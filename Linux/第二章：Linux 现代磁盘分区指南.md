这是[《Linux 桌面搭建流程》](https://zhida.zhihu.com/search?content_id=289397120&content_type=Article&match_order=1&q=%E3%80%8ALinux+%E6%A1%8C%E9%9D%A2%E6%90%AD%E5%BB%BA%E6%B5%81%E7%A8%8B%E3%80%8B&zhida_source=entity)专栏的第二章。对应[Void 文档中关于分区的部分](https://link.zhihu.com/?target=https%3A//docs.voidlinux.org/installation/live-images/partitions.html) ，在其基础上做了比较多的经验上的补充。

## 综述

BIOS/MBR 是上古时代的生物非常不适合这个系列，这里就不赘述了，这里直接进入 UEFI。现代 UEFI 系统通常用 GPT 分区表，至少需要两个分区：一个挂载到 `/boot/efi` 的 ESP，一个挂载到 `/` 的根分区。日常使用中，我们通常再把 `/home` 独立出来，这样系统损坏或重装时，用户文件更容易保留。

## 磁盘

首先，**什么是磁盘？** 在 Linux 中，它作为一个硬件设备被放置在 `/dev` 下，比如 `/dev/nvme0n1` 就指向一块磁盘。在现实中，一块磁盘刚到手时，上面什么都没有。要先写**分区表**（一般自带），告诉固件和系统这块盘怎么切；现代用 GPT，旧平台用 MBR。分区表本身不存文件，它只是描述分区布局的元数据。有了分区表后，磁盘就可以被切成若干**分区**，比如 `/dev/nvme0n1p1`、`/dev/nvme0n1p2`——分区是一段连续的扇区范围，是存放文件系统的容器，但本身还不能直接存文件。要让分区能存文件，得在分区里创建**文件系统**，比如 ext4、Btrfs、FAT32；文件系统负责目录结构、权限和空闲空间管理。最后，Linux 不像 Windows 那样给分区分配 C:、D: 盘符，而是把文件系统挂到目录树的某个目录上，这个目录就是**挂载点**。挂载之后，才能通过诸如 `/home`、`/boot/efi` 这样的路径访问分区内容。

我们可以使用 `lsblk -f` 看一眼磁盘、分区、文件系统、使用情况和挂载点。可以看到  `nvme0n1` 这个设备下有6个分区，挂载到了不同地方。后面几行比较有趣： `p4` 是空的一段空间，没有做任何分配， `p5` 没有被挂载（这实际上是 Windows 的系统盘，Windows 关闭后会有残留导致这边无法自动挂载，需要简单修复才行）， `p6` 挂载到了 `/mnt/data` 上。

```text
NAME       FSTYPE FSVER LABEL UUID              FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p1 vfat   FAT32       2513-07D4        468.1M   8%     /boot/efi
├─nvme0n1p2 ext4   1.0         根分区UUID        61.7G    32%    /
├─nvme0n1p3 ext4   1.0         HOME 分区 UUID    40.4G    60%    /home
├─nvme0n1p4
├─nvme0n1p5 ntfs               D8D28......AB8F0
└─nvme0n1p6 ntfs         Data  4A121......F2E07 48.9G    89%     /mnt/data
```

需要更细的 UUID 和分区类型信息时用 `blkid`。**这一步是只读的，可以放心执行**；真正要小心的是后面的分区和格式化。

> **注意**：分区和格式化是破坏性操作。动手前确认目标盘不是安装介质、不是移动硬盘、不是 Windows 系统盘；重要数据先备份。NVMe 设备常见 `nvme0n1p1`，不要和整盘 `nvme0n1` 混淆。

## ESP 分区：为什么需要、多大、什么格式

本节为 [2.1.2. Partitioning Notes: UEFI system notes](https://docs.voidlinux.org/installation/live-images/partitions.html#uefi-system-notes) 的阅读提示与补充。

ESP 是 **EFI System Partition** 的缩写，中文常叫 **EFI 系统分区**。EFI 是 Extensible Firmware Interface，可扩展固件接口；UEFI 是它的现代版本。System Partition 就是系统分区。合起来，ESP 是 UEFI 固件用来找引导程序的专用分区。

UEFI 固件（主板上的一小块芯片）会按 UEFI 规范扫描 GPT 磁盘上标记为 ESP 的分区，从里面的 FAT 文件系统加载一个 EFI 可执行文件。这个被固件加载、负责继续启动系统的程序，就是**引导器**。常见引导器有 GRUB、systemd-boot 等。引导器再读取配置、加载内核和 initramfs，最后把控制权交给内核。

> UEFI 规范要求固件支持 FAT12/16/32，并推荐系统分区用 FAT32；Linux 下通常叫 `vfat`。系统启动后通常会自动把 ESP 分区挂载到 `/boot/efi` ，所以在 Linux 中访问这些文件，才会看到 `/boot/efi/EFI/...` 这些东西。

**ESP 大小**取决于内核放在哪、由谁加载。用 GRUB 且内核和 initramfs 放在 `/boot` 时，此时 ESP 只放引导器，200–512 MB 通常够用；除非根分区用了 GRUB 读不了的布局（一般不会碰到这种情况）， `/boot` 就不必独立分区（[Boot partition (optional)](https://docs.voidlinux.org/installation/live-images/partitions.html#boot-partition-optional)）。如果用的是 systemd-boot、UKI，或把内核和快照绑定一起扔进 ESP 时，512 MB–1 GB 会比较合理；当然， systemd-boot 也可以用 XBOOTLDR 把内核放到独立 `/boot`，让 ESP 保持较小。

Void 是前一种情况：`/boot/efi` 里只有几个很小的引导文件，比如 `/boot/efi/EFI/void_grub/grubx64.efi` 通常只有几百 KB。即便双系统时 Windows 启动器会占一些空间（通常几十 MB）， 200 MB 对这类布局通常就足够了；如果以后可能用 UKI 或 systemd-boot（即便不太可能），考虑到不会有什么人缺这几百 MB ，但事后调整极其困难，所以还是**默认推荐 512 MB**。

> **为什么是 512 MB 不是 500 MB ，是有什么精妙的设计吗？** 没有，但是程序员喜欢 512 ，它是 2 的指数倍，程序员都喜欢 2 的指数。

安装系统时会自动创建 ESP、格式化为 FAT32、设置 EFI 标志并挂载到 `/boot/efi` ，除了分配一块地方，其它的事不用手动处理。

这里特别提一下双系统：不要格式化 Windows 的 ESP；关闭 Windows 快速启动；备份 BitLocker 恢复密钥。而且由于 Linux 和 Windows 采取的本地时间风格不同（一个保存本地时间，一个保存国际时间）会导致切换系统时会出现“时差”。

## 根分区与文件系统

根分区不要划得太小。桌面系统加上包管理器缓存、日志、容器、Flatpak、内核和 initramfs，30–50 GB 只是比较稳妥的起点；如果 `/home` 独立，根分区可以按软件规模调整，但非常不建议压到 20 GB 以下。**个人建议作为 PC 使用时给 `/` 划分 100 GB ，再让 `/home` 吃掉剩下的空间。**

文件系统按取舍选，没有银弹。下面是一些常见的：

1. ext4 是 Linux 的万能老黄牛，没有花里胡哨的 CoW，胜在稳定、断电恢复经验成熟，是大量服务器和 Android 底层的基石；它本身不提供文件系统级快照，需要快照时通常借助 LVM、Btrfs 或 ZFS。
2. Btrfs 特性多，单盘和 RAID1/RAID10 场景很实用，快照、子卷、压缩都有吸引力；但它长期因 RAID5/6 的 write hole 问题被标记为不适合重要数据，较新内核有所改善，但重要数据场景下 RAID1/RAID10 仍是更稳妥的选择。
3. XFS 是 Linux 服务器端的扛把子，极度稳定，吞吐量极高，处理大文件一绝，唯一缺点是“无法缩小容量”。
4. ZFS 是“内存吞噬者”，把所有空间放到一个池子里，可以动态吞入新盘，会尽量占用空闲内存（需要时会还给你）；对大多数桌面用户不是默认首选，但有多盘池化、数据完整性或快照需求，并且愿意接受复杂度时，它仍然是有效选项。

NTFS、exFAT、FAT32 不太适合 Linux 根分区或 `/home` 。NTFS 是 Windows 的绝对王者，兼容性无敌，但 Linux 下不适合做根分区。exFAT 解决了 FAT32 不能存大于 4GB 文件的问题，跨平台方便，但缺乏日志机制，随意拔盘容易损坏。FAT32 主要用于 ESP、老式 BIOS、车载音响、部分树莓派引导分区。（还有一种某些人可能见过——APFS ，但那是苹果专属，Linux 下写支持有限，不作日常根分区）。

> **进阶知识**：ext4 本身不提供文件系统级快照，需要快照时通常借助 LVM、Btrfs 或 ZFS。Btrfs 的 RAID1/RAID10 比 RAID5/6 更稳妥；ZFS 的 ARC 会尽量使用空闲内存，但内存不足时会回收，不是泄漏。

## 独立分区，特别是 `/home`

（[Other partitions](https://docs.voidlinux.org/installation/live-images/partitions.html#other-partitions)）独立分区，顾名思义，在硬盘上把不同空间在“半物理”层次上分割。即便对着某个分区狠狠地神秘操作一番，也很难创伤旁边的分区，对数据的保护有低成本的奇效。

**把 `/home` 独立出来是强烈推荐的。** 如果没有独立 `/home` 分区，重装前往往要把文件拷出来，既麻烦又容易漏。即便不认为会重装系统，分区仍然是良好习惯，毕竟系统出问题时，我们总是希望自己的文件不会受伤。况且独立分区成本极低，何乐而不为呢？

> **稍微专业：Btrfs 子卷** 子卷布局和快照回滚属于进阶用法，这里简要提点。可以用同一分区下的 `@home` 子卷实现类似隔离和快照，不一定要独立分区。**子卷不是分区**，仍然共享同一个 Btrfs 分区的空间；建了子卷不等于自动有独立容量。使用子卷时，fstab 要带 `subvol=@home` 一类选项；只建子卷不写挂载选项，系统不会自动用上。先定布局再分区，不要装完系统后再临时改。

`/etc` 和 `/usr` **不应**作为普通用户的独立分区选项。现代 Linux 中，除 `/boot` 外，启动必需的目录必须位于根分区，或由 initramfs 在早期用户空间中挂载。把 `/etc` 放在独立分区会与 `/etc/fstab` 形成循环依赖：系统还没读 `fstab`，就无法挂载 `/etc` （下一节讲 fstab ）。`/usr` 独立则要求 initramfs 早期挂载，现代发行版通常不推荐普通用户这么做。`/var`、`/tmp`、`/srv` 可以考虑独立分区，但属于更进阶的用法。

> **注意**：`/etc` 独立会形成 fstab 循环依赖；`/usr` 独立需要 initramfs 早期挂载。除非明确知道自己在配置早期挂载并愿意承担维护成本，否则不要独立分区 `/etc` 和 `/usr`。

## `/etc/fstab`：系统如何记住挂载

`/etc/fstab` 是系统启动时读取的挂载配置表。它告诉系统：哪个分区、用什么文件系统类型、挂到哪个挂载点、用什么挂载选项。（`fstab` **仅用于常驻的静态挂载**，经常热插拔的诸如U盘、SD卡这些动态设备归 `udisks2` 管，这里不展开）根分区、ESP、`/home`、swap 都会在这里出现。这个文件可以编辑，具体格式参考 `man fstab` ，这里给一个简单的例子：

```text
UUID=7e64..........7b891a / ext4 defaults 0 1
UUID=251...7D4 /boot/efi vfat defaults 0 2
UUID=ee74b............b27 /home ext4 defaults 0 2
```

大概的格式很明了，第一项是指定设备，第二项指定挂载到哪里，第三项是格式，第四项是标签。可以使用多种方式指定设备，fstab 里推荐用 UUID、LABEL 而非 `/dev/sdX` ，因为盘符会随设备接入顺序变化，UUID 不会。更多信息参考手册。

用 `blkid` 可以查看 UUID（之前提到的 lsblk 也可以）：

```text
/dev/nvme0n1p5: BLOCK_SIZE="512" UUID="D8D2......AB8F0" TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="【UUID】"
```

> Btrfs 根分区还要加 `subvol=@` 等选项。某些文件管理器需要添加 `x-gvfs-show` 标签才会将分区显示在界面中。这些只能自行摸索了。

安装系统时通常会自动生成 fstab，但是一般只包含跟分区、 `/home` 分区以及 `/boot/efi` 。如果有其它分区或者常驻的硬盘，则需要手动修改。改完 fstab 先执行 `mount -a` （`-a` 表示 `--auto`，执行 fstab 里的命令；`mount` 命令还能直接指定一个分区手动执行挂载），再用 `findmnt` 检查挂载结果。

fstab 写错可能导致启动系统认为发生了“无法修复的错误”，进入“安全模式”，直接获得最高 root 权限。命令行会提示发生了什么错误，如果你认为挂不上并不会造成什么大的问题（比如是外置的资源盘坏了之类的），直接 `exit` 是可以继续正常的启动过程的。但如果真的发生了大问题，而此时还能挂载根分区的话就检查 `/etc/fstab` ，先 `mount -a` 验证再重启试试，否则就要通过其它设备介入才能解决，比如安装介质里的环境，或者干脆报修。（其实更可能是系统盘坏掉了，呃，建议付费解决）

## swap：储存当内存

swap 是一种把硬盘上的空间当作内存的技术，虽然磁盘比内存慢得多，但是总比爆内存好。（Windows 也有，而且你很可能已经用过了）它可以是独立分区，也可以是一个 swap 文件。swap 文件更灵活，可以按需创建和调整大小，适合单盘和存储空间需要动态分配的场景；现代内核与 systemd 对 swap 文件的休眠支持也比较好。独立 swap 分区更传统，配置直观。在安装系统时分区时选择 Linux swap 就行，安装器会自动处理后续步骤的。手动处理使用 `mkswap` 工具。

> 存在一些所谓“内存倍数法”，就是按物理内存乘一个系数来给 swap：比如内存小于 2 GB 时给 2 倍，2–8 GB 给 1 倍，8–64 GB 至少 4 GB。它只是经验建议，**不是 Linux 通用标准**，不同来源的推荐**差异很大**。不需要休眠时，不必迷信倍数法，桌面系统 4–8 GB swap 往往已经够用，并可结合 `zram` 使用。

需要休眠时（把系统状态临时保存到内存中），swap 要能容纳休眠时的内存镜像。不同内核、发行版和休眠实现可能压缩镜像，但稳妥做法是 swap 不小于物理内存，并预留余量。swap 文件需要做一些配置，比如 `resume=`、`resume_offset=` 和 initramfs 配置；Btrfs 上还要处理 `nodatacow`/`chattr +C` 等限制。`zram` 可以配合 swap 使用，但不能替代休眠镜像存储。相关工具有 `swapon` 、 `swapoff` ，这里不展开。

[Void 文档](https://docs.voidlinux.org/installation/live-images/partitions.html#swap-partitions) 的推荐值如下。它是发行版文档建议，不是 Linux 通用标准：

|System RAM|Recommended swap space|Swap space if using hibernation|
|---|---|---|
|< 2GB|2x the amount of RAM|3x the amount of RAM|
|2-8GB|Equal to amount of RAM|2x the amount of RAM|
|8-64GB|At least 4GB|1.5x the amount of RAM|
|64GB|At least 4GB|Hibernation not recommended|

启用 swap 后看 `swapon --show` 和 `free -h`。注意，**swap 文件不能在线缩小，创建前想好大小。**

> **注意**：要休眠，先确认 swap 大小、`resume=` 参数和 initramfs 都已配置，再测试休眠。不要只看“系统能启动”就认为休眠可用。

## 你需要记住什么

- 现代系统用 UEFI + GPT；ESP 格式化为 FAT32，挂载到 `/boot/efi`，默认 512 MB，GRUB 小布局 200 MB 通常也够。
- 安装器会自动创建、格式化、挂载 ESP；你需要理解原因，不需要手写挂载流程。
- 根分区不要太小；`/home` 独立，或用 Btrfs 子卷实现隔离。
- `/etc`、`/usr` 不普通独立；`/etc` 独立会与 fstab 形成循环依赖。
- fstab 用 UUID，改完先 `mount -a` 验证，不要直接重启赌。
- swap 按需规划；倍数法是经验建议，不是标准；不休眠 4–8 GB 通常够，休眠另算。
- 文件系统看取舍：ext4 稳，Btrfs 适合单盘快照/子卷，XFS 大文件吞吐好但不能缩小，ZFS 复杂但适合多盘池化；NTFS/exFAT/FAT32 作数据盘、U 盘、ESP，不作 Linux 根分区默认。
- 双系统只记三件事：不动 Windows ESP、关快速启动、备份 BitLocker 恢复密钥。

## 故障

> 世界无奇不有，正如后面会讲到的桌面 `Hyprland` ，你可以执行 `hyprland --i-am-really-stupid` ，在 `--help` 有这样的描述：“Omits root user privileges check (why would you do that?)”，比如我就真试过。

**`/etc/fstab` 被删了怎么办？** 如果系统还能进，直接新建一个最小 fstab，把根、ESP、`/home`、swap 的 UUID 和挂载点写回去，先 `mount -a` 验证。如果已经进不去，用 Live 环境挂载根分区，补写 `/etc/fstab` 再重启。安装器生成的 fstab 如果有备份，优先用备份。

**`/boot/efi` 被误删了怎么办？** 它不是普通空目录，里面是引导文件。删掉后系统可能无法引导，需要重建 ESP 或重装引导器；不同发行版和引导器恢复方式不同，先保留 Live 环境，确认 ESP 分区还在，再按发行版文档恢复。不要把它当缓存目录随手 `rm -rf`。

**分区工具把磁盘信息弄乱了怎么办？** 立即停止写入，保留 Live 环境，先用 `lsblk`、`blkid` 看清现状，再评估是重建分区表还是恢复分区。分区表损坏比文件系统损坏更难恢复，动手前备份分区表是值得的。

## 趣味知识：眼见为虚！

`lsblk` **看到的容量不一定是实际空间**。稀疏文件、loop 设备、虚拟磁盘、扩容假硬盘都会让你看到“容量很大但实际没占那么多”的假象。海鲜市场买到一些极其廉价的比如SD卡很可能是**扩容假卡**，**标称 1TB 实际上只有几个 GB**，真的往里面写文件 **满容后不会报错但新文件会损坏！** 可以使用 `f3` 工具里的 `f3probe` 做初步甄别，**请务必在可信渠道消费**；虚拟机里给磁盘扩容后，客户机里可能还要扩展分区和文件系统才会真正用上；`lsblk` 显示的是块设备容量，不是文件系统可用空间，后者要看 `df -h`。

---

## 综述

对于现代硬件，硬盘至少需要两个分区，一个挂载到 `/boot/efi`，另一个则是日常使用的根文件夹 `/` 。但一般而言，我们习惯于把用户目录 `/home` 独立出来，这样即使系统因为某种原因出现损坏，也不会殃及我们珍贵的用户文件。
另外，还可以设置 swap，把一部分硬盘空间作为扩展内存使用，主要是为了防止爆内存。swap 可以是独立分区，也可以是 swap 文件；现代 Linux 上 swap 文件更灵活，可以按需创建和调整大小，不必在安装时预先划出固定分区。是否需要 swap、需要多大，取决于内存容量、是否使用休眠以及实际负载。依照经验，桌面系统保证 16 GB 内存比较舒适，32 GB 则更充裕；但即使内存较大，保留少量 swap 作为应急缓冲和休眠镜像存储仍然有价值。
## UEFI 分区

ESP 用 FAT 系列文件系统，实践中格式化为 **FAT32** 即可。UEFI 规范要求固件支持 FAT12/16/32，并推荐系统分区用 FAT32；Linux 下通常叫 `vfat`。现代硬件基本都用 UEFI 引导，引导器放在 `/boot/efi`。

ESP 大小取决于内核放在哪、由谁加载。用 GRUB 且内核和 initramfs 放在 `/boot` 时，ESP 只放引导器，**200–512 MB** 通常够用；`/boot` 不必独立分区，只要 GRUB 能读它所在的文件系统。根分区用了 GRUB 读不了的布局时，才需要把 `/boot` 单独分出来。用 systemd-boot、UKI，或把内核和快照绑定放进 ESP 时，**512 MB–1 GB** 更稳妥；systemd-boot 也可以用 XBOOTLDR 把内核放到独立 `/boot`，让 ESP 保持较小。

Void 就是前一种情况：`/boot/efi` 里只有几个很小的引导文件，`/boot/efi/EFI/void_grub/grubx64.efi` 只有 144 KB。双系统时 Windows 启动器会占一些空间，我这边约 32 MB。所以 200 MB 对这类布局通常够用；但如果以后可能用 UKI 或 systemd-boot，512 MB 会更省心。
## Swap 分区

swap 不必是独立分区，也可以是 swap 文件。swap 文件的好处是灵活：可以按需创建、调整大小，适合单盘和存储空间需要动态分配的场景；现代内核与 systemd 对 swap 文件的休眠支持也比较好。若使用独立 swap 分区，文件系统类型选 swap 即可。

除了扩展内存，系统休眠时内存镜像也会写入 swap。因此需要休眠时，swap 至少要能容纳休眠时的内存镜像**≥ 物理内存**是硬下限；具体留多少还要看发行版和休眠实现。不需要休眠时，不必迷信“内存倍数法”，桌面系统 4–8 GB swap 往往已经够用，并可结合 zram 使用。

下表是 Void Linux 文档的推荐值，**它是一个发行版文档的建议，不是 Linux 通用标准**，不同来源的推荐差异很大：

| System RAM | Recommended swap space | Swap space if using hibernation |
| ---------- | ---------------------- | ------------------------------- |
| < 2GB      | 2x the amount of RAM   | 3x the amount of RAM            |
| 2-8GB      | Equal to amount of RAM | 2x the amount of RAM            |
| 8-64GB     | At least 4GB           | 1.5x the amount of RAM          |
| 64GB       | At least 4GB           | Hibernation not recommended     |
> [https://docs.voidlinux.org/installation/live-images/partitions.html](https://docs.voidlinux.org/installation/live-images/partitions.html#swap-partitions)

## 其他分区

尽管可以将磁盘剩下的区域一股脑放到 `/` 上，但将 `/home` 用户目录单独分区是**强烈推荐**的，这使得重装系统时用户文件被保留。如果没有单独分区，重装时则不得不将文件拷贝出来，这相对于提前分区而言纯粹是引入了麻烦与浪费。即使不认为会重装系统，分区仍然是良好的习惯，毕竟若系统出现任何问题时，我们总是希望自己的文件不会受伤。

进一步地，`/var`、`/tmp`、`/srv` 等非启动必需目录可以考虑独立分区，但这属于更进阶的用法。需要特别强调的是：**`/etc` 和 `/usr` 不应作为普通用户的独立分区选项**。现代 Linux 中，除 `/boot` 外，启动必需的目录必须位于根分区，或由 initramfs 在早期用户空间中挂载；`/etc` 和 `/usr` 正属于这类目录。把 `/etc` 放在独立分区会与 `/etc/fstab` 形成循环依赖——系统还没读 `fstab`，就无法挂载 `/etc`；`/usr` 独立则要求 initramfs 早期挂载，现代发行版通常不推荐这么做。除非你明确知道自己在配置早期挂载并愿意承担维护成本，否则不要独立分区 `/etc` 和 `/usr`。
### 分区格式

在分区时能看到大量格式，实际上绝大多数都是为了某些奇妙的兼容性需求和历史残骸，都不用管。日常使用的文件系统也有不少可以选择的，这里讲一些一般人会碰到的。

省流：单盘且想要快照/子卷，选 Btrfs；不会缩小容量、追求大文件吞吐，选 XFS；求稳定、不想折腾，闭眼 ext4。没有银弹，关键是看你要不要快照、要不要缩小分区、是否使用 RAID。
#### 第一梯队

1. ZFS：永远的神，“内存吞噬者”，普通用户**几乎不需要**。它用一种充满魅力的方式管理储存空间——将所有空间，不管是不是一个盘上的，放到一个池子中，而且可以动态地吞入新插进来的盘。为了达到高速的访问目的，它会尽可能地占用所有**空闲的内存**（你需要用的时候会还给你）。对大多数桌面用户，ZFS 不是默认首选；但如果有数据完整性、多盘池化或快照需求，并且愿意接受其复杂度，它仍然是有效选项。
#### 第二梯队：偏科生

1. Btrfs（B树文件系统）：特性多，单盘和 RAID1/RAID10 场景下很实用，快照、子卷、压缩等功能都很有吸引力。但它长期因 RAID5/6 的 write hole 问题被标记为不适合重要数据；较新内核有所改善，但在生产或重要数据场景下，**RAID1/RAID10 仍是 Btrfs 下更稳妥的选择**。如果只做单盘使用或 RAID1/10，Btrfs 很香；如果打算用 RAID5/6，应避免存放不可丢弃的数据。
2. APFS：苹果专属。在 SSD 上表现极佳，但封闭生态和某些版本的数据兼容性（比如老机械硬盘用 APFS 体验极差）让它只能在自己圈子里称王。
#### 第三梯队：稳如老狗

1. NTFS ：Windows 的绝对王者，虽然老了（日志式文件系统），且经常在异常断电时产生“锁死”或者崩溃，但兼容性无敌。
2. ReFS ：微软在服务器端的亲儿子，可惜在 Windows 客户端里反反复复，甚至被微软自己“拔管子”降级。
3. XFS ：Linux 服务器端的扛把子，极度稳定，吞吐量极高，处理大文件一绝。唯一的缺点是“无法缩小容量”。
#### 第四梯队：陈旧但不可替代

1. ext4 ：Linux 的万能老黄牛。没有花里胡哨的 CoW，但胜在稳定，断电恢复快，是大量服务器和 Android 底层的基石。ext4 本身不提供文件系统级快照；需要快照时，通常借助 LVM、Btrfs 或 ZFS 等底层/上层机制。它不是最“现代”的选择，但作为默认文件系统依然可靠。
2. exFAT ：U盘和 SD 卡的格式。解决了 FAT32 不能存大于 4GB 文件的历史难题，跨平台（Windows/macOS/Linux/相机）无敌。缺点是缺乏日志机制，拔 U 盘太随意容易导致文件系统损坏，但瑕不掩瑜。
#### 吊车尾：历史的眼泪

1. FAT32 ：曾经的“单个文件不能超过 4GB”的诅咒，在当年毁了不知到多少人的高清电影。但很多老式 BIOS、车载音响、树莓派引导分区，都是它。
2. ext3 ：上古时期的化石。
3. HFS+ ：苹果的老古董，在机械硬盘时代还不错，面对 SSD 毫无招架之力。

---

下一部分的指引认为你跟随  [Void 的官方文档](https://link.zhihu.com/?target=https%3A//docs.voidlinux.org/) 至少推进到了 [3.1 Package Documentation](https://docs.voidlinux.org/config/package-documentation/index.html) 部分，将会对一系列新手不清楚的常识性问题进行集中解答。