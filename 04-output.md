# 输出 (Output)

This chapter will present how to display text on the console as well as writing data to the serial port. Furthermore, we will create our first _driver_, that is, code that acts as a layer between the kernel and the hardware, providing a higher abstraction than communicating directly with the hardware.  The first part of this chapter is about creating a driver for the _framebuffer_ [@wiki:fb] to be able to display text on the console. The second part shows how to create a driver for the serial port. Bochs can store output from the serial port in a file, effectively creating a logging mechanism for the operating system.

本章将介绍如何在控制台上显示文本以及如何将数据写入串行端口。此外，我们将创建第一个_Driver_，即充当内核和硬件之间的层的代码，提供比直接与硬件通信更高的抽像。本章的第一部分是为_frame Buffer_[@wiki：fb]创建一个能够在控制台上显示文本的驱动程序。第二部分介绍了如何为串行端口创建驱动程序。Bochs可以将串行端口的输出存储在文件中，从而有效地为操作系统创建日志记录机制。

## 与硬件交互 (Interacting with the Hardware)

There are usually two different ways to interact with the hardware, _memory-mapped I/O_ and _I/O ports_.

If the hardware uses memory-mapped I/O then you can write to a specific memory address and the hardware will be updated with the new data. One example of this is the framebuffer, which will be discussed in more detail later. For example, if you write the value `0x410F` to address `0x000B8000`, you will see the letter A in white color on a black background (see the section
on [the framebuffer](#the-framebuffer) for more details).

If the hardware uses I/O ports then the assembly code instructions `out` and `in` must be used to communicate with the hardware. The instruction `out` takes two parameters: the address of the I/O port and the data to send. The instruction `in` takes a single parameter, the address of the I/O port, and returns data from the hardware. One can think of I/O ports as communicating with hardware
the same way as you communicate with a server using sockets. The cursor (the blinking rectangle) of the framebuffer is one example of hardware controlled via I/O ports on a PC.

通常有两种不同的方式与硬件交互：_内存映射I/O_和_I/O端口_。

如果硬件使用内存映射I/O，则可以写入特定的内存地址，并且硬件将使用新数据进行更新。其中一个示例是帧缓冲区，稍后将对其进行更详细的讨论。例如，如果您将值“0x410F”写入地址“0x000B8000`”，您将在黑色背景上看到白色字母A(请参见。
在[帧缓冲区](#the-frame Buffer)上，了解更多详细信息。

如果硬件使用I/O端口，则必须使用程序集代码指令“out”和“in”与硬件通信。指令`out`有两个参数：I/O端口的地址和要发送的数据。指令`in`只有一个参数，即I/O端口的地址，并从硬件返回数据。人们可以把I/O端口看作是与硬件通信。
与使用套接字与服务器通信的方式相同。帧缓冲区的光标(闪烁的矩形)是通过PC上的I/O端口进行控制的硬件示例之一。

## 帧缓冲区 (The Framebuffer)

The framebuffer is a hardware device that is capable of displaying a buffer of memory on the screen [@wiki:fb]. The framebuffer has 80 columns and 25 rows, and the row and column indices start at 0 (so rows are labelled 0 - 24).

帧缓冲区是一种硬件设备，能够在屏幕上显示内存缓冲区[@wiki：fb]。帧缓冲区有80列和25行，行和列索引从0开始(因此行标记为0-24)。

### 编写文本 (Writing Text)

Writing text to the console via the framebuffer is done with memory-mapped I/O. The starting address of the memory-mapped I/O for the framebuffer is `0x000B8000` [@wiki:vga-compat]. The memory is divided into 16 bit cells, where the 16 bits determine both the character, the foreground color and the background color. The highest eight bits is the ASCII [@wiki:ascii] value of the character, bit 7 - 4 the background and bit 3 - 0 the foreground, as can be seen in the following figure:

通过帧缓冲区向控制台写入文本是通过内存映射I/O完成的。帧缓冲区的内存映射I/O的起始地址是`0x000B8000`[@wiki：vga-compat]。存储器被分成16位单元，其中16位决定字符、前景色和背景色。最高八位是字符的ASCII[@wiki：ASCII]值，第7-4位为背景，第3-0位为前景，如下图所示：

    Bit:     | 15 14 13 12 11 10 9 8 | 7 6 5 4 | 3 2 1 0 |
    Content: | ASCII                 | FG      | BG      |

The available colors are shown in the following table:

下表显示了可用的颜色：

 Color Value       Color Value         Color Value          Color Value
------ ------ ---------- ------- ----------- ------ ------------- ------
 Black 0             Red 4         Dark grey 8          Light red 12
  Blue 1         Magenta 5        Light blue 9      Light magenta 13
 Green 2           Brown 6       Light green 10       Light brown 14
  Cyan 3      Light grey 7        Light cyan 11             White 15

The first cell corresponds to row zero, column zero on the console.  Using an ASCII table, one can see that A corresponds to 65 or `0x41`. Therefore, to write the character A with a green foreground (2) and dark grey background (8) at place (0,0), the following assembly code instruction is used:

第一个单元格对应于控制台上的第0行，即第0列。使用ASCII表，可以看到A对应于65或`0x41‘。因此，要使用绿色前景(2)和深灰色背景(8)在适当位置(0，0)写入字符A，请使用以下彙编代码指令：

~~~ {.nasm}
    mov [0x000B8000], 0x4128
~~~

The second cell then corresponds to row zero, column one and its address is therefore:

然后，第二个单元格对应于行0，列1，因此它的地址是：

~~~
    0x000B8000 + 16 = 0x000B8010
~~~

Writing to the framebuffer can also be done in C by treating the address `0x000B8000` as a char pointer, `char *fb = (char *) 0x000B8000`. Then, writing A at place (0,0) with green foreground and dark grey background becomes:

通过将地址`0x000B8000`作为字符指针`char*fb=(char*)0x000B8000`，也可以在C中写入帧缓冲区。然后，在前景为绿色、背景为深灰色的位置(0，0)书写A成为：

~~~ {.nasm}
    fb[0] = 'A';
    fb[1] = 0x28;
~~~

The following code shows how this can be wrapped into a function:

下面的代码显示如何将其包装到函数中：

~~~ {.c}
    /** fb_write_cell:
     *  Writes a character with the given foreground and background to position i
     *  in the framebuffer.
     *
     *  @param i  The location in the framebuffer
     *  @param c  The character
     *  @param fg The foreground color
     *  @param bg The background color
     */
    void fb_write_cell(unsigned int i, char c, unsigned char fg, unsigned char bg)
    {
        fb[i] = c;
        fb[i + 1] = ((fg & 0x0F) << 4) | (bg & 0x0F)
    }
~~~

The function can then be used as follows:

然后，可以按以下方式使用该函数：

~~~ {.c}
    #define FB_GREEN     2
    #define FB_DARK_GREY 8

    fb_write_cell(0, 'A', FB_GREEN, FB_DARK_GREY);
~~~

### 移动光标 (Moving the Cursor)

Moving the cursor of the framebuffer is done via two different I/O ports. The cursor's position is determined with a 16 bits integer: 0 means row zero, column zero; 1 means row zero, column one; 80 means row one, column zero and so on.  Since the position is 16 bits large, and the `out` assembly code instruction argument is 8 bits, the position must be sent in two turns, first 8 bits then
the next 8 bits. The framebuffer has two I/O ports, one for accepting the data, and one for describing the data being received. Port `0x3D4` [@osdev:vga] is the port that describes the data and port `0x3D5` [@osdev:vga] is for the data itself.

To set the cursor at row one, column zero (position `80 = 0x0050`), one would use the following assembly code instructions:

通过两个不同的I/O端口移动帧缓冲区的光标。游标的位置由16位整数确定：0表示行0，列0；1表示行0，列1；80表示行1，列0，依此类推。由于位置是16位大，而“out”彙编码指令参数是8位，所以位置必须以两个回合发送，然后是前8位。
接下来的8位。帧缓冲区有两个I/O端口，一个用于接收数据，另一个用于描述正在接收的数据。端口`0x3D4`[@osdev：vga]是描述数据的端口，端口`0x3D5`[@osdev：vga]用于数据本身。

若要将光标设置在第一行零列(位置“80=0x0050”)，可以使用以下程序集代码说明：

~~~ {.nasm}
    out 0x3D4, 14      ; 14 tells the framebuffer to expect the highest 8 bits of the position
    out 0x3D5, 0x00    ; sending the highest 8 bits of 0x0050
    out 0x3D4, 15      ; 15 tells the framebuffer to expect the lowest 8 bits of the position
    out 0x3D5, 0x50    ; sending the lowest 8 bits of 0x0050
~~~

The `out` assembly code instruction can't be executed directly in C. Therefore it is a good idea to wrap `out` in a function in assembly code which can be accessed from C via the cdecl calling standard [@wiki:ccall]:

“out`彙编代码指令不能在C中直接执行，因此最好将`out‘封装在彙编代码中，该函数可以通过cdecl调用标准[@wiki：call]从C进行访问：

~~~ {.nasm}
    global outb             ; make the label outb visible outside this file

    ; outb - send a byte to an I/O port
    ; stack: [esp + 8] the data byte
    ;        [esp + 4] the I/O port
    ;        [esp    ] return address
    outb:
        mov al, [esp + 8]    ; move the data to be sent into the al register
        mov dx, [esp + 4]    ; move the address of the I/O port into the dx register
        out dx, al           ; send the data to the I/O port
        ret                  ; return to the calling function
~~~

By storing this function in a file called `io.s` and also creating a header `io.h`, the `out` assembly code instruction can be conveniently accessed from C:

通过将此函数存储在名为“io.s”的文件中并创建标题“ioAccess”，可以从C方便地访问“out”彙编代码指令：

~~~ {.c}
    #ifndef INCLUDE_IO_H
    #define INCLUDE_IO_H

    /** outb:
     *  Sends the given data to the given I/O port. Defined in io.s
     *
     *  @param port The I/O port to send the data to
     *  @param data The data to send to the I/O port
     */
    void outb(unsigned short port, unsigned char data);

    #endif /* INCLUDE_IO_H */
~~~

Moving the cursor can now be wrapped in a C function:

现在可以将光标移动到C函数中：

~~~ {.c}
    #include "io.h"

    /* The I/O ports */
    #define FB_COMMAND_PORT         0x3D4
    #define FB_DATA_PORT            0x3D5

    /* The I/O port commands */
    #define FB_HIGH_BYTE_COMMAND    14
    #define FB_LOW_BYTE_COMMAND     15

    /** fb_move_cursor:
     *  Moves the cursor of the framebuffer to the given position
     *
     *  @param pos The new position of the cursor
     */
    void fb_move_cursor(unsigned short pos)
    {
        outb(FB_COMMAND_PORT, FB_HIGH_BYTE_COMMAND);
        outb(FB_DATA_PORT,    ((pos >> 8) & 0x00FF));
        outb(FB_COMMAND_PORT, FB_LOW_BYTE_COMMAND);
        outb(FB_DATA_PORT,    pos & 0x00FF);
    }
~~~

### 驱动程序 (The Driver)

The driver should provide an interface that the rest of the code in the OS will use for interacting with the framebuffer.  There is no right or wrong in what functionality the interface should provide, but a suggestion is to have a `write` function with the following declaration:

驱动程序应提供一个界面，操作系统中的其余代码将用于与帧缓冲区交互。接口应该提供的功能没有对错，但建议有一个带有以下声明的“write”函数：

~~~ {.c}
    int write(char *buf, unsigned int len);
~~~

The `write` function writes the contents of the buffer `buf` of length `len` to the screen. The `write` function should automatically advance the cursor after a character has been written and scroll the screen if necessary.

“write”函数将长度为“len”的缓冲区“buf”的内容写入屏幕。在写入字符后，“write”函数应自动向前移动光标，并在必要时滚动屏幕。

## 串行端口 (The Serial Ports)
The serial port [@wiki:serial] is an interface for communicating between hardware devices and although it is available on almost all motherboards, it is seldom exposed to the user in the form of a DE-9 connector nowadays. The serial port is easy to use, and, more importantly, it can be used as a logging utility in Bochs. If a computer has support for a serial port, then it usually has support for multiple serial ports, but we will only make use of one of the ports. This is because we will only use the serial ports for logging. Furthermore, we will only use the serial ports for output, not input. The serial ports are completely controlled via I/O ports.

串行端口[@wiki：Serial]是用于在硬件设备之间进行通信的接口，尽管它几乎可以在所有主板上使用，但现在很少以DE-9连接器的形式向用户公开。串行端口易于使用，更重要的是，它可以用作Bochs中的日志记录实用程序。如果一台计算机支持一个串行端口，那麽它通常支持多个串行端口，但我们只使用其中一个端口。这是因为我们将只使用串行端口进行日志记录。此外，我们将只使用串行端口的输出，而不是输入。串行端口完全通过I/O端口进行控制。

### 配置串行端口 (Configuring the Serial Port)
The first data that need to be sent to the serial port is configuration data. In order for two hardware devices to be able to talk to each other they must agree upon a couple of things. These things include:

- The speed used for sending data (bit or baud rate)
- If any error checking should be used for the data (parity bit, stop bits)
- The number of bits that represent a unit of data (data bits)

需要发送到串行端口的第一个数据是配置数据。为了使两个硬件设备能够相互通信，它们必须在几件事情上达成一致。这些事项包括：

- 用于发送数据的速度(比特率或波特率)。
- 如果对数据使用任何错误检查(奇偶校验位、停止位)。
- 代表一个数据单元的位数(数据位)

### 配置线路 (Configuring the Line)

Configuring the line means to configure how data is being sent over the line. The serial port has an I/O port, the _line command port_, that is used for configuration.

First the speed for sending data will be set. The serial port has an internal clock that runs at 115200 Hz. Setting the speed means sending a divisor to the serial port, for example sending 2 results in a speed of `115200 / 2 = 57600` Hz.

The divisor is a 16 bit number but we can only send 8 bits at a time.  We must therefore send an instruction telling the serial port to first expect the highest 8 bits, then the lowest 8 bits. This is done by sending `0x80` to the line command port. An example is shown below:

配置线路意味着配置通过线路发送数据的方式。串行端口有一个用于配置的I/O端口，即_line命令端口_。

首先，将设置发送数据的速度。串行端口的内部时钟频率为115200 Hz。设置速度意味着向串行端口发送一个除数，例如，发送2会导致速度为 `115200/2=57600` Hz。

除数是一个16位的数字，但我们一次只能发送8位。因此，我们必须发送一条指令，告诉串行端口首先期望最高的8位，然后才是最低的8位。这是通过将 `0x80`发送到LINE命令端口来完成的。示例如下：

~~~ {.c}
    #include "io.h" /* io.h is implement in the section "Moving the cursor" */

    /* The I/O ports */

    /* All the I/O ports are calculated relative to the data port. This is because
     * all serial ports (COM1, COM2, COM3, COM4) have their ports in the same
     * order, but they start at different values.
     */

    #define SERIAL_COM1_BASE                0x3F8      /* COM1 base port */

    #define SERIAL_DATA_PORT(base)          (base)
    #define SERIAL_FIFO_COMMAND_PORT(base)  (base + 2)
    #define SERIAL_LINE_COMMAND_PORT(base)  (base + 3)
    #define SERIAL_MODEM_COMMAND_PORT(base) (base + 4)
    #define SERIAL_LINE_STATUS_PORT(base)   (base + 5)

    /* The I/O port commands */

    /* SERIAL_LINE_ENABLE_DLAB:
     * Tells the serial port to expect first the highest 8 bits on the data port,
     * then the lowest 8 bits will follow
     */
    #define SERIAL_LINE_ENABLE_DLAB         0x80

    /** serial_configure_baud_rate:
     *  Sets the speed of the data being sent. The default speed of a serial
     *  port is 115200 bits/s. The argument is a divisor of that number, hence
     *  the resulting speed becomes (115200 / divisor) bits/s.
     *
     *  @param com      The COM port to configure
     *  @param divisor  The divisor
     */
    void serial_configure_baud_rate(unsigned short com, unsigned short divisor)
    {
        outb(SERIAL_LINE_COMMAND_PORT(com),
             SERIAL_LINE_ENABLE_DLAB);
        outb(SERIAL_DATA_PORT(com),
             (divisor >> 8) & 0x00FF);
        outb(SERIAL_DATA_PORT(com),
             divisor & 0x00FF);
    }
~~~

The way that data should be sent must be configured. This is also done via the line command port by sending a byte. The layout of the 8 bits looks like the following:

必须配置发送数据的方式。这也是通过行命令端口发送一个字节来完成的。8位的布局如下所示：

    Bit:     | 7 | 6 | 5 4 3 | 2 | 1 0 |
    Content: | d | b | prty  | s | dl  |

A description for each name can be found in the table below (and in [@osdev:serial]):

每个名称的说明可在下表(和[@osdev：Serial])中找到：

 Name Description
----- ------------
    d Enables (`d = 1`) or disables (`d = 0`) DLAB
    b If break control is enabled (`b = 1`) or disabled (`b = 0`)
 prty The number of parity bits to use
    s The number of stop bits to use (`s = 0` equals 1, `s = 1` equals 1.5 or 2)
   dl Describes the length of the data

We will use the mostly standard value `0x03` [@osdev:serial], meaning a length of 8 bits, no parity bit, one stop bit and break control disabled. This is sent to the line command port, as seen in the following example:

我们将使用大部分标准值`0x03`[@osdev：Serial]，表示长度为8位、无奇偶校验位、一个停止位和禁用了中断控制。这将发送到line命令端口，如以下示例所示：

~~~ {.c}
    /** serial_configure_line:
     *  Configures the line of the given serial port. The port is set to have a
     *  data length of 8 bits, no parity bits, one stop bit and break control
     *  disabled.
     *
     *  @param com  The serial port to configure
     */
    void serial_configure_line(unsigned short com)
    {
        /* Bit:     | 7 | 6 | 5 4 3 | 2 | 1 0 |
         * Content: | d | b | prty  | s | dl  |
         * Value:   | 0 | 0 | 0 0 0 | 0 | 1 1 | = 0x03
         */
        outb(SERIAL_LINE_COMMAND_PORT(com), 0x03);
    }
~~~

The article on OSDev [@osdev:serial] has a more in-depth explanation of the values.

关于OSDev[@osdev：Serial]的文章对这些值进行了更深入的解释。

### 配置缓冲区 (Configuring the Buffers)
When data is transmitted via the serial port it is placed in buffers, both when receiving and sending data. This way, if you send data to the serial port faster than it can send it over the wire, it will be buffered. However, if you send too much data too fast the buffer will be full and data will be lost. In other words, the buffers are FIFO queues. The FIFO queue configuration byte looks like the following figure:

当数据通过串行端口传输时，无论是在接收还是发送数据时，它都被放在缓冲区中。这样，如果您将数据发送到串行端口的速度快于串行端口通过线路发送数据的速度，则数据将被缓冲。但是，如果发送太多的数据太快，缓冲区将被填满，数据将丢失。换句话说，缓冲区是FIFO队列。FIFO队列配置字节如下图所示

    Bit:     | 7 6 | 5  | 4 | 3   | 2   | 1   | 0 |
    Content: | lvl | bs | r | dma | clt | clr | e |

A description for each name can be found in the table below:

下表列出了每个名称的说明：

 Name Description
----- ------------
  lvl How many bytes should be stored in the FIFO buffers
   bs If the buffers should be 16 or 64 bytes large
    r Reserved for future use
  dma How the serial port data should be accessed
  clt Clear the transmission FIFO buffer
  clr Clear the receiver FIFO buffer
    e If the FIFO buffer should be enabled or not

We use the value `0xC7 = 11000111` that:



- Enables FIFO
- Clear both receiver and transmission FIFO queues
- Use 14 bytes as size of queue

The WikiBook on serial programming [@wikibook:serial] explains the values in more depth.

我们使用值“0xC7=11000111”，即：

-启用FIFO。
-清除接收和传输FIFO队列。
-使用14个字节作为队列大小。

有关串行编程的维基百科全书[@wikibook：Serial]更深入地解释了这些值。

### 配置调制解调器 (Configuring the Modem)
The modem control register is used for very simple hardware flow control via the Ready To Transmit (RTS) and Data Terminal Ready (DTR) pins. When configuring the serial port we want RTS and DTR to be 1, which means that we are ready to send data.

The modem configuration byte is shown in the following figure:

调制解调器控制寄存器通过就绪传输(RTS)和数据终端就绪(DTR)引脚用于非常简单的硬件流控制。在配置串行端口时，我们希望RTS和DTR为1，这意味着我们已准备好发送数据。

调制解调器配置字节如下图所示：

    Bit:     | 7 | 6 | 5  | 4  | 3   | 2   | 1   | 0   |
    Content: | r | r | af | lb | ao2 | ao1 | rts | dtr |

A description for each name can be found in the table below:

下表列出了每个名称的说明：

 Name Description
----- ------------
    r Reserved
   af Autoflow control enabled
   lb Loopback mode (used for debugging serial ports)
  ao2 Auxiliary output 2, used for receiving interrupts
  ao1 Auxiliary output 1
  rts Ready To Transmit
  dtr Data Terminal Ready

We don't need to enable interrupts, because we won't handle any received data. Therefore we use the configuration value `0x03 = 00000011` (RTS = 1 and DTS = 1).

我们不需要启用中断，因为我们不会处理任何接收到的数据。因此，我们使用配置值‘0x03=00000011`(RTS=1和DTS=1)。

### 将数据写入串行端口 (Writing Data to the Serial Port)

Writing data to the serial port is done via the data I/O port. However, before writing, the transmit FIFO queue has to be empty (all previous writes must have finished). The transmit FIFO queue is empty if bit 5 of the line status I/O port is equal to one.

Reading the contents of an I/O port is done via the `in` assembly code instruction. There is no way to use the `in` assembly code instruction from C, therefore it has to be wrapped (the same way as the `out` assembly code instruction):

通过数据I/O端口将数据写入串行端口。但是，在写入之前，传输FIFO队列必须为空(以前的所有写入都必须已完成)。如果线路状态I/O端口的位5等于1，则传输FIFO队列为空。

读取I/O端口的内容是通过`in`彙编代码指令完成的。无法使用来自C的`in‘彙编代码指令，因此必须对其进行包装(与`out`彙编代码指令相同)：

~~~ {.nasm}
    global inb

    ; inb - returns a byte from the given I/O port
    ; stack: [esp + 4] The address of the I/O port
    ;        [esp    ] The return address
    inb:
        mov dx, [esp + 4]       ; move the address of the I/O port to the dx register
        in  al, dx              ; read a byte from the I/O port and store it in the al register
        ret                     ; return the read byte
~~~

~~~ {.c}
    /* in file io.h */

    /** inb:
     *  Read a byte from an I/O port.
     *
     *  @param  port The address of the I/O port
     *  @return      The read byte
     */
    unsigned char inb(unsigned short port);
~~~

Checking if the transmit FIFO is empty can then be done from C:

然后，可以从C进行传输FIFO是否为空的检查：

~~~ {.c}
    #include "io.h"

    /** serial_is_transmit_fifo_empty:
     *  Checks whether the transmit FIFO queue is empty or not for the given COM
     *  port.
     *
     *  @param  com The COM port
     *  @return 0 if the transmit FIFO queue is not empty
     *          1 if the transmit FIFO queue is empty
     */
    int serial_is_transmit_fifo_empty(unsigned int com)
    {
        /* 0x20 = 0010 0000 */
        return inb(SERIAL_LINE_STATUS_PORT(com)) & 0x20;
    }
~~~

Writing to a serial port means spinning as long as the transmit FIFO queue isn't empty, and then writing the data to the data I/O port.

写入串行端口意味着，只要传输FIFO队列不为空，就会旋转，然后将数据写入数据I/O端口。

### 配置Bochs (Configuring Bochs)
To save the output from the first serial serial port the Bochs configuration file `bochsrc.txt` must be updated. The `com1` configuration instructs Bochs how to handle first serial port:

要保存第一个串行端口的输出，必须更新Bochs配置文件“bochsrc.txt”。“com1”配置指示Bochs如何首先处理串行端口：

~~~
    com1: enabled=1, mode=file, dev=com1.out
~~~

The output from serial port one will now be stored in the file `com1.out`.

串行端口1的输出现在将存储在文件`com1.out`中。

### 驱动程序 (The Driver)
We recommend that you implement a `write` function for the serial port similar to the `write` function in the driver for the framebuffer. To avoid name clashes with the `write` function for the framebuffer it is a good idea to name the functions `fb_write` and `serial_write` to distinguish them.

We further recommend that you try to write a `printf`-like function, see section 7.3 in [@knr]. The `printf` function could take an additional argument to decide to which device to write the output (framebuffer or serial).

A final recommendation is that you create some way of distinguishing the severeness of the log messages, for example by prepending the messages with `DEBUG`, `INFO` or `ERROR`.

我们建议您为串行端口实现“write”函数，类似于帧缓冲区驱动程序中的“write”函数。为了避免名称与帧缓冲区的“write”函数冲突，最好将函数命名为“fb_write”和“Serial_write”以区分它们。

我们还建议您尝试编写类似于“printf”的函数，请参见[@knr]中的7.3节。“printf”函数可以使用一个额外的参数来决定将输出写入哪个设备(帧缓冲区或串行)。

最后一项建议是创建某种方式来区分日志消息的严重性，例如，将消息放在“DEBUG”、“INFO”或“ERROR”的前面。

## Further Reading
- The book "Serial programming" (available on WikiBooks) has a great section on programming the serial port,
  <http://en.wikibooks.org/wiki/Serial_Programming/8250_UART_Programming#UART_Registers>
- The OSDev wiki has a page with a lot of information about the serial ports,
  <http://wiki.osdev.org/Serial_ports>
