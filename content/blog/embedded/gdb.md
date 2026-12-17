---
title: "使用 GDB 调试 QEMU 中的嵌入式 Linux 内核"
date: 2026-12-17T00:00:00+08:00
slug: "gdb"
description: "在 QEMU 启动的 ARM64 Linux 环境上，使用 gdb-multiarch 连接 QEMU gdbstub，调试内核并查看调用栈和寄存器。"
tags: ["embedded"]
---

上一篇文章[在 Ubuntu 中搭建 QEMU 嵌入式 Linux 调试环境](/p/qemu)中，我们已经编译好内核和 BusyBox 根文件系统，并能在 QEMU 中启动到 shell。这篇文章接着这个环境，使用 `gdb-multiarch` 连接 QEMU 内置的 gdbstub，演示如何在内核函数处打断点、查看调用栈和寄存器。

---

## QEMU 的调试链路

在开始连接 GDB 之前，我们先弄清楚调试链路中各组件分别负责什么，后面遇到连不上，或者断点不生效之类的问题时更容易定位。

| 角色 | 作用 |
| --- | --- |
| QEMU | 在 Ubuntu 上运行的一个进程，模拟目标机的 CPU、内存和外设，执行加载进去的内核 |
| gdbstub | QEMU 内置的调试服务，监听 TCP 端口，按 GDB Remote Serial Protocol 接收 GDB 的命令 |
| `vmlinux` | 编译内核生成的 ELF 文件，带符号表和调试信息，用来让 GDB 找到函数名、源码行号和变量 |

```text
    +---------------------------------------+
    |              Ubuntu host              |
    |                                       |
    |    +-----------------------------+    |
    |    |        gdb-multiarch        |    |
    |    |    loads vmlinux symbols    |    |
    |    +--------------+--------------+    |
    |                   |                   |
    |            RSP (TCP :1234)            |
    |                   v                   |
    |  +---------------------------------+  |
    |  |           QEMU process          |  |
    |  |                                 |  |
    |  |  +---------------------------+  |  |
    |  |  |    gdbstub (TCP :1234)    |  |  |
    |  |  +-------------+-------------+  |  |
    |  |                |  control CPU   |  |
    |  |                |  access memory |  |
    |  |                |  step/continue |  |
    |  |                v                |  |
    |  |  +---------------------------+  |  |
    |  |  |   Virtual target machine  |  |  |
    |  |  |    CPU / RAM / devices    |  |  |
    |  |  | +-----------------------+ |  |  |
    |  |  | |      Linux kernel     | |  |  |
    |  |  | |        + rootfs       | |  |  |
    |  |  | +-----------------------+ |  |  |
    |  |  +---------------------------+  |  |
    |  |                                 |  |
    |  +---------------------------------+  |
    +---------------------------------------+
```

启动 QEMU 时加上 `-s`（等价于 `-gdb tcp::1234`），gdbstub 就会在 1234 端口等待连接。在 GDB 中执行 `target remote :1234` 后，GDB 连接的是 QEMU 的 gdbstub，而不是 guest 里的 Linux 内核。之后下断点、单步、查看寄存器和内存，都是 GDB 发出 RSP 请求，由 QEMU 读写虚拟 CPU 的状态来完成。


## 启动 QEMU 等待 GDB 连接

在 QEMU 启动命令里加上 `-s -S` 两个参数：

```bash
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a53 \
  -smp 1 \
  -m 512M \
  -kernel $HOME/qemu-linux/arch/arm64/boot/Image \
  -initrd $HOME/rootfs.cpio.gz \
  -append "console=ttyAMA0 nokaslr" \
  -s -S \
  -nographic
```

`-s` 等价于 `-gdb tcp::1234`，QEMU 会在 TCP 1234 端口启动 gdbstub，等待调试器连接。`-S` 让虚拟 CPU 在启动前暂停，内核一条指令都还没执行。如果不加 `-S`，内核会直接跑起来，等 GDB 连上时可能已经错过启动阶段的函数，断点就打不上了。

