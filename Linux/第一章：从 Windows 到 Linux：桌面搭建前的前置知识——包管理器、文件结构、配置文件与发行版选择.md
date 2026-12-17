这是《Linux 桌面搭建流程》专栏的第一章。将从一个 Windows 用户转到 Linux 的新手角度开始讲解。

> 即将展开的这套流程**不适合**需要立刻投入工作的用户。如果你现在就要生产环境，直接安装 GNOME/KDE 或 Linux Mint 等开箱即用的系统更合适。本系列面向愿意理解“桌面由哪些部分组成”、能接受手动配置和排错的读者。

本章不安装任何东西，你可以在 Windows 浏览器里读完；下一章才安装 Void。跟做本系列后，你会先进入纯文字终端（类似 Windows 的 CMD/PowerShell 黑框，但是全屏），不是装完就有 Windows 式桌面。

本系列不直接安装**完整桌面环境**，而是从命令行开始，逐个配置窗口管理、状态栏、通知、音频、网络等组件，最终组成一个可日常使用的 Hyprland 桌面。Hyprland 是 Wayland（现代 Linux 图形显示协议）下的合成器/窗口管理器，并非完整桌面环境；完整桌面体验仍需要其它组件配合。合成器/窗口管理器的作用简单来讲就是把各个窗口进行最基础的管理（大小、位置、遮挡与前后台）并把它们渲染到屏幕上。

最终桌面 ≈ 窗口 + 状态栏 + 通知 + 音频 + 网络 + 登录管理器（可选）、门户等组件。本章只讲前置概念，后续逐个安装。已经有完整桌面环境如 GNOME/KDE 更接近 Windows 桌面整体。

> **术语：门户** 指 xdg-desktop-portal，应用通过它访问文件选择器、截图等桌面能力。

> **面向专业人士的介绍** （新手可跳过，别被吓到了）本系列使用 Void Linux：滚动更新、XBPS 包管理、runit 作为 init，不依赖 systemd。代价是部分软件需要自行处理，且可能涉及 elogind、D-Bus、Polkit、PipeWire、xdg-desktop-portal 等组件。本章先补齐包管理、文件结构、配置文件和发行版选择等前置知识；后续再安装 Void、配置 Hyprland 及周边组件。

> **安全提醒** 强烈建议先在虚拟机、备用机或独立的硬盘分区上跟做，提前备份重要数据；不要在主工作机上直接开始。

---

# 前置知识

## 包管理器

Windows 常见方式是从网络下载安装包，软件通常自带较多运行库；Linux 发行版则通常通过包管理器从仓库安装软件，由发行版/打包者构建，并记录依赖和文件清单。集中管理依赖的优点是卸载相对干净（用户配置和缓存可能残留）、依赖关系清楚、安全更新集中；代价是仓库没有的软件需要走其它途径。

这些途径包括：官方提供的二进制包、Flatpak/AppImage、第三方仓库、容器，以及 Void 下的 `xbps-src` 自行编译。自行编译不一定难，但如果需要特定版本依赖，可能与系统库冲突，排错成本不低。当然 Windows 也有 VC++ 运行库、.NET、winget/Chocolatey/Scoop 等统一依赖和包管理方案，只是生态和侧重点不同；Linux 的 Flatpak/AppImage 同样会带来运行库重复。各有取舍。

比如，在 Void Linux 上搜索安装、卸载一个软件 `foo`（科普：foo 是程序员里的经典张三李四、占位符，不是实际软件），不用深入理解。注意，Ubuntu 用 `apt`，Arch 用 `pacman`，不要照抄 Void  的 `xbps` 命令。一般使用时，安装和卸载需要高权限，此时需要在命令前添加 `sudo`，表示以管理员权限运行。

```bash
# 以“#”开头的命令被视作注释，不会被执行
# 仅适用于 Void Linux；实际使用时把 foo 换成软件名，如 firefox
xbps-query -Rs foo        # 搜索远程仓库，不需要 sudo
sudo xbps-install -S foo  # 同步仓库索引并安装，需要管理员权限
sudo xbps-remove foo      # 卸载，需要管理员权限。注意：不会自动卸载相关依赖
sudo xbps-remove -o       # 清理孤儿包（不再被其它包依赖的包）
# 提示：sudo 会要求输入你的用户密码，输入时屏幕不显示字符，这是正常的。
```

