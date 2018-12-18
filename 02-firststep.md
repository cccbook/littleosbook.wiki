# 第一步 (First Steps)


Developing an operating system (OS) is no easy task, and the question "How do I even begin to solve this problem?" is likely to come up several times during the course of the project for different problems. This chapter will help you set up your development environment and booting a very small (and primitive) operating system.

开发操作系统(OS)不是一件容易的事情，问题是“我如何才能开始解决这个问题？”在项目过程中可能会出现几次不同的问题。本章将帮助您设置您的开发环境并引导一个非常小的(和原始的) 操作系统。

## 工具 (Tools)

### 快速设置 (Quick Setup)

We (the authors) have used Ubuntu [@ubuntu] as the operating system for doing OS development, running it both physically and virtually (using the virtual machine VirtualBox [@virtualbox]). A quick way to get everything up and running is to use the same setup as we did, since we know that these tools work with the samples provided in this book.

Once Ubuntu is installed, either physical or virtual, the following packages should be installed using `apt-get`:

我们(作者)使用Ubuntu[@ubuntu]作为操作系统进行操作系统开发，以物理方式和虚拟方式运行它(使用虚拟机VirtualBox[@VirtualBox])。启动和运行所有内容的一个快速方法是使用与我们相同的设置，因为我们知道这些工具可以与本书中提供的示例一起使用。

一旦安装了Ubuntu，无论是物理的还是虚拟的，都应该使用‘APT-get`安装以下软件包：

~~~ {.bash}
    sudo apt-get install build-essential nasm genisoimage bochs bochs-sdl
~~~

### 程序设计语言 (Programming Languages)
The operating system will be developed using the C programming language [@knr][@wiki:c], using GCC [@gcc]. We use C because developing an OS requires a very precise control of the generated code and direct access to memory. Other languages that provide the same features can also be used, but this book will only cover C.

The code will make use of one type attribute that is specific for GCC:

该操作系统将使用C编程语言[@knr][@wiki：C]，使用GCC[@GCC]开发。我们使用C是因为开发操作系统需要对生成的代码进行非常精确的控制并直接访问内存。其他提供相同功能的语言也可以使用，但这本书只介绍C语言。

代码将使用特定于GCC的一个类型属性：

~~~
    __attribute__((packed))
~~~

This attribute allows us to ensure that the compiler uses a memory layout for a `struct` exactly as we define it in the code. This is explained in more detail in the next chapter.

Due to this attribute, the example code might be hard to compile using a C compiler other than GCC.

For writing assembly code, we have chosen NASM [@nasm] as the assembler, since we prefer NASM's syntax over GNU Assembler.

Bash [@wiki:bash] will be used as the scripting language throughout the book.

此属性允许我们确保编译器对“struct`”使用与我们在代码中定义的完全相同的内存布局。下一章将对此进行更详细的解释。

由于此属性，示例代码可能很难使用GCC以外的C编译器进行编译。

在编写彙编代码时，我们选择NASM[@NASM]作为彙编程序，因为我们更喜欢NASM的语法而不是GNU彙编程序。

Bash[@wiki：Bash]将在本书中用作脚本语言。

### 主机操作系统 (Host Operating System)


All the code examples assumes that the code is being compiled on a UNIX like operating system. All code examples have been successfully compiled using Ubuntu [@ubuntu] versions 11.04 and 11.10.

所有代码示例都假定代码是在类UNIX操作系统上编译的。所有代码示例都是使用Ubuntu[@ubuntu]版本11.04和11.10成功编译的。

### 建造系统 (Build System)

Make [@make] has been used when constructing the Makefile examples.

构造makefile示例时使用了make[@make]。

### 虚拟机 (Virtual Machine)

When developing an OS it is very convenient to be able to run your code in a _virtual machine_ instead of on a physical computer, since starting your OS in a virtual machine is much faster than getting your OS onto a physical medium and then running it on a physical machine.

Bochs [@bochs] is an emulator for the x86 (IA-32) platform which is well suited for OS development
due to its debugging features. Other popular choices are QEMU [@qemu] and VirtualBox [@virtualbox]. This book uses Bochs.

