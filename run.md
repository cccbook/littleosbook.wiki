# 編譯執行

```
root@localhost:~/test# git clone https://github.com/littleosbook/aenix.git
Cloning into 'aenix'...
remote: Enumerating objects: 1945, done.
remote: Total 1945 (delta 0), reused 0 (delta 0), pack-reused 1945
Receiving objects: 100% (1945/1945), 2.27 MiB | 3.97 MiB/s, done.
Resolving deltas: 100% (1341/1341), done.
root@localhost:~/test# ls
aenix
root@localhost:~/test# cd aenix
root@localhost:~/test/aenix# ls
doc  README.md  src  tools
root@localhost:~/test/aenix# cd src
root@localhost:~/test/aenix/src# ls
apps  create_iso.sh  kernel  libc  Makefile  mkfs.c  rdaefs.c  run_bochs.sh
root@localhost:~/test/aenix/src# make
-> Building kernel
./c_to_nasm.sh constants.inc
nasm -f elf loader.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c kmain.c -o kmain.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c fb.c -o fb.o
./c_to_nasm.sh constants.inc
nasm -f elf io.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c gdt.c -o gdt.o
./c_to_nasm.sh constants.inc
nasm -f elf gdt_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c pic.c -o pic.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c idt.c -o idt.o
./c_to_nasm.sh constants.inc
nasm -f elf idt_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c interrupt.c -o interrupt.o
./c_to_nasm.sh constants.inc
nasm -f elf interrupt_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c keyboard.c -o keyboard.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c pit.c -o pit.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c stdio.c -o stdio.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c string.c -o string.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c paging.c -o paging.o
./c_to_nasm.sh constants.inc
nasm -f elf paging_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c kmalloc.c -o kmalloc.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c module.c -o module.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c serial.c -o serial.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c log.c -o log.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c aefs.c -o aefs.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c process.c -o process.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c page_frame_allocator.c -o page_frame_allocator.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c mem.c -o mem.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c math.c -o math.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c tss.c -o tss.o
./c_to_nasm.sh constants.inc
nasm -f elf tss_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c syscall.c -o syscall.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c scheduler.c -o scheduler.o
./c_to_nasm.sh constants.inc
nasm -f elf scheduler_asm.s
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c vfs.c -o vfs.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c devfs.c -o devfs.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -fomit-frame-pointer -Wno-unused-function -c vnode.c -o vnode.o
ld -T link.ld -melf_i386 loader.o kmain.o fb.o io.o gdt.o gdt_asm.o pic.o idt.o idt_asm.o interrupt.o interrupt_asm.o keyboard.o pit.o stdio.o string.o paging.o paging_asm.o kmalloc.o module.o serial.o log.o aefs.o process.o page_frame_allocator.o mem.o math.o tss.o tss_asm.o syscall.o scheduler.o scheduler_asm.o vfs.o devfs.o vnode.o -o kernel.elf
ld: warning: dot moved backwards before `.text.__x86.get_pc_thunk.ax'
ld: warning: dot moved backwards before `.text.__x86.get_pc_thunk.ax'
ld: warning: dot moved backwards before `.text.__x86.get_pc_thunk.ax'

-> Building libc
nasm -f elf unistd.s -o unistd.o
nasm -f elf start.s -o start.o
gcc -m32 -nostdlib -nostdinc -fno-builtin -fno-stack-protector -nostartfiles -nodefaultlibs -Wall -Wextra -Werror -Wno-unused-function -c string.c -o string.o
ar rcs libc.a unistd.o start.o string.o

gcc -Wall -Wextra -Werror -m32 mkfs.c -o mkfs
mkfs.c:1:10: fatal error: sys/types.h: No such file or directory
 #include <sys/types.h>
          ^~~~~~~~~~~~~
compilation terminated.
Makefile:38: recipe for target 'mkfs' failed
make: *** [mkfs] Error 1
root@localhost:~/test/aenix/src# ^C
root@localhost:~/test/aenix/src# find /usr/include -name types.h
/usr/include/x86_64-linux-gnu/asm/types.h
/usr/include/x86_64-linux-gnu/bits/types.h
/usr/include/x86_64-linux-gnu/sys/types.h
/usr/include/rpc/types.h
/usr/include/c++/7/parallel/types.h
/usr/include/asm-generic/types.h
/usr/include/linux/types.h
/usr/include/linux/sched/types.h
/usr/include/linux/iio/types.h
```