
# Introduction

This text is a practical guide to writing your own x86 operating system. It is designed to give enough help with the technical details while at the same time not reveal too much with samples and code excerpts. We've tried to collect parts of the vast (and often excellent) expanse of material and tutorials available, on the web and otherwise, and add our own insights into the problems we encountered and struggled with.

This book is not about the theory behind operating systems, or how any specific operating system (OS) works. For OS theory we recommend the book _Modern Operating Systems_ by Andrew Tanenbaum [@ostanenbaum]. Lists and details on current operating systems are available on the Internet.

The starting chapters are quite detailed and explicit, to quickly get you into coding. Later chapters give more of an outline of what is needed, as more and more of the implementation and design becomes up to the reader, who should now be more familiar with the world of kernel development. At the end of some chapters there are links for further reading, which might be interesting and give a deeper understanding of the topics covered.

本文是编写您自己的x86操作系统的实用指南。它的设计目的是在技术细节方面提供足够的帮助，同时不会用示例和代码摘录显示太多内容。我们试图收集大量(通常是优秀的)可用的材料和教程的一部分，在网络上和其他方面，并添加我们自己的见解，以瞭解我们所遇到和挣扎的问题。

这本书不是关于操作系统背后的理论，也不是关于任何特定的操作系统(OS)是如何工作的。对于操作系统理论，我们推荐AndrewTanenbaum[@ostanenbaum]着的“现代操作系统”一书。有关当前操作系统的列表和详细信息可在Internet上获得。

开始的章节是非常详细和明确的，以使您快速进入编码。随着越来越多的实现和设计变得由读者决定，后面的章节将更多地概述所需的内容，读者现在应该更熟悉内核开发的世界了。在一些章节的结尾处有供进一步閲读的连结，这些连结可能会很有趣，并使人们对所涉及的主题有了更深入的瞭解。

