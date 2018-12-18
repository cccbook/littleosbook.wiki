# 分頁 (Paging)

Segmentation translates a logical address into a linear address. _Paging_ translates these linear addresses onto the physical address space, and determines access rights and how the memory should be cached.

分段将逻辑地址转换为线性地址。_Paging_将这些线性地址转换为物理地址空间，并确定访问权限和应如何缓存内存。

## 为什么要分頁 (Why Paging?)

Paging is the most common technique used in x86 to enable virtual memory. Virtual memory through paging means that each process will get the impression that the available memory range is `0x00000000` - `0xFFFFFFFF` even though the actual size of the memory might be much less. It also means that when a process addresses a byte of memory it will use a virtual (linear) address instead of physical one. The code in the user process won't notice any difference (except for execution delays). The linear address gets translated to a physical address by the MMU and the page table. If the virtual address isn't mapped to a physical address, the CPU will raise a page fault interrupt.

Paging is optional, and some operating systems do not make use of it. But if we want to mark certain areas of memory accessible only to code running at a certain privilege level (to be able to have processes running at different privilege levels), paging is the neatest way to do it.

分页是x86中用于启用虚拟内存的最常用技术。通过分页的虚拟内存意味着每个进程都会得到一个印象，即可用内存范围是‘0x0000000000’-‘0xFFFFFFFF`，即使内存的实际大小可能要小得多。这还意味着，当进程寻址一个字节的内存时，它将使用虚拟(线性)地址，而不是物理地址。用户进程中的代码不会注意到任何差异(除了执行延迟)。线性地址由MMU和页表转换为物理地址。如果虚拟地址没有映射到物理地址，CPU将引发页面故障中断。

分页是可选的，有些操作系统不使用分页。但是，如果我们希望将某些内存区域标记为仅对在特定权限级别运行的代码可访问(以便能够让进程在不同的权限级别运行)，则分页是最好的方法。

## x86中的分页 (Paging in x86)

Paging in x86 (chapter 4 in the Intel manual [@intel3a]) consists of a _page directory_ (PDT) that can contain references to 1024 _page tables_ (PT), each of which can point to 1024 sections of physical memory called _page frames_ (PF). Each page frame is 4096 byte large. In a virtual (linear) address, the highest 10 bits specifies the offset of a page directory entry (PDE) in the
current PDT, the next 10 bits the offset of a page table entry (PTE) within the page table pointed to by that PDE. The lowest 12 bits in the address is the offset within the page frame to be addressed.

All page directories, page tables and page frames need to be aligned on 4096 byte addresses. This makes it possible to address a PDT, PT or PF with just the highest 20 bits of a 32 bit address, since the lowest 12 need to be zero.

The PDE and PTE structure is very similar to each other: 32 bits (4 bytes), where the highest 20 bits points to a PTE or PF, and the lowest 12 bits control access rights and other configurations. 4 bytes times 1024 equals 4096 bytes, so a page directory and page table both fit in a page frame themselves.

The translation of linear addresses to physical addresses is described in the figure below.

While pages are normally 4096 bytes, it is also possible to use 4 MB pages. A PDE then points directly to a 4 MB page frame, which needs to be aligned on a 4 MB address boundary. The address translation is almost the same as in the figure, with just the page table step removed. It is possible to mix 4 MB and 4 KB pages.

![Translating virtual addresses (linear addresses) to physical addresses.](https://cccbook.github.io/littleosbook/images/intel_4_2_linear_address_translation.png)

The 20 bits pointing to the current PDT is stored in the register `cr3`. The lower 12 bits of `cr3` are used for configuration.

For more details on the paging structures, see chapter 4 in the Intel manual [@intel3a]. The most interesting bits are _U/S_, which determine what privilege levels can access this page (PL0 or PL3), and _R/W_, which makes the memory in the page read-write or read-only.

x86中的分页(Intel手册[@intel3a]第4章)包含一个_page目录_(Pdt)，其中可以包含对1024_page table_(Pt)的引用，每个引用都可以指向称为_page frame_(Pf)的1024段物理内存。每页帧大4096字节。在虚拟(线性)地址中，最高的10位指定页面目录条目(PDE)在。
当前PDT时，接下来的10位是页表条目(PTE)在该PDE指向的页表中的偏移量。地址中最低的12位是要寻址的页面帧内的偏移量。

所有页目录、页表和页帧都需要按4096字节地址对齐。这使得只使用32位地址中最高的20位来寻址PDT、PT或PF成为可能，因为最低的12位地址必须为零。

PDE和PTE结构非常相似：32位(4字节)，其中最高的20位指向PTE或PF，最低的12位控制访问权限和其他配置。4字节乘以1024等于4096字节，因此页面目录和页表都适合于页面框架本身。

线性地址到物理地址的转换如下图所示。

虽然页面通常是4096字节，但也可以使用4MB的页面。然后，PDE直接指向4MB页面框架，该页面框架需要与4MB地址边界对齐。地址转换几乎与图中所示相同，只是删除了页表步骤。可以混合使用4 MB和4 KB页面。

！[将虚拟地址(线性地址)转换为物理addresses.](images/intel_4_2_linear_address_translation.png)。

指向当前PDT的20位存储在寄存器`cr3‘中。“cr3”中较低的12位用于配置。

