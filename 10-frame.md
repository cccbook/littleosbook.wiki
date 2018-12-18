# 页帧分配 (Page Frame Allocation)

When using virtual memory, how does the OS know which parts of memory are free to use? That is the role of the page frame allocator.

当使用虚拟内存时，操作系统如何知道哪些部分内存可以自由使用？这就是页面框架分配器的作用。

## 管理可用内存 (Managing Available Memory)

### 有多少内存？ (How Much Memory is There?)

First we need to know how much memory is available on the computer the OS is running on.
The easiest way to do this is to read it from the multiboot structure [@multiboot] passed to us by GRUB. GRUB collects the information we need about the memory - what is reserved, I/O mapped, read-only etc. We must also make sure that we don't mark the part of memory used by the kernel as free (since GRUB doesn't mark this memory as reserved). One way to know how much memory the
kernel uses is to export labels at the beginning and the end of the kernel binary from the linker script:

首先，我们需要知道操作系统所在的计算机上有多少内存可用。

要做到这一点，最简单的方法是从GRUB传递给我们的多重引导结构[@multiboot]中读取它。GRUB收集我们需要的关于内存的信息-什么是保留的、I/O映射的、只读的等等。我们还必须确保不会将内核使用的内存部分标记为可用(因为GRUB不会将此内存标记为保留)。一种知道内存大小的方法。

内核使用的是从链接器脚本导出内核二进制文件开头和结尾的标签：

~~~
    ENTRY(loader)           /* the name of the entry symbol */

    . = 0xC0100000          /* the code should be relocated to 3 GB + 1 MB */

    /* these labels get exported to the code files */
    kernel_virtual_start = .;
    kernel_physical_start = . - 0xC0000000;

    /* align at 4 KB and load at 1 MB */
    .text ALIGN (0x1000) : AT(ADDR(.text)-0xC0000000)
    {
        *(.text)            /* all text sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .rodata ALIGN (0x1000) : AT(ADDR(.rodata)-0xC0000000)
    {
        *(.rodata*)         /* all read-only data sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .data ALIGN (0x1000) : AT(ADDR(.data)-0xC0000000)
    {
        *(.data)            /* all data sections from all files */
    }

    /* align at 4 KB and load at 1 MB + . */
    .bss ALIGN (0x1000) : AT(ADDR(.bss)-0xC0000000)
    {
        *(COMMON)           /* all COMMON sections from all files */
        *(.bss)             /* all bss sections from all files */
    }

    kernel_virtual_end = .;
    kernel_physical_end = . - 0xC0000000;
~~~

These labels can directly be read from assembly code and pushed on the stack to make them available to C code:

这些标签可以直接从程序集代码中读取，并推送到堆栈上，以使C代码可以使用这些标签：

~~~ {.nasm}
    extern kernel_virtual_start
    extern kernel_virtual_end
    extern kernel_physical_start
    extern kernel_physical_end

    ; ...

    push kernel_physical_end
    push kernel_physical_start
    push kernel_virtual_end
    push kernel_virtual_start

    call kmain
~~~

This way we get the labels as arguments to `kmain`. If you want to use C instead of assembly code, one way to do it is to declare the labels as functions and take the addresses of these functions:

这样，我们就可以将标签作为“kmain”的参数。如果要使用C而不是程序集代码，一种方法是将标签声明为函数并获取这些函数的地址：

~~~ {.c}
    void kernel_virtual_start(void);

    /* ... */

    unsigned int vaddr = (unsigned int) &kernel_virtual_start;
~~~

If you use GRUB modules you need to make sure the memory they use is marked as reserved as well.

Note that the available memory does not need to be contiguous. In the first 1 MB there are several I/O-mapped memory sections, as well as memory used by GRUB and the BIOS. Other parts of the memory might be similarly unavailable.

It's convenient to divide the memory sections into complete page frames, as we can't map part of pages into memory.

如果使用GRUB模块，则需要确保它们使用的内存也标记为保留。

请注意，可用内存不需要是连续的。在前1MB中，有几个I/O映射内存区，以及GRUB和BIOS使用的内存。内存的其他部分可能同样不可用。

将内存部分划分为完整的页面框架是很方便的，因为我们不能将部分页面映射到内存中。

### 管理可用内存 (Managing Available Memory)

How do we know which page frames are in use? The page frame allocator needs to keep track of which are free and which aren't. There are several ways to do this: bitmaps, linked lists, trees, the Buddy System (used by Linux) etc. For more information about the different algorithms see the article on OSDev [@osdev:pfa].

