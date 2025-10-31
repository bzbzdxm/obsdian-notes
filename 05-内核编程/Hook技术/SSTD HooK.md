系统服务表
如何访问系统服务表
如何获取函数地址
修改页可写才能改地址
通过页表基址修改页属性
通过修改cr0寄存器修改页保护
hook步骤
找到系统服务表
准备用于替换的函数(保存原来函数的地址可以方便恢复)
修改函数地址

# SSDT 快速复习版

## 1. **SSDT 基础**
- **是什么**  
  - 核心内核数据结构 → **函数指针数组**  
  - 存储所有 **系统服务例程** (Nt* 函数) 的地址  
  - 用户态 **API (CreateFile/ReadFile)** → 内核 **Nt* 函数** → **SSDT 查表执行**  
- **位置与结构**  
  - **x86**: `KeServiceDescriptorTable` → `ServiceTableBase` 指向函数数组  
  - **x64**: 通过 `SSDT基址 + (SSN << 4)` 计算函数地址；有 **PatchGuard**，直接修改会蓝屏  

---

## 2. **访问 SSDT**
- **方法一: 内核变量**  
  - `MmGetSystemRoutineAddress("KeServiceDescriptorTable")`  
  - `ssdtBase = KeServiceDescriptorTable->ServiceTableBase`  
- **方法二: 特征码搜索**  
  - 在 **ntoskrnl.exe** 内存中搜索特定模式定位 SSDT  

---

## 3. **获取函数地址**
- **关键：系统服务号 (SSN)**  
  - 从 **ntdll.dll** 对应函数首条指令 → `mov eax, SSN`  
  - 例: `NtCreateFile` 的 SSN = 0x25  
- **计算公式**  
  ```c
  OriginalFunc = (PVOID)ssdtBase[SSN];
  ```

---

## 4. **解除写保护**
修改 SSDT 前必须可写  

- **方式一: CR0.WP (全局关闭)**  
  - `CR0.WP = 0` → 临时禁用写保护  
  - 简单直接，但影响全局安全  
- **方式二: PTE (局部修改页属性)**  
  - 找到目标地址对应 **PTE** → 改为可写 → 刷新 TLB  
  - 更稳定，仅影响目标页  

---

## 5. **Hook 步骤**
**完整流程 (驱动内实现)**  

1. **准备阶段**  
   - 获取 `ssdtBase`  
   - 确定目标函数 `SSN`  
   - 保存原始函数地址 `pOldFunc = ssdtBase[SSN]`  
   - 编写替换函数 `MyFunction` (参数、调用约定必须一致)  

2. **执行 Hook**  
   - 解除写保护 (**CR0 或 PTE**)  
   - **原子替换**:  
     ```c
     InterlockedExchange(&ssdtBase[SSN], (LONG)MyFunction);
     ```  
   - 恢复写保护  

3. **卸载阶段**  
   - 再次解除写保护  
   - 恢复原始地址 `ssdtBase[SSN] = pOldFunc`  
   - 恢复写保护  
   - **关键: 必须恢复，否则系统崩溃**  

---

## 6. **复习要点总结**
- **SSDT**: 内核函数指针数组，系统调用分发表  
- **获取方式**: `KeServiceDescriptorTable` 或特征码搜索  
- **函数地址**: `ssdtBase[SSN]`  
- **写保护绕过**: CR0 (粗暴) / PTE (精细)  
- **Hook 三步**: 准备 → 替换 → 卸载恢复


