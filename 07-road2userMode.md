# 用户模式之路 (The Road to User Mode)

Now that the kernel boots, prints to screen and reads from keyboard - what do we do? Usually, a kernel is not supposed to do the application logic itself, but leave that for applications. The kernel creates the proper abstractions (for memory, files, devices) to make application development
easier, performs tasks on behalf of applications (system calls) and [schedules processes](#multitasking).

User mode, in contrast with kernel mode, is the environment in which the user's programs execute. This environment is less privileged than the kernel, and will prevent (badly written) user programs from messing with other programs or the kernel. Badly written kernels are free to mess up what they want.

There's quite a way to go until the OS created in this book can execute programs in user mode, but this chapter will show how to easily execute a small program in kernel mode.

现在内核启动，打印到屏幕上，并从键盘读取-我们该怎么办？通常，内核不应该自己执行应用程序逻辑，而是将其留给应用程序处理。内核创建适当的抽象(用于内存、文件、设备)来进行应用程序开发。
更简单，代表应用程序执行任务(系统调用)和[安排进程](#多任务处理)。

与内核模式不同，用户模式是用户程序执行的环境。这种环境没有内核那么有特权，可以防止(写得不好的)用户程序干扰其他程序或内核。写得不好的内核可以随意搞乱它们想要的东西。

直到本书中创建的操作系统能够在用户模式下执行程序，还有很长的路要走，但本章将介绍如何在内核模式下轻松执行小程序。

## 加载外部程序 (Loading an External Program)

Where do we get the external program from? Somehow we need to load the code we want to execute into memory. More feature-complete operating systems usually have drivers and file systems that enable them to load the software from a CD-ROM drive, a hard disk or other persistent media.

Instead of creating all these drivers and file systems we will use a feature in GRUB called modules to load the program.

我们从哪里得到外部程序？以某种方式，我们需要将想要执行的代码加载到内存中。功能更齐全的操作系统通常有驱动程序和文件系统，使它们能够从CD-ROM驱动器、硬盘或其他持久介质加载软件。

我们将使用GRUB中称为模块的特性来加载程序，而不是创建所有这些驱动程序和文件系统。

### GRUB模块 (GRUB Modules)

GRUB can load arbitrary files into memory from the ISO image, and these files are usually referred to as _modules_. To make GRUB load a module, edit the file `iso/boot/grub/menu.lst` and add the following line at the end of the file:

GRUB可以从ISO映像将任意文件加载到内存中，这些文件通常称为_MODURES_。要使GRUB加载模块，请编辑文件“iso/引导/GRUB/menu.lst`”，并在文件末尾添加以下行：

~~~
    module /modules/program
~~~

Now create the folder `iso/modules`:

现在创建文件夹“iso/Modes`：

~~~
    mkdir -p iso/modules
~~~

The application `program` will be created later in this chapter.

The code that calls `kmain` must be updated to pass information to `kmain` about where it can find the modules. We also want to tell GRUB that it should align all the modules on page boundaries when loading them (see the chapter ["Paging"](#paging) for details about page alignment).

To instruct GRUB how to load our modules, the "multiboot header" - the first bytes of the kernel - must be updated as follows:

应用程序“Program”将在本章后面创建。

调用“kmain”的代码必须更新，以便将有关在哪里可以找到模块的信息传递给“kmain”。我们还想告诉GRUB，在加载页面边界时，它应该对齐页面边界上的所有模块(有关页面对齐的详细信息，请参阅一章[“分页”](#分页)。

为了指示GRUB如何加载我们的模块，“多引导头”-内核的第一个字节-必须更新如下：

~~~ {.nasm}
    ; in file `loader.s`


    MAGIC_NUMBER    equ 0x1BADB002      ; define the magic number constant
    ALIGN_MODULES   equ 0x00000001      ; tell GRUB to align modules

    ; calculate the checksum (all options + checksum should equal 0)
    CHECKSUM        equ -(MAGIC_NUMBER + ALIGN_MODULES)

    section .text:                      ; start of the text (code) section
    align 4                             ; the code must be 4 byte aligned
        dd MAGIC_NUMBER                 ; write the magic number
        dd ALIGN_MODULES                ; write the align modules instruction
        dd CHECKSUM                     ; write the checksum
~~~

GRUB will also store a pointer to a `struct` in the register `ebx` that, among other things, describes at which addresses the modules are loaded. Therefore, you probably want to push `ebx` on the stack before calling `kmain` to make it an argument for `kmain`.

GRUB还将在寄存器“ebx”中存储指向“结构”的指针，除其他外，该寄存器描述模块加载的地址。因此，您可能希望在调用“kmain”使其成为“kmain”的参数之前，将“ebx”推到堆栈上。

## 执行程序 (Executing a Program)

### 一个非常简单的程序 (A Very Simple Program)

A program written at this stage can only perform a few actions. Therefore, a very short program that writes a value to a register suffices as a test program. Halting Bochs after a while and then check that register contains the correct number by looking in the Bochs log will verify that the program has run. This is an example of such a short program:

在此阶段编写的程序只能执行几个操作。因此，将值写入寄存器的非常短的程序作为测试程序就足够了。在一段时间后停止Bochs，然后通过查看Bochs日志检查寄存器是否包含正确的数字，将验证程序是否已运行。这是这样一个短程序的例子：

~~~ {.nasm}
    ; set eax to some distinguishable number, to read from the log afterwards
    mov eax, 0xDEADBEEF

    ; enter infinite loop, nothing more to do
    ; $ means "beginning of line", ie. the same instruction
    jmp $
~~~

### 编译 (Compiling)

Since our kernel cannot parse advanced executable formats we need to compile the code into a flat binary. NASM can do this with the flag `-f`:

因为我们的内核不能解析高级的可执行格式，所以我们需要将代码编译成一个平面二进制文件。NASM可以使用标志`-f‘执行此操作：

~~~
    nasm -f bin program.s -o program
~~~

This is all we need. You must now move the file `program` to the folder `iso/modules`.

这就是我们所需要的。现在，您必须将文件“Program”移到文件夹“iso/Modes`”中。

### 在内存中查找程序 (Finding the Program in Memory)

Before jumping to the program we must find where it resides in memory. Assuming that the contents of `ebx` is passed as an argument to `kmain`, we can do this entirely from C.

The pointer in `ebx` points to a _multiboot_ structure [@multiboot]. Download the `multiboot.h` file from <http://www.gnu.org/software/grub/manual/multiboot/html_node/multiboot.h.html>, which describes the structure.

The pointer passed to `kmain` in the `ebx` register can be cast to a `multiboot_info_t` pointer. The address of the first module is in the field `mods_addr`. The following code shows an example:

在跳转到程序之前，我们必须找到它驻留在内存中的位置。假设将`ebx`的内容作为参数传递给`kmain‘，则完全可以从C进行此操作。

‘ebx`中的指针指向一个_multibootstructure[@multiboot]。从<；http：/www.gnu.org/Software/GRUB/手动/multibootot/html_node/multiboot.h.html>；下载“multiboot.hk”文件，该文件描述了该文件的结构。

传递给“ebx”寄存器中的“kmain”的指针可以转换为“multibootinfo_t`”指针。第一个模块的地址在字段“mods_addr`”中。以下代码显示了一个示例：

~~~ {.c}
    int kmain(/* additional arguments */ unsigned int ebx)
    {
        multiboot_info_t *mbinfo = (multiboot_info_t *) ebx;
        unsigned int address_of_module = mbinfo->mods_addr;
    }
~~~

However, before just blindly following the pointer, you should check that the module got loaded correctly by GRUB. This can be done by checking the `flags` field of the `multiboot_info_t` structure. You should also check the field `mods_count` to make sure it is exactly 1. For more details about the multiboot structure, see the multiboot documentation [@multiboot].

但是，在盲目跟随指针之前，您应该检查GRUB是否正确加载了模块。这可以通过检查“multibootinfo_t`”结构的“标记”字段来完成。您还应该检查字段‘mods_Count`以确保它正好是1。有关多重引导结构的更多详细信息，请参阅多重引导文档[@multiboot]。

### 跳到代码 (Jumping to the Code)
The only thing left to do is to jump to the code loaded by GRUB.  Since it is easier to parse the multiboot structure in C than assembly code, calling the code from C is more convenient (it can of course be done with `jmp` or `call` in assembly code as well). The C code could look like this:

剩下的唯一要做的就是跳转到GRUB加载的代码。因为在C中解析多重引导结构比从汇编代码更容易，所以从C调用代码更方便(当然，在汇编代码中也可以使用`jmp`或‘call’来完成)。C代码可能如下所示：

~~~ {.c}
    typedef void (*call_module_t)(void);
    /* ... */
    call_module_t start_program = (call_module_t) address_of_module;
    start_program();
    /* we'll never get here, unless the module code returns */
~~~

If we start the kernel, wait until it has run and entered the infinite loop in the program, and then halt Bochs, we should see `0xDEADBEEF` in the register `eax` via the Bochs log. We have successfully started a program in our OS!

如果我们启动内核，等待它运行并进入程序中的无限循环，然后停止Bochs，我们应该通过Bochs日志在寄存器`eax`中看到‘0xDEADBEEF`。我们已经成功地在操作系统中启动了一个程序！

## 用户模式的开始 (The Beginning of User Mode)

The program we've written now runs at the same privilege level as the kernel - we've just entered it in a somewhat peculiar way. To enable applications to execute at a different privilege level we'll need to, beside [_segmentation_](#segmentation), do [_paging_](#paging) and [_page frame allocation_](#page-frame-allocation).

It's quite a lot of work and technical details to go through, but in a few chapters you'll have working user mode programs.

我们现在编写的程序与内核运行在相同的特权级别-我们只是以一种奇怪的方式进入它。要使应用程序能够以不同的权限级别执行，除了[_SECTION_](#分段)之外，还需要执行[_Paging_](#分页)和[_page Frame Allocation_](#页-帧-分配)。

这是相当多的工作和技术细节经过，但在几个章节，您将有工作的用户模式程序。
