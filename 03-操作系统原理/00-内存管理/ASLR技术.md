 现代内存地址管理 - ASLR技术

ASLR(地址空间布局随机化)

· 作用: 每次程序启动时随机分配基地址
· 影响范围: EXE基址、DLL基址、堆栈地址
· 安全目的: 防止攻击者预测内存布局

地址变化示例

```
第一次启动: 基址=0x140000000 → 目标地址=0x140012345
第二次启动: 基址=0x150000000 → 目标地址=0x150012345
```

3. 指针链概念与使用

指针链结构

```
固定模块基址 → 一级偏移 → 二级偏移 → 三级偏移 → 目标地址
```

实际应用代码

```cpp
uintptr_t moduleBase = GetModuleBase("target.exe");
uintptr_t firstLevel = moduleBase + 0x123456;
uintptr_t secondLevel = *(uintptr_t*)(firstLevel) + 0x78;
uintptr_t thirdLevel = *(uintptr_t*)(secondLevel) + 0xABC;
int* targetValue = (int*)(thirdLevel);
```

指针链特点

· 应对ASLR: 基址变化，相对偏移固定
· 稳定性: 级数越少越稳定
· 验证: 需在程序重启后测试有效性

4. 现代vs传统地址访问对比

传统方式(ASLR前)

```cpp
// 硬编码地址 - 永久有效
int* value = (int*)0x401234;
```

现代方式(ASLR后)

```cpp
// 动态计算地址 - 每次启动重新计算
uintptr_t base = GetModuleBase("program.exe");
uintptr_t valueAddr = base + 0x1234;
```

5. 相关工具和技术

静态分析工具

· IDA Pro、Ghidra - 分析代码结构和固定偏移

动态分析工具

· Cheat Engine - 内存扫描和指针扫描
· x64dbg - 调试和指针链跟踪

替代方案

· 模式扫描: 通过特征码定位，不依赖固定地址
· 相对偏移: 基址+固定偏移的动态计算

```cpp
uintptr_t FindPattern(const char* pattern, const char* mask);
```

关键结论

1. ASLR技术使得硬编码内存地址不再可行
2. 必须通过指针链或动态计算来定位数据
3. 模块基址+相对偏移是现代内存访问的标准做法
4. 这是安全技术进步带来的必然演变
