# 中断和输入 (Interrupts and Input)

Now that the OS can produce _output_ it would be nice if it also could get some _input_. (The operating system must be able to handle _interrupts_ in order to read information from the keyboard). An interrupt occurs when a hardware device, such as the keyboard, the serial port or the timer, signals the CPU that the state of the device has changed. The CPU itself can also send interrupts due to program errors, for example when a program references memory it doesn't have access to, or when a program divides a number by zero. Finally, there are also _software intterupts_, which are interrupts that are caused by the `int` assembly code instruction, and they are often used for
system calls.

既然操作系统可以生成_OUTPUT_，那么如果它也可以得到一些_INPUT_，那就更好了。(操作系统必须能够处理_中断，才能从键盘读取信息)。当硬件设备(例如键盘、串行端口或计时器)向CPU发出信号表示设备的状态发生变化时，就会发生中断。CPU本身也可以由于程序错误而发送中断，例如当一个程序引用它无法访问的内存时，或者当一个程序将一个数字除以0时。最后，还有_Software intterupts_，它是由“int.”汇编代码指令引起的中断，它们通常用于。
系统调用。

## 中断处理程序 (Interrupts Handlers)
Interrupts are handled via the _Interrupt Descriptor Table_ (IDT). The IDT describes a handler for each interrupt. The interrupts are numbered (0 - 255) and the handler for interrupt _i_ is defined at the _ith_ position in the table. There are three different kinds of handlers for interrupts:

- Task handler
- Interrupt handler
- Trap handler

The task handlers use functionality specific to the Intel version of x86, so they won't be covered
here (see the Intel manual [@intel3a], chapter 6, for more info). The only difference between an interrupt handler and a trap handler is that the interrupt handler disables interrupts, which means you cannot get an interrupt while at the same time handling an interrupt. In this book, we will use trap handlers and disable interrupts manually when we need to.

中断是通过_中断描述符Table_(IDT)处理的。IDT描述每个中断的处理程序。中断被编号(0-255)，中断_i_的处理程序在表中的_ith_位置定义。有三种不同类型的中断处理程序：

-任务处理程序。
-中断处理程序。
-陷阱处理程序。

任务处理程序使用特定于Intel版本x86的功能，因此不包括它们。
此处(有关更多信息，请参阅Intel手册[@intel3a]，第6章)。中断处理程序和陷阱处理程序之间的唯一区别是，中断处理程序禁用中断，这意味着您不能在处理中断的同时获得中断。在本书中，我们将使用陷阱处理程序，并在需要时手动禁用中断。

## 在IDT中创建条目 (Creating an Entry in the IDT)
An entry in the IDT for an interrupt handler consists of 64 bits. The highest 32 bits are shown in the figure below:

中断处理程序的IDT中的条目由64位组成。最高32位如下图所示：

    Bit:     | 31              16 | 15 | 14 13 | 12 | 11 | 10 9 8 | 7 6 5 | 4 3 2 1 0 |
    Content: | offset high        | P  | DPL   | 0  | D  | 1  1 0 | 0 0 0 | reserved  |

The lowest 32 bits are presented in the following figure:

最低的32位如下图所示：

    Bit:     | 31              16 | 15              0 |
    Content: | segment selector   | offset low        |

A description for each name can be found in the table below:

下表列出了每个名称的说明：

             Name Description
----------------- ------------
      offset high The 16 highest bits of the 32 bit address in the segment.
       offset low The 16 lowest bits of the 32 bits address in the segment.
                p If the handler is present in memory or not (1 = present, 0 = not present).
              DPL Descriptor Privilige Level, the privilege level the handler can be called from (0, 1, 2, 3).
                D Size of gate, (1 = 32 bits, 0 = 16 bits).
 segment selector The offset in the GDT.
                r Reserved.

The offset is a pointer to code (preferably an assembly code label). For example, to create an entry for a handler whose code starts at `0xDEADBEEF` and that runs in privilege level 0 (therefore using the same code segment selector as the kernel) the following two bytes would be used:

