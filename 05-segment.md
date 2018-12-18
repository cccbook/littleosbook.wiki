# 分段 (Segmentation)

_Segmentation_ in x86 means accessing the memory through segments. Segments are portions of the address space, possibly overlapping, specified by a base address and a limit. To address a byte in segmented memory you use a 48-bit _logical address_: 16 bits that specifies the segment and 32-bits that specifies what offset within that segment you want. The offset is added to the base address of the segment, and the resulting linear address is checked against the segment's limit - see the figure below. If everything works out fine (including access-rights checks ignored for now) the result is a _linear address_. When paging is disabled, then the linear address space is mapped 1:1 onto the _physical address_ space, and the physical memory can be accessed. (See the chapter ["Paging"](#paging) for how to enable paging.)


_SECTION_在x86中意味着通过数据段访问内存。段是地址空间的一部分，可能是重叠的，由基址和限制指定。要在分段内存中寻址一个字节，可以使用48位逻辑地址：16位(指定数据段)和32位(指定所需数据段内的偏移量)。偏移量将添加到数据段的基址，并根据数据段的限制检查生成的线性地址-请参见下图。如果一切正常(包括现在忽略的访问权限检查)，那么结果是一个线性地址。禁用分页后，线性地址空间将以1：1的比例映射到_Physical Address_space，并且可以访问物理内存。(有关如何启用分页，请参阅一章[“分页”](#分页)。)

![Translation of logical addresses to linear addresses.](https://cccbook.github.io/littleosbook/images/intel_3_5_logical_to_linear.png)

To enable segmentation you need to set up a table that describes each segment - a _segment descriptor table_. In x86, there are two types of descriptor tables: the _Global Descriptor Table_ (GDT) and _Local Descriptor Tables_ (LDT). An LDT is set up and managed by user-space processes, and all processes have their own LDT.  LDTs can be used if a more complex segmentation model is desired - we won't use it. The GDT is shared by everyone - it's global.

As we discuss in the sections on virtual memory and paging, segmentation is rarely used more than in a minimal setup, similar to what we do below.

要启用分段，您需要设置一个表来描述每个段-a_段描述符table_。在x86中，有两种类型的描述符表：_GlobalDescriptorTable_(GDT)和_LocalDescriptorTables_(LDT)。LDT由用户空间进程设置和管理，所有进程都有自己的LDT。如果需要更复杂的分段模型，可以使用LDT-我们不会使用它。GDT由每个人共享-它是全球性的。

正如我们在关于虚拟内存和分页的章节中讨论的那样，分段很少比在最小设置中使用得更多，就像我们在下面所做的那样。

## 访问内存 (Accessing Memory)
Most of the time when accessing memory there is no need to explicitly specify the segment to use. The processor has six 16-bit segment registers: `cs`, `ss`, `ds`, `es`, `gs` and  `fs`. The register `cs` is the code segment register and specifies the segment to use when fetching instructions. The register `ss` is used whenever accessing the stack (through the stack pointer `esp`), and `ds` is used for other data accesses. The OS is free to use the registers `es`, `gs`
and `fs` however it want.

Below is an example showing implicit use of the segment registers:

大多数情况下，在访问内存时，不需要显式地指定要使用的段。该处理器有六个16位段寄存器：`cs`、`ss`、`ds`、`es`、`gs`和`fs`。寄存器`cs`是代码段寄存器，指定在获取指令时要使用的段。每当访问堆栈时(通过堆栈指针‘esp`)使用寄存器`ss`，而`ds`用于其他数据访问。操作系统可以自由地使用寄存器`es`、`gs`。
它想要什么都行。

下面的示例显示了段寄存器的隐式使用：

~~~ {.nasm}
    func:
        mov eax, [esp+4]
        mov ebx, [eax]
        add ebx, 8
        mov [eax], ebx
        ret
~~~

The above example can be compared with the following one that makes explicit use of the segment registers:

可以将上面的示例与以下明确使用段寄存器的示例进行比较：

~~~ {.nasm}
    func:
        mov eax, [ss:esp+4]
        mov ebx, [ds:eax]
        add ebx, 8
        mov [ds:eax], ebx
        ret
~~~

You don't need to use `ss` for storing the stack segment selector, or `ds` for the data segment selector. You could store the stack segment selector in `ds` and vice versa. However, in order to use the implicit style shown above, you must store the segment selectors in their indented registers.

Segment descriptors and their fields are described in figure 3-8 in the Intel manual [@intel3a].

您不需要使用‘ss’来存储堆栈段选择器，也不需要使用‘ds’来存储数据段选择器。您可以将堆栈段选择器存储在‘ds’中，反之亦然。但是，为了使用上面显示的隐式样式，您必须将段选择器存储在它们的缩进寄存器中。

图3-8在Intel手册[@intel3a]中描述了段描述符及其字段。

## 全局描述符表(GDT) (The Global Descriptor Table)

A GDT/LDT is an array of 8-byte segment descriptors. The first descriptor in the GDT is always a null descriptor and can never be used to access memory. At least two segment descriptors (plus the null descriptor) are needed for the GDT, because the descriptor contains more information than just the base and limit fields. The two most relevant fields for us are the _Type_ field and the
_Descriptor Privilege Level_ (DPL) field.

Table 3-1 in chapter 3 of the Intel manual [@intel3a] specifies the values for the Type field. The table shows that the Type field can't be both writable _and_ executable at the same time. Therefore, two segments are needed: one segment for executing code to put in `cs` (Type is Execute-only or Execute-Read) and one segment for reading and writing data (Type is Read/Write) to put in the other segment registers.

The DPL specifies the _privilege levels_ required to use the segment. x86 allows for four privilege levels (PL), 0 to 3, where PL0 is the most privileged. In most operating systems (eg. Linux and Windows), only PL0 and PL3 are used. However, some operating system, such as MINIX, make use of all
levels. The kernel should be able to do anything, therefore it uses segments with DPL set to 0 (also called kernel mode). The current privilege level (CPL) is determined by the segment selector in `cs`.

The segments needed are described in the table below.

GDT/LDT是8字节段描述符的数组。GDT中的第一个描述符始终是NULL描述符，永远不能用于访问内存。GDT至少需要两个段描述符(加上NULL描述符)，因为描述符不仅包含基字段和限制字段，还包含更多的信息。对于我们来说，最相关的两个字段是_Type_field和。
_描述符特权级别_(DPL)字段。

Intel手册[@intel3a]第3章中的表3-1指定了Type字段的值。该表显示，Type字段不能同时为write_和_可执行文件。因此，需要两个段：一个段用于执行要放入`cs`中的代码(Type是Execute-Only或Execute-Read)，另一个段用于读写数据(Type是Read/Write)，以便放入其他段寄存器。

DPL指定使用数据段所需的_特权级别。x86允许四个特权级别(PL)，0到3，其中PL0是最有特权的。在大多数操作系统中(例如。Linux和Windows)中，仅使用PL0和PL3。然而，一些操作系统，如Minix，使用了所有。
水平。内核应该能够做任何事情，因此它使用DPL设置为0的段(也称为内核模式)。当前权限级别(CPL)由`cs`中的段选择器确定。

下表介绍了所需的数据段。

  Index   Offset   Name                 Address range             Type   DPL
-------  -------   -------------------  ------------------------- -----  ----
      0   `0x00`   null descriptor
      1   `0x08`   kernel code segment  `0x00000000 - 0xFFFFFFFF` RX     PL0
      2   `0x10`   kernel data segment  `0x00000000 - 0xFFFFFFFF` RW     PL0

表：所需的段描述符。 (Table: The segment descriptors needed.)

Note that the segments overlap - they both encompass the entire linear address space. In our minimal setup we'll only use segmentation to get privilege levels. See the Intel manual [@intel3a], chapter 3, for details on the other descriptor fields.

请注意，这两个段重叠-它们都包含整个线性地址空间。在我们的最小设置中，我们将只使用分段来获得特权级别。有关其他描述符字段的详细信息，请参阅Intel手册[@intel3a]，第3章。

## 加载GDT (Loading the GDT)

Loading the GDT into the processor is done with the `lgdt` assembly code instruction, which takes the address of a struct that specifies the start and size of the GDT.  It is easiest to encode this information using a ["packed struct"](#packing-structs) as shown in the following example:

将GDT加载到处理器中是通过“lgdt`汇编代码指令完成的，该指令接受指定GDT开始和大小的结构的地址。最简单的方法是使用[“Packedstruct”](#pack-structs)对此信息进行编码，如以下示例所示：

~~~ {.c}
    struct gdt {
        unsigned int address;
        unsigned short size;
    } __attribute__((packed));
~~~

If the content of the `eax` register is the address to such a struct, then the GDT can be loaded with the assembly code shown below:

如果`eax`寄存器的内容是此类结构的地址，则可以使用如下所示的程序集代码加载GDT：

~~~ {.nasm}
    lgdt [eax]
~~~

It might be easier if you make this instruction available from C, the same way as was done with the assembly code instructions `in` and `out`.

After the GDT has been loaded the segment registers needs to be loaded with their corresponding segment selectors. The content of a segment selector is described in the figure and table below:

如果在C中提供此指令，可能会更容易，就像对程序集代码指令“in”和“out”所做的一样。

加载GDT后，需要使用相应的段选择器加载段寄存器。段选择器的内容如下图和表格所示：

    Bit:     | 15                                3 | 2  | 1 0 |
    Content: | offset (index)                      | ti | rpl |

-------------------------------------------------------------------------
Name             Description
---------------- -------------------------------------------------------
rpl              Requested Privilege Level - we want to execute in PL0
                 for now.

ti               Table Indicator. 0 means that this specifies a GDT segment, 1
                 means an LDT Segment.

offset (index)   Offset within descriptor table.
------------------------------------------------------------------------

表：段选择器的布局。 (Table: The layout of segment selectors.)

The offset of the segment selector is added to the start of the GDT to get the address of the segment descriptor: `0x08` for the first descriptor and `0x10` for the second, since each descriptor is 8 bytes. The Requested Privilege Level (RPL) should be `0` since the kernel of the OS should execute in privilege level 0.

Loading the segment selector registers is easy for the data registers - just copy the correct offsets to the registers:

段选择器的偏移量被添加到GDT的开头，以获取段描述符的地址：第一个描述符为“0x08`”，第二个描述符为“0x10`”，因为每个描述符都是8个字节。所请求的特权级别(RPL)应该是‘0’，因为操作系统的内核应该在特权级别0中执行。

对于数据寄存器来说，加载段选择器寄存器很容易-只需将正确的偏移量复制到寄存器：

~~~ {.nasm}
    mov ds, 0x10
    mov ss, 0x10
    mov es, 0x10
    .
    .
    .
~~~

To load `cs` we have to do a "far jump":

要加载“cs”，我们必须进行“跳远”：

~~~ {.nasm}
    ; code here uses the previous cs
    jmp 0x08:flush_cs   ; specify cs when jumping to flush_cs

    flush_cs:
        ; now we've changed cs to 0x08
~~~

A far jump is a jump where we explicitly specify the full 48-bit logical address: the segment selector to use and the absolute address to jump to. It will first set `cs` to `0x08` and then jump to `flush_cs` using its absolute address.

远跳是指我们显式指定完整的48位逻辑地址的跳转：要使用的段选择器和要跳转到的绝对地址。它将首先将`cs`设置为`0x08`，然后使用其绝对地址跳转到`flush_cs`。

## Further Reading

- Chapter 3 of the Intel manual [@intel3a] is filled with low-level and technical details about segmentation.
- The OSDev wiki has a page about segmentation: <http://wiki.osdev.org/Segmentation>
- The Wikipedia page on x86 segmentation might be worth looking into:
  <http://en.wikipedia.org/wiki/X86_memory_segmentation>
