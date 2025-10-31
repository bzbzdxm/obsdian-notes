# Data Directory (可选头中的数据目录)

## 问题
PE 文件中 **Optional Header 的 Data Directory** 存储的是什么？它指向哪些内容？

## 结论
> [!info]- 详细解析
> **基本概念**  
> - Data Directory 是 **IMAGE_OPTIONAL_HEADER** 的最后一部分。  
> - 形式是一个 `IMAGE_DATA_DIRECTORY` 数组（通常长度为 16 项）。  
> - 每一项由两个字段组成：  
>   - `VirtualAddress` (RVA)：对应表在内存中的相对虚拟地址。  
>   - `Size`：该表的大小。  
> - 作用：为 Loader 提供一张“索引表”，指向一系列重要的结构（导入表、导出表、资源表等）。  
>
> **常见的数据目录项**  
> - **0 导出表 (Export Table)**：存储本模块对外暴露的函数/变量信息。DLL 常用。  
> - **1 导入表 (Import Table)**：存储本模块需要调用的外部 DLL 和 API 信息。  
> - **2 资源表 (Resource Table)**：图标、菜单、对话框、版本信息等资源。  
> - **3 异常表 (Exception Table)**：结构化异常处理（SEH）相关信息（主要在 x64/ARM 使用）。  
> - **4 安全目录 (Security Directory)**：数字签名（Authenticode），存储在文件末尾。  
> - **5 重定位表 (Base Relocation Table)**：基址不一致时用于修复地址。  
> - **6 调试目录 (Debug Directory)**：调试信息位置，例如 PDB 文件路径。  
> - **7 描述符表 (Architecture-specific)**：保留，特定架构用。  
> - **8 全局指针表 (GlobalPtr)**：较少使用。  
> - **9 TLS 表 (Thread Local Storage)**：线程局部存储的数据初始化信息。  
> - **10 Load Config 表 (Load Config Directory)**：安全相关的配置，如 GS cookie、SafeSEH 表。  
> - **11 Bound Import 表 (Bound Import Table)**：绑定导入，优化启动速度。  
> - **12 Import Address Table (IAT)**：函数调用时实际使用的 API 地址表。  
> - **13 Delay Import 表 (Delay Import Table)**：延迟加载 DLL 的信息。  
> - **14 COM 运行时表 (COM Descriptor Table)**：.NET 程序专用，存储 CLR 元数据入口。  
>
> **结构示意**
> ```
> IMAGE_DATA_DIRECTORY {
>   DWORD VirtualAddress;  // RVA
>   DWORD Size;            // 表大小
> }
> 
> IMAGE_OPTIONAL_HEADER {
>   ...
>   IMAGE_DATA_DIRECTORY DataDirectory[16];
> }
> ```
>
> **小结**  
> Data Directory 并不直接存放数据，而是存储一张“目录表”，告诉系统：  
> - 各种核心数据结构（导入表、导出表、资源表、重定位表等）在文件或内存中的位置和大小。  
> - Loader 根据这些目录项去解析和修复程序运行所需的信息。