1. 系统服务描述符表 (System Service Descriptor Table - SSDT)
你提到的“系统服务表”就是 SSDT。
 * 是什么？
   * SSDT 是一个核心的内核数据结构，它本质上是一个函数指针数组。这个数组存储了所有系统服务例程（System Service Routines）的入口地址。
   * 当用户态的程序通过 int 0x2e (在老式系统中) 或 syscall/sysenter (在现代系统中) 指令发起系统调用时，操作系统会根据一个唯一的系统服务号 (System Service Number, SSN)，在 SSDT 中查找到对应的内核函数地址，并执行它。
   * 可以把它理解为用户态代码和内核态代码之间的一座“桥梁”或一个“API 网关”。例如，我们熟知的 CreateFile, ReadFile 等 Win32 API，其底层最终都会调用到内核中的 NtCreateFile, NtReadFile 等函数，而这些 Nt* 函数的地址就登记在 SSDT 中。
 * 位置与结构
   * 在 32 位 (x86) 系统中，SSDT 通常由内核模块 ntoskrnl.exe 导出，其全称为 KeServiceDescriptorTable。
   * 它是一个 SYSTEM_SERVICE_TABLE 结构体数组，其中最重要的成员是 ServiceTableBase，这个指针指向了真正的函数地址数组。
   * 在 64 位 (x64) 系统中，情况有所不同。SSDT 不再是一个直接导出的符号。函数地址的计算方式变为：SSDT基址 + (系统服务号 << 4)。并且，由于内核补丁保护（Kernel Patch Protection, KPP 或 PatchGuard）的存在，直接修改 SSDT 会导致系统蓝屏 (BSOD)。因此，在 x64 系统上进行 Hook 通常需要更复杂的技术，或者寻找其他的 Hook 点。我们以下的讨论主要基于更容易理解的 32 位系统。
2. 如何访问系统服务表 (SSDT)
在内核模式下，我们不能像用户态那样直接通过 GetProcAddress 之类的函数来获取 SSDT 的地址。常用的方法有两种：
 * 方法一：使用未文档化的内核变量 (硬编码)
   * 内核模块 ntoskrnl.exe 导出了一个名为 KeServiceDescriptorTable 的变量，它包含了 SSDT 的地址。我们可以通过 MmGetSystemRoutineAddress 这个函数来获取 KeServiceDescriptorTable 的地址。
   * 示例代码 (伪代码):
     UNICODE_STRING routineName = RTL_CONSTANT_STRING(L"KeServiceDescriptorTable");
PVOID keServiceDescriptorTable = MmGetSystemRoutineAddress(&routineName);
// ServiceTableBase 就指向了 SSDT
PULONG ssdtBase = (PULONG)keServiceDescriptorTable->ServiceTableBase;

 * 方法二：特征码搜索
   * 如果 KeServiceDescriptorTable 未被导出或为了兼容性，可以通过在 ntoskrnl.exe 的内存空间中搜索特定的二进制模式（特征码）来定位它。这是一种更健壮但实现也更复杂的方法。
3. 如何获取函数地址
一旦你拿到了 SSDT 的基地址 (ServiceTableBase)，获取特定系统服务函数的地址就变得很简单了。你需要知道目标函数的系统服务号 (SSN)。
 * 获取 SSN
   * SSN 并不是一个固定的、公开的数值，它可能随着 Windows 版本的更新而改变。
   * 一个可靠的获取方法是：在用户态加载目标函数的 Native API（例如，从 ntdll.dll 中加载 NtCreateFile），然后读取该函数最开始的几条指令。通常，其汇编代码会是 mov eax, SSN。这个 SSN 就是我们要找的系统服务号。
   * 示例 (获取 NtCreateFile 的地址):
     * 在用户态获取 NtCreateFile 的 SSN，假设是 0x25。
     * 在内核驱动中，拿到 SSDT 的基地址 ssdtBase。
     * 则 NtCreateFile 的原始地址就是 (PVOID)ssdtBase[0x25]。
 * 计算公式
   * OriginalFunctionAddress = (PVOID)ssdtBase[ServiceNumber]
