---
title: "在 Ubuntu 中搭建 QEMU 嵌入式 Linux 调试环境"
date: 2026-12-16T00:00:00+08:00
slug: "qemu"
description: "记录在 Ubuntu 下使用 QEMU 搭建嵌入式 Linux 运行环境的过程，包括编译内核、用 BusyBox 制作根文件系统并启动系统。"
tags: ["embedded"]
---

刚开始学 Linux 嵌入式开发的同学，手上可能还没有开发板，或者想先从仿真环境入手。

这篇文章从安装 QEMU 和交叉工具链开始，通过手动编译 Linux 内核，用 BusyBox 制作根文件系统，最后在 QEMU 里把系统跑起来。

本文不涉及 U-Boot 移植和真实开发板的差异。

---

## 准备 Ubuntu 调试环境

我本地的系统是 Ubuntu 24.04。较新的版本里 `qemu` 包已经被移除了，这次做 aarch64 内核仿真，直接装 ARM 系统仿真和相关工具：

```bash
sudo apt update
sudo apt install qemu-system-arm qemu-utils
```

装好后确认 QEMU 版本和虚拟机类型：

```bash
qemu-system-aarch64 --version
qemu-system-aarch64 -machine help | grep '^virt'
```

x86 主机上编译、调试 ARM64 程序，还需要交叉编译工具和多架构的 GDB：

```bash
sudo apt install gcc-aarch64-linux-gnu gdb-multiarch
```

编译内核和 BusyBox 还依赖一些主机工具和开发库：

```bash
sudo apt install build-essential bison flex libncurses-dev libssl-dev \
  libelf-dev bc cpio wget xz-utils python3
```

`bison` 和 `flex` 用来解析内核和 BusyBox 的源码，`libncurses-dev` 给 `menuconfig` 提供界面，`libssl-dev`、`libelf-dev` 与内核构建和签名有关，`cpio` 用来打包 initramfs，`wget` 和 `xz-utils` 负责下载和解压源码。

检查这几个工具的版本：

```bash
qemu-system-aarch64 --version
gdb-multiarch --version
aarch64-linux-gnu-gcc --version
```

成功安装后交叉编译一个最简单的程序，确认工具链能生成 AArch64 可执行文件：

```bash
cat > hello.c <<'EOF'
#include <stdio.h>

int main(void)
{
    puts("hello aarch64");
    return 0;
}
EOF

aarch64-linux-gnu-gcc -static hello.c -o hello
file hello
```

`file` 的输出里应该能看到 `ELF 64-bit LSB executable, ARM aarch64` 和 `statically linked`。有这两项，环境就准备好了。


## 编译 Linux 内核

QEMU 负责模拟硬件，内核还是要我们自己编译。这里的源码和编译产物都放在 `~/qemu-linux`，内核使用 6.12 LTS。

```bash
git clone https://mirrors.tuna.tsinghua.edu.cn/git/linux.git ~/qemu-linux
cd ~/qemu-linux
git checkout v6.12
```

生成 arm64 默认配置的 `.config`：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
```

arm64 默认配置已经打开了调试信息，同时也开了 `CONFIG_DEBUG_INFO_REDUCED`，会减少结构体类型的调试信息。

如果后面想在 GDB 里看到完整的结构体成员，就需要进配置界面改一下：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig
```

进入 `Kernel hacking` → `Compile-time checks and compiler options`，确认 `Debug information` 选择的是 `Rely on the toolchain's implicit default DWARF version`，并取消 `Reduce debugging information`。

保存退出后检查配置：

```bash
grep -E '^CONFIG_DEBUG_INFO(=|_)' .config
```

应该能看到 `CONFIG_DEBUG_INFO=y` 和 `CONFIG_DEBUG_INFO_DWARF_TOOLCHAIN_DEFAULT=y`，并且没有 `CONFIG_DEBUG_INFO_REDUCED=y`。

确认无误后开始编译：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

第一次编译需要几分钟，完成后主要得到两个文件：

| 文件 | 用途 |
| --- | --- |
| `arch/arm64/boot/Image` | 内核原始镜像，启动 QEMU 时通过 `-kernel` 加载 |
| `vmlinux` | 带符号表和调试信息的 ELF 文件，供 GDB 加载 |

用 `file` 确认产物：

```bash
file arch/arm64/boot/Image vmlinux
```

`Image` 的输出里应该能看到 `Linux kernel ARM64 boot executable`，`vmlinux` 里应该有 `with debug_info, not stripped`。因为带着调试信息，`vmlinux` 会比 `Image` 大很多，这个文件要保留下来。

另外，arm64 默认配置开启了 KASLR（`CONFIG_RANDOMIZE_BASE=y`），内核启动时的加载地址会被随机化，和 `vmlinux` 里的符号地址对不上。后面启动 QEMU 时会在命令行加上 `nokaslr`，现在不用改内核配置。


## 用 BusyBox 制作根文件系统

内核跑完初始化、加载完驱动后，会启动第一个用户空间进程（PID 1），由它挂载文件系统、启动 shell 并管理后续程序。这个进程要从根文件系统里加载：内核会依次尝试 `/init`、`/sbin/init` 等路径，找不到就直接停止启动：

```text
Kernel panic - not syncing: No working init found. Try passing init= option to kernel.
```

日常交互要用的 shell、`ls`、`cat` 等命令，`/proc`、`/sys`、`/dev` 这些挂载点，以及 `console` 等设备节点，也都放在根文件系统里。没有根文件系统，内核就算启动完成，也进不了能操作的环境。

