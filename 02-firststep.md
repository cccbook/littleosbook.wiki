# 第一步 (First Steps)


Developing an operating system (OS) is no easy task, and the question "How do I even begin to solve this problem?" is likely to come up several times during the course of the project for different problems. This chapter will help you set up your development environment and booting a very small (and primitive) operating system.

開發操作系統(OS)不是一件容易的事情，問題是“我如何才能開始解決這個問題？”在項目過程中可能會出現幾次不同的問題。本章將幫助您設置您的開發環境並引導一個非常小的(和原始的) 操作系統。

## 工具 (Tools)

### 快速設置 (Quick Setup)

We (the authors) have used Ubuntu [@ubuntu] as the operating system for doing OS development, running it both physically and virtually (using the virtual machine VirtualBox [@virtualbox]). A quick way to get everything up and running is to use the same setup as we did, since we know that these tools work with the samples provided in this book.

Once Ubuntu is installed, either physical or virtual, the following packages should be installed using `apt-get`:

我們(作者)使用Ubuntu[@ubuntu]作為操作系統進行操作系統開發，以物理方式和虛擬方式運行它(使用虛擬機VirtualBox[@VirtualBox])。啟動和運行所有內容的一個快速方法是使用與我們相同的設置，因為我們知道這些工具可以與本書中提供的示例一起使用。

一旦安裝了Ubuntu，無論是物理的還是虛擬的，都應該使用‘APT-get`安裝以下軟件包：

~~~ {.bash}
    sudo apt-get install build-essential nasm genisoimage bochs bochs-sdl
~~~

### 程序設計語言 (Programming Languages)
The operating system will be developed using the C programming language [@knr][@wiki:c], using GCC [@gcc]. We use C because developing an OS requires a very precise control of the generated code and direct access to memory. Other languages that provide the same features can also be used, but this book will only cover C.

The code will make use of one type attribute that is specific for GCC:

該操作系統將使用C編程語言[@knr][@wiki：C]，使用GCC[@GCC]開發。我們使用C是因為開發操作系統需要對生成的代碼進行非常精確的控制並直接訪問內存。其他提供相同功能的語言也可以使用，但這本書只介紹C語言。

代碼將使用特定於GCC的一個類型屬性：

~~~
    __attribute__((packed))
~~~

This attribute allows us to ensure that the compiler uses a memory layout for a `struct` exactly as we define it in the code. This is explained in more detail in the next chapter.

Due to this attribute, the example code might be hard to compile using a C compiler other than GCC.

For writing assembly code, we have chosen NASM [@nasm] as the assembler, since we prefer NASM's syntax over GNU Assembler.

Bash [@wiki:bash] will be used as the scripting language throughout the book.

此屬性允許我們確保編譯器對“struct`”使用與我們在代碼中定義的完全相同的內存布局。下一章將對此進行更詳細的解釋。

由於此屬性，示例代碼可能很難使用GCC以外的C編譯器進行編譯。

在編寫彙編代碼時，我們選擇NASM[@NASM]作為彙編程序，因為我們更喜歡NASM的語法而不是GNU彙編程序。

Bash[@wiki：Bash]將在本書中用作腳本語言。

### 主機操作系統 (Host Operating System)


All the code examples assumes that the code is being compiled on a UNIX like operating system. All code examples have been successfully compiled using Ubuntu [@ubuntu] versions 11.04 and 11.10.

所有代碼示例都假定代碼是在類UNIX操作系統上編譯的。所有代碼示例都是使用Ubuntu[@ubuntu]版本11.04和11.10成功編譯的。

### 建造系統 (Build System)

Make [@make] has been used when constructing the Makefile examples.

構造makefile示例時使用了make[@make]。

### 虛擬機 (Virtual Machine)

When developing an OS it is very convenient to be able to run your code in a _virtual machine_ instead of on a physical computer, since starting your OS in a virtual machine is much faster than getting your OS onto a physical medium and then running it on a physical machine.

Bochs [@bochs] is an emulator for the x86 (IA-32) platform which is well suited for OS development
due to its debugging features. Other popular choices are QEMU [@qemu] and VirtualBox [@virtualbox]. This book uses Bochs.

By using a virtual machine we cannot ensure that our OS works on real, physical hardware. The environment simulated by the virtual machine is designed to be very similar to their physical counterparts, and the OS can be tested on one by just copying the executable to a CD and finding a suitable machine.

