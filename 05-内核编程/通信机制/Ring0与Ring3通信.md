
设备对象 msg结构体与irp结构体
内核能够接收消息的只能是设备对象
如何创建设备对象
设置交互数据格式
交互方式包括 缓冲区方式读写,直接方式读写,其它方式读写
创建符号链接名称
设置分发方式和卸载函数
创建符号链接
irp与派遣函数
irp的类型
派遣函数在哪里注册
派遣函数的格式
通过irp mj device control交互数据
# Windows **0环** 与 **3环** 通信核心概念 (快速复习版)

## 一、 **核心思想**
- **隔离与权限**: 用户程序在 **3环 (用户态)**，权限低；内核和驱动在 **0环 (内核态)**，权限高。  
- **通信目的**: **3环** 程序不能直接操作硬件，必须请求 **0环** 的驱动来完成特权操作。  
- **核心载体**: **IRP (I/O请求包)** 是所有通信的“信使”。  

---

## 二、 **通信的“三步走”：建立连接**
为了让 **3环应用** 能找到并与 **0环驱动** 通信，驱动在加载时 (**DriverEntry 函数**) 必须完成以下三件事：  

1. **创建设备对象 (DEVICE_OBJECT)**  
   - **作用**: 作为驱动在内核中的“终点”或“代表”，用来接收 **IRP**。  
   - **函数**: `IoCreateDevice`  
   - **命名**: 内核路径，如 `\Device\MyDeviceName` (**3环不可直接访问**)。  

2. **创建符号链接 (Symbolic Link)**  
   - **作用**: 给内核的设备对象起一个 **3环用户态能看到的“别名”**。  
   - **函数**: `IoCreateSymbolicLink`  
   - **命名**: 用户态路径，如 `\??\MyDeviceLink`。  
   - **结果**: 用户程序可以通过  
     ```CreateFile("\\\\.\\MyDeviceLink", ...)```  
     来打开设备，获得一个 **句柄 (Handle)**。  

3. **注册派遣函数 (Dispatch Function)**  
   - **作用**: 为不同类型的请求 (如读、写、控制) 指定处理函数。  
   - **方法**: 设置 `DriverObject->MajorFunction` 数组的函数指针。  
     - `MajorFunction[IRP_MJ_CREATE]`  -> 处理 **CreateFile** 请求  
     - `MajorFunction[IRP_MJ_CLOSE]`   -> 处理 **CloseHandle** 请求  
     - `MajorFunction[IRP_MJ_DEVICE_CONTROL]` -> 处理 **DeviceIoControl** 请求  

---

## 三、 **核心机制：IRP 与派遣**
- **IRP (I/O Request Packet)**:  
  - 一个数据结构，封装了 I/O 请求的全部信息 (**请求类型、缓冲区地址、长度**等)。  
  - 当用户调用 **ReadFile, WriteFile, DeviceIoControl** 时，I/O管理器会创建 IRP 并发送给驱动。  

- **派遣函数 (Dispatch Routine)**:  
  - 驱动中用于处理特定类型 **IRP** 的函数。  
  - 所有派遣函数原型相同：  
    ```NTSTATUS MyDispatch(PDEVICE_OBJECT pDeviceObject, PIRP pIrp);```  

---

## 四、 **关键流程：DeviceIoControl 自定义通信**
这是最常用、最灵活的通信方式。  

1. **定义控制码 (IOCTL)**  
   - 使用 **CTL_CODE 宏** 创建一个唯一的 32 位数字。  
   - 它打包了 **设备类型、功能码、传输方式、访问权限** 四个信息。  

2. **3环 (用户态) 调用**  
   - `DeviceIoControl(hDevice, MY_IOCTL, inBuffer, inSize, outBuffer, outSize, ...)`  

3. **0环 (内核态) 处理 (在派遣函数中)**  
   - I/O管理器创建 **IRP_MJ_DEVICE_CONTROL 类型的 IRP**。  
   - 驱动的派遣函数被调用。  
   - 驱动从 IRP 中解析出 **IOCTL 和缓冲区信息**。  
   - 根据 IOCTL 执行相应操作，并与用户缓冲区交换数据。  
   - 设置完成状态:  
     - `pIrp->IoStatus.Status`  
     - 返回数据长度 `pIrp->IoStatus.Information`  
   - 调用 `IoCompleteRequest(pIrp, IO_NO_INCREMENT)` 完成请求。  

