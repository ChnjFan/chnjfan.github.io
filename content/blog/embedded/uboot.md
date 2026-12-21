---
title: "使用 U-Boot 启动 QEMU 中的嵌入式 Linux"
date: 2026-12-21T00:00:00+08:00
slug: "uboot"
description: "在 QEMU 中编译并运行 U-Boot，通过 TFTP 加载内核和 BusyBox 根文件系统，使用 booti 命令启动 Linux。"
tags: ["embedded"]
---

[在 Ubuntu 中搭建 QEMU 嵌入式 Linux 调试环境](/p/qemu)里，我们用 QEMU 的 `-kernel` 和 `-initrd` 参数直接启动了内核。这种方式跳过了 Bootloader，适合快速验证内核，但和真实开发板的启动流程差别比较大。

这篇文章在同样的内核和 BusyBox 根文件系统基础上，编译 U-Boot，让 U-Boot 通过 TFTP 从主机加载内核和 initramfs，再用 `booti` 启动 Linux。

---

## 从直接启动到 U-Boot 启动

上一篇里，QEMU 通过 `-kernel` 和 `-initrd` 自己把内核、设备树和 initramfs 放进内存，然后直接跳到内核入口。整条链路是：

```text
QEMU（加载 kernel + initrd + DTB）
	│
	▼
Linux kernel
	│
	▼
  /init
```

这个流程里没有 Bootloader，QEMU 同时扮演了硬件和固件加载器的角色。验证内核和根文件系统时这样很方便，但真实开发板上电后先运行的是 Bootloader，由它初始化硬件、决定从哪里加载内核，再把启动参数和设备树交给内核。

改用 U-Boot 后，QEMU 只负责把 `u-boot.bin` 加载到虚拟 flash 的起始地址运行，后面的工作由 U-Boot 完成：

```text
QEMU（加载 u-boot.bin）
		│
		▼
U-Boot（加载 Image、rootfs 和 DTB）
		│
		▼
	Linux kernel
		│
		▼
	  /init
```

具体来说，U-Boot 在这个流程里做三件事：

1. 初始化串口、网卡等设备，探测内存，提供命令行交互；
2. 从网络（本文用 TFTP）把内核镜像 `Image` 和 initramfs 下载到内存；
3. 设置 `bootargs` 等内核启动参数，用 `booti` 命令把内核地址、initrd 地址和大小、设备树地址交给 Linux，然后跳转到内核入口。

设备树仍然由 QEMU 的 `virt` 生成，放在内存起始位置。U-Boot 启动后会接管这份设备树，最后通过 `fdtcontroladdr` 传给内核，所以内核看到的硬件描述和直接启动时是一样的。


## 编译 U-Boot

以 U-Boot 2024.10 为例，源码和内核一样放在用户主目录下：

```bash
cd ~
git clone --depth 1 --branch v2024.10 https://github.com/u-boot/u-boot.git
cd u-boot
```

先用 `qemu_arm64_defconfig` 生成面向 QEMU 64 位 ARM 虚拟机的默认配置：

```bash
make qemu_arm64_defconfig
```

这个配置已经包含了 QEMU `virt` 机器需要的 PL011 串口、PCI 控制器和 E1000 网卡等驱动，不需要再修改。接下来指定交叉编译器编译：

```bash
make CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)
```

编译完成后，源码根目录下会生成 `u-boot.bin`：

```bash
ls -lh u-boot.bin
```

## 准备 TFTP 文件和启动 QEMU

U-Boot 需要从某个地方拿到内核和 initramfs。这里用 QEMU 用户态网络自带的 TFTP 服务，把主机上的文件传给 U-Boot，省去制作磁盘镜像的步骤。

先在主机上建一个 TFTP 目录，把前面编译好的内核和根文件系统复制进去：

```bash
mkdir -p ~/tftp
cp ~/qemu-linux/arch/arm64/boot/Image ~/tftp/
cp ~/rootfs.cpio.gz ~/tftp/
```

然后启动 QEMU，用 `-bios` 加载 U-Boot：

```bash
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a53 \
  -smp 1 \
  -m 512M \
  -bios ~/u-boot/u-boot.bin \
  -netdev user,id=net0,tftp=$HOME/tftp \
  -device e1000,netdev=net0 \
  -nographic
```

各参数的作用：

| 参数 | 作用 |
| --- | --- |
| `-machine virt` | QEMU 提供的通用 ARM 虚拟机 |
| `-cpu cortex-a53` | 模拟 64 位 ARM 处理器 |
| `-smp 1` | 使用单个 CPU 核心 |
| `-m 512M` | 分配给虚拟机的内存大小 |
| `-bios .../u-boot.bin` | 把 U-Boot 作为固件加载到虚拟 flash 的起始地址执行 |
| `-netdev user,id=net0,tftp=$HOME/tftp` | 启用 QEMU 用户态网络，并把 `~/tftp` 作为内置 TFTP 服务的根目录 |
| `-device e1000,netdev=net0` | 添加一块 E1000 虚拟网卡 |
| `-nographic` | 把串口输出直接接到当前终端 |

启动后终端会输出 U-Boot 日志，其中 `Net:` 一行应该能看到 `e1000#0`。出现 `Hit any key to stop autoboot` 时按回车，就会进入 U-Boot 命令行：

```text
Hit any key to stop autoboot:  0
=>
```

## 在 U-Boot 中加载并启动内核

QEMU 用户态网络里，主机（TFTP 服务器）的地址是 `10.0.2.2`，虚拟机可以先用 `10.0.2.15`。在 U-Boot 命令行里配置好地址：

```text
=> setenv ipaddr 10.0.2.15
=> setenv netmask 255.255.255.0
=> setenv serverip 10.0.2.2
```

然后下载内核镜像，U-Boot 会把它放到 `${kernel_addr_r}` 指向的内存地址：

```text
=> tftp ${kernel_addr_r} Image
```

看到 `Bytes transferred = ...` 之类的输出，说明下载成功。接着下载根文件系统：

```text
=> tftp ${ramdisk_addr_r} rootfs.cpio.gz
```

`kernel_addr_r` 和 `ramdisk_addr_r` 是 `qemu_arm64_defconfig` 默认环境里定义好的加载地址，不需要自己指定。设置内核命令行参数，再用 `booti` 启动：

```text
=> setenv bootargs console=ttyAMA0 nokaslr
=> booti ${kernel_addr_r} ${ramdisk_addr_r}:${filesize} ${fdtcontroladdr}
```

`booti` 的三个参数依次是内核地址、initrd 地址和大小、设备树地址：

- `${kernel_addr_r}` 是刚加载的 `Image` 的地址；
- `${ramdisk_addr_r}:${filesize}` 指定 initramfs 的地址和大小，`${filesize}` 是最近一次 `tftp` 下载的文件大小，所以要在下载完 `rootfs.cpio.gz` 后立刻使用；
- `${fdtcontroladdr}` 是 U-Boot 当前使用的设备树地址，包含 QEMU 生成的硬件信息。

前面的 `bootargs` 里，`console=ttyAMA0` 让内核日志和 shell 输出到 PL011 串口，`nokaslr` 关闭内核地址随机化，和前面启动 QEMU 时保持一致。

执行后内核开始启动，终端会输出内核日志，最后进入 BusyBox 的 shell：

```text
Starting kernel ...
...
Welcome to QEMU embedded Linux
Type 'exit' to stop the shell.
/ #
```

到这里，Linux 已经通过 U-Boot 启动完成。