By using a virtual machine we cannot ensure that our OS works on real, physical hardware. The environment simulated by the virtual machine is designed to be very similar to their physical counterparts, and the OS can be tested on one by just copying the executable to a CD and finding a suitable machine.

在开发OS时，能够在_virtualMachine_而不是在物理计算机上运行代码是非常方便的，因为在虚拟机中启动操作系统要比将操作系统放到物理介质上然后在物理计算机上运行要快得多。

Bochs[@bochs]是x86(IA-32)平台的彷真器，非常适合操作系统开发。
由于它的调试功能。其他流行的选择是QEMU[@QEMU]和VirtualBox[@VirtualBox]。这本书是用波克斯写的。

通过使用虚拟机，我们无法确保操作系统在真实的物理硬件上工作。虚拟机模拟的环境与物理环境非常相似，只需将可执行文件復制到CD并找到合适的计算机，就可以在虚拟机上测试操作系统。

## 启动 (Booting)
Booting an operating system consists of transferring control along a chain of small programs, each one more "powerful" than the previous one, where the operating system is the last "program". See the following figure for an example of the boot process:

启动操作系统包括沿着一个小程序链转移控制权，每个小程序都比前一个“强大”，其中操作系统是最后一个“程序”。有关启动过程的示例，请参见下图：