---

## 五、 **数据交换的三种方式**

| **传输方式** | **核心机制** | **数据访问 (驱动侧)** | **优点** | **缺点** |
|---|---|---|---|---|
| **缓冲方式 (METHOD_BUFFERED)** | I/O管理器在内核分配系统缓冲区，并进行两次数据拷贝。 | `pIrp->AssociatedIrp.SystemBuffer` | 简单、安全，驱动只操作内核内存。 | 性能较低，不适合大数据。 |
| **直接方式 (METHOD_IN/OUT_DIRECT)** | I/O管理器将用户缓冲区锁定并映射到内核地址空间。 | 通过 **MDL (`pIrp->MdlAddress`)** 获取内核虚拟地址。 | 性能高，避免了拷贝，适合大数据。 | 比缓冲方式复杂。 |
| **其他方式 (METHOD_NEITHER)** | 直接将用户缓冲区的虚拟地址传递给驱动。 | `pIrp->UserBuffer` | 性能极高。 | 极其危险，驱动必须自行验证地址、处理异常。 |

---

## 六、 **驱动的“善后工作”：卸载**
- **目的**: 安全地释放所有资源，防止内存泄漏。  
- **注册**: 在 **DriverEntry** 中设置 `pDriverObject->DriverUnload` 指向卸载函数。  
- **卸载函数 (Unload Routine) 的任务 (与创建顺序相反)**:  
  1. 删除符号链接: `IoDeleteSymbolicLink`  
  2. 删除设备对象: `IoDeleteDevice`




# Windows 内核 <font color="red">0环</font> 与 <font color="cyan">3环</font> 通信核心概念总结

## 概述

在 **Windows** 操作系统中，为了保护系统的稳定性和安全性，代码执行被严格划分为不同的权限级别，即**保护环 (Protection Rings)**。

- **<font color="cyan">Ring 3 (3环)</font>**: 用户态应用程序运行在权限较低的3环。
- **<font color="red">Ring 0 (0环)</font>**: 操作系统内核和驱动程序则运行在权限最高的0环。

<font color="cyan">3环</font>的应用程序**不能**直接访问硬件或内核数据，必须通过一系列的机制向<font color="red">0环</font>的内核模式驱动程序提出请求，才能完成需要更高权限的操作。这个过程的核心就是 **<font color="red">0环</font>与<font color="cyan">3环</font>的通信**。下面我们将围绕您提出的关键词，对这一通信机制的关键组件和流程进行梳理。

---

## 1. 设备对象 (Device Object)

在Windows内核中，**`DEVICE_OBJECT`** 是一个核心的数据结构。它由操作系统用来表示一个逻辑、虚拟或物理设备。

* **<font color="orange">通信的内核终点</font>**: 从本质上讲，内核中能够直接接收和处理来自用户态I/O请求的实体就是**设备对象**。用户态应用程序通过API（如 `CreateFile`）打开的"设备"，实际上就是打开了一个指向内核中某个设备对象的句柄。
* **<font color="orange">驱动的代表</font>**: 每个驱动程序都会为其管理的每个设备创建一个或多个设备对象。当I/O管理器收到一个针对特定设备的请求时，它会将这个请求传递给该设备对应的设备对象所关联的驱动程序。

---

## 2. 如何创建设备对象

在驱动程序的入口点函数 **`DriverEntry`** 中，一个关键的任务就是创建设备对象，以便用户态应用程序可以找到并与之通信。

* **调用 `IoCreateDevice` 函数**: 驱动程序通过调用 **`IoCreateDevice`** 或 **`IoCreateDeviceSecure`** 函数来创建一个设备对象。
* **函数原型 (简化)**:
    ```c
    NTSTATUS IoCreateDevice(
      IN PDRIVER_OBJECT   DriverObject,         // 驱动对象指针
      IN ULONG            DeviceExtensionSize,  // 设备扩展大小
      IN PUNICODE_STRING  DeviceName,           // 设备名称
      IN DEVICE_TYPE      DeviceType,           // 设备类型
      IN ULONG            DeviceCharacteristics,// 设备特性
      IN BOOLEAN          Exclusive,            // 是否独占
      OUT PDEVICE_OBJECT *DeviceObject          // 返回创建的设备对象指针
    );
    ```
