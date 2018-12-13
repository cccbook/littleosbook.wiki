
# Introduction

This text is a practical guide to writing your own x86 operating system. It is designed to give enough help with the technical details while at the same time not reveal too much with samples and code excerpts. We've tried to collect parts of the vast (and often excellent) expanse of material and tutorials available, on the web and otherwise, and add our own insights into the problems we encountered and struggled with.

This book is not about the theory behind operating systems, or how any specific operating system (OS) works. For OS theory we recommend the book _Modern Operating Systems_ by Andrew Tanenbaum [@ostanenbaum]. Lists and details on current operating systems are available on the Internet.

The starting chapters are quite detailed and explicit, to quickly get you into coding. Later chapters give more of an outline of what is needed, as more and more of the implementation and design becomes up to the reader, who should now be more familiar with the world of kernel development. At the end of some chapters there are links for further reading, which might be interesting and give a deeper understanding of the topics covered.

本文是編寫您自己的x86操作系統的實用指南。它的設計目的是在技術細節方面提供足夠的幫助，同時不會用示例和代碼摘錄顯示太多內容。我們試圖收集大量(通常是優秀的)可用的材料和教程的一部分，在網絡上和其他方面，並添加我們自己的見解，以瞭解我們所遇到和掙扎的問題。

這本書不是關於操作系統背後的理論，也不是關於任何特定的操作系統(OS)是如何工作的。對於操作系統理論，我們推薦AndrewTanenbaum[@ostanenbaum]著的“現代操作系統”一書。有關當前操作系統的列表和詳細信息可在Internet上獲得。

開始的章節是非常詳細和明確的，以使您快速進入編碼。隨著越來越多的實現和設計變得由讀者決定，後面的章節將更多地概述所需的內容，讀者現在應該更熟悉內核開發的世界了。在一些章節的結尾處有供進一步閲讀的連結，這些連結可能會很有趣，並使人們對所涉及的主題有了更深入的瞭解。