启动后终端里看不到内核日志，这是正常现象，因为 CPU 还停着。不要关闭这个终端，下一步要在另一个终端里用 GDB 连过来。

如果提示 1234 端口已被占用，可以把 `-s` 换成 `-gdb tcp::1235`，到时候 GDB 也连接 `:1235`。

想退出 QEMU，还是先按 `Ctrl-a`，再按 `x`。


## 使用 GDB 连接 QEMU

另开一个终端，进入内核源码目录，用 `gdb-multiarch` 加载带调试信息的 `vmlinux`：

```bash
cd ~/qemu-linux
gdb-multiarch vmlinux
```

启动后 GDB 会停在 `(gdb)` 提示符。`gdb-multiarch` 读取 `vmlinux` 的 ELF 头后会识别出目标架构是 AArch64，不需要再手动执行 `set architecture`。

接着连接 QEMU 的 gdbstub：

```text
(gdb) target remote :1234
Remote debugging using :1234
...
```

GDB 连接启动的 QEMU 进程，`vmlinux` 只提供符号和调试信息，不会把内核重新下载到目标机里。

连接成功后，可以用两个命令确认目标状态：

```text
(gdb) info registers
(gdb) info threads
```

`info registers` 应该能看到 `x0` 到 `x30`、`sp`、`pc`、`cpsr` 等 AArch64 寄存器；`info threads` 只有一个线程，因为启动 QEMU 时用了 `-smp 1`。看到这些说明 GDB 已经连上，目标正停在启动前的位置。

如果连接时报 `Connection refused`，先检查 QEMU 终端是否还在运行、启动命令里有没有加 `-s`，以及端口是否一致（`-s` 对应 1234，使用 `-gdb tcp::1235` 时这里也要写成 `:1235`）。


## 在内核函数打断点

GDB 连上后，目标还停在启动前的位置。先在内核初始化入口 `start_kernel` 上设置断点：

```text
(gdb) break start_kernel
Breakpoint 1 at 0x...: file init/main.c, line ...
```

然后让 QEMU 开始执行：

```text
(gdb) continue
Continuing.

Breakpoint 1, start_kernel () at init/main.c:...
```

GDB 停在 `start_kernel` 函数开头，说明断点生效了。接下来可以查看这一时刻的内核状态：

```text
(gdb) bt
(gdb) list
(gdb) info registers
```

`bt` 打印调用栈；`list` 显示当前源码周围的代码；`info registers` 查看 AArch64 寄存器的值。启动早期的调用链很短，`bt` 里看不到太多栈帧是正常的。

想看代码怎么一步步执行，可以用 `next` 和 `step`：

- `next` 执行当前行，遇到函数调用时不进入函数内部；
- `step` 单步执行，遇到函数调用时进入被调用的函数。

内核编译时带有优化，源码行和实际指令的对应偶尔会跳一下，单步时看到跳转不用以为目标跑飞了。

查看完后再执行一次 `continue`，内核会继续启动，直到 QEMU 终端打印出 BusyBox 的欢迎信息和 shell 提示符。之后如果想再次暂停目标，回到 GDB 终端按 `Ctrl-C`。


## 调试内核模块

前面的断点都打在 `vmlinux` 里，符号会随内核一起加载。内核模块的代码不在 `vmlinux` 中，而是在加载时才分配内存并注册符号，所以 GDB 需要额外加载模块的 `.ko` 文件，才能按函数名下断点。