偏移是指向代码(最好是程序集代码标签)的指针。例如，要为代码以0xDEADBEEF`开头并在权限级别0中运行(因此使用与内核相同的代码段选择器)的处理程序创建条目，将使用以下两个字节：

~~~
    0xDEAD8E00
    0x0008BEEF
~~~

If the IDT is represented as an `unsigned integer idt[512]` then to register the above example as an handler for interrupt 0 (divide-by-zero), the following code would be used:

如果IDT表示为“无符号整数IDT[512]”，则将上述示例注册为中断0(除以0)的处理程序，将使用以下代码：

~~~ {.c}
    idt[0] = 0xDEAD8E00
    idt[1] = 0x0008BEEF
~~~

As written in the chapter ["Getting to C"](#getting-to-c), we recommend that you instead of using bytes (or unsigned integers) use packed structures to make the code more readable.

正如在本章[“获取C”](#get-to-c)中所写的，我们建议您不要使用字节(或无符号整数)，而使用打包结构来使代码更具可读性。


## 处理中断 (Handling an Interrupt)
When an interrupt occurs the CPU will push some information about the interrupt onto the stack, then look up the appropriate interrupt hander in the IDT and jump to it. The stack at the time of the interrupt will look like the following:

当中断发生时，CPU会将一些关于中断的信息推到堆栈上，然后在IDT中查找适当的中断处理程序并跳转到它。中断时的堆栈如下所示：

~~~
    [esp + 12] eflags
    [esp + 8]  cs
    [esp + 4]  eip
    [esp]      error code?
~~~

The reason for the question mark behind error code is that not all interrupts create an _error code_. The specific CPU interrupts that put an error code on the stack are 8, 10, 11, 12, 13, 14 and 17. The error code can be used by the interrupt handler to get more information on what has happened.

Also, note that the interrupt _number_ is _not_ pushed onto the stack. We can only determine what interrupt has occurred by knowing what code is executing - if the handler registered for interrupt 17 is executing, then interrupt 17 has occurred.

Once the interrupt handler is done, it uses the `iret` instruction to return. The instruction `iret` expects the stack to be the same as at the time of the interrupt (see the figure above). Therefore, any values pushed onto the stack by the interrupt handler must be popped.  Before returning, `iret` restores `eflags` by popping the value from the stack and then finally jumps to
`cs:eip` as specified by the values on the stack.

错误代码后面出现问号的原因是并非所有中断都会创建_ERROR CODE_。在堆栈上放置错误代码的特定CPU中断是8、10、11、12、13、14和17。中断处理程序可以使用错误代码来获取有关所发生情况的更多信息。

另外，请注意INTERTUP_Number_NOT_PUSH到堆栈上。我们只能通过知道正在执行的代码来确定发生了什么中断-如果为中断17注册的处理程序正在执行，那么就发生了中断17。

一旦中断处理程序完成，它就使用‘iret`指令返回。指令`iret`要求堆栈与中断时相同(见上图)。因此，中断处理程序推入堆栈的任何值都必须弹出。在返回之前，‘iret`通过从堆栈中弹出值并最终跳到。
‘cs：由堆栈上的值指定的eip’。

The interrupt handler has to be written in assembly code, since all registers that the interrupt handlers use must be preserved by pushing them onto the stack. This is because the code that was interrupted doesn't know about the interrupt and will therefore expect that its registers stay the same. Writing all the logic of the interrupt handler in assembly code will be tiresome. Creating a
handler in assembly code that saves the registers, calls a C function, restores the registers and finally executes `iret` is a good idea!

The C handler should get the state of the registers, the state of the stack and the number of the interrupt as arguments. The following definitions can for example be used:

中断处理程序必须用程序集代码编写，因为中断处理程序使用的所有寄存器都必须通过将它们推到堆栈上来保留。这是因为被中断的代码不知道中断，因此希望它的寄存器保持不变。用程序集代码编写中断处理程序的所有逻辑将会很烦人。创建一个。
程序集代码中的处理程序保存寄存器、调用C函数、恢复寄存器并最终执行‘iret`是一个好主意！

C处理程序应该将寄存器的状态、堆栈的状态和中断的数量作为参数获取。例如，可以使用以下定义：

~~~ {.c}
    struct cpu_state {
        unsigned int eax;
        unsigned int ebx;
        unsigned int ecx;
        .
        .
        .
        unsigned int esp;
    } __attribute__((packed));

    struct stack_state {
        unsigned int error_code;
        unsigned int eip;
        unsigned int cs;
        unsigned int eflags;
    } __attribute__((packed));

    void interrupt_handler(struct cpu_state cpu, struct stack_state stack, unsigned int interrupt);
~~~

## 创建通用中断处理程序 (Creating a Generic Interrupt Handler)
Since the CPU does not push the interrupt number on the stack it is a little tricky to write a generic interrupt handler. This section will use macros to show how it can be done. Writing one version for each interrupt is tedious - it is better to use the macro functionality of NASM
[@nasm:macros]. And since not all interrupts produce an error code the value 0 will be added as the "error code" for interrupts without an error code. The following code shows an example of how this can be done:

