# Windows 内核常用表

## 执行控制
- **SSDT (System Service Descriptor Table)**
  → 系统调用分发表，用户态 syscall 入口
- **IDT (Interrupt Descriptor Table)**
  → 中断/异常入口，分发到对应 ISR
- **GDT (Global Descriptor Table)**
  → 段描述符，保护模式/64位兼容

## 内存管理
- **页表 (Page Tables: PML4 → PDPT → PD → PT)**
  → 虚拟地址 → 物理地址
- **TLB (Translation Lookaside Buffer)**
  → 页表缓存，非严格意义的“表”

## 对象与资源
- **对象表 (Object Table)**
  → 全局对象管理 (进程、线程、文件、事件等)
- **句柄表 (Handle Table)**
  → 用户态句柄 → 内核对象
- **进程/线程表**
  → EPROCESS / ETHREAD 链表 & 哈希表
- **内核调度器队列**
  → 就绪线程表、等待队列

## 驱动层
- **DRIVER_OBJECT**
  → 每个驱动对应，挂接 MajorFunction 表
- **DEVICE_OBJECT**
  → 驱动管理的设备对象链表

## 文件加载 (PE 结构)
- **导入表 (Import Table)**
  → 模块依赖 API
- **导出表 (Export Table)**
  → 模块提供 API




# Windows 内核常用表（补充版）

## 执行控制
- **SSDT (System Service Descriptor Table)**
  → 系统调用分发表，用户态 syscall 入口  
  ▸ 分为 KeServiceDescriptorTable（内核）和 KeServiceDescriptorTableShadow（GUI 线程扩展）  
  ▸ 32位系统中常被 Rootkit Hook，64位启用 PatchGuard 后受保护  
  ▸ 通过 `Nt*` / `Zw*` 函数索引进入内核

- **IDT (Interrupt Descriptor Table)**
  → 中断/异常入口，分发到对应 ISR  
  ▸ 包含 256 个中断向量，0~31 为 CPU 异常，32+ 为外部/可编程中断  
  ▸ 每项为 16 字节门描述符（64位为 16 字节 Interrupt Gate）  
  ▸ 可通过 `lidt` / `sidt` 指令读写，Ring0 权限要求

- **GDT (Global Descriptor Table)**
  → 段描述符，保护模式/64位兼容  
  ▸ 存储代码段、数据段、TSS 等描述符，64位下段基址/限长大多忽略  
  ▸ FS/GS 段寄存器在64位下用于指向 KPCR（处理器控制区）  
  ▸ 通过 `lgdt` / `sgdt` 指令操作

## 内存管理
- **页表 (Page Tables: PML4 → PDPT → PD → PT)**
  → 虚拟地址 → 物理地址  
  ▸ 四级页表结构（x64），支持 48 位虚拟地址空间（Canonical Address）  
  ▸ 每级表项 512 项，每项 8 字节，支持大页（2MB/1GB）  
  ▸ 页属性：NX（执行禁用）、RW、P（存在）、A/D（访问/脏位）等

- **TLB (Translation Lookaside Buffer)**
  → 页表缓存，非严格意义的“表”  
  ▸ 分为指令 TLB 与数据 TLB，多级缓存结构（L1/L2）  
  ▸ 刷新方式：`invlpg` 指令、CR3 重载、任务切换  
  ▸ 支持 PCID（进程上下文ID）优化 TLB 刷新（Windows 10+）

## 对象与资源
- **对象表 (Object Table)**
  → 全局对象管理 (进程、线程、文件、事件等)  
  ▸ 由对象管理器（Ob）维护，根目录为 `\`，如 `\BaseNamedObjects`、`\Device`  
  ▸ 对象头含引用计数、安全描述符、对象类型指针等  
  ▸ 可通过 `!object`（WinDbg）或 `NtQueryObject` 查询

- **句柄表 (Handle Table)**
  → 用户态句柄 → 内核对象  
  ▸ 每个进程拥有独立句柄表（`_HANDLE_TABLE`），存储在 `EPROCESS` 中  
  ▸ 句柄值为索引，低2位保留（保护属性），实际指向 `HANDLE_TABLE_ENTRY`  
  ▸ 支持继承、复制、关闭，通过 `NtDuplicateObject` / `NtClose` 操作

- **进程/线程表**
  → EPROCESS / ETHREAD 链表 & 哈希表  
  ▸ `EPROCESS`：进程核心结构，含句柄表、VAD 树、PEB、Token、Job 链接等  
  ▸ `ETHREAD`：线程核心结构，含 TEB、KTHREAD、起始地址、等待状态等  
  ▸ 通过 `PsActiveProcessHead` 全局链表遍历，也可用 `PsLookupProcessByProcessId`

- **内核调度器队列**
  → 就绪线程表、等待队列  
  ▸ 调度器维护每 CPU 的 `KPRCB`，含当前线程、就绪队列（按优先级分 32 个）  
  ▸ 等待对象使用 `DISPATCHER_HEADER`，支持事件、互斥体、信号量等同步原语  
  ▸ 线程状态：Running, Ready, Waiting, Terminated 等（`THREAD_STATE`）

## 驱动层
- **DRIVER_OBJECT**
  → 每个驱动对应，挂接 MajorFunction 表  
  ▸ 包含驱动名、设备对象链表、DriverStart/Size、分发函数表（28+项）  
  ▸ 初始化由 `DriverEntry` 完成，卸载由 `DriverUnload` 回调  
  ▸ 可通过 `IoGetDriverObject` 或 `!drvobj`（WinDbg）查看

- **DEVICE_OBJECT**
  → 驱动管理的设备对象链表  
  ▸ 表示一个设备或过滤层，含设备类型、栈大小、挂载驱动对象、设备扩展  
  ▸ 支持命名（`\Device\XXX`）或匿名，可被符号链接（`\??\XXX`）访问  
  ▸ I/O 请求通过设备栈向下传递，由 `IRP` + `IO_STACK_LOCATION` 驱动

## 文件加载 (PE 结构)
- **导入表 (Import Table)**
  → 模块依赖 API  
  ▸ 位于 `.idata` 节区，由 `IMAGE_IMPORT_DESCRIPTOR` 数组构成  
  ▸ 包含 DLL 名、INT（导入名称表）、IAT（导入地址表）  
  ▸ 加载器填充 IAT 为真实函数地址，支持绑定导入与延迟加载

- **导出表 (Export Table)**
  → 模块提供 API  
  ▸ 位于 `.edata` 或 `.rdata`，由 `IMAGE_EXPORT_DIRECTORY` 描述  
  ▸ 包含函数名数组、序号数组、地址数组，支持按名或按序号导出  
  ▸ `GetProcAddress` 通过此表解析函数地址，支持转发（如 `NTDLL.RtlXXX -> KERNEL32.RtlXXX`）