Bitmaps are quite easy to implement. One bit is used for each page frame and one (or more) page frames are dedicated to store the bitmap. (Note that this is just one way to do it, other designs might be better and/or more fun to implement.)

我们如何知道哪些页面框架正在使用？页面框架分配器需要跟踪哪些是免费的，哪些不是。有几种方法可以做到这一点：位图、链表、树、Buddy系统(由Linux使用)等等。有关不同算法的更多信息，请参阅关于OSDev[@osdev：pfa]的文章。

位图很容易实现。每个页面框架使用一个位，一个(或多个)页面框架专门用于存储位图。(请注意，这只是一种方法，实现其他设计可能更好和/或更有趣。)

## 如何访问页面框架？ (How Can We Access a Page Frame?)

The page frame allocator returns the physical start address of the page frame. This page frame is not mapped in - no page table points to this page frame. How can we read and write data to the frame?

We need to map the page frame into virtual memory, by updating the PDT and/or PT used by the kernel. What if all available page tables are full? Then we can't map the page frame into memory, because we'd need a new page table - which takes up an entire page frame - and to write to this page frame we'd need to map its page frame... Somehow this circular dependency must be broken.

One solution is to reserve a part of the first page table used by the kernel (or some other higher-half page table) for temporarily mapping page frames to make them accessible. If the kernel is mapped at `0xC0000000` (page directory entry with index 768), and 4 KB page frames are used, then the kernel has at least one page table. If we assume - or limit us to - a kernel of size at most 4 MB minus 4 KB we can dedicate the last entry (entry 1023) of this page table for temporary mappings. The virtual address of pages mapped in using the last entry of the kernel's PT will be:

页面框架分配器返回页面框架的物理起始地址。此页面框架未映射到-没有页面表格指向此页面框架。如何将数据读写到框架？

我们需要通过更新内核使用的PDT和/或PT，将页面框架映射到虚拟内存中。如果所有可用的页表都已满了怎么办？那么我们就不能将页面框架映射到内存中，因为我们需要一个新的页表-它占用了整个页面框架-而要写到这个页面框架，我们需要映射它的页面框架…。不知何故，这种循环依赖关系必须被打破。

一种解决方案是保留内核(或其他上半页表)使用的第一页表的一部分，以便临时映射页帧以使其可访问。如果内核映射到‘0xC0000000`(索引为768的页面目录项)，并且使用4KB的页帧，则内核至少有一个页表。如果我们假设-或者限制为-一个最大4MB减去4KB的内核，我们可以将这个页表的最后一个条目(条目1023)专门用于临时映射。使用内核PT的最后一个条目映射的页面的虚拟地址为：

~~~
    (768 << 22) | (1023 << 12) | 0x000 = 0xC03FF000
~~~

After we've temporarily mapped the page frame we want to use as a page table, and set it up to map in our first page frame, we can add it to the paging directory, and remove the temporary mapping.

在临时映射要用作页表的页面框架并将其设置为在第一个页面框架中映射之后，我们可以将其添加到分页目录中，并删除临时映射。

## 内核堆 (A Kernel Heap)

So far we've only been able to work with fixed-size data, or directly with raw memory. Now that we have a page frame allocator we can implement `malloc` and `free` to use in the kernel.

Kernighan and Ritchie [@knr] have an example implementation in their book [@knr] that we can draw inspiration from. The only modification we need to do is to replace calls to `sbrk`/`brk` with calls to the page frame allocator when more memory is needed. We must also make sure to map the page frames returned by the page frame allocator to virtual addresses.

A correct implementation should also return page frames to the page frame allocator on call to `free`, whenever sufficiently large blocks of memory are freed.

到目前为止，我们只能处理固定大小的数据，或者直接使用原始内存。现在我们有了一个页面框架分配器，我们可以实现‘malloct’和‘free’来在内核中使用。

Kernighan和Ritchie[@KNR]在他们的书[@KNR]中有一个示例实现，我们可以从中得到启发。我们需要做的唯一修改是，在需要更多内存时，将对“sbrk”/“brk”的调用替换为对页框架分配器的调用。我们还必须确保将页面帧分配器返回的页面帧映射到虚拟地址。

当释放足够大的内存块时，正确的实现还应该在调用“free”时将页帧返回到页框架分配器。

## Further reading

- The OSDev wiki page on page frame allocation:
  <http://wiki.osdev.org/Page_Frame_Allocation>
