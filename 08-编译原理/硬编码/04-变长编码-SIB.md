硬编码-变长-SIB
88 82
88 mov Eb,Gb
82 10 000 010
mov Eb,al
mod 00[] 01[x+dis8]=10[x+dis32]
010 是edx
mov byte ptr ds[edx + dis 32]
88 82 4个自字节就是dis32
88 84
mov Eb,Gb
84 10 000 100
mov Eb,al (000)
理应是mov byte ptr ds:[esp+12345678],al
但100不是esp
SIB字段
什么情况有modR/M是由表决定的
表里定义了那些opcode后面有modR/M
也可以说opcode决定有没有modR/M
modR/M可能也有个字节 就是SIB
opcode决定有没有modR/M 
modR/M决定有没有SIB
只要modrR/M低四位是100那么一定有SIB
modR/M后四位是100的话常见的16进制数
0000 0 100 也就是以4 0100 还有C1100
则后面一定有SIB
88 84 48 
48      01      001    000   → SIB
     scale index base
base 8个通用寄存器的一个
index 8个通用寄存器的一个
base+index * 2 ^scale (1 2 4 8)
一个寄存器加上一个寄存器成2 4 8
eax + ecx * 2
88 84 48 mov byte ptr ds:[eax+ecx* 2 +dis32],al
总共7个字节多了个sib
89 84 84
mov Ev , Gv 10 000 100      10 000 100
mov deword ptr ds:xxx,eax  xxx= esp + eax* 40+dis 32
mov deword ptr ds [esp + eax * 4+ dis32]

# 硬编码 - 变长 - SIB 详解知识体系

## 一、背景
在 **x86 指令编码**中，指令长度是变长的。除了 **opcode（操作码）** 外，是否存在 **ModR/M 字节**、**SIB 字节**、**位移（displacement）**、**立即数（immediate）** 等，都会影响最终的长度和语义。  
其中，**SIB（Scale-Index-Base）字节** 是在 32 位寻址模式下引入的，用来描述更复杂的寻址方式（例如 `base + index * scale + displacement`）。

---

## 二、SIB 出现的条件
1. **由 Opcode 决定是否有 ModR/M**
   - 每条指令的表项会规定它是否需要 ModR/M 字节。
   - 例如：`88 /r → MOV Eb,Gb`，后面的 `/r` 就意味着需要 ModR/M。

2. **由 ModR/M 决定是否有 SIB**
   - **ModR/M 字节结构**: `mod(2) reg/opcode(3) r/m(3)`
   - 当 **r/m = 100（二进制）** 时，必须跟随一个 **SIB 字节**。
   - 特例：如果 `mod=00 且 r/m=101`，不使用 SIB，而是直接表示一个 **32 位位移**。

3. **典型情况**
   - `modR/M = 00 100b`  
   - `modR/M = 01 100b`  
   - `modR/M = 10 100b`  
   → 均会引入 SIB。

---

## 三、SIB 字节结构
SIB = `scale(2) index(3) base(3)`

- **scale (缩放因子)**：2 位，用来控制指数寄存器的倍数  
  - 00 → ×1  
  - 01 → ×2  
  - 10 → ×4  
  - 11 → ×8  

- **index (变址寄存器)**：3 位，选择一个通用寄存器作为索引寄存器  
  - 若 `index = 100b (ESP)`，则表示“无 index” → 只使用 base。

- **base (基址寄存器)**：3 位，选择一个寄存器作为基址  
  - 特例：`base = 101b` 时含义取决于 mod 值：  
    - `mod=00` → 表示 **无 base，使用 disp32 作为绝对地址**  
    - 其他 mod → 正常表示 EBP。

---

## 四、寻址公式
最终有效地址（EA）的计算方式为：

EA = base + (index * 2^scale) + displacement

- **displacement** 大小由 `mod` 字段决定：  
  - mod=00 → 无位移或 disp32（特殊情况）  
  - mod=01 → disp8  
  - mod=10 → disp32  

---

## 五、实例解析

### 例一：`88 82 xx xx xx xx`
- `88 /r` → `MOV Eb, Gb`
- ModR/M = `1000 0010b` → `mod=10, reg=000(AL), r/m=010(EDX)`
- 表示：`mov byte ptr ds:[edx+disp32], al`

---

### 例二：`88 84 48 xx xx xx xx`
- `88 /r` → `MOV Eb, Gb`
- ModR/M = `1000 0100b` → `mod=10, reg=000(AL), r/m=100` → 触发 SIB
- SIB = `0100 1000b`  
  - scale=01 (×2)  
  - index=001 (ECX)  
  - base=000 (EAX)
- EA = EAX + ECX×2 + disp32
- 指令语义：  
  `mov byte ptr ds:[eax + ecx*2 + disp32], al`  
- 总长度：7 字节 (1B opcode + 1B ModR/M + 1B SIB + 4B disp32)

---

### 例三：`89 84 84 xx xx xx xx`
- `89 /r` → `MOV Ev, Gv`
- ModR/M = `1000 0100b` → `mod=10, reg=000(EAX), r/m=100` → 触发 SIB
- SIB = `1000 0100b`  
  - scale=10 (×4)  
  - index=000 (EAX)  
  - base=100 (ESP)
- EA = ESP + EAX×4 + disp32
- 指令语义：  
  `mov dword ptr ds:[esp + eax*4 + disp32], eax`

---

## 六、关键要点总结
1. **Opcode 决定有无 ModR/M**，**ModR/M 决定有无 SIB**。
2. **SIB 出现条件**：只要 ModR/M 的 r/m=100，就会跟随 SIB。
3. **SIB 公式**：`EA = base + index * 2^scale + disp`。
4. **特例**
   - index=100 → 无 index。  
   - base=101 且 mod=00 → 无 base，EA=disp32。  
   - base=101 且 mod≠00 → 正常表示 EBP。
5. **SIB 常用场景**：复杂寻址，如数组访问、结构体偏移、多重索引等。

---

## 七、学习扩展
- **32 位模式 vs 64 位模式差异**：  
  - 在 x64 下，SIB 依旧存在，但寄存器扩展到 R8-R15。  
  - `REX 前缀` 会影响 index 和 base 的高位选择。
- **优化意义**：  
  - 使用 SIB 能够高效描述类似 `base + index * scale` 的地址计算。  
  - 对应高级语言中如 `arr[i]` 的寻址。  
- **调试技巧**：  
  - IDA、objdump 等反汇编工具会自动翻译。  
  - 但手动分析时要重点盯住 `ModR/M` 和 `SIB` 的组合。

