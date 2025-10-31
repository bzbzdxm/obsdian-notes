# PE 头 (NT Headers)
[[NT头多大]]

## 问题
PE 文件结构中的 PE 头 (NT Headers) 是什么？它包含哪些部分，作用是什么？

## 结论
> [!info]- 详细解析
> **基本概念**  
> - PE 头的正式名称是 **IMAGE_NT_HEADERS**。  
> - 位置：由 DOS 头中的 `e_lfanew` 指定偏移。  
> - 作用：标识文件是一个 PE 格式，并提供文件的总体信息，包括机器架构、节数量、可选头位置等。  
>
> **组成部分**  
> 1. **Signature (签名)**  
>    - 固定 4 字节，值为 `"PE\0\0"` (50 45 00 00)。  
>    - 用于标识该文件为有效的 PE 文件。  
>
> 2. **File Header (IMAGE_FILE_HEADER)**  
>    - 描述文件的基本信息，大小固定为 20 字节。  
>    - 关键字段：  
>      - `Machine`：目标 CPU 架构（0x14c 表示 x86，0x8664 表示 x64）。  
>      - `NumberOfSections`：节的数量。  
>      - `TimeDateStamp`：时间戳，编译时生成。  
>      - `SizeOfOptionalHeader`：可选头大小。  
>      - `Characteristics`：文件属性标志（如 EXE/DLL、是否可执行、32 位或 64 位等）。  
>
> 3. **Optional Header (IMAGE_OPTIONAL_HEADER)**  
>    - 尽管名字叫“可选”，但在正常的 EXE/DLL 文件里 **必不可少**。  
>    - 提供程序加载和运行所需的关键信息。  
>    - 内容包括：  
>      - `AddressOfEntryPoint`：程序入口点的 RVA。  
>      - `ImageBase`：默认装载基址。  
>      - `SectionAlignment` / `FileAlignment`：内存对齐与文件对齐。  
>      - `Subsystem`：子系统类型（GUI / 控制台 / 驱动）。  
>      - `DataDirectory[]`：一张表，指向导入表、导出表、资源表、重定位表等。  
>
> **结构层次 (IMAGE_NT_HEADERS)**  
> ```
> IMAGE_NT_HEADERS
> ├── Signature ("PE\0\0")
> ├── IMAGE_FILE_HEADER
> └── IMAGE_OPTIONAL_HEADER
> ```
>
> **小结**  
> PE 头是 PE 文件的“核心入口”，操作系统 Loader 通过它确认文件类型、架构、节数量，以及如何加载和运行。它相当于程序的“身份证 + 加载说明书”。