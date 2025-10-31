## 问题
PE文件结构中的NT头有多大？

## 结论
> [!info]- NT头大小分析
> NT头 (`IMAGE_NT_HEADERS`) 的大小不是固定的，而是由以下三部分组成：
> 
> 1.  **Signature (签名)**：固定 **4字节**
> 2.  **File Header (文件头)**：固定 **20字节**
> 3.  **Optional Header (可选头)**：**可变大小**，其具体值由文件头中的 `SizeOfOptionalHeader` 字段定义
> 
> **计算公式**：
> `NT头总大小 = 4字节 + 20字节 + SizeOfOptionalHeader值`
> 
> **常见大小**：
> *   对于 **32位 (x86)** PE文件：`SizeOfOptionalHeader` 通常为 **224字节** (`0xE0`)
>     *   `4 + 20 + 224 = 248 字节`
> *   对于 **64位 (x64)** PE文件：`SizeOfOptionalHeader` 通常为 **240字节** (`0xF0`)
>     *   `4 + 20 + 240 = 264 字节`
> 
> **如何确定**：
> 要获取一个特定PE文件中NT头的精确大小，必须按以下步骤解析：
> 1.  读取 `IMAGE_DOS_HEADER` 中的 `e_lfanew` 字段，找到NT头在文件中的偏移量。
> 2.  从此偏移量读取4字节的Signature并跳过。
> 3.  读取接下来的20字节，即 `IMAGE_FILE_HEADER` 结构。
> 4.  从 `IMAGE_FILE_HEADER` 的 `SizeOfOptionalHeader` 成员中获取可选头的实际大小。
> 5.  最终大小即为 `24字节 + SizeOfOptionalHeader`。
>
> 因此，NT头的大小是动态的，取决于 `SizeOfOptionalHeader` 的值。