有关分页结构的更多详细信息，请参阅Intel手册[@intel3a]的第4章。最有趣的位是_U/S_，它确定可以访问此页的权限级别(PL0或PL3)，以及_R/W_，它使页中的内存变为读写或只读。

### 單元 (Identity Paging)

The simplest kind of paging is when we map each virtual address onto the same physical address, called _identity paging_. This can be done at compile time by creating a page directory where each entry points to its corresponding 4 MB frame. In NASM this can be done with macros and commands (`%rep`, `times` and `dd`). It can of course also be done at run-time by using ordinary assembly code instructions.

最简单的分页方式是将每个虚拟地址映射到相同的物理地址(称为_Identity分页_)。这可以在编译时通过创建一个页面目录来完成，在该目录中，每个条目都指向其对应的4MB帧。在NASM中，这可以通过宏和命令(‘%rep`、’times‘和’dd‘)来完成。当然，它也可以在运行时使用普通的程序集代码指令来完成。

### 启用分頁 (Enabling Paging)

Paging is enabled by first writing the address of a page directory to `cr3` and then setting bit 31 (the PG "paging-enable" bit) of `cr0` to `1`. To use 4 MB pages, set the PSE bit (Page Size Extensions, bit 4) of `cr4`. The following assembly code shows an example:

分页是通过首先将页面目录的地址写入“cr3”，然后将“cr0”的第31位(pg“分页启用”位)设置为“1”来启用的。若要使用4MB的页面，请设置“cr4”的PSE位(页面大小扩展，第4位)。以下部件代码显示了一个示例：

~~~ {.nasm}
    ; eax has the address of the page directory
    mov cr3, eax

    mov ebx, cr4        ; read current cr4
    or  ebx, 0x00000010 ; set PSE
    mov cr4, ebx        ; update cr4

    mov ebx, cr0        ; read current cr0
    or  ebx, 0x80000000 ; set PG
    mov cr0, ebx        ; update cr0

    ; now paging is enabled
~~~

### 一些细节 (A Few Details)

It is important to note that all addresses within the page directory, page tables and in `cr3` need to be physical addresses to the structures, never virtual. This will be more relevant in later sections where we dynamically update the paging structures (see the chapter ["User Mode"](#user-mode)).

An instruction that is useful when an updating a PDT or PT is `invlpg`. It invalidates the _Translation Lookaside Buffer_ (TLB) entry for a virtual address. The TLB is a cache for translated addresses, mapping physical addresses corresponding to virtual addresses.

This is only required when changing a PDE or PTE that was previously mapped to something else. If the PDE or PTE had previously been marked as not present (bit 0 was set to 0), executing `invlpg` is unnecessary. Changing the value of `cr3` will cause all entries in the TLB to be invalidated.

An example of invalidating a TLB entry is shown below:

需要注意的是，页面目录、页表和“cr3”中的所有地址都必须是结构的物理地址，而不是虚拟地址。在后面的章节中，我们将动态更新分页结构(请参阅一章[“用户模式”](#user-mode)。

当更新PDT或PT为“invlpg”时有用的指令。它使虚拟地址的_TranslationLookasideBuffer_(TLB)项无效。TLB是用于转换地址的高速缓存，映射对应于虚拟地址的物理地址。

仅当更改以前映射到其他对象的PDE或PTE时，才需要这样做。如果PDE或PTE先前被标记为不存在(第0位设置为0)，则不需要执行`invlpg`。更改“cr3”的值将导致TLB中的所有条目无效。

下面显示了一个使TLB条目无效的示例：

~~~ {.nasm}
    ; invalidate any TLB references to virtual address 0
    invlpg [0]
~~~

## 分页和内核 (Paging and the Kernel)
This section will describe how paging affects the OS kernel. We encourage you to run your OS using identity paging before trying to implement a more advanced paging setup, since it can be hard to debug a malfunctioning page table that is set up via assembly code.

本节将描述分页如何影响OS内核。我们鼓励您在尝试实现更高级的分页设置之前使用身份分页来运行操作系统，因为很难调试通过程序集代码设置的出现故障的页表。

### 不能对内核进行單元映射的原因 (Reasons to Not Identity Map the Kernel)

If the kernel is placed at the beginning of the virtual address space - that is, the virtual address space (`0x00000000`, `"size of kernel"`) maps to the location of the kernel in memory - there will be issues when linking the user mode process code. Normally, during linking, the linker assumes that the code will be loaded into the memory position `0x00000000`. Therefore, when resolving absolute references, `0x00000000` will be the base address for calculating the exact position. But if the kernel is mapped onto the virtual address space (`0x00000000`, `"size of kernel"`), the user mode process cannot be loaded at virtual address `0x00000000` - it must be placed somewhere else. Therefore, the assumption from the linker that the user mode process is loaded into memory at position `0x00000000` is wrong. This can be corrected by using a linker script
which tells the linker to assume a different starting address, but that is a very cumbersome solution for the users of the operating system.

This also assumes that we want the kernel to be part of the user mode process address space. As we will see later, this is a nice feature, since during system calls we don't have to change any paging structures to get access to the kernel's code and data. The kernel pages will of course require privilege level 0 for access, to prevent a user process from reading or writing kernel memory.

如果内核位于虚拟地址空间的开头，即虚拟地址空间(‘0x00000000`，’内核大小‘)映射到内核在内存中的位置，则在链接用户模式进程代码时会出现问题。通常，在链接期间，链接器假定代码将加载到内存位置“0x00000000`”中。因此，在解析绝对引用时，“0x0000000000”将是计算确切位置的基址。但是，如果内核映射到虚拟地址空间(“0x0000000000”、“内核大小”)，则用户模式进程不能加载到虚拟地址“0x00000000`”-它必须放在其他地方。因此，链接器将用户模式进程加载到内存位置“0x00000000`”的假设是错误的。这可以通过使用链接器脚本来纠正。
它告诉链接器采用不同的起始地址，但对于操作系统的用户来说，这是一个非常麻烦的解决方案。

这也假设我们希望内核成为用户模式进程地址空间的一部分。正如我们稍后将看到的，这是一个很好的特性，因为在系统调用期间，我们不需要更改任何分页结构来访问内核的代码和数据。内核页面当然需要权限级别为0的访问权限，以防止用户进程读取或写入内核内存。

### 内核的虚拟地址 (The Virtual Address for the Kernel)

Preferably, the kernel should be placed at a very high virtual memory address, for example `0xC0000000` (3 GB). The user mode process is not likely to be 3 GB large, which is now the only way that it can conflict with the kernel. When the kernel uses virtual addresses at 3 GB and above it is called a _higher-half kernel_. `0xC0000000` is just an example, the kernel can be placed
at any address higher than 0 to get the same benefits. Choosing the correct address depends on how much virtual memory should be available for the kernel (it is easiest if all memory above the kernel virtual address should belong to the kernel) and how much virtual memory should be available for the process.

If the user mode process is larger than 3 GB, some pages will need to be swapped out by the kernel. Swapping pages is not part of this book.

最好将内核放在一个非常高的虚拟内存地址上，例如`0xC0000000`(3 GB)。用户模式进程不太可能是3 GB大的，这是它与内核冲突的唯一方式。当内核使用3 GB或3 GB以上的虚拟地址时，它被称为a_Higher-Half内核_。‘0xC0000000`只是一个例子，可以放置内核。
在任何高于0的地址获得相同的收益。选择正确的地址取决于内核应该有多少虚拟内存(如果内核虚拟地址以上的所有内存都属于内核，这是最简单的)，以及进程应该有多少虚拟内存。