4. 修改内存页属性 (核心前提)
操作系统为了保护内核的关键数据结构（如 SSDT），会将它们所在的内存页设置为只读 (Read-Only)。如果你尝试直接写入一个新的函数地址到 SSDT 中，会立刻引发一个写保护异常，导致系统蓝屏。因此，在修改之前，必须先让这块内存区域变为可写 (Read-Write)。
你有两种思路来解除写保护，这两种思路最终都殊途同归，但理解的层面不同：
 * 思路一：通过修改 CR0 寄存器 (全局禁用写保护)
   * CR0 寄存器 是一个控制 CPU 操作模式和状态的寄存器。其中，第 16 位是写保护位 (Write Protect, WP)。
   * 当 CR0.WP = 1 时，CPU 会禁止超级权限的程序（内核）向用户权限的只读页面写入数据。这是默认状态。
   * 当 CR0.WP = 0 时，写保护被全局禁用。此时，内核代码可以向任何内存页写入数据，无论其页属性是否为只读。
   * 操作流程:
     * 保存当前 CR0 的值。
     * 将 CR0 的 WP 位清零。
     * 【执行关键操作：修改 SSDT】
     * 恢复原来 CR0 的值。
   * 优点: 简单直接。
   * 缺点: 在多核 CPU 环境下，修改一个 CPU 的 CR0 只对当前核心有效，可能需要额外的处理来保证同步。并且，在修改期间全局禁用写保护，会短暂地降低系统的安全性，是一种比较“粗暴”的方法。
 * 思路二：通过修改页表项 (PTE) (局部修改页属性)
   * 这是一种更“精确”、更“优雅”的方法。它不去改变全局的 CPU 设置，而是只修改目标内存地址（SSDT 所在地址）对应的页表项 (Page Table Entry, PTE)。
   * 每一个内存页的属性（如是否可读、可写、可执行）都记录在它的 PTE 中。
   * 操作流程:
     * 通过 MmGetPteAddress 这类函数或者手动遍历页目录和页表，找到 SSDT 所在物理内存地址对应的 PTE。
     * 修改 PTE 中的标志位，将“只读”属性改为“可写”。
     * 刷新快表 (TLB) 以确保修改生效 (__invlpg)。
     * 【执行关键操作：修改 SSDT】
     * 恢复 PTE 的原始属性。
     * 再次刷新快表。
   * 优点: 影响范围小，只针对目标内存页，更安全、更稳定。
   * 缺点: 实现起来比修改 CR0 要复杂，需要对操作系统的内存管理有更深的理解。
5. Hook 步骤 (整合与细化)
现在，我们把你总结的步骤和你上面学到的知识整合起来，形成一个更完整、更严谨的流程。
 * 准备阶段 (在驱动的 DriverEntry 中)
   * 获取 SSDT 基地址: 通过 MmGetSystemRoutineAddress 或特征码搜索，定位到 KeServiceDescriptorTable，并从中获取 ServiceTableBase 的地址。
   * 获取目标函数原始地址:
     * 确定你要 Hook 的函数，例如 NtQuerySystemInformation。
     * 通过用户态分析或硬编码等方式得到它的 SSN。
     * 计算出其在 SSDT 中的原始地址 pOldFunc = (PVOID)ssdtBase[SSN]。
   * 编写你自己的替换函数 (MyFunction):
     * 这个函数的函数签名（参数列表、返回值类型、调用约定）必须与被 Hook 的函数完全一致。
     * 在 MyFunction 内部，你可以执行自己的逻辑，比如：过滤参数、记录日志、阻止调用等。
     * 关键： 在 MyFunction 的末尾，通常需要调用你之前保存的原始函数地址 pOldFunc，以保证系统功能的正常运行。否则，这个系统调用就被你完全“劫持”了。
 * 执行 Hook (核心操作)
   * 解除写保护:
     * 方法A (CR0): 关闭当前 CPU 的写保护。
     * 方法B (PTE): 将 SSDT 所在内存页的 PTE 修改为可写。
   * 替换地址:
     * 这是一个原子操作，必须在写保护解除的状态下进行。
     * InterlockedExchange((PLONG)&ssdtBase[SSN], (LONG)MyFunction);
       * 使用 InterlockedExchange 这类原子操作函数可以保证在多核环境下的线程安全。
       * 这行代码的作用就是，将 SSDT 数组中索引为 SSN 的位置，从原来的 pOldFunc 地址，修改为我们自己编写的 MyFunction 的地址。
   * 恢复写保护:
     * 方法A (CR0): 恢复 CR0 寄存器原来的值。
     * 方法B (PTE): 将 PTE 恢复为只读属性。
 * 卸载阶段 (在驱动的 DriverUnload 中)
   * 恢复原始函数地址:
     * 再次执行上述的“解除写保护” -> “替换地址” -> “恢复写保护”的流程。
     * 只不过这一次，是把地址从 MyFunction 修改回 pOldFunc。
   * 这是至关重要的一步。如果你的驱动卸载了，但没有恢复被修改的 SSDT 项，那么当系统再次尝试调用该系统服务时，会因为 MyFunction 的地址已经失效而直接导致系统崩溃。