In [chapter 2](#first-steps) and [3](#getting-to-c) we set up our development environment and boot up our OS kernel in a virtual machine, eventually starting to write code in C. We continue in [chapter 4](#output) with writing to the screen and the serial port, and then we dive into segmentation in [chapter 5](#segmentation) and interrupts and input in [chapter 6](#interrupts-and-input).

After this we have a quite functional but bare-bones OS kernel. In [chapter 7](#the-road-to-user-mode) we start the road to user mode applications, with virtual memory through paging ([chapter 8](#a-short-introduction-to-virtual-memory) and [9](#paging)), memory allocation ([chapter 10](#page-frame-allocation)), and finally running a user application in [chapter 11](#user-mode).

In the last three chapters we discuss the more advanced topics of file systems ([chapter 12](#file-systems)), system calls ([chapter 13](#system-calls)), and multitasking ([chapter 14](#multitasking)).

在[第2章](#第一步)和[3](#Get-to-c)中，我们设置了我们的开发环境，并在虚拟机中启动我们的OS内核，最终开始用C编写代码。我们继续在[第4章](#输出)中向屏幕和串口写入，然后我们在[第5章]中深入研究分段(#分段)，在[第6章]中进行中断和输入(#中断和输入)。

在此之后，我们有了一个非常实用但很简单的OS内核。在[第7章](#the-Road-to-user-mode)中，我们通过分页使用虚拟内存启动了用户模式应用程序([第。8](#a-Short-Introduction-to-Virtual-Memory)和[9](#分页)，内存。最后运行[第11章]中的用户应用程序(#user-mode)。

在最后三章中，我们讨论了更高级的主题：文件系统([第12章](#file-systems)、系统调用([第13章](#system-调用)和多任务处理([第14章](#多任务处理)。

## About the Book

The OS kernel and this book were produced as part of an advanced individual course at the Royal Institute of Technology [@kth], Stockholm.  The authors had previously taken courses in OS theory, but had only minor practical experience with OS kernel development.  In order to get more insight and a deeper understanding of how the theory from the previous OS courses works out in practice, the authors decided to create a new course, which focused on the development of a small OS. Another goal of the course was writing a thorough tutorial on how to develop a small OS basically from scratch, and this short book is the result.

The x86 architecture is, and has been for a long time, one of the most common hardware architectures. It was not a difficult choice to use the x86 architecture as the target of the OS, with its large community, extensive reference material and mature emulators. The documentation and information surrounding the details of the hardware we had to work with was not always easy to find or understand, despite (or perhaps due to) the age of the architecture.

The OS was developed in about six weeks of full-time work. The implementation was done in many small steps, and after each step the OS was tested manually.

By developing in this incremental and iterative way, it was often easier to find any bugs that were introduced, since only a small part of the code had changed since the last known good state of the code. We encourage the reader to work in a similar way.

During the six weeks of development, almost every single line of code was written by the authors together (this way of working is also called _pair-programming_). It is our belief that we managed to avoid a lot of bugs due to this style of development, but this is hard to prove scientifically.

操作系统内核和这本书是斯德哥尔摩皇家技术学院(RoyalInstituteofTechnology[@KTH])的一门高级个人课程的一部分。作者以前修过操作系统理论的课程，但在操作系统内核开发方面只有少量的实践经验。为了获得更多的洞察力和对以往OS课程理论在实践中的更深层次的理解，作者决定创建一门新的课程，重点放在小型OS的开发上。这门课的另一个目标是写一篇关于如何从零开始开发一个小型操作系统的完整教程，这本短书就是这本教程的结果。

x86体系结构是最常见的硬件体系结构之一，而且很长一段时间以来都是如此。使用x86体系结构作为操作系统的目标并不困难，因为它具有庞大的社区、广泛的参考资料和成熟的彷真器。与我们必须使用的硬件的细节相关的文档和信息并不总是很容易找到或理解的，儘管(或者可能是由于)体系结构的时代。

该操作系统是在大约六个星期的全职工作中开发出来的。这个实现是在许多小步骤中完成的，在每一个步骤之后，操作系统都是手动测试的。

通过以这种增量和叠代的方式进行开发，通常更容易找到引入的任何bug，因为自代码的上一次已知良好状态以来，代码中只有一小部分发生了更改。我们鼓励读者以类似的方式工作。

在六週的开发过程中，几乎每一行代码都是由作者共同编写的(这种工作方式也称为_Pair-Programming_)。我们相信，由于这种开发方式，我们成功地避免了很多bug，但这很难科学地证明。

## The Reader

The reader of this book should be comfortable with UNIX/Linux, systems programming, the C language and computer systems in general (such as hexadecimal notation [@wiki:hex]). This book could be a way to get started learning those things, but it will be more difficult, and developing an
operating system is already challenging on its own. Search engines and other tutorials are often helpful if you get stuck.

本书的读者应该熟悉UNIX/Linux、系统编程、C语言和一般的计算机系统(例如十六进制记法[@wiki：hex])。这本书可能是一种开始学习这些东西的方法，但是它将更加困难，并且开发一个。
操作系统本身已经具有挑战性。搜索引擎和其他教程通常是有用的，如果你陷入困境。

## Credits, Thanks and Acknowledgements

We'd like to thank the OSDev community [@osdev] for their great wiki and helpful members, and James Malloy for his eminent kernel development tutorial [@malloy]. We'd also like to thank our supervisor Torbjörn Granlund for his insightful questions and interesting discussions.

Most of the CSS formatting of the book is based on the work by Scott Chacon for the book Pro Git, <http://progit.org/>.

我们要感谢OSDev社区[@osdev]提供了出色的wiki和有帮助的成员，并感谢JamesMalloy提供了出色的内核开发教程[@Malloy]。我们还要感谢我们的主管Torbjörn Granlund提出的富有洞察力的问题和有趣的讨论。

这本书的大部分css格式都是基于ScottChaconfortheBookProGit，<；http://progit.org/>；.所做的工作。

## Contributors
We are very grateful for the patches that people send us. The following users have all contributed to this book:

我们非常感谢人们寄给我们的补丁。以下用户都为本书做出了贡献：

- [alexschneider](https://github.com/alexschneider)
- [Avidanborisov](https://github.com/Avidanborisov)
- [nirs](https://github.com/nirs)
- [kedarmhaswade](https://github.com/kedarmhaswade)
- [vamanea](https://github.com/vamanea)
- [ansjob](https://github.com/ansjob)

## Changes and Corrections

This book is hosted on Github - if you have any suggestions, comments or corrections, just fork the book, write your changes, and send us a pull request. We'll happily incorporate anything that makes this book better.

这本书是託管在 Github -如果你有任何建议，评论或更正，只需叉子书，写下你的更改，并发送给我们一个拉请求。我们很乐意加入任何能让这本书变得更好的东西。

## 问题和从哪裡获得帮助 (Issues and where to get help)

If you run into problems while reading the book, please check the issues on Github for help: 

如果您在閲读这本书时遇到问题，请查看Githb上的问题以获得帮助：

<https://github.com/littleosbook/littleosbook/issues>.



## 许可证 (License)

All content is under the Creative Commons Attribution Non Commercial Share Alike 3.0 license, <http://creativecommons.org/licenses/by-nc-sa/3.0/us/>. The code samples are in the public domain - use them however you want. References to this book are always received with warmth.

所有内容都在CreativeCommonsAttribution非商业共享3.0许可证下，<http://creativecommons.org/licenses/by-nc-sa/3.0/us/> ；。代码示例位于公共领域-您可以随意使用它们。对这本书的引用总是受到热烈的欢迎。
