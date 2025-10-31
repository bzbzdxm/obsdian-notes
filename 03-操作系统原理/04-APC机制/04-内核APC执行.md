apc函数的执行和插入不是在同一个线程,
a线程中向b线程插入一个apc
插入的动作是在a线程中完成的但
什么时候执行是由b线程决定的 所以叫异步线程过程调用
内核apc函数与用户apc函数执行时间和执行方式也有区别
一执行点 线程切换 
swapcontext 判断是否有内核apc
↓
kiswapthread 
↓
kideliverapc 执行内核apc函数
二执行点 系统调用 中断 或者异常(kiserviceexit)
 当要执行用户apc之前 先执行内核apc
 三 kideliverapc函数执行流程
 1判断第一个链表是否为空
 2判断kthread.apcstate.kernelapcinprocess是否1
 3判断是否禁用内核apc(kthread.kernelapcdisable是否为1)
 4当前kapc结构体从链表中删除
 5执行kapc.kernelroutine制定的函数释放pakc结构体占用的空间
 6将kthread.apcstate.kernelapcinprocess设置为1标识正在执行内核apc
 7执行真正的内核apc函数(kapc.normalroutine)
 8执行完毕将kernelapcinprocess设置为
四总结
内核apc在线程切换的是否就会执行,也就意味着,只要插入内核apc很快就会执行
执行用户apc之前会先执行内核apc
内核apc在内核空间执行不需要换栈一个循环全部执行完毕



# 内核 APC 执行过程完整知识体系扩展

## 基础概念
**APC (Asynchronous Procedure Call, 异步过程调用)**  
是一种在特定线程上下文中执行特定回调函数的机制。特点是**插入和执行分离**：  
- 插入：由任意线程向目标线程 APC 队列插入一个 `KAPC` 结构。  
- 执行：真正的执行时机由**目标线程的调度点**决定，而不是插入方。  

因此称为“异步过程调用”。

---

## APC 的分类
1. **内核 APC (Kernel-mode APC)**  
   - 执行在内核态。  
   - 不需要切换到用户栈。  
   - 常用于内核组件之间的异步通知和回调。  
   - 在**线程切换**、**系统调用返回内核态**、**异常/中断返回内核态**等时机触发。

2. **用户 APC (User-mode APC)**  
   - 执行在用户态。  
   - 在执行用户 APC 之前，内核会优先交付内核 APC。  
   - 必须等待线程进入 **alertable 状态**（例如 `SleepEx`、`WaitForSingleObjectEx` 等带 alertable 参数的 API）。  
   - 常用于 I/O 完成通知、异步操作回调。

---

## 内核 APC 的执行时机
### 1. 线程切换 (上下文切换路径)
- 在 `SwapContext` → `KiSwapThread` → `KiDeliverApc` 流程中检查并执行内核 APC。  
- **保证线程在切换到新的执行点之前先清理并执行内核 APC**。

### 2. 系统调用、异常、中断返回 (KiServiceExit 等路径)
- 当线程从内核态返回用户态前，会检查 APC 队列。  
- 如果存在待处理的 APC：  
  - 优先执行内核 APC。  
  - 然后在合适时机执行用户 APC。

---

## KiDeliverApc 内核函数执行流程
`KiDeliverApc` 是 APC 执行的核心调度函数，主要逻辑：

1. **检查 APC 队列**  
   - 判断 APC 链表是否为空。  
   - 空 → 无需处理，返回。

2. **检查执行条件**  
   - `KTHREAD.ApcState.KernelApcInProgress` 是否为 1（正在处理 APC）。  
   - `KTHREAD.KernelApcDisable` 是否为 1（是否禁用内核 APC）。  
   - 如果条件不允许，则延迟执行。

3. **取出 APC 结构体**  
   - 从 APC 队列链表中移除 `KAPC` 节点。  
   - 释放其占用的空间（通过 `Kapc.KernelRoutine` 回调清理）。

4. **设置执行状态**  
   - 将 `KernelApcInProgress` 置为 1，表示内核 APC 执行中，防止递归或嵌套执行。

5. **执行 APC**  
   - 调用 `Kapc.NormalRoutine`，这是开发者或系统组件注册的核心函数逻辑。  

6. **收尾处理**  
   - APC 执行完毕后，将 `KernelApcInProgress` 复位为 0。  
   - 若链表中仍有 APC，则继续循环执行，直到全部处理完成。

---

## 执行顺序总结
1. **插入**：  
   - 任意线程可向目标线程插入 APC。  
   - 插入操作发生在“调用方线程”，但执行时机由“目标线程”决定。  

2. **执行优先级**：  
   - 执行用户 APC 之前，必须先执行内核 APC。  
   - 内核 APC 执行不依赖用户态栈，在内核栈中直接完成。  

3. **执行特点**：  
   - 内核 APC 在线程切换时几乎立即执行，响应很快。  
   - 在返回用户态前，APC 机制确保队列被清空（避免堆积）。  
   - 用户 APC 需要线程主动进入可警醒状态(alertable state)才能被调度。

---

## 知识体系扩展要点
- **KAPC 结构体**：描述 APC 的基本单元，包含 `KernelRoutine`、`NormalRoutine`、`RundownRoutine` 等函数指针。  
- **APC 队列**：每个线程的 `KTHREAD.ApcState` 中维护两个队列（内核 APC 队列、用户 APC 队列）。  
- **禁用/启用机制**：通过 `KernelApcDisable` 和 `SpecialApcDisable` 控制，确保关键代码区间不被 APC 打断。  
- **Rundown 机制**：当线程终止或 APC 无法正常执行时，调用 `RundownRoutine` 做清理。  
- **应用场景**：  
  - I/O 完成通知（用户 APC）。  
  - 内核对象清理与延迟执行（内核 APC）。  
  - 线程终止时的资源回收。  

---

## 最终总结
- **内核 APC** 在 **线程切换点或返回用户态前**立即执行，不依赖用户栈，执行速度快且不可延迟。  
- **用户 APC** 必须在线程 alertable 状态下才会触发，并且在执行前会先清理内核 APC。  
- **KiDeliverApc** 是关键函数，通过队列管理 + 状态位控制，保证 APC 的有序、安全执行。  
- 理解 APC 执行过程的本质：**插入和执行解耦，执行点由内核调度逻辑决定**。