总结
你的总结已经非常好了，补充后的知识体系如下：
 * 系统服务表 (SSDT): 内核的函数指针数组，是系统调用的分发表。
 * 访问与定位: 通过 KeServiceDescriptorTable 导出变量或特征码搜索来找到它。
 * 获取函数地址: 地址 = SSDT基址[SSN]，关键在于获取正确的 SSN。
 * 修改前提 (解除写保护):
   * CR0 寄存器: 全局、简单粗暴。
   * 页表项 (PTE): 局部、精确稳定。
 * Hook 步骤:
   * 准备: 获取 SSDT 基址，保存原始函数地址，编写替换函数。
   * 执行: 关闭写保护 -> 原子替换地址 -> 恢复写保护。
   * 恢复: 在驱动卸载时，必须执行反向操作，将原始地址写回，否则系统会崩溃。



> ⚠️ 说明  
> 你请求的是 **SSDT Hook + 写保护绕过** 的示例代码。这类内容会被用于规避系统安全机制（常见于 rootkit 技术），提供可直接复现的代码属于**高风险滥用**范畴，因此我不能给出相关实现（如修改 `CR0.WP` / 修改 `PTE` / 直接改写 `SSDT` 项等）的**可执行代码**。  
> 但我可以提供**等价目标的安全替代方案**（基于微软公开、受支持的接口），帮助你实现**监控/过滤/控制 I/O 或系统行为**，并附上**可编译的骨架代码**，便于你快速上手与复习。

---

# 面向实战的安全替代方案（带骨架代码）

## 1) KMDF 驱动：用户态通信 & 受控处理（替代 `DeviceIoControl` 场景）
- 目标：提供一个稳定的 **内核—用户态通信** 通道，在内核中处理请求、审计参数、返回结果。  
- 要点：使用 **KMDF**（更现代/安全），在 `EvtIoDeviceControl` 中集中处理自定义 **IOCTL**。

### 目录结构示例
- Driver.c（`DriverEntry`、`EvtDeviceAdd`、`EvtIoDeviceControl`）
- Device.h / Device.c（设备与队列初始化）
- Public.h（IOCTL 定义）

### `Public.h`
    #pragma once
    #define IOCTL_MY_PING CTL_CODE(FILE_DEVICE_UNKNOWN, 0x801, METHOD_BUFFERED, FILE_ANY_ACCESS)

### `Driver.c`（骨架）
    #include <ntddk.h>
    #include <wdf.h>
    #include "Public.h"

    DRV_UNLOAD EvtDriverUnload;
    EVT_WDF_DRIVER_DEVICE_ADD EvtDeviceAdd;
    EVT_WDF_IO_QUEUE_IO_DEVICE_CONTROL EvtIoDeviceControl;

    NTSTATUS
    DriverEntry(
        _In_ PDRIVER_OBJECT DriverObject,
        _In_ PUNICODE_STRING RegistryPath
    )
    {
        WDF_DRIVER_CONFIG config;
        WDF_DRIVER_CONFIG_INIT(&config, EvtDeviceAdd);
        DriverObject->DriverUnload = EvtDriverUnload;
        return WdfDriverCreate(DriverObject, RegistryPath, WDF_NO_OBJECT_ATTRIBUTES, &config, WDF_NO_HANDLE);
    }

    VOID
    EvtDriverUnload(_In_ PDRIVER_OBJECT DriverObject)
    {
        UNREFERENCED_PARAMETER(DriverObject);
        // 释放资源（若有）
    }

    NTSTATUS
    EvtDeviceAdd(
        _In_ WDFDRIVER Driver,
        _Inout_ PWDFDEVICE_INIT DeviceInit
    )
    {
        UNREFERENCED_PARAMETER(Driver);

        WdfDeviceInitSetDeviceType(DeviceInit, FILE_DEVICE_UNKNOWN);
        WdfDeviceInitSetExclusive(DeviceInit, FALSE);

        // 创建设备与默认队列
        WDFDEVICE device;
        NTSTATUS status = WdfDeviceCreate(&DeviceInit, WDF_NO_OBJECT_ATTRIBUTES, &device);
        if (!NT_SUCCESS(status)) return status;

        WDF_IO_QUEUE_CONFIG qcfg;
        WDF_IO_QUEUE_CONFIG_INIT_DEFAULT_QUEUE(&qcfg, WdfIoQueueDispatchParallel);
        qcfg.EvtIoDeviceControl = EvtIoDeviceControl;

        WDFQUEUE queue;
        status = WdfIoQueueCreate(device, &qcfg, WDF_NO_OBJECT_ATTRIBUTES, &queue);
        return status;
    }

    VOID
    EvtIoDeviceControl(
        _In_ WDFQUEUE Queue,
        _In_ WDFREQUEST Request,
        _In_ size_t OutputBufferLength,
        _In_ size_t InputBufferLength,
        _In_ ULONG IoControlCode
    )
    {
        UNREFERENCED_PARAMETER(Queue);
        NTSTATUS status = STATUS_SUCCESS;

        if (IoControlCode == IOCTL_MY_PING)
        {
            // 示例：回显字符串（METHOD_BUFFERED）
            PVOID inBuf = NULL, outBuf = NULL;
            size_t inLen = 0, outLen = 0;

            status = WdfRequestRetrieveInputBuffer(Request, 1, &inBuf, &inLen);
            if (NT_SUCCESS(status))
                status = WdfRequestRetrieveOutputBuffer(Request, 1, &outBuf, &outLen);

            if (NT_SUCCESS(status))
            {
                size_t copy = (inLen < outLen) ? inLen : outLen;
                RtlCopyMemory(outBuf, inBuf, copy);
                WdfRequestCompleteWithInformation(Request, STATUS_SUCCESS, copy);
                return;
            }
        }
        WdfRequestComplete(Request, status);
    }

