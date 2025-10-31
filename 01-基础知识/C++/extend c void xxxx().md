# C/C++ 调用汇编函数与 extern "C" 知识点总结

## 一、核心概念
- `extern "C"` 用于告诉编译器：  
  “这个函数按 **C 语言方式** 编译和链接，不要使用 C++ 的符号名修饰（Name Mangling）。”
- 它保证 C/C++ 与汇编函数之间在 **符号层面** 能正确匹配，避免链接错误。

---

## 二、使用场景
1. **C++ 调用汇编函数**
   - 当汇编实现的函数标签是 `myfunc` 时，C++ 中必须这样声明：
     ```cpp
     extern "C" int myfunc(int x);
     ```
   - 这样生成的符号名仍是 `myfunc`，不会变成 `_Z6myfunci`。

2. **C++ 与 C 混合编译**
   - 用于引用或导出 C 风格的函数，使 C 和 C++ 模块能互相调用。  
   - 示例：
     ```cpp
     extern "C" {
         void init();
         void cleanup();
     }
     ```

3. **导出 DLL 函数**
   - 用于防止导出符号被修饰：
     ```cpp
     extern "C" __declspec(dllexport) void Start();
     ```

---

## 三、汇编示例（MASM）
```asm
PUBLIC myfunc
myfunc PROC
    mov eax, [esp+4]
    inc eax
    ret
myfunc ENDP
END
```

对应的 C++ 声明：

extern "C" int myfunc(int x);

这样 C++ 编译器生成的符号与汇编定义完全一致，能正确链接。


---

四、符号修饰对比

语言/模式	函数声明	编译后符号名

C	int f(int)	f
C++	int f(int)	_Z1fi
C++ + extern "C"	extern "C" int f(int)	f



---

五、总结

extern "C" 的作用是关闭 C++ 的函数名修饰机制。

在调用汇编函数时，它确保符号名一致，避免链接器找不到函数。

对于纯汇编实现，只要符号名匹配即可被 C/C++ 调用。