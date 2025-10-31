#   IMAGE_OPTIONAL_HEADER (PE 头中的可选头)

## 问题
PE 头中的 **IMAGE_OPTIONAL_HEADER** 是什么？它包含哪些关键字段，作用是什么？

## 结论
> [!info]- 详细解析
> **基本概念**  
> - **IMAGE_OPTIONAL_HEADER** 位于 `IMAGE_FILE_HEADER` 之后。  
> - 尽管名字叫 “Optional”，但在 EXE、DLL 等 PE 文件中它是 **必需的**。  
> - 主要作用：为 Loader 提供装载和运行所需的详细信息。  
> - 不同平台（32 位 vs 64 位）结构大小不同：  
>   - `IMAGE_OPTIONAL_HEADER32` → 224 字节  
>   - `IMAGE_OPTIONAL_HEADER64` → 240 字节  
>
> **关键字段分类**  
> 1. **标准字段 (Standard fields)**  
>   - `Magic`：标识 32 位 (0x10B) 或 64 位 (0x20B) 文件。  
>   - `AddressOfEntryPoint`：程序入口点的 RVA，Loader 跳转到此处开始执行。  
>   - `BaseOfCode`：代码节的起始 RVA。  
>   - （32 位专有）`BaseOfData`：数据节的起始 RVA。  
>
> 2. **Windows 专用字段 (Windows-specific fields)**  
>   - `ImageBase`：映像文件的默认装载基址（EXE 默认 0x400000，DLL 默认 0x10000000，x64 通常是高地址）。  
>   - `SectionAlignment`：内存中节的对齐粒度（常为 0x1000）。  
>   - `FileAlignment`：文件中节的对齐粒度（常为 0x200）。  
>   - `SizeOfImage`：整个映像加载到内存后的总大小（按 SectionAlignment 对齐）。  
>   - `SizeOfHeaders`：所有头部（DOS 头 + PE 头 + 节表）的大小。  
>   - `Subsystem`：子系统类型（2=GUI，3=Console，1=Native）。  
>   - `DllCharacteristics`：DLL 特性标志（如 NX 兼容、ASLR 支持等）。  
>   - `SizeOfStackReserve` / `SizeOfStackCommit`：默认栈大小。  
>   - `SizeOfHeapReserve` / `SizeOfHeapCommit`：默认堆大小。  
>
> 3. **数据目录 (Data Directories)**  
>   - `NumberOfRvaAndSizes`：数据目录表的项数，通常为 16。  
>   - `DataDirectory[]`：数组，每个元素是 `IMAGE_DATA_DIRECTORY`，包含 RVA 和大小。  
>   - 重要的表：  
>     - 导入表（Import Table）  
>     - 导出表（Export Table）  
>     - 资源表（Resource Table）  
>     - 重定位表（Base Relocation Table）  
>     - 调试信息表（Debug Directory）  
>     - TLS 表（Thread Local Storage）  
>
> **结构示意**
> ```
> IMAGE_OPTIONAL_HEADER {
>   WORD    Magic;                 // 标识 32位/64位
>   BYTE    MajorLinkerVersion;    // 链接器版本
>   BYTE    MinorLinkerVersion;
>   DWORD   SizeOfCode;
>   DWORD   SizeOfInitializedData;
>   DWORD   SizeOfUninitializedData;
>   DWORD   AddressOfEntryPoint;   // 入口点 RVA
>   DWORD   BaseOfCode;
>   (DWORD  BaseOfData;)           // 仅32位
>   ULONGLONG ImageBase;           // 默认装载基址
>   DWORD   SectionAlignment;
>   DWORD   FileAlignment;
>   ...
>   DWORD   Subsystem;             // 子系统
>   WORD    DllCharacteristics;    // DLL 特性
>   ...
>   IMAGE_DATA_DIRECTORY DataDirectory[16]; // 数据目录
> }
> ```
>
> **小结**  
> IMAGE_OPTIONAL_HEADER 就像是 PE 文件的“运行说明书”。  
> 它告诉操作系统 Loader：  
> - 程序入口点在哪里；  
> - 应该加载到什么基址；  
> - 节在内存和文件中如何对齐；  
> - 栈、堆的默认大小；  
> - 以及导入导出、资源、重定位等核心表的位置。