In [chapter 2](#first-steps) and [3](#getting-to-c) we set up our development environment and boot up our OS kernel in a virtual machine, eventually starting to write code in C. We continue in [chapter 4](#output) with writing to the screen and the serial port, and then we dive into segmentation in [chapter 5](#segmentation) and interrupts and input in [chapter 6](#interrupts-and-input).

After this we have a quite functional but bare-bones OS kernel. In [chapter 7](#the-road-to-user-mode) we start the road to user mode applications, with virtual memory through paging ([chapter 8](#a-short-introduction-to-virtual-memory) and [9](#paging)), memory allocation ([chapter 10](#page-frame-allocation)), and finally running a user application in [chapter 11](#user-mode).

In the last three chapters we discuss the more advanced topics of file systems ([chapter 12](#file-systems)), system calls ([chapter 13](#system-calls)), and multitasking ([chapter 14](#multitasking)).

在[第2章](#第一步)和[3](#Get-to-c)中，我們設置了我們的開發環境，並在虛擬機中啟動我們的OS內核，最終開始用C編寫代碼。我們繼續在[第4章](#輸出)中向屏幕和串口寫入，然後我們在[第5章]中深入研究分段(#分段)，在[第6章]中進行中斷和輸入(#中斷和輸入)。

在此之後，我們有了一個非常實用但很簡單的OS內核。在[第7章](#the-Road-to-user-mode)中，我們通過分頁使用虛擬內存啟動了用戶模式應用程序([第。8](#a-Short-Introduction-to-Virtual-Memory)和[9](#分頁)，內存。最後運行[第11章]中的用戶應用程序(#user-mode)。

在最後三章中，我們討論了更高級的主題：文件系統([第12章](#file-systems)、系統調用([第13章](#system-調用)和多任務處理([第14章](#多任務處理)。

## About the Book

The OS kernel and this book were produced as part of an advanced individual course at the Royal Institute of Technology [@kth], Stockholm.  The authors had previously taken courses in OS theory, but had only minor practical experience with OS kernel development.  In order to get more insight and a deeper understanding of how the theory from the previous OS courses works out in practice, the authors decided to create a new course, which focused on the development of a small OS. Another goal of the course was writing a thorough tutorial on how to develop a small OS basically from scratch, and this short book is the result.

The x86 architecture is, and has been for a long time, one of the most common hardware architectures. It was not a difficult choice to use the x86 architecture as the target of the OS, with its large community, extensive reference material and mature emulators. The documentation and information surrounding the details of the hardware we had to work with was not always easy to find or understand, despite (or perhaps due to) the age of the architecture.

The OS was developed in about six weeks of full-time work. The implementation was done in many small steps, and after each step the OS was tested manually.

By developing in this incremental and iterative way, it was often easier to find any bugs that were introduced, since only a small part of the code had changed since the last known good state of the code. We encourage the reader to work in a similar way.

During the six weeks of development, almost every single line of code was written by the authors together (this way of working is also called _pair-programming_). It is our belief that we managed to avoid a lot of bugs due to this style of development, but this is hard to prove scientifically.

操作系統內核和這本書是斯德哥爾摩皇家技術學院(RoyalInstituteofTechnology[@KTH])的一門高級個人課程的一部分。作者以前修過操作系統理論的課程，但在操作系統內核開發方面只有少量的實踐經驗。為了獲得更多的洞察力和對以往OS課程理論在實踐中的更深層次的理解，作者決定創建一門新的課程，重點放在小型OS的開發上。這門課的另一個目標是寫一篇關於如何從零開始開發一個小型操作系統的完整教程，這本短書就是這本教程的結果。

x86體系結構是最常見的硬件體系結構之一，而且很長一段時間以來都是如此。使用x86體系結構作為操作系統的目標並不困難，因為它具有龐大的社區、廣泛的參考資料和成熟的仿真器。與我們必須使用的硬件的細節相關的文檔和信息並不總是很容易找到或理解的，儘管(或者可能是由於)體系結構的時代。

該操作系統是在大約六個星期的全職工作中開發出來的。這個實現是在許多小步驟中完成的，在每一個步驟之後，操作系統都是手動測試的。

通過以這種增量和疊代的方式進行開發，通常更容易找到引入的任何bug，因為自代碼的上一次已知良好狀態以來，代碼中只有一小部分發生了更改。我們鼓勵讀者以類似的方式工作。

在六週的開發過程中，幾乎每一行代碼都是由作者共同編寫的(這種工作方式也稱為_Pair-Programming_)。我們相信，由於這種開發方式，我們成功地避免了很多bug，但這很難科學地證明。

## The Reader

The reader of this book should be comfortable with UNIX/Linux, systems programming, the C language and computer systems in general (such as hexadecimal notation [@wiki:hex]). This book could be a way to get started learning those things, but it will be more difficult, and developing an
operating system is already challenging on its own. Search engines and other tutorials are often helpful if you get stuck.

本書的讀者應該熟悉UNIX/Linux、系統編程、C語言和一般的計算機系統(例如十六進制記法[@wiki：hex])。這本書可能是一種開始學習這些東西的方法，但是它將更加困難，並且開發一個。
操作系統本身已經具有挑戰性。搜索引擎和其他教程通常是有用的，如果你陷入困境。

## Credits, Thanks and Acknowledgements

We'd like to thank the OSDev community [@osdev] for their great wiki and helpful members, and James Malloy for his eminent kernel development tutorial [@malloy]. We'd also like to thank our supervisor Torbjörn Granlund for his insightful questions and interesting discussions.

Most of the CSS formatting of the book is based on the work by Scott Chacon for the book Pro Git, <http://progit.org/>.

我們要感謝OSDev社區[@osdev]提供了出色的wiki和有幫助的成員，並感謝JamesMalloy提供了出色的內核開發教程[@Malloy]。我們還要感謝我們的主管Torbjörn Granlund提出的富有洞察力的問題和有趣的討論。

這本書的大部分css格式都是基於ScottChaconfortheBookProGit，<；http://progit.org/>；.所做的工作。

## Contributors
We are very grateful for the patches that people send us. The following users have all contributed to this book:

我們非常感謝人們寄給我們的補丁。以下用戶都為本書做出了貢獻：

- [alexschneider](https://github.com/alexschneider)
- [Avidanborisov](https://github.com/Avidanborisov)
- [nirs](https://github.com/nirs)
- [kedarmhaswade](https://github.com/kedarmhaswade)
- [vamanea](https://github.com/vamanea)
- [ansjob](https://github.com/ansjob)

## Changes and Corrections

This book is hosted on Github - if you have any suggestions, comments or corrections, just fork the book, write your changes, and send us a pull request. We'll happily incorporate anything that makes this book better.

這本書是託管在 Github -如果你有任何建議，評論或更正，只需叉子書，寫下你的更改，並發送給我們一個拉請求。我們很樂意加入任何能讓這本書變得更好的東西。

## 問題和從哪裡獲得幫助 (Issues and where to get help)

If you run into problems while reading the book, please check the issues on Github for help: 

如果您在閲讀這本書時遇到問題，請查看Githb上的問題以獲得幫助：

<https://github.com/littleosbook/littleosbook/issues>.



## 許可證 (License)

All content is under the Creative Commons Attribution Non Commercial Share Alike 3.0 license, <http://creativecommons.org/licenses/by-nc-sa/3.0/us/>. The code samples are in the public domain - use them however you want. References to this book are always received with warmth.

所有內容都在CreativeCommonsAttribution非商業共享3.0許可證下，<http://creativecommons.org/licenses/by-nc-sa/3.0/us/> ；。代碼示例位於公共領域-您可以隨意使用它們。對這本書的引用總是受到熱烈的歡迎。