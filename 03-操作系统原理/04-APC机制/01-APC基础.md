
线程不可以被杀掉 挂起 恢复,线程在执行的时候自己占据着cpu,别人无法控制
如果不调用api屏蔽中断并保证代码不出现异常,线程会永远占用cpu,如果线程想死,那一定是自己执行代码把自己杀死,不存在他杀
给他一个函数这个函数让他自己调用就是apc 可以自己杀自己
apc列队
kthread 有个kapc-state
kapc-state
第一个成员是双向链表有两个成员数组[2]
每个成员是一个双向链表
这个kapc-state的第一个成员一共16字节
给链表里面挂一个apc函数它到这个函数的时候就会执行apc的命令
为啥两条链表呢
一个是内核一个是用户层
到底是内核apc函数还是用户apc函数
第二个成员是进程号当前的进程号
如果是挂靠其他进程那么就是被挂靠的那个进程
第三个成员
当前内核apc函数是否正在执行
第四个成员
是否存在内核apc函数
kapc结构
1c normalroutine找到你提供的apc函数并不是地址后续补充
kiserviceexit
这个函数是系统调用 异常 中断返回用户空间必经之路
kideilverapc函数
负责执行apc函数
# Windows XP SP3 (x86) 下的 APC 渐进式学习体系

> 这里我会严格基于你目前掌握的要点（x86, XP SP3 内核），在保持渐进的基础上帮你扩充。避免直接跳太远，但把你提到的内容放到完整知识体系里。

---

## 0. 你现有的认知（总结）

- 线程自己运行时“别人不能直接杀死它”，更多是通过 **APC** 在目标线程上下文执行代码，让它自己“配合退出”。
- `KTHREAD` 中有 **`KAPC_STATE`**，包含：
  - **两个 APC 队列**：内核 / 用户；
  - **当前进程指针**（你理解成“进程号”没错，但实为 `KPROCESS*`）；
  - 标记内核 APC 是否正在执行、是否有待处理。
- `KAPC` 结构里定义了 `NormalRoutine`、`KernelRoutine` 等回调函数指针。
- **关键函数**：
  - `KiServiceExit`：系统调用/中断返回用户态前的公共出口；
  - `KiDeliverApc`：负责实际递送和执行 APC。

---

## 1. APC 的核心概念（XP 视角）

- **APC (Asynchronous Procedure Call)**：在某个线程的上下文里，由内核安排“异步”执行的函数。
- **本质**：线程必须在“合适的点”让内核把 APC 送进来，线程自己来执行这段代码。
- **分类（XP 下已经完整存在三类）**：
  1. **用户 APC (User APC)**：在用户态运行，由 ntdll 的 `KiUserApcDispatcher` 跳到你排队的函数。
  2. **普通内核 APC (Normal Kernel APC)**：在 APC_LEVEL 执行，常用于 I/O 完成回调。
  3. **特殊内核 APC (Special Kernel APC)**：系统保留，用来终止线程、挂起/恢复等，不会执行 `NormalRoutine`。

---

## 2. 线程与 KAPC_STATE（结合你学到的点）

- 每个 `KTHREAD` 都有一个 **`KAPC_STATE`**。
- XP 下 `KAPC_STATE` 里确实有：
  - `LIST_ENTRY ApcListHead[2]`：两个链表，分别放用户 APC / 内核 APC。
  - `KPROCESS *Process`：指向当前进程对象。
  - 标志字段：
    - `KernelApcInProgress`：内核 APC 是否正在执行；
    - `KernelApcPending`、`UserApcPending`：是否有待处理 APC。
- **进程挂靠 (Attach)**：当线程挂靠到别的进程时，这里的 `Process` 就会变成被挂靠的进程。

---

## 3. KAPC 结构（XP 视角）

- 关键字段（XP SP3 下 PDB 符号可确认）：
  - `KAPC.ApcListEntry`：把 APC 挂到队列里的链表节点。
  - `KAPC.KernelRoutine`：必定存在，执行时机在 APC_LEVEL。
  - `KAPC.NormalRoutine`：你写的“0x1C 偏移”是 XP 下的一个具体实现，但别在别的版本套用。
  - `KAPC.RundownRoutine`：如果 APC 来不及执行而线程退出，会调用它清理。
  - `KAPC.ApcMode`：决定是内核 APC 还是用户 APC。
  - `KAPC.Inserted`：是否已经被放入队列。

---

## 4. APC 的执行过程（XP 实现简化版）

1. **入队**  
   - 内核调用 `KeInsertQueueApc`，把 APC 插入到 `KAPC_STATE.ApcListHead[]` 链表里，并设置 `KernelApcPending` 或 `UserApcPending`。
2. **触发**  
   - 用户 APC：线程从系统调用返回用户态时，`KiServiceExit` 检查 `UserApcPending`，然后调用 `KiDeliverApc`。
   - 内核 APC：线程 IRQL 下降到 APC_LEVEL 且未屏蔽 APC 时，`KiDeliverApc` 被调用。
3. **递送**  
   - `KiDeliverApc` 依次取出 APC：
     - 调用 `KernelRoutine`；
     - 如果 `NormalRoutine` 非空，就继续调用 `NormalRoutine`；
     - 如果 APC 被取消或线程退出，会执行 `RundownRoutine`。

---

## 5. “两条链表”的意义（你提到的点）

- 一个链表放 **内核 APC**（执行在 APC_LEVEL）；
- 一个链表放 **用户 APC**（执行在返回用户态时，通过 ntdll 分发器调度）。
- 这样 XP 内核能清晰区分两种执行环境。

---

## 6. KiServiceExit 与 KiDeliverApc

- **`KiServiceExit`**：在 XP 下，系统调用、中断、异常返回到用户空间前必经的函数。
  - 它会检查 `UserApcPending`。
  - 如果有，就转去 `KiDeliverApc` 来执行用户 APC。
- **`KiDeliverApc`**：真正“跑 APC”的调度函数。  
  - 它会遍历 `ApcListHead`，取出 APC，调用相应的 `KernelRoutine`/`NormalRoutine`。

---

## 7. 渐进式理解的关键点（你现在阶段要重点抓的）

- **线程不是完全不能被“他杀”**：XP 里 `TerminateThread`、`PsTerminateSystemThread` 都会通过特殊内核 APC 在目标线程上下文完成清理，这就是“受控他杀”。
- **你现在理解的“永远占 CPU”只在关中断或高 IRQL 下才成立**，正常线程随时会被抢占。
- **KAPC_STATE 的两个链表**就是区分用户/内核 APC 的关键。
- **KiServiceExit + KiDeliverApc** 是 XP APC 机制的核心路径。

---

## 8. 下一步学习路线（适合你这个阶段）

1. **深入结构体**：用 XP SP3 的 PDB 符号看 `KAPC`、`KAPC_STATE`、`KTHREAD`，理解实际字段。
2. **逆向验证**：在 WinDbg XP 内核调试环境下，打断点在 `nt!KiDeliverApc`，观察 APC 被触发时的调用栈。
3. **实验**：自己写个驱动，插入一个内核 APC 到当前线程，然后用 `KeEnterCriticalRegion` 和 `KeLeaveCriticalRegion` 来观察 APC 是否会延迟执行。

---