由于CPU不会在堆栈上推送中断号，所以编写一个通用的中断处理程序就有点棘手了。本节将使用宏来说明如何完成此操作。为每个中断编写一个版本是乏味的-最好使用nasm的宏功能。
[@NASM：宏]。而且，由于并非所有的中断都会产生错误代码，所以值0将被添加为没有错误代码的中断的“错误代码”。以下代码显示了如何执行此操作的示例：

~~~ {.nasm}
    %macro no_error_code_interrupt_handler %1
    global interrupt_handler_%1
    interrupt_handler_%1:
        push    dword 0                     ; push 0 as error code
        push    dword %1                    ; push the interrupt number
        jmp     common_interrupt_handler    ; jump to the common handler
    %endmacro

    %macro error_code_interrupt_handler %1
    global interrupt_handler_%1
    interrupt_handler_%1:
        push    dword %1                    ; push the interrupt number
        jmp     common_interrupt_handler    ; jump to the common handler
    %endmacro

    common_interrupt_handler:               ; the common parts of the generic interrupt handler
        ; save the registers
        push    eax
        push    ebx
        .
        .
        .
        push    ebp

        ; call the C function
        call    interrupt_handler

        ; restore the registers
        pop     ebp
        .
        .
        .
        pop     ebx
        pop     eax

        ; restore the esp
        add     esp, 8

        ; return to the code that got interrupted
        iret

    no_error_code_interrupt_handler 0       ; create handler for interrupt 0
    no_error_code_interrupt_handler 1       ; create handler for interrupt 1
    .
    .
    .
    error_code_handler              7       ; create handler for interrupt 7
    .
    .
    .
~~~

The `common_interrupt_handler` does the following:

- Push the registers on the stack.
- Call the C function `interrupt_handler`.
- Pop the registers from the stack.
- Add 8 to `esp` (because of the error code and the interrupt number pushed earlier).
- Execute `iret` to return to the interrupted code.

Since the macros declare global labels the addresses of the interrupt handlers can be accessed from C or assembly code when creating the IDT.

“COMMON_INTERUT_HANDLER”执行以下操作：

-推动堆栈上的寄存器。
-调用C函数`inter中断_handler`。
-从堆栈中弹出寄存器。
-将8添加到“esp`(由于前面推送的错误代码和中断号)。
-执行`iret`以返回中断的代码。

由于宏声明全局标签，因此在创建IDT时可以从C或程序集代码访问中断处理程序的地址。

## 加载IDT (Loading the IDT)
The IDT is loaded with the `lidt` assembly code instruction which takes the address of the first element in the table. It is easiest to wrap this instruction and use it from C:

IDT被加载到“lidt”汇编代码指令中，该指令获取表中第一个元素的地址。最简单的方法是包装此说明并在C中使用：

~~~ {.nasm}
    global  load_idt

    ; load_idt - Loads the interrupt descriptor table (IDT).
    ; stack: [esp + 4] the address of the first entry in the IDT
    ;        [esp    ] the return address
    load_idt:
        mov     eax, [esp+4]    ; load the address of the IDT into register eax
        lidt    eax             ; load the IDT
        ret                     ; return to the calling function
~~~

## 可编程中断控制器(PIC) (Programmable Interrupt Controller)
To start using hardware interrupts you must first configure the Programmable Interrupt Controller (PIC). The PIC makes it possible to map signals from the hardware to interrupts. The reasons for configuring the PIC are:

- Remap the interrupts. The PIC uses interrupts 0 - 15 for hardware interrupts by default, which conflicts with the CPU interrupts. Therefore the PIC interrupts must be remapped to another interval.
- Select which interrupts to receive. You probably don't want to receive interrupts from all devices since you don't have code that handles these interrupts anyway.
- Set up the correct mode for the PIC.

In the beginning there was only one PIC (PIC 1) and eight interrupts. As more hardware were added, 8 interrupts were too few. The solution chosen was to chain on another PIC (PIC 2) on the first PIC (see interrupt 2 on PIC 1).

The hardware interrupts are shown in the table below:


要开始使用硬件中断，必须首先配置可编程中断控制器(PIC)。PIC可以将信号从硬件映射到中断。配置PIC的原因包括：

-重新映射中断。PIC在默认情况下对硬件中断使用中断0-15，这与CPU中断冲突。因此，PIC中断必须重新映射到另一个间隔。
-选择要接收的中断。您可能不希望接收来自所有设备的中断，因为您没有处理这些中断的代码。
-为PIC设置正确的模式。

开始时只有一个PIC(PIC 1)和八个中断。随着硬件的增加，8个中断太少了。选择的解决方案是在第一个PIC上链接另一个PIC(PIC 2)(参见PIC 1的中断2)。

下表显示了硬件中断：

 PIC 1 Hardware     PIC 2 Hardware
------ ---------   ------ ---------
     0 Timer            8 Real Time Clock
     1 Keyboard         9 General I/O
     2 PIC 2           10 General I/O
     3 COM 2           11 General I/O
     4 COM 1           12 General I/O
     5 LPT 2           13 Coprocessor
     6 Floppy disk     14 IDE Bus
     7 LPT 1           15 IDE Bus

A great tutorial for configuring the PIC can be found at the SigOPS website [@acm]. We won't repeat that information here.

Every interrupt from the PIC has to be acknowledged - that is, sending a message to the PIC confirming that the interrupt has been handled. If this isn't done the PIC won't generate any more interrupts.

Acknowledging a PIC interrupt is done by sending the byte `0x20` to the PIC that raised the interrupt. Implementing a `pic_acknowledge` function can thus be done as follows:

有关配置PIC的教程可以在SigOPS网站[@acm]上找到。我们不会在这里重复这些信息。

来自PIC的每个中断都必须得到确认-也就是说，向PIC发送一条消息，确认中断已被处理。如果不这样做，PIC就不会产生更多的中断。

确认PIC中断是通过将字节“0x20”发送到引发中断的PIC来完成的。因此，可以按以下方式实现`PIC_ACLECTERGE‘函数：

