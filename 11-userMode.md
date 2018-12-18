# 用户模式 (User Mode)

User mode is now almost within our reach, there are just a few more steps required to get there. Although these steps might seem easy the way they are presented in this chapter, they can be tricky to implement, since there are a lot of places where small errors will cause bugs that are hard to find.

用户模式现在几乎就在我们的触手可及之处，只需要多几个步骤就可以到达那里了。尽管这些步骤看起来像本章中介绍的那样简单，但它们的实现可能很棘手，因为在许多地方，小错误会导致很难发现的bug。

## 用户模式的数据段 (Segments for User Mode)

To enable user mode we need to add two more segments to the GDT. They are very similar to the kernel segments we added when we [set up the GDT](#the-global-descriptor-table-gdt) in the [chapter about segmentation](#segmentation):

要启用用户模式，我们需要再向GDT添加两个数据段。它们与我们在[关于分段的一章](#分段)中[设置GDT](#the-global-Descriptor-table-GDT)时添加的内核段非常相似：

  Index   Offset   Name                 Address range             Type   DPL
-------  -------   -------------------  ------------------------- -----  ----
      3   `0x18`   user code segment    `0x00000000 - 0xFFFFFFFF` RX     PL3
      4   `0x20`   user data segment    `0x00000000 - 0xFFFFFFFF` RW     PL3

表：用户模式所需的段描述符 (Table: The segment descriptors needed for user mode.)

The difference is the DPL, which now allows code to execute in PL3. The segments can still be used to address the entire address space, just using these segments for user mode code will not protect the kernel. For that we need paging.

不同之处在于DPL，它现在允许代码在PL3中执行。这些段仍然可以用来寻址整个地址空间，仅仅将这些段用于用户模式代码并不能保护内核。为此，我们需要分页。

## 设置用户模式 (Setting Up For User Mode)

There are a few things every user mode process needs:

- Page frames for code, data and stack. At the moment it suffices to allocate   one page frame for the stack and enough page frames to fit the program's code. Don't worry about setting up a stack that can grow and shrink at this point in time, focus on getting a basic implementation work first.

- The binary from the GRUB module has to be copied to the page frames used for the programs code.

- A page directory and page tables are needed to map the page frames described above into memory. At least two page tables are needed, because the code and data should be mapped in at `0x00000000` and increasing, and the stack should start just below the kernel, at `0xBFFFFFFB`, growing towards lower addresses. The U/S flag has to be set to allow PL3 access.

It might be convenient to store this information in a `struct` representing a process. This process `struct` can be dynamically allocated with the kernel's `malloc` function.

每个用户模式进程都需要一些东西：

-用于代码、数据和堆栈的页面框架。目前，只需为堆栈分配一个页面框架和足够的页面框架以适应程序的代码就足够了。不要担心在这一点上建立一个可以增减的堆栈，首先要专注于获得一个基本的实现工作。

-GRUB模块中的二进制文件必须复制到用于程序代码的页面框架中。

-需要一个页面目录和页表，以将上述页面框架映射到内存中。至少需要两个页表，因为代码和数据应该在`0x0000000000`位置映射并增加，堆栈应该从内核正下方的`0xBFFFFFFB`开始，向低地址方向增长。必须设置U/S标志以允许PL3访问。

将此信息存储在表示进程的`struct`中可能比较方便。这个进程`struct`可以通过内核的`malloc`函数动态分配。

## 进入用户模式 (Entering User Mode)

The only way to execute code with a lower privilege level than the current privilege level (CPL) is to execute an `iret` or `lret` instruction - interrupt return or long return, respectively.

To enter user mode we set up the stack as if the processor had raised an inter-privilege level interrupt. The stack should look like the following: 

执行特权级别低于当前特权级别(CPL)的代码的唯一方法是分别执行‘iret`或’lret`指令中断返回或长返回。

为了进入用户模式，我们设置了堆栈，就像处理器引发了一个权限间级别的中断一样。堆栈应如下所示：

~~~
    [esp + 16]  ss      ; the stack segment selector we want for user mode
    [esp + 12]  esp     ; the user mode stack pointer
    [esp +  8]  eflags  ; the control flags we want to use in user mode
    [esp +  4]  cs      ; the code segment selector
    [esp +  0]  eip     ; the instruction pointer of user mode code to execute
~~~

See the Intel manual [@intel3a], section 6.2.1, figure 6-4 for more information.

The instruction `iret` will then read these values from the stack and fill in the corresponding registers. Before we execute `iret` we need to change to the page directory we setup for the user mode process. It is important to remember that to continue executing kernel code after we've switched PDT, the kernel needs to be mapped in. One way to accomplish this is to have a separate PDT for the kernel, which maps all data at `0xC0000000` and above, and merge it with
the user PDT (which only maps below `0xC0000000`) when performing the switch. Remember that physical address of the PDT has to be used when setting the register `cr3`.

The register `eflags` contains a set of different flags, specified in section 2.3 of the Intel manual [@intel3a]. Most important for us is the interrupt enable (IF) flag. The assembly code instruction `sti` can't be used in privilege level 3 for enabling interrupts. If interrupts are disabled when entering user mode, then interrupts can't enabled once user mode is entered. Setting the IF flag in the `eflags` entry on the stack will enable interrupts in user mode, since the assembly code instruction `iret` will set the register `eflags` to the corresponding value on the stack.

For now, we should have interrupts disabled, as it requires a little more work to get inter-privilege level interrupts to work properly (see the section ["System calls"](#system-calls)).

The value `eip` on the stack should point to the entry point for the user code - `0x00000000` in our case. The value `esp` on the stack should be where the stack starts - `0xBFFFFFFB` (`0xC0000000 - 4`).

The values `cs` and `ss` on the stack should be the segment selectors for the user code and user data segments, respectively. As we saw in the [segmentation chapter](#loading-the-gdt), the lowest two bits of a segment selector is the RPL - the Requested Privilege Level. When using `iret` to enter PL3, the RPL of `cs` and `ss` should be `0x3`. The following code shows an example:

有关详细信息，请参阅Intel手册[@intel3a]，第6.2.1节，图6-4。

然后，指令`iret`将从堆栈中读取这些值并填充相应的寄存器。在执行‘iret`之前，我们需要切换到为用户模式进程设置的页面目录。重要的是要记住，要在切换PDT之后继续执行内核代码，需要将内核映射到。实现这一点的一种方法是为内核设置一个单独的PDT，它将所有数据映射到0xC0000000`及更高版本，并将其与。
执行切换时，用户PDT(仅映射到“0xC0000000`”下方)。请记住，在设置寄存器“cr3”时必须使用PDT的物理地址。

寄存器“eFlags`包含一组不同的标志，在Intel手册[@intel3a]第2.3节中指定。对我们来说，最重要的是中断启用(IF)标志。汇编代码指令`sti`不能在特权级别3中用于启用中断。如果在进入用户模式时禁用了中断，那么一旦进入用户模式，中断就无法启用。在堆栈上的‘eFlags`条目中设置IF标志将在用户模式下启用中断，因为汇编代码指令’iret`将把寄存器‘eFlags’设置为堆栈上的对应值。

现在，我们应该禁用中断，因为需要做更多的工作才能使权限间级别的中断正常工作(请参阅[“系统调用”]一节(#system-调用)。

堆栈上的值“eip”应指向用户代码的入口点-在我们的示例中为“0x000000000000”。堆栈上的值`esp‘应该是堆栈开始的位置-’0xBFFFFFFB`(‘0xC0000000-4’)。

堆栈上的值‘cs`和’ss‘应该分别作为用户代码段和用户数据段的段选择器。正如我们在[分段]一章(#load-the-gdt)中看到的，数据段选择器的最低两位是RPL-请求的特权级别。使用`iret`进入PL3时，`cs`和`ss`的rpl应为`0x3‘。以下代码显示了一个示例：

~~~ {.nasm}
    USER_MODE_CODE_SEGMENT_SELECTOR equ 0x18
    USER_MODE_DATA_SEGMENT_SELECTOR equ 0x20
    mov cs, USER_MODE_CODE_SEGMENT_SELECTOR | 0x3
    mov ss, USER_MODE_DATA_SEGMENT_SELECTOR | 0x3
~~~

The register `ds`, and the other data segment registers, should be set to the same segment selector as `ss`. They can be set the ordinary way, with the `mov` assembly code instruction.

We are now ready to execute `iret`. If everything has been set up right, we should now have a kernel that can enter user mode.

寄存器“ds”和其他数据段寄存器应设置为与“ss”相同的段选择器。可以用普通的方式设置它们，使用“mov”汇编代码指令。

我们现在准备执行“iret.”。如果一切都设置好了，我们现在应该有一个可以进入用户模式的内核。

## 为用户模式程序使用C语言 (Using C for User Mode Programs)

When C is used as the programming language for user mode programs, it is important to think about the structure of the file that will be the result of the compilation.

The reason we can use ELF [@wiki:elf] as the file format for for the kernel executable is because GRUB knows how to parse and interpret the ELF file format. If we implemented an ELF parser, we could compile the user mode programs into ELF binaries as well. We leave this as an exercise for the reader.

One thing we can do to make it easier to develop user mode programs is to allow the programs to be written in C, but compile them to flat binaries instead of ELF binaries. In C the layout of the generated code is more unpredictable and the entry point, `main`, might not be at offset 0 in the binary. One common way to work around this is to add a few assembly code lines placed at offset 0 which calls `main`:

当使用C作为用户模式程序的编程语言时，考虑将作为编译结果的文件的结构是很重要的。

我们可以使用ELF[@wiki：Elf]作为内核可执行文件格式的原因是GRUB知道如何解析和解释ELF文件格式。如果我们实现了ELF解析器，我们也可以将用户模式程序编译成ELF二进制文件。我们把这作为一个练习留给读者。

为了使用户模式程序的开发变得更容易，我们可以做的一件事是允许用C编写程序，但是将它们编译成平面二进制文件而不是ELF二进制文件。在C中，生成的代码的布局更加不可预测，而且入口点“main”在二进制文件中可能不是偏移量0。解决此问题的一种常见方法是添加几个位于偏移量0处的装配代码行，这些代码行称为“main”：

~~~ {.nasm}
    extern main

    section .text
        ; push argv
        ; push argc
        call main
        ; main has returned, eax is return value
        jmp  $    ; loop forever
~~~

If this code is saved in a file called `start.s`, then the following code show an example of a linker script that places these instructions first in executable (remember that `start.s` gets compiled to `start.o`):

如果此代码保存在名为“start.s”的文件中，则下面的代码显示一个链接器脚本示例，该脚本将这些指令首先放在可执行文件中(请记住，“start.s”将编译为“start.o`”：

~~~
    OUTPUT_FORMAT("binary")    /* output flat binary */

    SECTIONS
    {
        . = 0;                 /* relocate to address 0 */

        .text ALIGN(4):
        {
            start.o(.text)     /* include the .text section of start.o */
            *(.text)           /* include all other .text sections */
        }

        .data ALIGN(4):
        {
            *(.data)
        }

        .rodata ALIGN(4):
        {
            *(.rodata*)
        }
    }
~~~

_Note_: `*(.text)` will not include the `.text` section of `start.o` again.

With this script we can write programs in C or assembler (or any other language that compiles to object files linkable with `ld`), and it is easy to load and map for the kernel (`.rodata` will be mapped in as writeable, though).

When we compile user programs we want the following GCC flags:

_NOTE_：“*(.text)”将不会再次包含“start.o”的“.text”部分。

有了这个脚本，我们就可以用C或汇编语言(或编译成可用‘ld`链接的对象文件的任何其他语言)编写程序，而且很容易为内核加载和映射(不过，.rodata将被映射为可写)。

在编译用户程序时，我们需要以下GCC标志：

~~~
    -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles
    -nodefaultlibs
~~~

For linking, the followings flags should be used:

对于链接，应使用以下标志：

~~~
    -T link.ld -melf_i386  # emulate 32 bits ELF, the binary output is specified
                           # in the linker script
~~~

The option `-T` instructs the linker to use the linker script `link.ld`.

选项`-t‘指示链接器使用链接器脚本`link.ld`。

### C 函式庫 (A C Library)

It might now be interesting to start thinking about writing a small "standard library" for your programs. Some of the functionality requires [system calls](#system-calls) to work, but some, such as the functions in `string.h`, does not.

现在开始考虑为您的程序编写一个小的“标准库”可能会很有趣。有些功能需要[系统调用](#system-调用)才能工作，但有些功能则不能工作，例如“字符串调用”中的函数。



## Further Reading

- Gustavo Duarte has an article on privilege levels:
  <http://duartes.org/gustavo/blog/post/cpu-rings-privilege-and-protection>