嵌入式设备通常不需要完整的 Linux 发行版。BusyBox 把 shell 和几百个常用命令集成到一个可执行文件里，通过符号链接提供 `sh`、`ls`、`mount` 等命令，体积只有几百 KB。

我们把 BusyBox、`/init` 脚本和必要的目录结构打包成 initramfs（gzip 压缩的 cpio 归档），启动 QEMU 时通过 `-initrd` 交给内核。内核把它解压后直接作为内存中的根文件系统，不需要再制作 ext4 之类的磁盘镜像。

以 BusyBox 1.36.1 为例，源码放在主目录下，和内核源码分开：

```bash
cd ~
wget https://busybox.net/downloads/busybox-1.36.1.tar.bz2
tar -xjf busybox-1.36.1.tar.bz2
cd busybox-1.36.1
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig
```

进入 `Settings`，勾选 `Build static binary (no shared libs)`。根文件系统里没有放 glibc 这类动态库，静态链接之后 BusyBox 才能直接运行。

Ubuntu 24.04 的内核头文件已经移除了 CBQ 的相关定义，但 BusyBox 的 `networking/tc.c` 里还保留着 CBQ 解析代码。可以在 BusyBox 的 `Settings` → `Networking Utilities` 中取消勾选 `tc`。

编译并安装到临时根目录：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- CONFIG_PREFIX=$HOME/rootfs install
```

确认生成的 busybox 是 AArch64 静态程序：

```bash
file $HOME/rootfs/bin/busybox
```

输出中应包含 `ELF 64-bit LSB executable, ARM aarch64` 和 `statically linked`。

BusyBox 的 install 目标会创建 `bin`、`sbin`、`usr` 等目录，还需要补上内核和 shell 会用到的挂载点：

```bash
mkdir -p $HOME/rootfs/{dev,proc,sys,tmp,etc,root,home,mnt,var}
sudo mknod -m 600 $HOME/rootfs/dev/console c 5 1
sudo mknod -m 666 $HOME/rootfs/dev/null c 1 3
```

创建 `/dev/console` 是为了让内核在执行 `/init` 之前能打开控制台；没有它，交互 shell 的输入输出可能看不到。

内核把 initramfs 解压成根文件系统后，会寻找并执行 `/init`。这里写一个最简单的 init 脚本，挂载几个虚拟文件系统后启动 shell：

```bash
cat > $HOME/rootfs/init <<'EOF'
#!/bin/sh

mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev 2>/dev/null

echo "Welcome to QEMU embedded Linux"
echo "Type 'exit' to stop the shell."
exec /bin/sh
EOF
chmod +x $HOME/rootfs/init
```

这里的 `/init` 是内核启动的第一个用户进程（PID 1），`exec /bin/sh` 让 BusyBox 的 shell 接管交互。在 shell 里输入 `exit` 后 PID 1 退出，内核停止运行，QEMU 也会退出。脚本开头的 `#!/bin/sh` 依赖 BusyBox 安装生成的 `/bin/sh` 符号链接。

进入根文件系统目录，用 `cpio` 按 `newc` 格式打包并 gzip 压缩：

```bash
cd $HOME/rootfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > $HOME/rootfs.cpio.gz
```

如果提示无法读取 `dev/console` 等设备节点，可以在命令前加 `sudo`，并把命令中的 `$HOME` 换成实际路径。

查看归档大小：

```bash
ls -lh $HOME/rootfs.cpio.gz
```

生成的文件通常小于 2MB。


## 启动 QEMU

把内核镜像和根文件系统一起交给 QEMU，先确认系统能正常启动到 shell：

```bash
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a53 \
  -smp 1 \
  -m 512M \
  -kernel $HOME/qemu-linux/arch/arm64/boot/Image \
  -initrd $HOME/rootfs.cpio.gz \
  -append "console=ttyAMA0 nokaslr" \
  -nographic
```

各参数的作用：

| 参数 | 作用 |
| --- | --- |
| `-machine virt` | QEMU 提供的通用 ARM 虚拟机，包含虚拟 CPU、内存和 PL011 串口等设备 |
| `-cpu cortex-a53` | 模拟 Cortex-A53 处理器 |
| `-smp 1` | 使用单核，方便后面连接 GDB 时跟踪 |
| `-m 512M` | 分配给虚拟机的内存大小 |
| `-kernel .../Image` | 加载编译的内核镜像 |
| `-initrd .../rootfs.cpio.gz` | 把 BusyBox 根文件系统作为 initramfs 传给内核 |
| `-append "console=ttyAMA0 nokaslr"` | 内核命令行：串口输出到 PL011，并关闭 KASLR |
| `-nographic` | 不打开图形窗口，把串口输出直接接到当前终端 |

启动后终端会先输出内核日志，然后看到 init 脚本打印的欢迎信息和 shell 提示符：

```text
...
Welcome to QEMU embedded Linux
Type 'exit' to stop the shell.
/ #
```

在 shell 里执行 `uname -m` 和 `uname -r`，确认运行的是 AArch64 架构的 6.12 内核：

```text
/ # uname -m
aarch64
/ # uname -r
6.12.0
```

要退出 QEMU，先按 `Ctrl-a`，再按 `x`。

如果启动时出现 `Kernel panic - not syncing: No working init found`，说明内核没有找到 `/init`。先检查 `-initrd` 路径是否正确、`rootfs.cpio.gz` 是否已经打包，以及 rootfs 里的 `/init` 是否可执行。如果完全没有串口输出，先检查 `-kernel` 路径和 `console=ttyAMA0` 参数。

到这里，QEMU 中的嵌入式 Linux 已经能够正常启动。
