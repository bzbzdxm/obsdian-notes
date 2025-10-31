x64系统运行基础的gdt条目有六个
但是因为运行32位程序或者16位程序而增加条目
gdt表一共可以有8192个因为 段选择子的13位可以代表这么多个
每个cpu一个gdt
gdt表的地位
cpu硬件级别的表
ldt gdt idt tss
而句柄表属于操作系统层面的

CPU级表：
 ├─ GDT / LDT / IDT / TSS / MSR
操作系统级表：
 ├─ 对象管理表（句柄表、对象目录）
 ├─ 进程线程表（EPROCESS / ETHREAD）
 ├─ 内存页表（PTE / PDE）
 ├─ 系统调用表（SSDT）
 ├─ 驱动与模块表（DriverObject / PsLoadedModuleList）
 ├─ 调度队列（APC / DPC）
 └─ I/O 队列（IRP）
拓展级：
 ├─ EPT / NPT
 ├─ Shadow Stack
 ├─ 调试符号表
 └─ 内核调试表（KDBG / KPCR）