* **设备名称**: **`DeviceName`** 参数非常重要，它指定了设备在内核对象命名空间中的路径，通常格式为 `\Device\MyDeviceName`。这个名字是**内核级**的，用户态通常不能直接访问。

---

## 3. 创建符号链接 (Symbolic Link)

由于用户态应用程序无法直接通过内核中的 `\Device\XXX` 路径访问设备对象，为了让应用程序能够方便地“看到”并打开设备，我们需要创建一个**符号链接**。

* **目的**: 符号链接为内核中的设备对象起了一个**用户态可见的“别名”**。
* **创建函数 `IoCreateSymbolicLink`**:
    ```c
    NTSTATUS IoCreateSymbolicLink(
      IN PUNICODE_STRING SymbolicLinkName, // 符号链接名 (用户态可见)
      IN PUNICODE_STRING DeviceName        // 指向的设备名 (内核态)
    );
    ```
* **符号链接名称**: **`SymbolicLinkName`** 的格式通常是 `\??\MyDeviceLink` 或 `\DosDevices\MyDeviceLink`。例如，`\??\HelloWorld`。创建成功后，用户态应用程序就可以通过调用 `CreateFile("\\\\.\\HelloWorld", ...)` 来打开这个设备，从而与我们的驱动进行通信。

---

## 4. IRP (I/O请求包) 与 派遣函数 (Dispatch Function)

**IRP (I/O Request Packet)** 是整个Windows I/O模型的核心。它是一个数据结构，封装了关于一个I/O操作的所有信息。当用户态程序调用 `ReadFile`, `WriteFile`, 或 `DeviceIoControl` 等函数时，I/O管理器会创建一个IRP，并将其发送给目标设备对象对应的驱动程序。

### IRP的类型 (Major Function Codes)

IRP通过**主功能码 (Major Function Code)** 来区分请求的类型。一些常见的类型包括：

* **`IRP_MJ_CREATE`**: 当应用程序调用 `CreateFile` 打开设备时产生。
* **`IRP_MJ_CLOSE`**: 当应用程序调用 `CloseHandle` 关闭设备句柄时产生。
* **`IRP_MJ_READ`**: 对应 `ReadFile` 请求。
* **`IRP_MJ_WRITE`**: 对应 `WriteFile` 请求。
* **`IRP_MJ_DEVICE_CONTROL`**: 对应 `DeviceIoControl` 请求，这是最常用和灵活的自定义通信方式。

### 派遣函数在哪里注册？

**派遣函数 (Dispatch Routine)** 是驱动程序中用于处理特定类型IRP的函数。驱动程序必须在 **`DriverEntry`** 函数中，通过设置**驱动对象 (`DRIVER_OBJECT`)** 的 **`MajorFunction`** 成员来注册这些函数。`MajorFunction` 是一个函数指针数组。

```c
// 在 DriverEntry 中注册派遣函数
pDriverObject->MajorFunction[IRP_MJ_CREATE] = MyDispatchCreate;
pDriverObject->MajorFunction[IRP_MJ_CLOSE] = MyDispatchClose;
pDriverObject->MajorFunction[IRP_MJ_DEVICE_CONTROL] = MyDispatchDeviceControl;

// 注册卸载函数
pDriverObject->DriverUnload = MyDriverUnload;
```

### 派遣函数的格式

所有派遣函数都遵循相同的函数原型：
```c
NTSTATUS MyDispatchFunction(
  IN PDEVICE_OBJECT pDeviceObject, // 指向目标设备对象
  IN PIRP           pIrp           // 指向描述请求的IRP
);
```

---

## 5. 数据交互方式

当用户态和内核态需要交换数据时（例如通过`ReadFile`, `WriteFile`, `DeviceIoControl`），内存的访问和管理至关重要。主要有以下几种方式：

### 缓冲区方式读写 (Buffered I/O - `METHOD_BUFFERED`)

