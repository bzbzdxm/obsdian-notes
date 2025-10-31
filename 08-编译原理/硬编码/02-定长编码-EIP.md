硬编码-定长指令-修改eip
70  XX
JO short ipmsg.00418364
条件跳转
70后 跟得是一个立即数 一个字节
O标志寄存器 
这个一字节立即数是有符号的
0-7F是正数 80-FF是负数
正数往下跳负数往上跳
如果条件成立跳转到
当前指令地址+当前指令长度+70后面那个字节(Ib 立即数一个字节)

71 XX
JNO short ipmsg.00418364 为0就跳
72 XX
JB short ipmsg.00418364
cf = 1就跳转

JCC指令 定长 条件受标志寄存器
70-7f 都是条件跳转 都是必定两字节

0x0F 0x80 - 0x0F 
硬编码opcode两个字节 加四个字节的地址
0F80 12345678 
JO 6940EEC9 ⚠️也需要计算而得到
0F81 44556677
JNO 8633DD01
小于7FFFFFFF往下跳 大于80000000往上跳

E0 XX 
(004183E3)0E0 41 
Loopne short ipmsg.0041B426
地址加指令长度2加立既数得到的
ecx = ecx-1 当zf = 0 且 ecx != 0 跳转(计算后的地址)
E1 XX
ecx = ecx-1 当zf = 1 且 ecx != 0 跳转(计算后的地址)
E2 XX
ecx = ecx-1 ecx != 0 跳转(计算后的地址)
E3 XX 
JECXZ SHORT ipmsg.0041844B
当ecx = 0 跳转(计算后的地址)
E8 XX XX XX XX (Id) d就是doble word 四个字节
call指令的下一条地址入栈后跳转到 (本地址+指令长度 +Id)

E9 XX XX XX XX
jmp (相同的地址计算方法)
直接接触dpu

8个段寄存器
es cs ss ds fs gs ldtr tr顺序固定
(96位的16位汇编指令可以访问到)
EA Ap (Ap 6字节长度的直接地址) 一共7字节定长
EA 12345678 1B00
Jmp FAR 001B : 78 56 34 12
Ap的高2字节 给CS 低4字节给 EIP 然后跳转
EB Ib 
跳转到 当前指令地址 + 指令长度+Ib

C3 RET 共一个字节
EIP出栈
C2 RET Iw 共三个字节
EIP出栈后 ESP=ESP +Iw
C2 0004
ret 4 == pop eip/esp+4
CB RETF (return for) 共一个字节
出栈8个字节 低4字节 给eip 高4字节 中低二位给 cs
CA RETF Iw共三个字节
出栈8个字节 低4字节非eip高4字节中低二位给cs后 esp = esp + Iw
ret → pop eip
retf → pop eip,pop cs
# 硬编码 - 定长指令 - 修改 EIP 知识体系（整理+扩充）

下面我先帮你快速排查：  
- 你的总结里大方向没问题，指令编码和 EIP 计算方法基本正确。  
- 小问题：  
  - `0x0F 0x80` 系列的跳转并不是“定长指令”，而是**变长指令**（opcode 两字节 + disp32 四字节，总共 6 字节）。  
  - 你写的“小于 7FFFFFFF 往下跳，大于 80000000 往上跳”其实是因为 disp32 作为**有符号数**来解释，正数向前，负数向后。不是绝对的大小比较。  
  - `直接接触 dpu` 这句有点模糊，应该是“直接修改 EIP（无条件跳转）”。  
  - `RETF` 出栈的规则：远返回时要出栈 `EIP` 和 `CS`，然后如果带 `Iw` 参数，还要调整栈指针。你写的“出栈 8 个字节”对应的是 32 位保护模式，栈上保存了 EIP + CS 两个 doubleword。  

下面是完整的知识体系扩充版。

---

## 一、条件跳转指令 (Jcc)

### 1. 短跳 (short jump)
- **Opcode 范围**：`70h` - `7Fh`
- **长度**：2 字节 (`Opcode + Ib`)
- **操作数**：`Ib` 为有符号 8 位立即数 (disp8)，范围 -128 到 +127。
- **跳转目标**：

