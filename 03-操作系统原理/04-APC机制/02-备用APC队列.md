savedapcstate
结构跟apcstate一样
线程apc队列的apc函数都是与进程相关 a进程的t线程中所有apc函数 要访问的内存地址都是a进程的 cr3
a进程的t线程挂靠到b进程以后,apc列队中存储的仍然是原来的apc 假如apc现在要读一个地址xxxxxxxx 它读的是a进程因为地址空间记录的是a可是现在进程挂靠了 cr3是b进程这时候读不就出问题了
为了避免混乱 a进程的t线程挂b进程的时候会将apcstate中的值章存在savedapcstate等后面t进程回到a进程的时候再将apc恢复
所以savedapcstate叫备用apc列队
挂靠环境下的apcstate
apcstate指的是当前进程的apc不挂靠那么就是本身的进程的apcstate挂靠过去这个apcstate就是被挂靠进程的
挂靠环境下加入的apc就是放入apcstate的
kthread的apcstatepointer
apcstate
apcstatepointer
savedapcstate
apcstateindex
apcqueueable
成员顺序
正常情况下
apcstatepointer[0]指向apcstate
apcstatepointer[1]指向savedapcstate
挂靠情况下
apcstatepointer[0]指向 savedapcstate
apcstatepointer[1]指向 apcstate

apcstateindex 当前进程处于状态 0正常状态 1挂靠状态
windows一般用apcstatepointer和apcstateimdex寻址
正常情况下 向apcstate队列中插入apc时
apcstatepointer[0]指向apcstate 此时恰好apcstateindex=0
apcstatepointer[apcstateindex] 指向apcstate
挂靠情况下向apcstate队列插入apc时
apcstatepointer[1]指向apcstate 此时恰好
apcstateindex=1
apcstatepointer[apcstateindex]指向apcstate
总结无论什么环境下
apcstatepointer[apcstateindex]指向的都是apcstate
apcstate则表示线程当前使用的apc状态
apcqueueable
用于表示是否可以向线程的apc列队中插入apc
当线程正在执行退出的代码时会将这个值设置为0(keinsertqueueapc)在插入函数中会判断这个值的状态如果是0则插入失败

# Windows XP SP3 (x86) APC 机制 —— SavedApcState 与挂靠环境

## **1. SavedApcState 的引入**
- **作用**：  
  当一个线程被“挂靠”（Attach）到其他进程时，必须保证 **APC 队列** 的一致性。  
  因为 **APC 回调函数与原进程地址空间绑定**（访问的内存属于 A 进程）。  
  - 如果线程挂靠到 **B 进程**，切换了 **CR3 → B 的页表**，而 APC 队列还是 A 的函数和地址，就会发生访问异常。
- **解决方法**：  
  在挂靠前，将当前 **ApcState** 保存到 **SavedApcState**，并在恢复时再切换回来。
- **因此**：  
  - `ApcState` → 表示当前使用的 APC 队列（随挂靠环境变化）。  
  - `SavedApcState` → 表示备用 APC 队列（保存原始进程 APC 状态）。  

---

## **2. KTHREAD 与 APC 状态相关的成员**
KTHREAD 内部与 APC 有关的关键成员：
- **ApcState**
  - 保存线程正常情况下的 APC 队列（内核 APC 队列 & 用户 APC 队列）。
- **SavedApcState**
  - 备用 APC 队列，用于进程挂靠时临时存放。
- **ApcStatePointer[2]**
  - 一个数组，指针形式动态指向 `ApcState` 或 `SavedApcState`。
  - 正常情况下：
    - `ApcStatePointer[0] → ApcState`
    - `ApcStatePointer[1] → SavedApcState`
  - 挂靠情况下：
    - `ApcStatePointer[0] → SavedApcState`
    - `ApcStatePointer[1] → ApcState`
- **ApcStateIndex**
  - 当前 APC 状态索引：  
    - `0 → 正常状态`  
    - `1 → 挂靠状态`
  - **实际访问 APC 队列时使用 `ApcStatePointer[ApcStateIndex]`**，确保无论挂靠与否都能正确寻址。
- **ApcQueueable**
  - 表示是否允许向 APC 队列中插入 APC：  
    - `=1` → 可插入。  
    - `=0` → 禁止插入（线程即将退出等情况，防止新 APC 被挂入）。

---

## **3. APC 队列一致性与寻址方式**
- 在 **正常情况下**：  
  - `ApcStatePointer[0] → ApcState`  
  - `ApcStateIndex=0`  
  - 插入 APC 时：`ApcStatePointer[ApcStateIndex] = ApcState`
- 在 **挂靠情况下**：  
  - `ApcStatePointer[0] → SavedApcState`  
  - `ApcStatePointer[1] → ApcState`  
  - `ApcStateIndex=1`  
  - 插入 APC 时：`ApcStatePointer[ApcStateIndex] = ApcState`
- **总结**：  
  无论挂靠与否，**统一通过 `ApcStatePointer[ApcStateIndex]` 来寻址当前 APC 队列**，保证内核代码逻辑简洁。

---

## **4. 核心知识点总结**
1. **SavedApcState**  
   - 用于保存线程原始进程的 APC 队列。  
   - 挂靠时切换到被挂靠进程的 APC 队列，防止 APC 地址空间错乱。
2. **ApcState vs SavedApcState**  
   - **ApcState**：当前进程 APC 队列。  
   - **SavedApcState**：备用存储，挂靠时临时保存。
3. **ApcStatePointer + ApcStateIndex**  
   - 提供统一寻址机制。  
   - 内核通过 `ApcStatePointer[ApcStateIndex]` 获取“当前 APC 状态”。
4. **ApcQueueable**  
   - 防止线程退出过程中继续插入新的 APC。

---

## **5. 前瞻思考**
- 在 **Windows XP SP3** 的 APC 机制中，这一设计主要为了解决 **进程挂靠（AttachProcess/DetachProcess）** 带来的 APC 队列混乱问题。  
- 到 **Win7 之后**，APC 的调度、线程挂靠、线程池 APC 等机制更复杂，会引入 **内核调度优化** 和 **更严格的用户 APC 检查**。  
- 学习 APC 时，可以继续深入以下方向：
  1. **KiDeliverApc** 的详细执行流程（特别是如何区分 Kernel APC / User APC）。  
  2. **系统调用返回路径 KiServiceExit → KiDeliverApc** 如何触发 User APC 执行。  
  3. **KeInsertQueueApc** 的实现细节，如何检查 `ApcQueueable`、`ApcStatePointer`、`ApcStateIndex`。  
  4. **线程终止与 APC** 的交互逻辑（特别是 ExitThread 时的处理）。