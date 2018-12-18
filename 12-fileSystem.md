# 文件系统 (File Systems)

We are not required to have file systems in our operating system, but it is a very usable abstraction, and it often plays a central part of many operating systems, especially UNIX-like operating systems. Before we start the process of supporting multiple processes and system calls we might want to consider implementing a simple file system.

我们的操作系统中不需要有文件系统，但它是一个非常有用的抽象，而且它经常在许多操作系统中扮演核心角色，尤其是类UNIX操作系统。在开始支持多个进程和系统调用之前，我们可能需要考虑实现一个简单的文件系统。

## 为什么是文件系统？ (Why a File System?)

How do we specify what programs to run in our OS? Which is the first program to run? How do programs output data or read input?

In UNIX-like systems, with their almost-everything-is-a-file convention, these problems are solved by the file system. (It might also be interesting to read a bit about the Plan 9 project, which takes this idea one step further.)

我们如何指定在操作系统中运行哪些程序？哪个程序是第一个运行的程序？程序如何输出数据或读取输入？

在类UNIX系统中，由于其几乎一切都是文件的约定，这些问题由文件系统来解决。(读一读关于Plan9项目的一些内容可能也会很有趣，该项目将这个想法进一步推进了一步。)

## 一个简单的只读文件系统 (A Simple Read-Only File System)

The simplest file system might be what we already have - one file, existing only in RAM, loaded by GRUB before the kernel starts. When the kernel and operating system grows this is probably too limiting.

A file system that is slightly more advanced than just the bits of one file is a file with metadata. The metadata can describe the type of the file, the size of the file and so on.  A utility program can be created that runs at build time, adding this metadata to a file. This way, a "file system in a file" can be constructed by concatenating several files with metadata into one large file. The result of this technique is a read-only file system that resides in memory
(once GRUB has loaded the file).

The program constructing the file system can traverse a directory on the host system and add all subdirectories and files as part of the target file system. Each object in the file system (directory or file) can consist of a header and a body, where the body of a file is the actual file and the body of a directory is a list of entries - names and "addresses" of other files and directories.

Each object in this file system will become contiguous, so they will be easy to read from memory for the kernel. All objects will also have a fixed size (except for the last one, which can grow), therefore it is difficult to add new files or modify existing ones.

最简单的文件系统可能就是我们已经拥有的文件-一个只存在于RAM中的文件，在内核启动之前由GRUB加载。当内核和操作系统增长时，这可能是太有限了。

比一个文件的位稍微高级一点的文件系统是一个具有元数据的文件。元数据可以描述文件的类型、文件的大小等等。可以创建在生成时运行的实用程序，将此元数据添加到文件中。这样，“文件中的文件系统”可以通过将多个文件与元数据连接到一个大文件中来构建。此技术的结果是驻留在内存中的只读文件系统。
(GRUB加载文件后)。

构建文件系统的程序可以遍历主机系统上的目录，并添加所有子目录和文件作为目标文件系统的一部分。文件系统(目录或文件)中的每个对象都可以由标题和主体组成，其中文件主体是实际文件，目录主体是其他文件和目录的条目列表-名称和“地址”。

这个文件系统中的每个对象都将变得连续，因此很容易从内核的内存中读取它们。所有对象也将有一个固定的大小(除了最后一个可以增长)，因此很难添加新的文件或修改现有的文件。

## 信息节点和可写文件系统 (Inodes and Writable File Systems)

When the need for a writable file system arises, then it is a good idea to look into the concept of an _inode_. See the section ["Further Reading"](#further-reading-9) for recommended reading.

当需要可写文件系统时，最好研究一下_inode_的概念。推荐阅读见[“进一步阅读”]一节(#深入阅读-9)。

## 虚拟文件系统 (A Virtual File System)

What abstraction should be used for reading and writing to devices such as the screen and the keyboard?

A virtual file system (VFS) creates an abstraction on top of the concrete file systems. A VFS mainly supplies the path system and file hierarchy, it delegates operations on files to the underlying file systems. The original paper on VFS is succinct and well worth a read. See the section ["Further Reading"](#further-reading-9) for a reference.

With a VFS we could mount a special file system on the path `/dev`. This file system would handle all devices such as keyboards and the console. However, one could also take the traditional UNIX approach, with major/minor device numbers and `mknod` to create special files for devices. Which approach you think is the most appropriate is up to you, there is no right or wrong when building abstraction layers (although some abstractions turn out way more useful than others).


在读取和写入设备(如屏幕和键盘)时应该使用什么抽象？

虚拟文件系统(VFS)在具体的文件系统之上创建一个抽象。VFS主要提供路径系统和文件层次结构，它将对文件的操作委托给底层的文件系统。关于VFS的原始论文简明扼要，值得一读。参见[“进一步阅读”](#深入阅读-9)一节中的参考资料。

使用VFS，我们可以在路径‘/dev`上挂载一个特殊的文件系统。此文件系统将处理所有设备，如键盘和控制台。但是，也可以采用传统的UNIX方法，使用主要/次要设备编号和`mknd`为设备创建特殊文件。您认为哪种方法最合适取决于您，在构建抽象层时没有对错(尽管有些抽象结果比其他抽象更有用)。

## Further Reading

- The ideas behind the Plan 9 operating systems is worth taking a look at:
  <http://plan9.bell-labs.com/plan9/index.html>
- Wikipedia's page on inodes: <http://en.wikipedia.org/wiki/Inode> and the inode pointer structure:
  <http://en.wikipedia.org/wiki/Inode_pointer_structure>.
- The original paper on the concept of vnodes and a virtual file system is quite interesting:
  <http://www.arl.wustl.edu/~fredk/Courses/cs523/fall01/Papers/kleiman86vnodes.pdf>
- Poul-Henning Kamp discusses the idea of a special file system for `/dev` in
  <http://static.usenix.org/publications/library/proceedings/bsdcon02/full_papers/kamp/kamp_html/index.html>
