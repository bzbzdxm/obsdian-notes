# IMAGE_FILE_HEADER (PE 头中的文件头)

## 问题
PE 头中的 **IMAGE_FILE_HEADER** 是什么？它有哪些关键字段，作用是什么？

## 结论
> [!info]- 详细解析
> **基本概念**  
> - **IMAGE_FILE_HEADER** 又称 **COFF File Header**，大小固定为 20 字节。  
> - 位于 `"PE\0\0"` 签名之后，用于描述文件的基本信息（目标平台、节数量、属性等）。  
> - 可以看作是 PE 文件的“总体概况表”。  
>
> **关键字段**  
> - `Machine` (2 字节)：目标 CPU 架构  
>   - 0x14c → Intel 386 (x86)  
>   - 0x8664 → x64  
>   - 0x1c0 → ARM  
> - `NumberOfSections` (2 字节)：节的数量，对应后续的 Section Table 项数。  
> - `TimeDateStamp` (4 字节)：时间戳，编译器生成，值为从 1970-01-01 UTC 起的秒数。  
> - `PointerToSymbolTable` / `NumberOfSymbols` (8 字节)：调试符号表位置和数量，一般为 0（除非是目标文件而不是最终 PE）。  
> - `SizeOfOptionalHeader` (2 字节)：可选头大小，通常为 0xE0 (32 位) 或 0xF0 (64 位)。  
> - `Characteristics` (2 字节)：文件属性标志位，例如：  
>   - 0x0002 → 可执行文件  
>   - 0x2000 → DLL  
>   - 0x0100 → 32 位机器  
>   - 0x0020 → 大地址感知（Large Address Aware）  
>
> **结构示意**  
> ```
> IMAGE_FILE_HEADER {
>   WORD  Machine;               // CPU 架构
>   WORD  NumberOfSections;      // 节数量
>   DWORD TimeDateStamp;         // 时间戳
>   DWORD PointerToSymbolTable;  // 符号表指针
>   DWORD NumberOfSymbols;       // 符号数量
>   WORD  SizeOfOptionalHeader;  // 可选头大小
>   WORD  Characteristics;       // 文件属性
> }
> ```
>
> **小结**  
> IMAGE_FILE_HEADER 提供 Loader 装载文件时的基础信息：目标平台、节数量、是否为 DLL/EXE、是否可执行。它就像是 PE 文件的“封面信息”，告诉系统这是一本什么样的“书”。