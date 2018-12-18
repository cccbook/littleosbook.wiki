# 多任务 (Multitasking)
How do you make multiple processes appear to run at the same time? Today, this question has two answers:

- With the availability of multi-core processors, or on system with multiple processors, two processes can actually run at the same time by running two processes on different cores or processors.
- Fake it. That is, switch rapidly (faster than a human can notice) between the processes. At any given moment there is only one process executing, but the rapid switching gives the impression that they are running "at the same time".

Since the operating system created in this book does not support multi-core processors or multiple processors the only option is to fake it. The part of the operating system responsible for rapidly switching between the processes is called the _scheduling algorithm_.

如何使多个进程看起来同时运行？今天，这个问题有两个答案：

-随着多核处理器的出现，或者在具有多个处理器的系统上，通过在不同的内核或处理器上运行两个进程，两个进程实际上可以同时运行。
-装出来.。也就是说，在进程之间快速切换(比人类所能注意到的还要快)。在任何给定的时刻，只有一个进程在执行，但快速切换给人的印象是它们正在“同时”运行。

由于本书中创建的操作系统不支持多核处理器或多处理器，所以唯一的选择就是伪造它。操作系统中负责在进程之间快速切换的部分称为_Scheduling Algorithm_。

## 创建新流程 (Creating New Processes)
Creating new processes is usually done with two different system calls: `fork` and `exec`. `fork` creates an exact copy of the currently running process, while `exec` replaces the current process with one that is specified by a path to the location of a program in the file system. Of these two we recommend that you start implementing `exec`, since this system call will do almost exactly the same steps as described in the section ["Setting up for user mode"](#setting-up-for-user-mode) in the chapter ["User Mode"](#user-mode).

创建新进程通常是通过两个不同的系统调用完成的：`fork`和`exe‘。“fork”创建当前正在运行的进程的精确副本，而“exe”则将当前进程替换为由程序在文件系统中的位置的路径指定的进程。在这两个步骤中，我们建议您开始实现`exe‘，因为这个系统调用所执行的步骤几乎与本章[“User Mode”](#user-mode)一节[“Setting-up-user-mode”](#user-mode)中所描述的步骤完全相同。

## 带产出的协同调度 (Cooperative Scheduling with Yielding)
The easiest way to achieve rapid switching between processes is if the processes themselves are responsible for the switching. The processes run for a while and then tell the OS (via a system call) that it can now switch to another process. Giving up the control of CPU to another process is called _yielding_ and when the processes themselves are responsible for the scheduling it's called _cooperative scheduling_, since all the processes must cooperate with each other.

When a process yields the process' entire state must be saved (all the registers), preferably on the kernel heap in a structure that represents a process. When changing to a new process all the registers must be restored from the saved values.

Scheduling can be implemented by keeping a list of which processes are running. The system call `yield` should then run the next process in the list and put the current one last (other schemes are possible, but this is a simple one).

The transfer of control to the new process is done via the `iret` assembly code instruction in exactly the same way as explained in the section ["Entering user mode"](#entering-user-mode) in the chapter ["User Mode"](#user-mode).

We __strongly__ recommend that you start to implement support for multiple processes by implementing cooperative scheduling. We further recommend that you have a working solution for both `exec`, `fork` and `yield` before implementing preemptive scheduling. Since cooperative scheduling is deterministic, it is much easier to debug than preemptive scheduling.

实现进程间快速切换的最简单方法是进程本身是否负责切换。这些进程运行一段时间，然后告诉操作系统(通过系统调用)它现在可以切换到另一个进程。将CPU的控制权让给另一个进程称为_Producing_，当进程本身负责调度时，它称为_cooperativeScheduling_，因为所有的进程都必须相互协作。

当进程产生时，必须保存进程的整个状态(所有寄存器)，最好是保存在内核堆中表示进程的结构中。当更改到一个新的进程时，所有的寄存器都必须从保存的值中恢复。

可以通过保持正在运行的进程的列表来实现调度。然后，系统调用`yield`应该运行列表中的下一个进程，并将当前进程放在最后一个进程(其他方案也是可能的，但这是一个简单的方案)。

通过`iret`汇编代码指令向新进程转移控制权的方式与本章[“用户模式”](#用户模式)一节[“输入用户模式”](#Enter-user-mode)中所述的方式完全相同。

我们强烈建议您开始通过实现协作调度来实现对多个进程的支持。我们还建议您在实施抢占调度之前，为“exe”、“fork”和“yieldd”都提供一个可行的解决方案。由于协作调度是确定性的，因此它比抢占调度更容易调试。

## 带中断的抢先调度 (Preemptive Scheduling with Interrupts)
Instead of letting the processes themselves manage when to change to another process the OS can switch processes automatically after a short period of time. The OS can set up the _programmable interval timer_ (PIT) to raise an interrupt after a short period of time, for example 20 ms. In the interrupt handler for the PIT interrupt the OS will change the running process to a new one. This way the processes themselves don't need to worry about scheduling. This kind of scheduling is called _preemptive scheduling_.

操作系统可以在短时间内自动切换进程，而不是让进程自己管理何时切换到另一个进程。操作系统可以设置_ProgrammableInterval Timer_(PIT)以在短时间内(例如20毫秒)引发中断。在PIT中断的中断处理程序中，操作系统将把正在运行的进程更改为新的进程。这样，流程本身就不需要担心日程安排。这种调度称为抢先调度。

### 可编程间隔计时器 (Programmable Interval Timer)

To be able to do preemptive scheduling the PIT must first be configured to raise interrupts every _x_ milliseconds, where _x_ should be configurable.

The configuration of the PIT is very similar to the configuration of other hardware devices: a byte is sent to an I/O port. The command port of the PIT is `0x43`. To read about all the configuration options, see the article about the PIT on OSDev [@osdev:pit]. We use the following options:

- Raise interrupts (use channel 0)
- Send the divider as low byte then high byte (see next section for an explanation)
- Use a square wave
- Use binary mode

This results in the configuration byte `00110110`.

Setting the interval for how often interrupts are to be raised is done via a _divider_, the same way as for the serial port. Instead of sending the PIT a value (e.g. in milliseconds) that says how often an interrupt should be raised you send the divider. The PIT operates at 1193182 Hz as default. Sending the divider 10 results in the PIT running at `1193182 / 10 = 119318` Hz. The divider can only be 16 bits, so it is only possible to configure the timer's frequency between 1193182 Hz and `1193182 / 65535 = 18.2` Hz. We recommend that you create a function that takes an interval in milliseconds and converts it to the correct divider.

The divider is sent to the channel 0 data I/O port of the PIT, but since only one byte can be sent at at a time, the lowest 8 bits of the divider has to sent first, then the highest 8 bits of the divider can be sent. The channel 0 data I/O port is located at `0x40`. Again, see the article on OSDev [@osdev:pit] for more details.

为了能够进行抢占调度，必须首先将PIT配置为每隔_x_毫秒引发中断，其中_x_应该是可配置的。

PIT的配置与其他硬件设备的配置非常相似：向I/O端口发送一个字节。PIT的命令端口是0x43`。要阅读所有配置选项，请参阅OSDev上有关PIT的文章[@osdev：PIT]。我们使用以下选项：

-增加中断(使用通道0)。
-将除法器以低字节再高字节的形式发送(有关说明，请参阅下一节)。
-使用方波。
-使用二进制模式。

这将导致配置字节`00110110‘。

通过_divider_设置引发中断的频率间隔，方法与串行端口相同。不是向PIT发送一个值(例如以毫秒为单位)，该值表示应该多长时间引发一次中断，而是发送分割器。默认情况下，工频为1193182 Hz。发送除法器10会导致坑以`1186182/10=119318`Hz的频率运行。除法器只能是16位，因此只能将计时器的频率配置在1193182 Hz和`1186182/65535=18.2`Hz之间。我们建议您创建一个以毫秒为单位间隔的函数，并将其转换为正确的除法器。

除法器被发送到PIT的通道0数据I/O端口，但由于一次只能发送一个字节，所以必须首先发送除法器的最低8位，然后才能发送除法器的最高8位。通道0数据I/O端口位于“0x40”。同样，请参阅关于OSDev[@osdev：PIT]的文章以获得更多详细信息。

### 进程的分离内核堆栈 (Separate Kernel Stacks for Processes)
If all processes uses the same kernel stack (the stack exposed by the TSS) there will be trouble if a process is interrupted while still in kernel mode. The process that is being switched to will now use the same kernel stack and will overwrite what the previous process have written on the stack (remember that TSS data structure points to the _beginning_ of the stack).

To solve this problem every process should have it's own kernel stack, the same way that each process have their own user mode stack. When switching process the TSS must be updated to point to the new process' kernel stack.


如果所有进程都使用相同的内核堆栈(由TSS公开的堆栈)，那么如果进程在内核模式下被中断，将会出现问题。现在切换到的进程将使用相同的内核堆栈，并将覆盖前一个进程在堆栈上写入的内容(请记住，TSS数据结构指向堆栈的_start_)。

为了解决这个问题，每个进程都应该有自己的内核堆栈，就像每个进程都有自己的用户模式堆栈一样。在切换进程时，必须更新TSS以指向新进程的内核堆栈。

### 搶先调度的困难 (Difficulties with Preemptive Scheduling)
When using preemptive scheduling one problem arises that doesn't exist with cooperative scheduling. With cooperative scheduling every time a process yields, it must be in user mode (privilege level 3), since yield is a system call. With preemptive scheduling, the processes can be interrupted in either user mode or kernel mode (privilege level 0), since the process itself does not control when it gets interrupted.

Interrupting a process in kernel mode is a little bit different than interrupting a process in user mode, due to the way the CPU sets up the stack at interrupts. If a privilege level change occurred (the process was interrupted in user mode) the CPU will push the value of the process `ss` and `esp` register on the stack. If _no_ privilege level change occurs (the process was interrupted in kernel mode) the CPU won't push the `esp` register on the stack. Furthermore, if there was no privilege level change, the CPU won't change stack to the one defined it the TSS.

This problem is solved by calculating what the value of `esp` was _before_ the interrupt. Since you know that the CPU pushes 3 things on the stack when no privilege change happens and you know how much you have pushed on the stack, you can calculate what the value of `esp` was at the time of the interrupt.

This is possible since the CPU won't change stacks if there is no privilege level change, so the content of `esp` will be the same as at the time of the interrupt.

To further complicate things, one must think of how to handle case when switching to a new process that should be running in kernel mode. Since `iret` is being used without a privilege level change the CPU won't update the value of `esp` with the one placed on the stack - you must update `esp` yourself.

当使用抢先调度时，出现了一个不存在于协作调度中的问题。对于协作调度，每次一个进程产生时，它必须处于用户模式(特权级别3)，因为它是一个系统调用。通过抢占调度，进程可以在用户模式或内核模式(权限级别为0)下中断，因为进程本身并不控制何时中断。

由于CPU在中断时设置堆栈的方式，在内核模式下中断进程与在用户模式下中断进程略有不同。如果发生特权级别更改(进程在用户模式下中断)，CPU将在堆栈上推送进程‘ss`和’esp‘寄存器的值。如果发生_no_特权级别更改(进程在内核模式下中断)，CPU将不会在堆栈上推送“esp”寄存器。此外，如果没有特权级别的更改，CPU就不会将堆栈更改为定义为TSS的堆栈。

这个问题可以通过计算中断前的esp值来解决。因为您知道CPU在没有特权更改的情况下在堆栈上推送3个东西，并且知道您在堆栈上推送了多少，所以您可以计算中断时‘esp’的值。

这是可能的，因为如果没有特权级别的改变，CPU就不会改变堆栈，所以`esp‘的内容将与中断时的内容相同。

为了使事情更加复杂，在切换到应该在内核模式下运行的新进程时，必须考虑如何处理案例。由于‘iret`是在没有特权级别更改的情况下使用的，所以CPU不会用放在堆栈中的值来更新`esp’的值-您必须自己更新`esp‘。

## Further Reading
- For more information about different scheduling algorithms, see
  <http://wiki.osdev.org/Scheduling_Algorithms>