新 EIP = 当前 EIP + 指令长度 + disp8

- **依赖标志寄存器**：根据 OF, CF, ZF 等进行跳转。
- 示例：
- `70 xx` JO (Overflow = 1)
- `71 xx` JNO (Overflow = 0)
- `72 xx` JB/JC (CF = 1)

### 2. 近跳 (near jump, 32 位偏移)
- **Opcode**：`0F 80h` - `0F 8Fh`
- **长度**：6 字节 (`0F + opcode + disp32`)
- **操作数**：`disp32` 为有符号 32 位立即数。
- **跳转目标**：

新 EIP = 当前 EIP + 指令长度 + disp32

- 范围更大，可覆盖整个 32 位地址空间。

---

## 二、循环类跳转 (LOOP 系列)

- **E0 xx**: `LOOPNE` (ECX--, 如果 ECX != 0 且 ZF = 0 跳转)
- **E1 xx**: `LOOPE`  (ECX--, 如果 ECX != 0 且 ZF = 1 跳转)
- **E2 xx**: `LOOP`   (ECX--, 如果 ECX != 0 跳转)
- **E3 xx**: `JECXZ`  (如果 ECX = 0 跳转)
- **长度**：2 字节
- **操作数**：`disp8` (有符号偏移)
- **目标**：

新 EIP = 当前 EIP + 指令长度 + disp8

---

## 三、CALL 指令

- **E8 Id**: `CALL rel32`
- **长度**：5 字节 (`E8 + disp32`)
- **操作**：
  1. `下一条指令地址` 压栈。
  2. 跳转到 `EIP + 指令长度 + disp32`。
- **FF /2**: `CALL r/m32`  
间接调用（寄存器或内存操作数）。

---

## 四、JMP 指令

- **E9 Id**: `JMP rel32`  
- 无条件跳转，相对 32 位偏移。
- **EB Ib**: `JMP rel8`  
- 短跳，范围 -128 到 +127。
- **EA Ap**: `JMP ptr16:32` (far jump, 绝对远跳转)
- 7 字节：`EA + 4字节偏移 + 2字节段选择子`
- 操作：设置 CS:EIP，跨段跳转。

---

## 五、RET / RETF 指令

- **C3**: `RET`  
- 出栈 EIP → 回到调用点。
- **C2 Iw**: `RET Iw`  
- 出栈 EIP 后，`ESP = ESP + Iw`，清理调用者栈参数。
- **CB**: `RETF`  
- 出栈 EIP + CS → 跨段返回。
- **CA Iw**: `RETF Iw`  
- 同上，并额外 `ESP = ESP + Iw`。

---

## 六、段寄存器与远跳转

- 段寄存器：`CS, DS, SS, ES, FS, GS, LDTR, TR`
- **远跳转指令**：  
`EA Ap` (Ap = 6 字节指针: 32 位偏移 + 16 位段选择子)  
- 直接把低 4 字节加载到 EIP，高 2 字节加载到 CS。

---

## 七、指令长度与 EIP 变化规律

1. **短跳转 (2 字节)**  
 `EIP = EIP + 2 + disp8`
2. **近跳转 (6 字节)**  
 `EIP = EIP + 6 + disp32`
3. **循环指令 (2 字节)**  
 `EIP = EIP + 2 + disp8`
4. **Call/Jmp (相对)**  
 `EIP = EIP + 指令长度 + disp`
5. **Far JMP / RETF**  
 - 修改 CS:EIP，直接切换代码段。

---

## 八、注意点

- 所有 **相对跳转/调用** 的立即数 (disp) 都是 **有符号数**。  
- 正数：向前（下地址方向）跳。  
- 负数：向后（上地址方向）跳。  
- `RETF`、`JMP FAR` 会修改 CS:EIP，不仅仅是 EIP。  
- 32 位模式下 CALL/RET 默认对栈操作是 4 字节；16 位模式则是 2 字节。

---