内核自带的 GDB 脚本可以自动完成这件事。先确认内核开启了脚本支持：在 `menuconfig` 里进入 `Kernel hacking` → `Compile-time checks and compiler options`，勾选 `Provide GDB scripts for kernel debugging`，保存后生成脚本：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- scripts_gdb
```

完成后内核源码目录下会出现 `vmlinux-gdb.py`。这一步只生成脚本链接，不会重新编译内核。

写一个最简单的可加载模块，放在内核源码目录外面：

```bash
mkdir -p ~/hello_module
cd ~/hello_module
```

创建 `hello_module.c`：

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

static int __init hello_init(void)
{
    pr_info("hello_module loaded\n");
    return 0;
}

static void __exit hello_exit(void)
{
    pr_info("hello_module removed\n");
}

module_init(hello_init);
module_exit(hello_exit);

MODULE_LICENSE("GPL");
```

用内核的构建系统编译，创建 `Makefile`（配方行开头是 Tab，不是空格）：

```makefile
obj-m := hello_module.o
KDIR ?= $(HOME)/qemu-linux

all:
	$(MAKE) -C $(KDIR) M=$(shell pwd) ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- modules

clean:
	$(MAKE) -C $(KDIR) M=$(shell pwd) ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- clean
```

编译模块：

```bash
make
file hello_module.ko
```

`file` 的输出里应该能看到 `ARM aarch64` 和 `with debug_info, not stripped`。模块必须用同一份内核源码和配置编译，否则加载时会因为版本信息不一致被拒绝。

把模块放进根文件系统并重新打包：

```bash
cp ~/hello_module/hello_module.ko ~/rootfs/
cd ~/rootfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ~/rootfs.cpio.gz
```

重新启动 QEMU（带上 `-s -S`），用 `gdb-multiarch vmlinux` 连接，然后执行 `continue`，等 QEMU 终端出现 BusyBox 的 shell 提示符。

回到 GDB 终端按 `Ctrl-C` 暂停目标，加载内核脚本并让它扫描示例模块所在目录：

```text
(gdb) source vmlinux-gdb.py
(gdb) lx-symbols ../hello_module
```

`lx-symbols` 会加载当前已加载模块的符号，并在 `do_init_module` 上设置内部断点，以后有模块加载时会自动把它的 `.ko` 符号加进 GDB。现在还没有模块加载，输出 `no modules found` 是正常的。

`lx-symbols` 可能由于白名单限制，会告警拒绝自动加载：

```text
(gdb) lx-symbols ../hello_module/
loading vmlinux
warning: File "~/qemu-linux/scripts/gdb/vmlinux-gdb.py" auto-loading has been declined by your `auto-load safe-path' set to "$debugdir:$datadir/auto-load".
```

可以手动设置 `auto-load safe-path` 来解决：

```text
set auto-load safe-path ~/qemu-linux/scripts/gdb:$debugdir:$datadir/auto-load
```

给模块的初始化函数设置一个待定断点，再让内核继续执行：

```text
(gdb) break hello_init
Function "hello_init" is not defined.
Make breakpoint pending on future shared library load? (y or [n]) y
Breakpoint ... (hello_init) pending.
(gdb) continue
```

切到 QEMU 终端，在 shell 里加载模块：

```text
/ # insmod hello_module.ko
```

模块加载到 `do_init_module` 时，GDB 会先输出加载模块符号的信息，然后停在 `hello_init`：

```text
loading @0x...: ../hello_module/hello_module.ko
...
Breakpoint ..., hello_init () at .../hello_module.c:...
```

这时就可以像调试内核函数一样查看调用栈、源码和寄存器：

```text
(gdb) bt
(gdb) list
(gdb) info registers
```

执行 `continue` 后模块初始化完成，guest shell 返回。想观察卸载流程，可以在 GDB 里按 `Ctrl-C` 暂停目标，再给退出函数下断点：

```text
(gdb) break hello_exit
(gdb) continue
```

然后在 QEMU 终端执行 `rmmod hello_module`，就会停在 `hello_exit`。

如果 `lx-symbols` 提示 `no module object found for 'hello_module'`，检查传给它的路径是否包含编译好的 `hello_module.ko`。如果 `source vmlinux-gdb.py` 报找不到文件，确认已经开启 `CONFIG_GDB_SCRIPTS` 并执行过 `make scripts_gdb`。