~~~ {.c}
    #include "io.h"

    #define PIC1_PORT_A 0x20
    #define PIC2_PORT_A 0xA0

    /* The PIC interrupts have been remapped */
    #define PIC1_START_INTERRUPT 0x20
    #define PIC2_START_INTERRUPT 0x28
    #define PIC2_END_INTERRUPT   PIC2_START_INTERRUPT + 7

    #define PIC_ACK     0x20

    /** pic_acknowledge:
     *  Acknowledges an interrupt from either PIC 1 or PIC 2.
     *
     *  @param num The number of the interrupt
     */
    void pic_acknowledge(unsigned integer interrupt)
    {
        if (interrupt < PIC1_START_INTERRUPT || interrupt > PIC2_END_INTERRUPT) {
          return;
        }

        if (interrupt < PIC2_START_INTERRUPT) {
          outb(PIC1_PORT_A, PIC_ACK);
        } else {
          outb(PIC2_PORT_A, PIC_ACK);
        }
    }
~~~

## 从键盘读取输入 (Reading Input from the Keyboard)

The keyboard does not generate ASCII characters, it generates scan codes. A scan code represents a button - both presses and releases. The scan code representing the just pressed button can be read from the keyboard's data I/O port which has address `0x60`. How this can be done is shown in the following
example:

键盘不生成ASCII字符，而是生成扫描码。扫描代码表示按钮-按键和释放键。表示刚刚按下的按钮的扫描代码可以从键盘的数据I/O端口读取，该端口的地址为“0x60”。如何做到这一点，如下所示。
举例：

~~~ {.c}
    #include "io.h"

    #define KBD_DATA_PORT   0x60

    /** read_scan_code:
     *  Reads a scan code from the keyboard
     *
     *  @return The scan code (NOT an ASCII character!)
     */
    unsigned char read_scan_code(void)
    {
        return inb(KBD_DATA_PORT);
    }
~~~

The next step is to write a function that translates a scan code to the corresponding ASCII character. If you want to map the scan codes to ASCII characters as is done on an American keyboard then Andries Brouwer has a great tutorial [@scancodes].

Remember, since the keyboard interrupt is raised by the PIC, you must call `pic_acknowledge` at the end of the keyboard interrupt handler. Also, the keyboard will not send you any more interrupts until you read the scan code from the keyboard.

下一步是编写一个函数，将扫描代码转换为相应的ASCII字符。如果您想将扫描码映射到ASCII字符，就像在美国键盘上所做的那样，那么AndriesBrouwer有一个很好的教程[@scanncode]。

请记住，由于键盘中断是由PIC引发的，所以您必须在键盘中断处理程序的末尾调用‘PIC_ACHERGGE’。此外，在您从键盘读取扫描代码之前，键盘不会再向您发送任何中断。

## Further Reading

- The OSDev wiki has a great page on interrupts,
  <http://wiki.osdev.org/Interrupts>
- Chapter 6 of Intel Manual 3a [@intel3a] describes everything there is to know
  about interrupts.