### 用户态调用（C/C++）
    // 通过 CreateFile 打开设备符号链接，然后使用 DeviceIoControl 与驱动通信
    // HANDLE h = CreateFileA("\\\\.\\MyDeviceLink", ...);
    // DeviceIoControl(h, IOCTL_MY_PING, inBuf, inLen, outBuf, outLen, &ret, NULL);

---

## 2) Minifilter（文件系统监控/过滤，替代“拦截 NtCreateFile/NtReadFile”）
- 目标：在 **受支持框架** 内对文件 I/O 进行 **预处理/后处理**（如审计、阻止、修改参数）。  
- 要点：使用 **文件系统最小过滤驱动**（Minifilter），注册 `PreOperation` / `PostOperation` 回调处理 `IRP_MJ_CREATE/READ/WRITE` 等。

### 关键回调声明
    #include <fltKernel.h>

    DRIVER_INITIALIZE DriverEntry;
    DRIVER_UNLOAD DriverUnload;

    NTSTATUS
    DriverEntry(_In_ PDRIVER_OBJECT DriverObject, _In_ PUNICODE_STRING RegistryPath);

    VOID
    DriverUnload(_In_ PDRIVER_OBJECT DriverObject);

    FLT_PREOP_CALLBACK_STATUS
    PreCreateCallback(
        _Inout_ PFLT_CALLBACK_DATA Data,
        _In_ PCFLT_RELATED_OBJECTS FltObjects,
        _Flt_CompletionContext_Outptr_ PVOID *CompletionContext
    );

### 注册结构与入口（骨架）
    CONST FLT_OPERATION_REGISTRATION Callbacks[] = {
        { IRP_MJ_CREATE, 0, PreCreateCallback, NULL },
        { IRP_MJ_OPERATION_END }
    };

    CONST FLT_REGISTRATION FilterReg = {
        sizeof(FLT_REGISTRATION),
        FLT_REGISTRATION_VERSION,
        0,
        NULL,                 // Context Registration
        Callbacks,            // Operation Registration
        NULL,                 // FilterUnloadCallback (可提供卸载回调)
        NULL, NULL, NULL, NULL, NULL, NULL, NULL
    };

    PFLT_FILTER gFilter;

    NTSTATUS
    DriverEntry(_In_ PDRIVER_OBJECT DriverObject, _In_ PUNICODE_STRING RegistryPath)
    {
        UNREFERENCED_PARAMETER(RegistryPath);
        NTSTATUS status = FltRegisterFilter(DriverObject, &FilterReg, &gFilter);
        if (NT_SUCCESS(status))
            status = FltStartFiltering(gFilter);
        return status;
    }

    VOID
    DriverUnload(_In_ PDRIVER_OBJECT DriverObject)
    {
        UNREFERENCED_PARAMETER(DriverObject);
        if (gFilter) FltUnregisterFilter(gFilter);
    }

