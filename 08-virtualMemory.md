# 虚拟内存简介 (A Short Introduction to Virtual Memory)

_Virtual memory_ is an abstraction of physical memory. The purpose of virtual memory is generally to simplify application development and to let processes address more memory than what is actually physically present in the machine. We also don't want applications messing with the kernel or other applications' memory due to security.

In the x86 architecture, virtual memory can be accomplished in two ways: _segmentation_ and _paging_. Paging is by far the most common and versatile technique, and we'll implement it the next chapter. Some use of segmentation is still necessary to allow for code to execute under different privilege levels.

Managing memory is a big part of what an operating system does. [Paging](#paging) and [page frame allocation](#page-frame-allocation) deals with that.

Segmentation and paging is described in the [@intel3a], chapter 3 and 4.


_虚拟内存_是物理内存的抽象。虚拟内存的目的通常是简化应用程序开发，并让进程处理比机器中实际存在的内存更多的内存。我们也不希望应用程序由于安全性而破坏内核或其他应用程序的内存。

在x86体系结构中，虚拟内存可以通过两种方式完成：_SECTION_和_分页_。分页是到目前为止最常用和最通用的技术，我们将在下一章中实现它。仍然需要使用某些分段来允许代码在不同的权限级别下执行。

管理内存是操作系统所做的很大一部分工作。[分页](#分页)和[分页帧分配](#页-帧-分配)处理此问题。

分段和分页在[@intel3a]第3章和第4章中有介绍。

## 通过分段的虚拟内存？ (Virtual Memory Through Segmentation?)

You could skip paging entirely and just use segmentation for virtual memory. Each user mode process would get its own segment, with base address and limit properly set up. This way no process can see the memory of another process. A problem with this is that the physical memory for a process needs to be contiguous (or at least it is very convenient if it is). Either we need to know in advance how much memory the program will require (unlikely), or we can move the memory segments to places where they can grow when the limit is reached (expensive, causes fragmentation - can result in "out of memory" even though enough memory is available). Paging solves both these problems.

It is interesting to note that in x86\_64 (the 64-bit version of the x86 architecture), segmentation is almost completely removed.

您可以完全跳过分页，只需对虚拟内存使用分段。每个用户模式进程将获得自己的段，并正确设置基址和限制。这样，任何进程都无法看到另一个进程的内存。这样做的一个问题是，一个进程的物理内存需要是连续的(或者至少是非常方便的，如果是这样的话)。要么我们需要事先知道程序将需要多少内存(不太可能)，或者我们可以将内存段移动到达到限制时它们可以增长的位置(昂贵，导致碎片-即使有足够的内存，也可能导致“内存不足”)。分页解决了这两个问题。

有趣的是，在x86 64(x86体系结构的64位版本)中，分段几乎被完全删除。

## Further Reading

- LWN.net has an article on virtual memory: <http://lwn.net/Articles/253361/>
- Gustavo Duarte has also written an article about virtual memory:
  <http://duartes.org/gustavo/blog/post/memory-translation-and-segmentation>