## 文件结构

Linux 不使用 `C:\`、`D:\` 盘符来组织文件，而是把所有分区和存储设备“挂载”到单一目录树中。`/` 是目录树根，不对应 Windows 式盘符；根文件系统通常位于某个分区。额外分区和 U 盘等可移动设备常挂载到 `/mnt`、`/media` 或 `/run/media/$USER`（`$USER` 是你的用户名），现代桌面自动挂载常在最后那个位置，当然也可以挂载到你喜欢的任何地方，这是后话。

> **术语：挂载** Windows 给 U 盘分配 `E:`；Linux 不分配盘符，而是把 U 盘“接到”某个文件夹，比如 `/media/你的用户名/U盘名`。这个“接到目录”的动作叫挂载。

新手注意：Linux 下路径通常区分大小写。

这里简单介绍 Linux 安装好之后 `/` 下都放着什么。初次接触只需重点看 `/home`、`/etc`、`/usr`、`/var`、`/tmp`、`/mnt`、`/media`。

```text
/home       (home) 普通用户主目录的父目录
/etc        (et cetera / Editable Text Configuration) 系统和软件的配置文件
/usr        (Unix System Resources，常见解释) 系统安装的程序、库和只读数据；不是个人文件
/var        (variable) 经常变化的数据，如日志、缓存、本地邮件等
/tmp        (temporary) 临时文件目录
/media      (media) 可移动介质（U 盘、光盘等）的挂载点
/mnt        (mount) 临时挂载文件系统的挂载点

==== 以下仅作了解，新手别动（图一乐那种了解） ====