如果用户模式进程大于3 GB，则内核需要交换某些页面。交换页面不是这本书的一部分。

### 将内核放置在“0xC0000000” (Placing the Kernel at `0xC0000000`)
To start with, it is better to place the kernel at `0xC0100000` than `0xC0000000`, since this makes it possible to map (`0x00000000`, `0x00100000`) to (`0xC0000000`, `0xC0100000`). This way, the entire range (`0x00000000`, `"size of kernel"`) of memory is mapped to the range (`0xC0000000`, `0xC0000000  + "size of kernel"`).

Placing the kernel at `0xC0100000` isn't hard, but it does require some thought. This is once again a linking problem.  When the linker resolves all absolute references in the kernel, it will assume that our kernel is loaded at physical memory location `0x00100000`, not `0x00000000`, since relocation is used in the linker script (see the section ["Linking the kernel"](#linking-the-kernel)). However, we want the jumps to be resolved using `0xC0100000` as base address, since otherwise a kernel jump will jump straight into the user mode process code (remember that the user mode
process is loaded at virtual memory `0x00000000`).

However, we can't simply tell the linker to assume that the kernel starts (is loaded) at `0xC01000000`, since we want it to be loaded at the physical address `0x00100000`. The reason for having the kernel loaded at 1 MB is because it can't be loaded at `0x00000000`, since there is BIOS and GRUB code loaded below 1 MB. Furthermore, we cannot assume that we can load the kernel at
`0xC0100000`, since the machine might not have 3 GB of physical memory.