* **工作方式**: I/O管理器在内核空间分配一块与用户缓冲区同样大小的**系统缓冲区**。
    * **写操作** (`WriteFile`/`DeviceIoControl` Input): I/O管理器将用户态缓冲区的数据**拷贝到**内核的系统缓冲区，驱动程序直接操作这个系统缓冲区。
    * **读操作** (`ReadFile`/`DeviceIoControl` Output): 驱动程序将数据写入系统缓冲区，I/O管理器在请求完成时，再将数据从系统缓冲区**拷贝回**用户态缓冲区。
* **数据访问**: 驱动通过 **`pIrp->AssociatedIrp.SystemBuffer`** 指针访问这块内核缓冲区。
* **<font color="green">优点</font>**: 简单、安全。因为驱动只访问内核内存，不会意外地访问到无效的用户地址。
* **<font color="red">缺点</font>**: 有**两次数据拷贝**，对于大量数据的传输，性能开销较大。

### 直接方式读写 (Direct I/O - `METHOD_IN_DIRECT` / `METHOD_OUT_DIRECT`)

* **工作方式**: I/O管理器将用户态的物理内存页面**锁定**，然后将这些物理页面**映射**到内核的地址空间。
* **数据访问**: 驱动程序通过**内存描述符列表 (MDL - `pIrp->MdlAddress`)** 来获取这块内存的内核虚拟地址，然后直接对这块内存进行读写。
* **<font color="green">优点</font>**: **避免了数据拷贝**，性能较高，适合大数据量传输。
* **<font color="red">缺点</font>**: 比缓冲区方式复杂。

### 其他方式读写 (Neither I/O - `METHOD_NEITHER`)

* **工作方式**: I/O管理器**不创建**任何系统缓冲区或MDL，直接将用户态缓冲区的**虚拟地址**传递给驱动程序。
* **数据访问**: 驱动通过 **`pIrp->UserBuffer`** 直接获得用户态地址。
* **<font color="red">风险</font>**: **<font color="red">极其危险</font>**。驱动程序必须自行处理所有安全问题：
    * **验证地址**: 必须检查该地址是否在当前进程的用户空间内。
    * **异常处理**: 所有对用户地址的访问都必须放在 **`try/except`** 块中，因为该内存页面可能在任何时候被换出或变得无效。
* **适用场景**: 极少数需要极高性能且能确保安全的场景。

---

## 6. 通过 `IRP_MJ_DEVICE_CONTROL` 交互数据

**`DeviceIoControl`** 是实现用户态和内核态自定义通信最灵活的方式。

1.  **定义控制码 (IOCTL)**: 首先需要使用 **`CTL_CODE`** 宏定义一个或多个IOCTL。这个宏会把设备类型、功能代码、传输方式和访问权限打包成一个32位的控制码。
    ```c
    #define MY_IOCTL CTL_CODE(FILE_DEVICE_UNKNOWN, 0x800, METHOD_BUFFERED, FILE_ANY_ACCESS)
    ```
2.  **用户态调用**: 应用程序使用 **`DeviceIoControl`** 函数，传入设备句柄、定义的IOCTL、输入/输出缓冲区等参数来发起请求。
3.  **内核态处理**:
    * I/O管理器创建 `IRP_MJ_DEVICE_CONTROL` 类型的IRP。
    * 驱动中对应的派遣函数 (`MyDispatchDeviceControl`) 被调用。
    * 驱动从IRP的堆栈位置 (**`IO_STACK_LOCATION`**) 中获取IOCTL、输入输出缓冲区长度等信息。
    * 根据之前定义的传输方式（如 `METHOD_BUFFERED`）访问缓冲区，执行相应操作。
    * 操作完成后，设置IRP的完成状态（**`pIrp->IoStatus.Status`**）和信息（**`pIrp->IoStatus.Information`**，如返回的数据长度）。
    * 调用 **`IoCompleteRequest`** 完成IRP。

---

## 7. 设置卸载函数 (Unload Routine)

一个编写良好的驱动程序必须能够被安全地卸载。这需要一个卸载函数，并在**`DriverEntry`**中注册它。

```c
// 在 DriverEntry 中注册
pDriverObject->DriverUnload = MyDriverUnload;
```
id1((Some text))

卸载函数 **`MyDriverUnload`** 负责释放在`DriverEntry`中申请的所有资源，主要包括：

* **删除符号链接**: 调用 **`IoDeleteSymbolicLink`**。
* **删除设备对象**: 调用 **`IoDeleteDevice`**。