/bin        (binary) 软件的可执行文件
/boot       (boot) 引导加载程序、内核和启动相关文件
/dev        (device) 设备文件，如硬盘、终端等
/lib        (library) 共享库和内核模块
/lib32      (library 32-bit) 32 位共享库（部分系统存在）
/lib64      (library 64-bit) 64 位共享库（部分系统存在）
/lost+found (lost and found) 文件系统修复后找回的孤立文件存放处，见于 ext 系列文件系统
/opt        (optional) 额外安装的第三方软件包
/proc       (process) 内核和进程信息的虚拟文件系统
/root       (root) root 用户的主目录
/run        (runtime) 系统运行时的临时数据
/sbin       (system binary / superuser binary) 系统管理相关的可执行文件
/sys        (system) 内核、设备和驱动信息的虚拟文件系统
```

> **题外话**：Linux 根目录下的早期命名故事，存在争议
> 早期 Unix 中 `/usr` 常被解释为 `user` 的简写，后来因磁盘空间等历史原因形成了 `/usr/bin`、`/usr/lib` 等层级。现代多数发行版采用 usrmerge：`/bin`、`/sbin`、`/lib` 等只是指向 `/usr` 下对应目录的兼容性符号链接，例如 `/bin -> usr/bin`、`/sbin -> usr/sbin`。并非所有系统都如此，历史细节也有争议；这不影响日常使用，可通过 `ls -la /` 查看。

## 配置文件

前置知识（记住）：在 Linux 中，`~` 是当前用户家目录，绝大多数指的是 `/home/用户名`，类比 Windows 下 `C:\Users\用户名`。以 `.` 开头的文件或文件夹是“隐藏文件”（Windows 的隐藏文件靠属性标记，Linux 这里靠文件名前缀），在各种列出文件的软件中默认不显示，但也是不需要任何特殊操作就能直接访问的普通文件，常用于配置、缓存和用户数据。

Linux 软件通常不会像 Windows 大量软件使用注册表，而是分散在约定俗成的目录中。常见分层是：

- `/usr/share/`：软件自带的默认配置和数据，由包管理器管理，手动修改可能被更新覆盖
- `/etc/`：系统管理员配置；`/etc/xdg/` 常放系统级 XDG 配置
-  `~/.config/`：用户级配置，最常见
- `~/.local/share/`：用户级数据
- `~/.local/state/`：用户级状态数据
- `~/.cache/`：用户级缓存

> **面向有一定经验的读者** 很多软件会在 `~/.config/<软件名>/` 下放配置，当然这不是强制标准，例如 `/etc/fstab`、`~/.bashrc`、`~/.gitconfig` 等；不要假设所有软件都遵循 `~/.config/<软件名>/`。
> **进阶知识** 对于桌面，XDG Base Directory 规范定义了 `XDG_CONFIG_HOME`、`XDG_DATA_HOME`、`XDG_CACHE_HOME` 等变量，现代桌面软件大多遵循。当然，Linux 也有类似注册表的集中配置系统，比如 GNOME 使用 dconf 集中存储部分桌面配置，但它不是全 Linux 通用的注册表——好吧，里面的黑暗模式这个设置被广泛使用了，但几乎就仅限于此。

## 从零开始：发行版

首要问题是要下载并安装 Linux，这需要选择一个发行版。我们必须下载一个发行版才能安装，而不是下载 Linux，那只是个内核——对于普通用户，它什么都干不了。

> **一个比较严谨的说法** Linux 内核负责系统调用、进程调度、内存管理、文件系统、网络和驱动等基础能力；但一个能日常使用的系统还需要用户空间软件：GNU 工具、库、init/服务管理、桌面项目、应用、包管理器与仓库、安装器和默认配置。发行版就是把这些东西集成、打包、配置默认值并维护发布周期和支持的组织形式。

在这里对常见的发行版做简要介绍（专业术语不少，也是图一乐即可，真的要选发行版建议自己和 AI 做深入交流；本系列使用的 Void 发行版稍显小众，不在此列）：

> **再次重申主旨** 只想日常使用或者从 Windows 迁移，优先 Linux Mint、Ubuntu；想深入再 Arch；本系列选 Void 是作者的技术路线，不是新手推荐。

| 发行版/系列                                          | 特点                                                                          | 目标用户                           |
| ----------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------ |
| **Debian**                                      | 极其稳定、社区驱动、软件包丰富，发布周期较慢；APT/dpkg 包管理；衍生版众多                                   | 服务器、追求稳定的用户、高级桌面用户、衍生版基础       |
| **Ubuntu**                                      | 基于 Debian，易用性和硬件兼容性好，LTS 版本支持长；桌面和云生态强                                      | 桌面新手/开发者、云服务器、企业入门             |
| **Fedora**                                      | Red Hat 系上游，较新软件和技术先行，Fedora Workstation 默认 GNOME，社区活跃                      | 开发者、喜欢新技术的桌面用户、RHEL 生态体验者      |
| **RHEL 系**（RHEL / Rocky / Alma / CentOS Stream） | 企业级稳定、长期支持、认证生态强；Rocky/Alma 为 RHEL 兼容重建版；CentOS Stream 是 RHEL 上游开发流，非稳定的预览版 | 企业服务器、生产环境、需要商业支持或 RHEL 兼容性的用户 |
| **Arch Linux**                                  | 滚动更新、极简、高度可定制，需自行配置；AUR 软件丰富（非官方，有风险）                                       | 高级用户、DIY 爱好者、想深入理解 Linux 的人    |
| **openSUSE**（Leap / Tumbleweed）                 | YaST 管理工具强，企业/桌面兼顾；Leap 稳定，Tumbleweed 滚动                                    | 企业用户、系统管理员、喜欢 YaST 的桌面用户       |
| **Linux Mint**                                  | 基于 Ubuntu（LMDE 基于 Debian），桌面开箱即用，Cinnamon 等桌面友好                             | 桌面新手、从 Windows 迁移的用户、日常办公      |
| **Kali Linux**                                  | 基于 Debian，预装大量渗透测试/安全工具，不适合作为日常桌面或新手入门                                      | 安全研究人员、渗透测试人员、CTF 学习者          |

发行版差异不只在包管理器，还包括发布模式（固定版本/滚动）、init 系统、libc、仓库政策、默认桌面、安装器、支持周期和社区生态。本系列选 Void 的原因是想在无 systemd 环境下搭建 Hyprland，同时保持滚动更新和较简单的包管理；代价是部分软件要自行编译或走 Flatpak，排错时资料相对少。如果你只是跟着本系列操作，**不需要现在理解 systemd/runit、libc、仓库政策的区别**。可以先把 Void 理解为：滚动更新、不用 systemd、包管理较简单，但资料比 Ubuntu/Arch 少，遇到问题要更愿意**自己查**。

选择 Void 的原因还有其[官方文档](https://docs.voidlinux.org)提供了一份线性安装流程，我不会直接翻译这份英文文档逐步照做式引导，而倾向于提供一些简单的阅读提示，比如展开篇幅说明一些新手没有接触到的概念，但重点在文档中不包含的**桌面**安装流程。

> 如果你只是日常使用：不要跟本系列装 Void，直接 Mint/Ubuntu。  
> 如果你想跟做本系列：必须用 Void，并接受资料少、要查英文文档、可能重装。  
> 如果你完全零基础但好奇：先在虚拟机装 Mint/Ubuntu 体验，再回来读概念。

## 你需要记住什么

1.  Linux 软件通常从发行版仓库安装，包管理器负责依赖。
2.  Linux 用单一目录树组织文件，分区/U 盘挂载到目录。
3.  用户配置多在 `~/.config`，系统配置多在 `/etc`，不要乱改 `/usr`。
4. 本系列选 Void 是进阶路线；日常使用可先选 Mint/Ubuntu。
5. 看不懂 `systemd/runit、D-Bus、PipeWire` 没关系，后续用到再解释。

## Windows 与 Linux 粗略对照表

| Windows        | Linux                                                              |
| -------------- | ------------------------------------------------------------------ |
| `C:\Users\用户名` | `/home/用户名`，即 `~`                                                  |
| `D:\`、`E:\`    | 挂载到 `/mnt/data`、`/media/...` 等目录；个人文件仍建议放 `/home`                  |
| 管理员权限/UAC      | `sudo`（临时以管理员权限运行命令）、`root`（最高权限管理员账户）                             |
| 隐藏文件属性         | 以 `.` 开头；显示它们在文件管理器中常为 `Ctrl+H`，终端用 `ls -a`                        |
| 安装包/卸载         | 包管理器仓库，如 Void 的 `xbps`、Ubuntu 的 `apt`                              |
| CMD/PowerShell | Windows Terminal 是终端，PowerShell 是 shell；Linux 中终端 + bash/zsh 可粗略对应 |

## 接下来

请开始阅读 [Void 的官方文档](https://link.zhihu.com/?target=https%3A//docs.voidlinux.org/) ，跟随其线性指引，开始装机。

Void 下载镜像在 [下载页面](https://voidlinux.org/download/) ，但是一般而言会选择国内镜像，你可以在 [镜像页面](https://xmirror.voidlinux.org) 进行选择。如下载页面所说，请导航到 /live/current 目录下载。

你会发现不少选项，一般会选择 x86_64 的 base 版本。xfce 版本包含了一个比较简陋的 xfce 桌面，本系列用不到。你还会发现有 musl 版本，本系列使用 glibc 版本，更多信息请转到 [[EXTRA 1：musl 杂谈——Void 的另一种 libc，以及你该不该选它]]。

省流选择，这里用清华镜像（有时效性，注意版本更迭）：[void-live-x86_64-20250202-base.iso](https://mirrors.tuna.tsinghua.edu.cn/voidlinux/live/current/void-live-x86_64-20250202-base.iso "void-live-x86_64-20250202-base.iso")

下一部分的指引认为你跟随  [Void 的官方文档](https://link.zhihu.com/?target=https%3A//docs.voidlinux.org/) 推进到了 [Partitioning Notes（硬盘分区）](https://docs.voidlinux.org/installation/live-images/partitions.html) 部分，将会对硬盘分区进行额外的补充。