本章从硬件启动链讲到 Void 的 runit 三阶段与 rc 文件，涉及到 Void Linux 文档中 [**3.6.** rc.conf, rc.local and rc.shutdown](https://docs.voidlinux.org/config/rc-files.html) 部分，并围绕 Void 默认安装进行叙述。难度较高，尤其在硬件阶段，然而略去该部分并不严重影响到主线推进，各位读者量力而行。

---

硬件准备就绪后，一个系统如何从“只有内核”的状态逐步被设置成“用户可用”的状态，这个过程很大程度上是由发行版决定的，但实际上主流的工具链并不多且互不干涉，因此很大程度上也可以说由“启动工具”（即 init ）决定，它们是： `systemd` 、 `runit` 、 `SysVinit` 。这个系列讲 Void Linux ，仅就它使用的 `runit` 进行说明。当然，这一切还是要从最根本的硬件说起——主板。

> 本章对于硬件上的讲解仅限**最浅显**的层次，作为粗略、形象化的介绍。目标是让读者对于启动这个概念有一个最起码的完整路径，因此故意避免使用严谨但无法一眼理解的专业词汇。
> 
> 本文默认系统为 x86_64。

# 硬件阶段

## 主板通电：盘古开天地

在 x86 架构中，通电后，CPU 复位，从物理地址 `0xFFFFFFF0`（即 4GB 空间的末尾 16 字节）开始取指。这个地址是由硬件固定的，指向（姑且这么理解）**SPI Flash 芯片**（通常 8MB～32MB），里面烧录着**固件**——传统上叫 BIOS，现代系统则多为 UEFI 固件。

> **传统 BIOS** 现代设备基本不再使用，此处不进行讨论。

固件接管 CPU 后，任务是把一个只有基本功能的裸机，初始化到足以运行操作系统加载器的状态。在很多平台上 UEFI 将这个过程划分为几个严格有序的阶段：

1. **SEC（安全阶段）**：此时内存尚未初始化，CPU 只能使用缓存作为临时 RAM。这一阶段的代码极少，核心是建立最初步的信任根，确认 CPU、芯片组和主板的基本状态。
2. **PEI（EFI 前初始化）**：**内存（RAM）被正式初始化**，同时芯片组和主板的关键通路也被打通。只有内存可用之后，后续才能把更大的固件模块和驱动加载进来。
3. **DXE（驱动执行环境）**：大量的 UEFI 驱动被加载，完成对存储控制器、USB、网络、显示等硬件的初始化。提供块设备、分区和 FAT 文件系统协议，足以读取 ESP 并加载 EFI 应用
4. **BDS（启动设备选择）**：固件按照预设的启动顺序，扫描可启动设备。对于 UEFI 系统，它会查找各分区上的 **EFI 系统分区（ESP）**，寻找 `.efi` 格式的程序

> BDS 的扫描主要通过读取 SPI Flash 的“非易失性变量存储”（NVRAM）区域，得到启动项 `Boot####` 列表和启动项优先级顺序 `BootOrder` 。每个启动项指向设备路径和 `.efi` 文件（如 `分区/EFI/void_grub/grub64.efi`）；没有有效项时通常回退到 ESP 分区上的 `/EFI/BOOT/BOOTX64.EFI` ，如果连这个都没有可能报错或者不显示该启动项了。
> 
> 另见第二章中关于 ESP 分区的内容。

## Bootloader：内核，启动！

这个 `.efi` 的内容就由发行版决定了。通常里面放的是引导程序，比如 GRUB。GRUB 启动后加载需要的模块（一般在 `/boot/grub/x86_64-efi/`），然后读配置文件 `/boot/grub/grub.cfg`。按照配置把内核 `vmlinuz` 和 initramfs 加载到内存，再把控制权交给内核。总之就是启动内核，具体过程由发行版决定。

> Void 安装器默认不单独为 `/boot/` 分区（当然发行版本身没有要求这一点，单独为其分区也不失为一种可行路径），下文的讨论也不会涉及 Secure Boot、LUKS/加密根、ZFS 等复杂场景。

看起来比较复杂，但目标很明确：将内核顺利加载到内存中去。内核文件是 `/boot/vmlinuz-版本` ，很明显它并不在独立分区的 `/boot/efi/` 中，而是作为根分区下的目录 `/boot/` 里。于是有一个问题：平时安装软件和驱动都放在根文件夹下，尚未读取根分区就无法加载其中的驱动，而没有驱动又怎么读取根文件夹、加载内核呢？于是这个 `efi` 程序就不得不自己带着驱动了——当然这个驱动并不需要完整的功能，只要能读 `/boot/` 里的文件即可。

现在引导程序已经成功在内存里塞进了 Linux 内核，但是 Void 没有在内核中构建很多文件系统，一些相当重要的模块也没有构建进去，而且刚刚加载内核的 `efi` 程序里也没有完整的驱动，于是需要另外提供它们：initramfs ，引导程序会像内核一样将它也搬进内存里。

> **initramfs（Initial RAM Filesystem）** 是内核启动早期使用的一个内存中的**临时根文件系统**（本质上是 cpio 归档，被内核解压成最早的内存根）。它让内核在**根分区还没挂载时**，先有一个**最小用户空间**。这个用户空间里的 init 和工具会加载**挂根分区所需的模块**，挂上真正的根分区后再将根目录通过 `switch_root` 切换过去。

难道不能把驱动直接塞进内核里吗——有的，比如树莓派 Raspberry Pi OS 默认就是这么干的（默认不使用 initramfs ，除非遇到加密的根分区等复杂情况），但 Void 没有这么做。【树莓派仅作为对比举例，并注意时效性】

> 之所以 Void 安装器**在安装时**约定把 ESP 分区挂载到 `/boot/efi/`，只是为了在此时将引导文件放进去。技术上，在安装完成后，移动挂载位置、甚至不再挂载这个分区都是可以的，但总可能会遇到更新引导相关程序等后果严重的麻烦事——况且完全没有乱来的必要，所以除非明确知道自己在做什么，否则不建议改动默认的 `/boot/efi` 挂载。

当然，没有谁规定 `.efi` 必须是引导程序。也可以把内核本身塞进 EFI 程序直接启动（事实上是内核镜像本身包含 EFI stub，可作为 EFI 应用直接启动，叫作 EFISTUB ），跳过 GRUB。这样启动链更短，然而配置也未必更精简，通用发行版一般不会这么做。（doge：理论上你自己手搓固件让 EFI 程序根据你的旨意干点奇怪勾当的也行，不过那就和启动 Linux 没什么关系了）

# 软件阶段：Runit

系统引导时，内核会创建**第一个用户空间进程**，其 PID （进程 ID）固定为 1。内核会尝试执行默认的 `/sbin/init` （或者根据内核启动参数执行程序）。在 Void 中，这个文件是指向 `/sbin/runit-init` 的软链接。它启动后如果发现自己的 PID 是 1 ，则立刻将自身替换（`exec`）为 `runit` 程序。（其它情况见 runit-init(8) ）

`runit` 的核心设计思想是将系统的启动、运行和关闭清晰地划分为**三个连续的阶段（Stage）**。这种简洁的架构使其成为传统 SysVinit 和 systemd 之外的一种轻量级替代方案。相关内容在 runit(8) 讲得很详细，这里仅少量补充。

## Stage 1：初始化

在这个阶段，`runit` 会执行 `/etc/runit/1` 脚本，并**等待其运行结束**。这个脚本通常负责挂载文件系统、设置主机名、初始化设备节点等基础工作——以及“Welcome to Void!”

主要的初始化逻辑被分散到 `/etc/runit/core-services/` 里，脚本会依次执行它们。Void 在这个目录放了一些极其基础的初始化脚本，在我的系统中包含了以下文件：

```text
00-pseudofs.sh        # 挂载伪文件系统（运行时目录）
01-static-devnodes.sh # 准备静态设备节点
02-kmods.sh           # 加载额外内核模块
02-udev.sh            # 启动 udev 守护进程，触发初始的设备发现流程
03-console-setup.sh   # 配置字体、键盘与硬件时钟
03-filesystems.sh     # 存储激活与文件系统挂载
04-swap.sh            # 初始化交换空间
05-misc.sh            # 杂项系统初始化
08-sysctl.sh          # 应用内核参数
10-runit-control.sh   # 准备 runit 控制接口
97-dmesg.sh           # 保存内核环形缓冲区日志
98-sbin-merge.sh      # usr/sbin 合并处理，处理 usrmerge 布局
99-cleanup.sh         # 最终清理与状态文件准备
```

## Stage 2：正常运行的主要阶段，服务运行与监管

在这个阶段，`runit` 会执行 `/etc/runit/2` 脚本，并且在崩溃时尝试重新启动。

这里就是上一章的内容了，它启动 `runsvdir`，并由 `runsv` 监督服务，尽可能让系统持续运行。

## Stage 3：系统关闭与重启

在系统关机或重启时，有序地停止所有服务，并完成最终的清理工作。

在这个阶段，`runit` 会终止 stage 2 的脚本，并执行 `/etc/runit/3` ，然后判断并执行应该关机还是重启。

# rc 配置文件

Void 提供三个 rc 文件：

1. `/etc/rc.conf` 由 Stage 1 和 3 在**系统配置前** `source` ，用于提供启动脚本使用的配置变量；
2. `/etc/rc.local` 由 Stage 2 在**服务监督启动前** `source` ；
3. `/etc/rc.shutdown` 由 Stage 3 在**停止服务前** `source` 。

rc 在各个对应的 stage 中**先于 `runit` 的其它命令被 `source`** 。

> `source` 是 shell 内建命令（POSIX `sh` 标准写法是 `.`），用于在当前 shell 进程中读取并执行脚本，使脚本中的变量、函数等修改直接对当前 shell 生效；注意 `source` 并非所有 `sh`（如 dash）都支持，跨 POSIX `sh` 请用 `.`。

要注意， `rc.conf` 被期望是一个**配置文件（configuration file）**，里面存放 `variable="value"` 形式的变量赋值，用于控制各项系统服务的开关和参数。虽然 `rc.conf` 的语法必须是合法的 Shell 语法，以便被 `rc` 脚本 `source` 进来读取变量，但它的设计目的**是“被读取”，而非“被执行”**。因此它的后缀被约定为 `.conf` ——将一个纯配置文件命名为 `.sh` 会严重误导使用者，让人误以为它是一个可以独立运行的命令脚本。

> `/etc/` 下的不带后缀是一种普遍的历史习惯。在 Linux 中后缀只起到对人的提示和工具识别，并不实际决定任何事。

Void 文档中比较有用的是关于 Windows 双系统的部分：

> [**HARDWARECLOCK**](https://docs.voidlinux.org/config/rc-files.html#hardwareclock)
>
> Specifies whether the hardware clock is set to UTC or local time.
>
> By default this is set to `utc`. However, Windows sets the hardware clock to local time, so if you are dual-booting with Windows, you need to either configure Windows to use UTC, or set this variable to `localtime`.
>
> For further details, refer to [hwclock(8)](https://man.voidlinux.org/hwclock.8).

在 Windows 侧修改则稍显麻烦（只用改一侧即可）：打开注册表编辑器，导航到 `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation`，新建一个名为 `RealTimeIsUniversal` 的 **DWORD (32位) 值**，并将其数值数据设置为 **`1`**，然后重启 Windows。不论是便携性还是稳定性考虑，**一般推荐在 Linux 侧改动**。

注意不要在 rc 文件中配置环境变量，不要指望里面的变量被传递到 stage 脚本外任何地方，不管是服务还是 Shell ，因为在 stage 2 中启动服务监督程序的代码是：

```sh
exec env - PATH=$PATH \
    runsvdir -P /run/runit/runsvdir/current 'log: ....................'
```

它将环境重置为只有 `$PATH` 了，通常对于登录会话而言，真正开始有意义的环境变量是从 `/etc/environment` 开始的。要设置服务的环境变量，老实在服务的 `conf` 里面改。相关内容详见 间章 4-5 对于环境变量的详细描述。