This can be solved by using both relocation (`.=0xC0100000`) and the `AT` instruction in the linker script. Relocation specifies that non-relative memory-references should should use the relocation address as base in address calculations. `AT` specifies where the kernel should be loaded into memory. Relocation is done at link time by GNU ld [@ldcmdlang], the load address specified by `AT` is handled by GRUB when loading the kernel, and is part of the ELF format [@wiki:elf].

首先，将内核放在“0xC0100000000”比“0xC0000000000”更好，因为这样可以将(0x00000000000000`、0x000000000`)映射到(0xC000000000`、0xC010000000`)。这样，内存的整个范围(“0x000000000”、“内核大小”)映射到范围(“0xC0000000`、”0xC0000000+“内核大小”)。

将内核放在0xC0100000`并不难，但它确实需要一些考虑。这又是一个联系问题。当链接器解析内核中的所有绝对引用时，它将假定我们的内核加载在物理内存位置“0x00100000`”，而不是“0x0000000000”，因为重新定位在链接器脚本中使用(参见[“链接内核”]一节(#Linking-the-内核)。但是，我们希望使用“0xC0100000`作为基地址来解析跳转，否则内核跳转将直接跳到用户模式进程代码中(请记住，用户模式。
进程加载在虚拟内存“0x0000000000`)中。

但是，我们不能简单地告诉链接器假设内核从“0xC01000000`开始(加载)，因为我们希望它在物理地址”0x00100000`处加载。将内核加载到1MB的原因是它不能在0x0000000000`加载，因为加载的BIOS和GRUB代码低于1MB。此外，我们不能假设可以将内核加载到。
“0xC0100000`”，因为计算机可能没有3 GB的物理内存。

这可以通过在链接器脚本中使用位置调整(`.=0xC0100000`)和‘AT`指令来解决。位置调整指定非相对内存引用应在地址计算中使用位置调整地址作为基础。‘AT’指定将内核加载到内存中的位置。重新定位由GNUld[@ldcmdlang]在链接时完成，由`AT`指定的加载地址在加载内核时由GRUB处理，并且是ELF格式[@wiki：Elf]的一部分。

### 上半链接器脚本 (Higher-half Linker Script)

We can modify the [first linker script](#linking-the-kernel) to implement this:

我们可以修改[第一个链接器脚本](#link-the-内核)以实现以下功能：

~~~
    ENTRY(loader)           /* the name of the entry symbol */

    . = 0xC0100000          /* the code should be relocated to 3GB + 1MB */

    /* align at 4 KB and load at 1 MB */
    .text ALIGN (0x1000) : AT(ADDR(.text)-0xC0000000)
    {
        *(.text)            /* all text sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .rodata ALIGN (0x1000) : AT(ADDR(.text)-0xC0000000)
    {
        *(.rodata*)         /* all read-only data sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .data ALIGN (0x1000) : AT(ADDR(.text)-0xC0000000)
    {
        *(.data)            /* all data sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .bss ALIGN (0x1000) : AT(ADDR(.text)-0xC0000000)
    {
        *(COMMON)           /* all COMMON sections from all files */
        *(.bss)             /* all bss sections from all files */
    }
~~~

### 进入上半场 (Entering the Higher Half)

When GRUB jumps to the kernel code, there is no paging table.  Therefore, all references to `0xC0100000 + X` won't be mapped to the correct physical address, and will therefore cause a general protection exception (GPE) at the very best, otherwise (if the computer has more than 3 GB of memory) the computer will just crash.

Therefore, assembly code that doesn't use relative jumps or relative memory addressing must be used to do the following:

- Set up a page table.
- Add identity mapping for the first 4 MB of the virtual address space.
- Add an entry for `0xC0100000` that maps to `0x0010000`

If we skip the identity mapping for the first 4 MB, the CPU would generate a page fault immediately after paging was enabled when trying to fetch the next instruction from memory. After the table
has been created, an jump can be done to a label to make `eip` point to a virtual address in the higher half:


当GRUB跳转到内核代码时，没有分页表。因此，对“0xC0100000+X”的所有引用都不会映射到正确的物理地址，因此最好会导致一般保护异常(GPE)，否则(如果计算机的内存超过3 GB)计算机就会崩溃。

因此，必须使用不使用相对跳转或相对内存寻址的程序集代码来执行以下操作：

-设置页表。
-为虚拟地址空间的前4 MB添加身份映射。
-为映射到“0x0010000”的“0xC0100000`”添加一个条目。

如果跳过前4MB的标识映射，在尝试从内存获取下一条指令时，CPU将在启用分页后立即生成页错误。饭后。
已创建，则可以跳转到标签以使“eip”指向上半部分的虚拟地址：

~~~ {.nasm}
    ; assembly code executing at around 0x00100000
    ; enable paging for both actual location of kernel
    ; and its higher-half virtual location

    lea ebx, [higher_half] ; load the address of the label in ebx
    jmp ebx                ; jump to the label

    higher_half:
        ; code here executes in the higher half kernel
        ; eip is larger than 0xC0000000
        ; can continue kernel initialisation, calling C code, etc.
~~~

The register `eip` will now point to a memory location somewhere right after `0xC0100000` - all the code can now execute as if it were located at `0xC0100000`, the higher-half.  The entry mapping of the first 4 MB of virtual memory to the first 4 MB of physical memory can now be removed from the page table and its corresponding entry in the TLB invalidated with `invlpg [0]`.

寄存器“eip”现在将指向位于“0xC0100000`”之后的某个内存位置-所有代码现在都可以执行，就好像它位于“0xC0100000`”的上半部分。现在可以从页表中删除前4MB虚拟内存到前4MB物理内存的条目映射，并且在TLB中的相应条目被“invlpg[0]”无效。

### 在上半段執行 (Running in the Higher Half)

There are a few more details we must deal with when using a higher-half kernel. We must be careful when using memory-mapped I/O that uses specific memory locations. For example, the frame buffer is located at `0x000B8000`, but since there is no entry in the page table for the address `0x000B8000` any longer, the address `0xC00B8000` must be used, since the virtual address `0xC0000000` maps to the physical address `0x00000000`.

Any explicit references to addresses within the multiboot structure needs to be changed to reflect the new virtual addresses as well.

Mapping 4 MB pages for the kernel is simple, but wastes memory (unless you have a really big kernel). Creating a higher-half kernel mapped in as 4 KB pages saves memory but is harder to set up. Memory for the page directory and one page table can be reserved in the `.data` section, but one needs to configure the mappings from virtual to physical addresses at run-time. The size of the kernel can be determined by exporting labels from the linker script [@ldcmdlang], which we'll need to do later anyway when writing the page frame allocator (see the chapter ["Page Frame Allocation](#page-frame-allocation)).

在使用上半部分内核时，我们必须处理一些更多的细节。使用特定内存位置的内存映射I/O时，我们必须小心。例如，帧缓冲区位于“0x000B8000`，但由于页表中不再有地址”0x000B8000`的条目，必须使用地址“0xC00B8000`，因为虚拟地址”0xC0000000`映射到物理地址“0x00000000`。

对多重引导结构中地址的任何显式引用都需要更改，以反映新的虚拟地址。

为内核映射4MB的页面很简单，但是会浪费内存(除非您有一个非常大的内核)。创建映射在4KB页面中的上半内核可以节省内存，但更难设置。页目录和一个页表的内存可以在.data节中保留，但是需要在运行时配置从虚拟地址到物理地址的映射。内核的大小可以通过从链接器脚本[@ldcmdlang]导出标签来确定，我们在以后编写页面框架分配器时仍然需要这样做(请参阅一章[“PageFrameAllocation](#page-Frame-Allocation)。

## 通过分页实现虚拟内存 (Virtual Memory Through Paging)

Paging enables two things that are good for virtual memory. First, it allows for fine-grained access control to memory. You can mark pages as read-only, read-write, only for PL0 etc. Second, it creates the illusion of contiguous memory. User mode processes, and the kernel, can access memory as if it were contiguous, and the contiguous memory can be extended without the need to move data around in memory. We can also allow the user mode programs access to all memory below 3 GB, but unless they actually use it, we don't have to assign page frames to the pages. This allows processes to have code located near `0x00000000` and the stack at just below `0xC0000000`, and still not require more than two actual pages.

分页支持两个对虚拟内存有好处的功能。首先，它允许对内存进行细粒度的访问控制。您可以将页面标记为只读、读写、仅用于PL0等。其次，它制造了连续内存的错觉。用户模式进程和内核可以像访问连续内存一样访问内存，并且可以扩展连续内存，而无需在内存中移动数据。我们还可以允许用户模式程序访问3 GB以下的所有内存，但除非他们实际使用它，否则我们不必为页面分配页帧。这允许进程的代码位于“0x00000000000”附近，堆栈位于“0xC0000000`”的正下方，并且仍然不需要超过两个实际页面。

## Further Reading

- Chapter 4 (and to some extent chapter 3) of the Intel manual [@intel3a] are your definitive sources for the details about paging.
- Wikipedia has an article on paging: <http://en.wikipedia.org/wiki/Paging>
- The OSDev wiki has a page on paging: <http://wiki.osdev.org/Paging> and a tutorial for making a higher-half kernel:
  <http://wiki.osdev.org/Higher_Half_bare_bones>
- Gustavo Duarte's article on how a kernel manages memory is well worth a read:
  <http://duartes.org/gustavo/blog/post/anatomy-of-a-program-in-memory>
- Details on the linker command language can be found at Steve Chamberlain's website [@ldcmdlang].
- More details on the ELF format can be found in this presentation:
  <http://flint.cs.yale.edu/cs422/doc/ELF_Format.pdf>
