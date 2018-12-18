# 系统调用 (System Calls)
_System calls_ is the way user-mode applications interact with the kernel - to ask for resources, request operations to be performed, etc. The system call API is the part of the kernel that is most exposed to the users, therefore its design requires some thought.

_system调用是用户模式应用程序与内核交互的方式-请求资源、请求要执行的操作，等等。系统调用API是内核中最容易暴露给用户的部分，因此它的设计需要一些思考。

## 设计系统调用 (Designing System Calls)

It is up to us, the kernel developers, to design the system calls that application developers can use. We can draw inspiration from the POSIX standards or, if they seem like too much work, just look at the ones for Linux, and pick and choose. See the section ["Further Reading"](#further-reading-7) at the end of the chapter for references.

由我们内核开发人员来设计应用程序开发人员可以使用的系统调用。我们可以从POSIX标准中获得灵感，或者，如果它们看起来有太多的工作，只需看看Linux上的那些标准，然后从中挑选。参见本章结尾处的[“进一步阅读”](#深入阅读-7)一节，以获得参考资料。

## 实现系统调用 (Implementing System Calls)

System calls are traditionally invoked with software interrupts. The user applications put the appropriate values in registers or on the stack and then initiates a pre-defined interrupt which transfers execution to the kernel. The interrupt number used is dependent on the kernel, Linux uses the number `0x80` to identify that an interrupt is intended as a system call.

When system calls are executed, the current privilege level is typically changed from PL3 to PL0 (if the application is running in user mode). To allow this, the DPL of the entry in the IDT for the system call interrupt needs to allow PL3 access.

Whenever inter-privilege level interrupts occur, the processor pushes a few important registers onto the stack - the same ones we used to enter user mode [before](#user-mode), see figure 6-4, section 6.12.1, in the Intel manual [@intel3a]. What stack is used? The same section in [@intel3a] specifies that if an interrupt leads to code executing at a numerically lower privilege level, a stack switch occurs. The new values for the registers `ss` and `esp` is loaded from the current Task State Segment (TSS). The TSS structure is specified in figure 7-2, section 7.2.1 of the Intel manual [@intel3a].

To enable system calls we need to setup a TSS before entering user mode. Setting it up can be done in C by setting the `ss0` and `esp0` fields of a "packed struct" that represents a TSS. Before loading the "packed struct" into the processor, a TSS descriptor has to be added to the GDT. The structure of the TSS descriptor is described in section 7.2.2 in [@intel3a].

You specify the current TSS segment selector by loading it into the `tr` register with the `ltr` assembly code instruction. If the TSS segment descriptor has index 5, and thus offset `5 * 8 = 40 = 0x28`, this is the value that should be loaded into the register `tr`.

When we entered user mode before in the chapter ["Entering User Mode"](#entering-user-mode) we disabled interrupts when executing in PL3. Since system calls are implemented using interrupts, interrupts must be enabled in user mode. Setting the IF flag bit in the `eflags` value on the stack will make `iret` enable interrupts (since the `eflags` value on the stack will be loaded into the `eflags` register by the assembly code instruction `iret`).

传统上，系统调用是通过软件中断来调用的。用户应用程序将适当的值放入寄存器或堆栈中，然后启动预定义的中断，将执行传输到内核。使用的中断号取决于内核，Linux使用数字“0x80`”来标识中断是作为系统调用使用的。

执行系统调用时，当前权限级别通常从PL3更改为PL0(如果应用程序在用户模式下运行)。为此，IDT中用于系统调用中断的条目的DPL需要允许PL3访问。

每当发生特权间级别中断时，处理器会将几个重要寄存器推入堆栈-与我们用来进入用户模式[之前](#user-mode)的寄存器相同，请参见Intel手册[@intel3a]中的图6-4，第6.12.1节。使用什么堆栈？[@intel3a]中的同一部分指定，如果中断导致代码以数字较低的权限级别执行，则会发生堆栈切换。寄存器`ss`和`esp`的新值是从当前任务状态段(TSS)加载的。TSS结构在Intel手册[@intel3a]的图7-2第7.2.1节中指定。

要启用系统调用，我们需要在进入用户模式之前设置TSS。通过设置表示TSS的“打包结构”的“ss0”和“esp0”字段，可以在C中进行设置。在将“打包的结构”加载到处理器之前，必须向GDT添加一个TSS描述符。TSS描述符的结构在[@intel3a]的7.2.2节中进行了描述。

您可以指定当前的TSS段选择器，方法是使用`ltr`汇编代码指令将其加载到`tr`寄存器中。如果TSS段描述符的索引为5，因此偏移量为`5*8=40=0x28`，则应将该值加载到寄存器`tr`中。

在前面的章节[“进入用户模式”](#Enter-user-mode)中，当我们进入用户模式时，我们在PL3中执行时禁用了中断。由于系统调用是使用中断实现的，因此必须在用户模式下启用中断。在堆栈上的“eFlags值”中设置if标志位将使“iret”启用中断(因为堆栈上的“eFlags值”将由程序集代码指令“iret`”加载到“eFlags`寄存器中)。

## Further Reading

- The Wikipedia page on POSIX, with links to the specifications:
  <http://en.wikipedia.org/wiki/POSIX>
- A list of system calls used in Linux:
  <http://bluemaster.iu.hio.no/edu/dark/lin-asm/syscalls.html>
- The Wikipedia page on system calls:
  <http://en.wikipedia.org/wiki/System_call>
- The Intel manual [@intel3a] sections on interrupts (chapter 6) and TSS
  (chapter 7) are where you get all the details you need.