在開發OS時，能夠在_virtualMachine_而不是在物理計算機上運行代碼是非常方便的，因為在虛擬機中啟動操作系統要比將操作系統放到物理介質上然後在物理計算機上運行要快得多。

Bochs[@bochs]是x86(IA-32)平台的仿真器，非常適合操作系統開發。
由於它的調試功能。其他流行的選擇是QEMU[@QEMU]和VirtualBox[@VirtualBox]。這本書是用波克斯寫的。

通過使用虛擬機，我們無法確保操作系統在真實的物理硬件上工作。虛擬機模擬的環境與物理環境非常相似，只需將可執行文件復制到CD並找到合適的計算機，就可以在虛擬機上測試操作系統。

## 啟動 (Booting)
Booting an operating system consists of transferring control along a chain of small programs, each one more "powerful" than the previous one, where the operating system is the last "program". See the following figure for an example of the boot process:

啟動操作系統包括沿著一個小程序鏈轉移控制權，每個小程序都比前一個“強大”，其中操作系統是最後一個“程序”。有關啟動過程的示例，請參見下圖：

![An example of the boot process. Each box is a program.](images/boot_chain.png)

### BIOS

When the PC is turned on, the computer will start a small program that adheres to the _Basic Input Output System_ (BIOS) [@wiki:bios] standard. This program is usually stored on a read only memory chip on the motherboard of the PC. The original role of the BIOS program was to export some library functions for
printing to the screen, reading keyboard input etc. Modern operating systems do not use the BIOS' functions, they use drivers that interact directly with the hardware, bypassing the BIOS.

Today, BIOS mainly runs some early diagnostics (power-on-self-test) and then transfers control to the bootloader.

打開PC後，計算機將啟動一個符合_BASIC輸入輸出系統(BIOS)[@wiki：BIOS]標准的小程序。此程序通常存儲在PC主板上的只讀存儲芯片上。BIOS程序的最初作用是將一些庫函數導出到。
打印到屏幕上，讀取鍵盤輸入等。現代操作系統不使用BIOS的功能，它們使用直接與硬件交互的驅動程序，繞過BIOS。

現在，BIOS主要運行一些早期診斷程序(開機自檢)，然後將控制權移交給引導加載程序。

### 引導加載程序 (The Bootloader)

The BIOS program will transfer control of the PC to a program called a _bootloader_. The bootloader's task is to transfer control to us, the operating system developers, and our code. However, due to some restrictions[^1] of the hardware and because of backward compatibility, the bootloader is often split
into two parts: the first part of the bootloader will transfer control to the second part, which finally gives control of the PC to the operating system.

[^1]: The bootloader must fit into the _master boot record_ (MBR) boot sector of a hard drive, which is only 512 bytes large.

Writing a bootloader involves writing a lot of low-level code that interacts with the BIOS. Therefore, an existing bootloader will be used: the GNU GRand Unified Bootloader (GRUB) [@grub].

Using GRUB, the operating system can be built as an ordinary ELF [@wiki:elf] executable, which will be loaded by GRUB into the correct memory location.

The compilation of the kernel requires that the code is laid out in memory in a specific way (how to compile the kernel will be discussed later in this chapter).


BIOS程序將把對PC的控制轉移到名為_bootloader_的程序中。引導加載程序的任務是將控制權轉移給我們、操作系統開發人員和我們的代碼。但是，由於硬件的某些限制[^1]以及向後兼容性，引導加載程序經常被拆分為兩個部分：引導加載程序的第一部分將控制權轉移到第二部分，最終將PC的控制權交給操作系統。

[^1]：引導加載程序必須適合硬盤驅動器的_master引導記錄_(MBR)引導扇區，該引導扇區只有512字節大。

編寫引導加載程序需要編寫大量與BIOS交互的低級代碼。因此，將使用現有的引導加載程序：GNU大統一引導加載程序(GRUB)[@GRUB]。

使用GRUB，操作系統可以構建為一個普通的ELF[@wiki：Elf]可執行文件，它將被GRUB加載到正確的內存位置。

內核的編譯要求代碼以特定的方式放在內存中(如何編譯內核將在本章後面討論)。

### 操作系統 (The Operating System)
GRUB will transfer control to the operating system by jumping to a position in memory. Before the jump, GRUB will look for a magic number to ensure that it is actually jumping to an OS and not some random code. This magic number is part of the _multiboot specification_ [@multiboot] which GRUB adheres to. Once GRUB
has made the jump, the OS has full control of the computer.