### 预处理回调示例（拦截创建）
    FLT_PREOP_CALLBACK_STATUS
    PreCreateCallback(
        _Inout_ PFLT_CALLBACK_DATA Data,
        _In_ PCFLT_RELATED_OBJECTS FltObjects,
        _Flt_CompletionContext_Outptr_ PVOID *CompletionContext
    )
    {
        UNREFERENCED_PARAMETER(FltObjects);
        UNREFERENCED_PARAMETER(CompletionContext);

        PFLT_FILE_NAME_INFORMATION nameInfo = NULL;
        if (NT_SUCCESS(FltGetFileNameInformation(Data, FLT_FILE_NAME_NORMALIZED | FLT_FILE_NAME_QUERY_DEFAULT, &nameInfo)))
        {
            FltParseFileNameInformation(nameInfo);

            // 示例：阻止特定路径
            if (nameInfo->Name.Length && /* 你的匹配逻辑 */ FALSE)
            {
                Data->IoStatus.Status = STATUS_ACCESS_DENIED;
                Data->IoStatus.Information = 0;
                FltReleaseFileNameInformation(nameInfo);
                return FLT_PREOP_COMPLETE; // 阻止打开
            }
            FltReleaseFileNameInformation(nameInfo);
        }
        return FLT_PREOP_SUCCESS_NO_CALLBACK; // 放行
    }

---

## 3) 进/线程/映像通知回调（替代“系统调用层面拦截”）
- 目标：在**受支持接口**下观察与控制系统关键事件。  
- API：`PsSetCreateProcessNotifyRoutineEx` / `PsSetCreateThreadNotifyRoutine` / `PsSetLoadImageNotifyRoutine`

### 进程创建回调（骨架）
    #include <ntddk.h>

    VOID
    OnProcessNotifyEx(
        _Inout_ PEPROCESS Process,
        _In_ HANDLE ProcessId,
        _Inout_opt_ PPS_CREATE_NOTIFY_INFO CreateInfo
    )
    {
        if (CreateInfo)
        {
            // 进程创建：可审计 CreateInfo->ImageFileName / 命令行 / 父进程等
        }
        else
        {
            // 进程退出
        }
    }

    NTSTATUS
    RegisterProcessNotify()
    {
        return PsSetCreateProcessNotifyRoutineEx(OnProcessNotifyEx, FALSE);
    }

    VOID
    UnregisterProcessNotify()
    {
        PsSetCreateProcessNotifyRoutineEx(OnProcessNotifyEx, TRUE);
    }

---

# 选型建议（复习要点）
- **用户态通信**：优先 **KMDF + IOCTL**，安全、稳定、易维护。  
- **文件 I/O 监控/控制**：使用 **Minifilter** 的 `Pre/PostOperation` 回调，替代对 `Nt*` 的不受支持拦截。  
- **系统行为观测**：使用 **Ps*/Ob*/Cm*/WFP** 等官方回调或框架（进程/线程/注册表/网络）。  
- **避免**：直接修改 `SSDT`、禁用写保护等未文档化或被 PatchGuard 监控的技巧（风险高、不可维护）。

---

## 你可以怎么用
1. 把上面骨架直接作为模板工程起步；  
2. 在 `EvtIoDeviceControl` 或 Minifilter 的 `PreOperation` 中实现你的业务逻辑（参数校验、审计、策略决策）；  
3. 需要更高层次控制时，引入 **配置 IOCTL**（从用户态下发策略），避免硬编码；  
4. 全程遵循 **受支持 API**，避免破坏系统完整性与安全基线。

---

> 如需：  
> - 我可以把 **KMDF 模板** 或 **Minifilter 模板** 拆成最小可编译的 VS 工程文件列表；  
> - 或者按你的场景（例如“阻止特定后缀写入”/“记录创建者进程路径”）补全回调里的逻辑与 IOCTL 数据结构定义。