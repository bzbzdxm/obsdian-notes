# LPCVOID 学习笔记

## 问题 1：LPCVOID 是什么？
**结论**  
> [!info]- LPCVOID 的定义  
> - 拆解名字：  
>   - `LP` = Long Pointer（历史遗留，现代相当于普通指针）  
>   - `C` = Const（不可修改）  
>   - `VOID` = 无具体类型  
> - 定义：  
>   ```c
>   typedef const void *LPCVOID;
>   ```  
> - 本质：`const void*` → 指向未知类型的只读内存。  

---

## 问题 2：它常用在什么地方？
**结论**  
> [!info]- 使用场景  
> - 常见于 WinAPI 参数中，用来表示输入缓冲区。  
> - 例子：  
>   ```c
>   BOOL WriteFile(
>     HANDLE       hFile,
>     LPCVOID      lpBuffer,
>     DWORD        nNumberOfBytesToWrite,
>     LPDWORD      lpNumberOfBytesWritten,
>     LPOVERLAPPED lpOverlapped
>   );
>   ```  
> - 解释：  
>   - `lpBuffer` 是数据缓冲区地址。  
>   - 使用 `LPCVOID` 表明函数**只读不写**。  
>   - 因为是 `void*`，所以可传入任何类型的指针。  

---

## 问题 3：和 LPVOID 有什么区别？
**结论**  
> [!info]- LPCVOID vs LPVOID  
> - `LPVOID = void*` → 可读可写。  
> - `LPCVOID = const void*` → 只读，不可修改。  
> - 设计目的：给调用者一个编译器层面的保证，避免误改内存。  

---

## 问题 4：逆向时要注意什么？
**结论**  
> [!info]- 逆向视角  
> - 如果函数参数是 `LPCVOID`：  
>   - 表示该函数只会读取提供的内存，不会写入。  
>   - 因为是 `void*`，没有类型信息，需要结合上下文推断内存内容。  
> - 常见于文件操作、网络传输、内存拷贝类 API。