GRUB將通過跳轉到內存中的某個位置將控制權轉移到操作系統。在跳轉之前，GRUB將尋找一個神奇的數字，以確保它實際上是跳到一個操作系統，而不是某個隨機代碼。這個神奇的數字是GRUB所遵循的_multiboot規範[@multiboot]的一部分。一旦取得了飛躍，操作系統完全控制了計算機。

## Hello Cafebabe
This section will describe how to implement of the smallest possible OS that can be used together with GRUB. The only thing the OS will do is write `0xCAFEBABE` to the `eax` register (most people would probably not even call this an OS).

本節將描述如何實現與GRUB一起使用的盡可能小的操作系統。該操作系統將做的唯一事情是將“0xCAFEBABE”寫入“eax”寄存器(大多數人可能甚至不會將其稱為OS)。

### 編譯操作系統 (Compiling the Operating System)
This part of the OS has to be written in assembly code, since C requires a stack, which isn't available (the chapter ["Getting to C"](#getting-to-c) describes how to set one up). Save the following code in a file called `loader.s`:

操作系統的這一部分必須用彙編代碼編寫，因為C需要一個堆棧，而堆棧是不可用的(這一章[“到C”](#get-to-c)描述了如何設置一個堆棧)。將以下代碼保存在名為“loader.s”的文件中：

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

這個操作系統要做的唯一件事就是將非常具體的數字“0xCAFEBABE”寫入到“eax”寄存器中。如果操作系統沒有將0xCAFEBABE值放在“eax”寄存器中，那麼它就不太可能出現在“eaxe”寄存器中。
那裡。

可以使用以下命令將文件“loader.s”編譯為32位ELF[@wiki：Elf]對像文件：

~~~ {.bash}
    nasm -f elf32 loader.s
~~~

### 鏈接內核 (Linking the Kernel)

The code must now be linked to produce an executable file, which requires some extra thought compared to when linking most programs. We want GRUB to load the kernel at a memory address larger than or equal to `0x00100000` (1 megabyte (MB)), because addresses lower than 1 MB are used by GRUB itself, BIOS
and memory-mapped I/O. Therefore, the following linker script is needed (written for GNU LD [@gnubinutils]):

現在必須鏈接代碼以生成可執行文件，與鏈接大多數程序相比，這需要一些額外的考慮。我們希望GRUB以大於或等於0x00100000`(1MB)的內存地址加載內核，因為GRUB本身使用低於1MB的地址，BIOS。和內存映射的I/O，因此，需要以下鏈接器腳本(為GNU LD[@gnubinutils]編寫)：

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

將鏈接器腳本保存到名為“link.ld`”的文件中。現在可以使用以下命令鏈接可執行文件：

~~~ {.bash}
    ld -T link.ld -melf_i386 loader.o -o kernel.elf
~~~

The final executable will be called `kernel.elf`.

最終的可執行文件將被命名為“kernel.elf”。

### 獲取GRUB (Obtaining GRUB)
The GRUB version we will use is GRUB Legacy, since the OS ISO image can then be generated on systems using both GRUB Legacy and GRUB 2. More specifically, the GRUB Legacy `stage2_eltorito` bootloader will be used. This file can be built from GRUB 0.97 by downloading the source from <ftp://alpha.gnu.org/gnu/grub/grub-0.97.tar.gz>.  However, the `configure` script doesn't work well with Ubuntu [@ubuntu-grub], so the binary file can be downloaded from <http://littleosbook.github.com/files/stage2_eltorito>. Copy the file `stage2_eltorito` to the folder that already contains `loader.s` and `link.ld`.

我們將使用的GRUB版本是GRUBLegacy，因為可以在同時使用GRUBLegacy和GRUB2的系統上生成OS ISO映像。更具體地說，將使用GRUBLegacy`stage2_eltorito`引導加載程序。通過從<；ftp：/alpha.gnu.org/gnu/GRUB/GRUB-0.97.tar.gz>；下載源代碼，可以從GRUB 0.97構建這個文件。但是，“config”腳本與Ubuntu[@ubuntu-GRUB]不兼容，因此可以從<；http：/littleosbook.gitrub.com/files/stage2_eltorito>；下載二進制文件。將文件“stage2_eltorito”復制到已經包含“loader.s”和“link.ld”的文件夾中。

### 構建ISO映像 (Building an ISO Image)

The executable must be placed on a media that can be loaded by a virtual or physical machine. In this book we will use ISO [@wiki:iso] image files as the media, but one can also use floppy images, depending on what the virtual or physical machine supports.

We will create the kernel ISO image with the program `genisoimage`. A folder must first be created that contains the files that will be on the ISO image.

The following commands create the folder and copy the files to their correct places:

可執行文件必須放在可由虛擬機或物理機加載的介質上。在本書中，我們將使用ISO[@wiki：ISO]映像文件作為介質，但也可以使用軟盤映像，具體取決於虛擬機或物理機支持的內容。

我們將使用程序“genisoimage`”創建內核ISO映像。必須首先創建一個文件夾，其中包含ISO映像上的文件。

以下命令創建文件夾並將文件復制到正確的位置：

~~~ {.bash}
    mkdir -p iso/boot/grub              # create the folder structure
    cp stage2_eltorito iso/boot/grub/   # copy the bootloader
    cp kernel.elf iso/boot/             # copy the kernel
~~~

A configuration file `menu.lst` for GRUB must be created. This file tells GRUB where the kernel is located and configures some options:

必須為GRUB創建一個配置文件‘menu.lst`。此文件告訴GRUB內核所在的位置並配置一些選項：

~~~
    default=0
    timeout=0

    title os
    kernel /boot/kernel.elf
~~~

Place the file `menu.lst` in the folder `iso/boot/grub/`. The contents of the `iso` folder should now look like the following figure:

將文件‘menu.lst`放在文件夾’iso/boot/GRUB/‘中。“iso`文件夾的內容現在應如下圖所示：

~~~
    iso
    |-- boot
      |-- grub
      | |-- menu.lst
      | |-- stage2_eltorito
      |-- kernel.elf
~~~

The ISO image can then be generated with the following command:

然後，可以使用以下命令生成ISO映像：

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

有關該命令中使用的標志的更多信息，請參見“genisoimage`手冊”。

ISO映像`os.iso`現在包含內核可執行文件、GRUB引導加載程序和配置文件。

### 運行Bochs (Running Bochs)
Now we can run the OS in the Bochs emulator using the `os.iso` ISO image. Bochs needs a configuration file to start and an example of a simple configuration file is given below:

現在，我們可以使用`os.iso`ISO映像在Bochs仿真器中運行操作系統。Bochs需要一個配置文件才能啟動，下面給出了一個簡單配置文件的示例：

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

根據您安裝Bochs的方式，您可能需要將路徑更改為“ROTIMAGE”和“vgaromimage`”。有關Bochs配置文件的更多信息，請訪問Boch的網站[@bochs-config]。

如果將配置保存在名為“bochsrc.txt”的文件中，則可以使用以下命令運行Bochs：

~~~
    bochs -f bochsrc.txt -q
~~~

The flag `-f` tells Bochs to use the given configuration file and the flag `-q` tells Bochs to skip the interactive start menu. You should now see Bochs starting and displaying a console with some information from GRUB on it.

After quitting Bochs, display the log produced by Boch:

標志`-f‘告訴Bochs使用給定的配置文件，標志`-q`告訴Bochs跳過交互式的開始菜單。您現在應該看到Bochs啟動並顯示了一個控制台，其中包含來自GRUB的一些信息。

退出Bochs後，顯示Boch生成的日志：

~~~
    cat bochslog.txt
~~~

You should now see the contents of the registers of the CPU simulated by Bochs somewhere in the output. If you find `RAX=00000000CAFEBABE` or `EAX=CAFEBABE` (depending on if you are running Bochs with or without 64 bit support) in the output then your OS has successfully booted!

現在，您應該在輸出的某個地方看到Bochs模擬的CPU寄存器的內容。如果您在輸出中找到了`RAX=00000000CAFEBABE‘或`EAX=CAFEBABE’(取決於您運行的Bochs是否支持64位)，那麼您的操作系統已經成功啟動了！

## Further Reading
- Gustavo Duertes has written an in-depth article about what actually happens   when a x86 computer boots up, <http://duartes.org/gustavo/blog/post/how-computers-boot-up>
- Gustavo continues to describe what the kernel does in the very early stages at <http://duartes.org/gustavo/blog/post/kernel-boot-process>
- The OSDev wiki also contains a nice article about booting an x86 computer:
  <http://wiki.osdev.org/Boot_Sequence>