![An example of the boot process. Each box is a program.](https://cccbook.github.io/littleosbook/images/boot_chain.png)

### BIOS

When the PC is turned on, the computer will start a small program that adheres to the _Basic Input Output System_ (BIOS) [@wiki:bios] standard. This program is usually stored on a read only memory chip on the motherboard of the PC. The original role of the BIOS program was to export some library functions for
printing to the screen, reading keyboard input etc. Modern operating systems do not use the BIOS' functions, they use drivers that interact directly with the hardware, bypassing the BIOS.

Today, BIOS mainly runs some early diagnostics (power-on-self-test) and then transfers control to the bootloader.

打开PC后，计算机将启动一个符合_BASIC输入输出系统(BIOS)[@wiki：BIOS]标准的小程序。此程序通常存储在PC主板上的只读存储芯片上。BIOS程序的最初作用是将一些库函数导出到。
打印到屏幕上，读取键盘输入等。现代操作系统不使用BIOS的功能，它们使用直接与硬件交互的驱动程序，绕过BIOS。

现在，BIOS主要运行一些早期诊断程序(开机自检)，然后将控制权移交给引导加载程序。

### 引导加载程序 (The Bootloader)

The BIOS program will transfer control of the PC to a program called a _bootloader_. The bootloader's task is to transfer control to us, the operating system developers, and our code. However, due to some restrictions[^1] of the hardware and because of backward compatibility, the bootloader is often split
into two parts: the first part of the bootloader will transfer control to the second part, which finally gives control of the PC to the operating system.

[^1]: The bootloader must fit into the _master boot record_ (MBR) boot sector of a hard drive, which is only 512 bytes large.

Writing a bootloader involves writing a lot of low-level code that interacts with the BIOS. Therefore, an existing bootloader will be used: the GNU GRand Unified Bootloader (GRUB) [@grub].

Using GRUB, the operating system can be built as an ordinary ELF [@wiki:elf] executable, which will be loaded by GRUB into the correct memory location.

The compilation of the kernel requires that the code is laid out in memory in a specific way (how to compile the kernel will be discussed later in this chapter).


BIOS程序将把对PC的控制转移到名为_bootloader_的程序中。引导加载程序的任务是将控制权转移给我们、操作系统开发人员和我们的代码。但是，由于硬件的某些限制[^1]以及向后兼容性，引导加载程序经常被拆分为两个部分：引导加载程序的第一部分将控制权转移到第二部分，最终将PC的控制权交给操作系统。

[^1]：引导加载程序必须适合硬盘驱动器的_master引导记录_(MBR)引导扇区，该引导扇区只有512字节大。

编写引导加载程序需要编写大量与BIOS交互的低级代码。因此，将使用现有的引导加载程序：GNU大统一引导加载程序(GRUB)[@GRUB]。

使用GRUB，操作系统可以构建为一个普通的ELF[@wiki：Elf]可执行文件，它将被GRUB加载到正确的内存位置。

内核的编译要求代码以特定的方式放在内存中(如何编译内核将在本章后面讨论)。

### 操作系统 (The Operating System)
GRUB will transfer control to the operating system by jumping to a position in memory. Before the jump, GRUB will look for a magic number to ensure that it is actually jumping to an OS and not some random code. This magic number is part of the _multiboot specification_ [@multiboot] which GRUB adheres to. Once GRUB
has made the jump, the OS has full control of the computer.


GRUB将通过跳转到内存中的某个位置将控制权转移到操作系统。在跳转之前，GRUB将寻找一个神奇的数字，以确保它实际上是跳到一个操作系统，而不是某个随机代码。这个神奇的数字是GRUB所遵循的_multiboot规范[@multiboot]的一部分。一旦取得了飞跃，操作系统完全控制了计算机。

## Hello Cafebabe
This section will describe how to implement of the smallest possible OS that can be used together with GRUB. The only thing the OS will do is write `0xCAFEBABE` to the `eax` register (most people would probably not even call this an OS).

本节将描述如何实现与GRUB一起使用的尽可能小的操作系统。该操作系统将做的唯一事情是将“0xCAFEBABE”写入“eax”寄存器(大多数人可能甚至不会将其称为OS)。

### 编译操作系统 (Compiling the Operating System)
This part of the OS has to be written in assembly code, since C requires a stack, which isn't available (the chapter ["Getting to C"](#getting-to-c) describes how to set one up). Save the following code in a file called `loader.s`:

操作系统的这一部分必须用彙编代码编写，因为C需要一个堆栈，而堆栈是不可用的(这一章[“到C”](#get-to-c)描述了如何设置一个堆栈)。将以下代码保存在名为“loader.s”的文件中：

~~~ {.nasm}
    global loader                   ; the entry symbol for ELF

    MAGIC_NUMBER equ 0x1BADB002     ; define the magic number constant
    FLAGS        equ 0x0            ; multiboot flags
    CHECKSUM     equ -MAGIC_NUMBER  ; calculate the checksum
                                    ; (magic number + checksum + flags should equal 0)

    section .text:                  ; start of the text (code) section
    align 4                         ; the code must be 4 byte aligned
        dd MAGIC_NUMBER             ; write the magic number to the machine code,
        dd FLAGS                    ; the flags,
        dd CHECKSUM                 ; and the checksum

    loader:                         ; the loader label (defined as entry point in linker script)
        mov eax, 0xCAFEBABE         ; place the number 0xCAFEBABE in the register eax
    .loop:
        jmp .loop                   ; loop forever
~~~

The only thing this OS will do is write the very specific number `0xCAFEBABE` to the `eax` register. It is _very_ unlikely that the number `0xCAFEBABE` would be in the `eax` register if the OS did _not_ put it
there.

The file `loader.s` can be compiled into a 32 bits ELF [@wiki:elf] object file with the following command:

这个操作系统要做的唯一件事就是将非常具体的数字“0xCAFEBABE”写入到“eax”寄存器中。如果操作系统没有将0xCAFEBABE值放在“eax”寄存器中，那麽它就不太可能出现在“eaxe”寄存器中。
那裡。

可以使用以下命令将文件“loader.s”编译为32位ELF[@wiki：Elf]对像文件：

~~~ {.bash}
    nasm -f elf32 loader.s
~~~

### 链接内核 (Linking the Kernel)

The code must now be linked to produce an executable file, which requires some extra thought compared to when linking most programs. We want GRUB to load the kernel at a memory address larger than or equal to `0x00100000` (1 megabyte (MB)), because addresses lower than 1 MB are used by GRUB itself, BIOS
and memory-mapped I/O. Therefore, the following linker script is needed (written for GNU LD [@gnubinutils]):

现在必须链接代码以生成可执行文件，与链接大多数程序相比，这需要一些额外的考虑。我们希望GRUB以大于或等于0x00100000`(1MB)的内存地址加载内核，因为GRUB本身使用低于1MB的地址，BIOS。和内存映射的I/O，因此，需要以下链接器脚本(为GNU LD[@gnubinutils]编写)：

~~~
ENTRY(loader)                /* the name of the entry label */

SECTIONS {
    . = 0x00100000;          /* the code should be loaded at 1 MB */

    .text ALIGN (0x1000) :   /* align at 4 KB */
    {
        *(.text)             /* all text sections from all files */
    }

    .rodata ALIGN (0x1000) : /* align at 4 KB */
    {
        *(.rodata*)          /* all read-only data sections from all files */
    }

    .data ALIGN (0x1000) :   /* align at 4 KB */
    {
        *(.data)             /* all data sections from all files */
    }

    .bss ALIGN (0x1000) :    /* align at 4 KB */
    {
        *(COMMON)            /* all COMMON sections from all files */
        *(.bss)              /* all bss sections from all files */
    }
}
~~~

Save the linker script into a file called `link.ld`. The executable can now be linked with the following command:

将链接器脚本保存到名为“link.ld`”的文件中。现在可以使用以下命令链接可执行文件：

~~~ {.bash}
    ld -T link.ld -melf_i386 loader.o -o kernel.elf
~~~

The final executable will be called `kernel.elf`.

最终的可执行文件将被命名为“kernel.elf”。

### 获取GRUB (Obtaining GRUB)
The GRUB version we will use is GRUB Legacy, since the OS ISO image can then be generated on systems using both GRUB Legacy and GRUB 2. More specifically, the GRUB Legacy `stage2_eltorito` bootloader will be used. This file can be built from GRUB 0.97 by downloading the source from <ftp://alpha.gnu.org/gnu/grub/grub-0.97.tar.gz>.  However, the `configure` script doesn't work well with Ubuntu [@ubuntu-grub], so the binary file can be downloaded from <http://littleosbook.github.com/files/stage2_eltorito>. Copy the file `stage2_eltorito` to the folder that already contains `loader.s` and `link.ld`.

我们将使用的GRUB版本是GRUBLegacy，因为可以在同时使用GRUBLegacy和GRUB2的系统上生成OS ISO映像。更具体地说，将使用GRUBLegacy`stage2_eltorito`引导加载程序。通过从<；ftp：/alpha.gnu.org/gnu/GRUB/GRUB-0.97.tar.gz>；下载源代码，可以从GRUB 0.97构建这个文件。但是，“config”脚本与Ubuntu[@ubuntu-GRUB]不兼容，因此可以从<；http：/littleosbook.gitrub.com/files/stage2_eltorito>；下载二进制文件。将文件“stage2_eltorito”復制到已经包含“loader.s”和“link.ld”的文件夹中。

### 构建ISO映像 (Building an ISO Image)

The executable must be placed on a media that can be loaded by a virtual or physical machine. In this book we will use ISO [@wiki:iso] image files as the media, but one can also use floppy images, depending on what the virtual or physical machine supports.

We will create the kernel ISO image with the program `genisoimage`. A folder must first be created that contains the files that will be on the ISO image.

The following commands create the folder and copy the files to their correct places:

可执行文件必须放在可由虚拟机或物理机加载的介质上。在本书中，我们将使用ISO[@wiki：ISO]映像文件作为介质，但也可以使用软盘映像，具体取决于虚拟机或物理机支持的内容。

我们将使用程序“genisoimage`”创建内核ISO映像。必须首先创建一个文件夹，其中包含ISO映像上的文件。

以下命令创建文件夹并将文件復制到正确的位置：

~~~ {.bash}
    mkdir -p iso/boot/grub              # create the folder structure
    cp stage2_eltorito iso/boot/grub/   # copy the bootloader
    cp kernel.elf iso/boot/             # copy the kernel
~~~

A configuration file `menu.lst` for GRUB must be created. This file tells GRUB where the kernel is located and configures some options:

必须为GRUB创建一个配置文件‘menu.lst`。此文件告诉GRUB内核所在的位置并配置一些选项：

~~~
    default=0
    timeout=0

    title os
    kernel /boot/kernel.elf
~~~

Place the file `menu.lst` in the folder `iso/boot/grub/`. The contents of the `iso` folder should now look like the following figure:

将文件‘menu.lst`放在文件夹’iso/boot/GRUB/‘中。“iso`文件夹的内容现在应如下图所示：

~~~
    iso
    |-- boot
      |-- grub
      | |-- menu.lst
      | |-- stage2_eltorito
      |-- kernel.elf
~~~

The ISO image can then be generated with the following command:

然后，可以使用以下命令生成ISO映像：

~~~
    genisoimage -R                              \
                -b boot/grub/stage2_eltorito    \
                -no-emul-boot                   \
                -boot-load-size 4               \
                -A os                           \
                -input-charset utf8             \
                -quiet                          \
                -boot-info-table                \
                -o os.iso                       \
                iso
~~~

For more information about the flags used in the command, see the manual for `genisoimage`.

The ISO image `os.iso` now contains the kernel executable, the GRUB bootloader and the configuration file.

有关该命令中使用的标志的更多信息，请参见“genisoimage`手册”。

ISO映像`os.iso`现在包含内核可执行文件、GRUB引导加载程序和配置文件。

### 运行Bochs (Running Bochs)
Now we can run the OS in the Bochs emulator using the `os.iso` ISO image. Bochs needs a configuration file to start and an example of a simple configuration file is given below:

现在，我们可以使用`os.iso`ISO映像在Bochs彷真器中运行操作系统。Bochs需要一个配置文件才能启动，下面给出了一个简单配置文件的示例：

~~~
    megs:            32
    display_library: sdl
    romimage:        file=/usr/share/bochs/BIOS-bochs-latest
    vgaromimage:     file=/usr/share/bochs/VGABIOS-lgpl-latest
    ata0-master:     type=cdrom, path=os.iso, status=inserted
    boot:            cdrom
    log:             bochslog.txt
    clock:           sync=realtime, time0=local
    cpu:             count=1, ips=1000000
~~~

You might need to change the path to `romimage` and `vgaromimage` depending on how you installed Bochs. More information about the Bochs config file can be found at Boch's website [@bochs-config].

If you saved the configuration in a file named `bochsrc.txt` then you can run Bochs with the following command:

根据您安装Bochs的方式，您可能需要将路径更改为“ROTIMAGE”和“vgaromimage`”。有关Bochs配置文件的更多信息，请访问Boch的网站[@bochs-config]。

如果将配置保存在名为“bochsrc.txt”的文件中，则可以使用以下命令运行Bochs：

~~~
    bochs -f bochsrc.txt -q
~~~

The flag `-f` tells Bochs to use the given configuration file and the flag `-q` tells Bochs to skip the interactive start menu. You should now see Bochs starting and displaying a console with some information from GRUB on it.

After quitting Bochs, display the log produced by Boch:

标志`-f‘告诉Bochs使用给定的配置文件，标志`-q`告诉Bochs跳过交互式的开始菜单。您现在应该看到Bochs启动并显示了一个控制台，其中包含来自GRUB的一些信息。

退出Bochs后，显示Boch生成的日志：

~~~
    cat bochslog.txt
~~~

You should now see the contents of the registers of the CPU simulated by Bochs somewhere in the output. If you find `RAX=00000000CAFEBABE` or `EAX=CAFEBABE` (depending on if you are running Bochs with or without 64 bit support) in the output then your OS has successfully booted!

现在，您应该在输出的某个地方看到Bochs模拟的CPU寄存器的内容。如果您在输出中找到了`RAX=00000000CAFEBABE‘或`EAX=CAFEBABE’(取决于您运行的Bochs是否支持64位)，那麽您的操作系统已经成功启动了！

## Further Reading
- Gustavo Duertes has written an in-depth article about what actually happens   when a x86 computer boots up, <http://duartes.org/gustavo/blog/post/how-computers-boot-up>
- Gustavo continues to describe what the kernel does in the very early stages at <http://duartes.org/gustavo/blog/post/kernel-boot-process>
- The OSDev wiki also contains a nice article about booting an x86 computer:
  <http://wiki.osdev.org/Boot_Sequence>
