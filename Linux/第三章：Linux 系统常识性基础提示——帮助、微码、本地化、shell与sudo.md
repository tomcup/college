这是[《Linux 桌面搭建流程》](https://zhida.zhihu.com/search?content_id=289397120&content_type=Article&match_order=1&q=%E3%80%8ALinux+%E6%A1%8C%E9%9D%A2%E6%90%AD%E5%BB%BA%E6%B5%81%E7%A8%8B%E3%80%8B&zhida_source=entity)专栏的第三章。对应 [Void 文档中关于配置的部分](https://docs.voidlinux.org/config/index.html)  ，具体包括了从 [3.1 Package Documentation](https://docs.voidlinux.org/config/package-documentation/index.html) 到 [3.4 Users and Groups](https://docs.voidlinux.org/config/users-and-groups.html) 的阅读提示。

# 软件包手册（帮助文档）

本节为 [3.1. Package Documentation](https://docs.voidlinux.org/config/package-documentation/index.html) 和 [3.1.1. Manual Pages](https://docs.voidlinux.org/config/package-documentation/man.html) 的阅读提示与补充。

和 Windows 不同，Linux 上大多数软件并不拥有易上手的 UI 页面，在桌面完整搭建之前，所有行为都只能在命令行中操作——即便是搭建完成后，许多操作仍无法离开命令行。但不要为此感到困扰，大多数没有图形界面的软件之所以没有人去实现美观的软件，很大程度上是因为即便实现了也并不比在命令行中执行有什么效率上的提升；如果真的能带来提升，那么社区中很有可能已经有了对应软件。

这里必须澄清一个事实，命令行不是天书——它是**设计给人用的**，不是专门为初学者设立门槛的。

假设现在我们通过某种手段知晓、安装了一个命令行软件（这里仅考虑一般的可执行程序），我们如何一步步上手。

1. 包管理器在搜索可安装包时绝大多数情况会附带简短的介绍，通常是一句话但是极为精辟的。
2. 如果有 AI ，那么它能对你进行相当实用的教导，后面的步骤就显得不太必要了。直接一句没头没尾的 `Linux 软件包名称` 甩给 AI 就行（当然还是需以本地 `--help`、`man` 和官方文档为准）。
3. 如果能联网，在网络中寻找教程也是非常好的学习途径，但是网络中的信息比较杂碎，尤其是在不知道某个功能或者概念的准确名称的时候，属于典型的信息壁垒。
4. 如果找不到或者离线，又或者想完整阅读软件官方的文档时，就必须在本地进行寻找了。（这份文档在网络中一般也能找到完全一样的，但是搜索和阅读很多时候还不如本地）接下来介绍一般的流程。

一般地，命令行程序会接收一个 `--help` 参数，输出一份（不一定完整）实用帮助文档。比如，要查看用于列出一个目录下的文件系统自带的命令 `ls`，可以输入命令 `ls --help`，就能得到一份帮助：
```bash
$ ls --help
用法：ls [选项]... [文件]...
列出 <文件>（默认为当前目录）的信息。
如果既没有指定 -cftuvSUX 中任何一个，也没有指定 --sort，则按字母排序项目。

长选项的必选参数对于短选项也是必选的。
  -a, --all                  不要隐藏以 . 开头的项目
  -A, --almost-all           列出除 . 及 .. 以外的所有项目
      --author               与 -l 同时使用时，列出每个文件的作者
  -b, --escape               以 C 风格的转义序列表示不可打印的字符
      --block-size=大小      与 -l 同时使用时，打印大小前将其除以 <大小>；
                             例如："--block-size=M"；参见下方的 <大小> 格式

  -B, --ignore-backups       不要列出以 ~ 结尾的项目
  
...

<大小> 参数是一个整数，后面可以跟一个单位（例如：10K 指 10*1024）。
可用的单位有 K、M、G、T、P、E、Z、Y、R、Q（1024 的幂），
以及 KB、MB、...（1000 的幂）。
也可以使用二进制前缀：KiB=K、MiB=M，以此类推。

...

GNU coreutils 在线帮助：<https://www.gnu.org/software/coreutils/>
请向 <http://translationproject.org/team/zh_CN.html> 报告任何翻译错误
完整文档 <https://www.gnu.org/software/coreutils/ls>
或者在本地使用：info '(coreutils) ls invocation'
```

注意没有强制的规范指导这些工具的作者写一个赏心悦目的说明，也没有一个全体使用的、普遍的、自动化的文档生成器，这更多是约定俗成、自觉遵守的习惯，但是几乎不会存在一个作者故意写出丑陋或含有误导性的说明。因而在一些小型项目或独立开发者编写的程序附带的说明可能不像上面 `ls` 这个由无数人使用的 GNU 大厂写得那么规范，很多情况下也不会有中文的说明（当然也见过只有中文的）。

但是另有一个普遍使用的手册命令工具： `man` (manual)，使用了相关功能的软件只需要通过 `man 手册页名称` 即可查看作者给你写的完整的使用手册。比如， `fcron`（一款按规定的时间周期性自动执行任务的定时任务调度程序）软件包在安装后，即可查看 `man fcron`，当然软件包可能附带更多的手册页面，比如 `fcron.conf`、`fcrondyn`、`fcrontab`等。一般地，这些页面会在主页面 `fcron` 中最后的 `SEE ALSO` 章节看到：

```text
SEE ALSO
       fcrontab(1),

       fcrondyn(1),

       fcrontab(5),

       fcron.conf(5),

       fcron(8).

       If you're learning how to use fcron from scratch, I suggest that you
       read the HTML version of the documentation (if your are not reading it
       right now! :) ): the content is the same, but it is easier to navigate
       thanks to the hyperlinks.
```

有时（比如这个例子）会发现有同名但分属不同章节的手册页，这个时候就可以在 `man` 命令后紧跟着一个相应的数字来访问不同页面。在这个例子中，`man 1 fcrontab` 和 `man 5 fcrontab` 会打开两个不同的手册。默认情况下，如果不指定章节号，`man` 会按照预设的顺序（通常是 1, 8, 3, 2... 等）搜索并只显示**第一个**匹配的结果，这可能并不是你所期望的。

`man` 通常默认使用 `less` 工具浏览手册页面，这个工具解决了文件太长，直接输出到命令行后无法全部阅读的问题（没有桌面环境的时候命令行界面是难以滚动的），这里简单介绍这个工具的使用，它几乎完全由键盘控制：
- `q` 退出
- `j / Down` 下一行
- `k / Up` 上一行
- `/` 查找
	- `n` 查找下一个
	- `N` 查找上一个

在 [Void 官方文档](https://docs.voidlinux.org/) 中可以看到许多形如“软件名(数字) ”的链接，指向的是对应的 `man` 在线页面，内容和在本地访问对应页面时完全一致。

软件作者有时会给一些额外的提示，它们通常存放在 `/usr/share/doc/` 中，其中的文件可以直接通过 `less 文件` 打开。如果你想把文件直接输出到命令行中，可以使用 `cat 文件` 命令，但要明白它只适合短文件。比这个额外提示还要少见一点的是配置示例，通常是配置文件比较复杂，作者把完整的默认配置和实用说明直接通过示例的方式提供给你，通常在 `/usr/share/examples/` 中。

# 硬件微码

本节对应 [3.2. Firmware](https://docs.voidlinux.org/config/firmware.html#firmware)  。

原文写的非常棒，这里逐字照搬 [Microcode](https://docs.voidlinux.org/config/firmware.html#microcode) 节：

> Microcode is loaded onto the CPU or GPU at boot by the BIOS, but can be replaced later by the OS itself. An update to microcode can allow a CPU's or GPU's behavior to be modified to work around certain yet to be discovered bugs, without the need to replace the hardware.

通常而言，**直接选择对应的品牌对应的包安装就是了**，比如对于 Void，一行 `xbps-install linux-firmware-amd` 搞定，这是对于系统安全的一个底层保障。接下来稍微用一点行话讲讲为什么会有“bugs”以及安装后可能的代价。

微码更新主要用于修复 CPU/GPU 的缺陷，包括安全漏洞、功能与稳定性问题。现代 CPU 为了追求高性能而使用的“推测执行”（Speculative Execution）机制被滥用了。简单说，CPU 为了快，会“猜”着提前执行一些指令，即便后来发现猜错了，计算留下的痕迹（比如缓存状态）也可能被攻击者利用，从而侧信道地“偷看”到本不该访问的**敏感数据**（如密码、密钥）。这些缓解措施的共同代价是可能带来一定的**性能回退**，尤其是在 I/O 密集或系统调用频繁的场景下，影响程度通常在百分之几左右。对于绝大多数个人和服务器场景，**保持内核和微码更新，让默认的缓解措施生效，是安全和性能之间最稳妥的平衡**。只有在隔离的、性能极度敏感且安全边界可控的特定环境中，才需要考虑谨慎地评估禁用某些缓解措施的风险与收益。

# 本地化

本节对应 [3.3. Locales and Translations](https://docs.voidlinux.org/config/locales.html) 。

**在桌面搭建之前将全局 locale 设置为中文**（比如 `zh_CN.UTF-8`）**不是明智的行为**，至少在安装阶段，应该保持默认的 `en_US.UTF-8` 。**待系统安装完成、图形界面就绪后，再按需启用中文**，且**仅在图形会话或用户级别设置**，这样，桌面界面和应用程序是中文的，而 TTY 和系统级日志仍然是英文的。

> **UTF-8 编码格式** 一种比较通用的编码格式，可以顺利保存亚洲地区的字符。某些软件还可能会默认使用**GBK 编码**（常见于 Windows），对于普通用户而言没有感知上的区别，但是软件错误地识别编码或没有相应字体，将无法正确显示字符。

在最初的终端中，**字形支持非常有限，通常不包含中文字形**。如果在 `/etc/locale.conf` 中全局设置了 `LANG=zh_CN.UTF-8`，所有 TTY 都会尝试以中文输出信息。当内核或程序输出中文时（例如启动日志、命令的错误提示等），TTY 无法渲染这些字符，屏幕上就会出现**菱形、方块或完全乱码**，导致你无法阅读关键的报错信息。

即便使用 `en_US.UTF-8` 你之后依然可以在图形界面或 SSH 终端中正常查看和输入中文，因为现代终端模拟器都支持 UTF-8。后期如果真的需要 TTY 中文显示，可以考虑安装并配置 `zhcon` 等工具，但这并非安装阶段的必要步骤。

# 命令行 shell

本节对应 [3.4. Users and Groups ： Default shell 节](https://docs.voidlinux.org/config/users-and-groups.html) 。

我们在其中写下一行行命令的命令行本身并不是 Linux 内核自带的功能，实际上只是一个预装的交互软件 shell。日常简单输入一行中寻找名称一致的程序将其开启命令基本上是直接让命令行软件去 `$PATH` 环境变量（shell 会在 `$PATH` 列出的目录中按顺序查找同名可执行文件，可用 `echo $PATH` 查看），但 shell 还可以循环、判断、后台等丰富的操作，标准是 POSIX sh ，但具体语法是由 shell 这个软件自己规定的，只不过在这个赛道上 `bash` （Bourne Again Shell）已经成为了事实上的脚本标准，通用、稳定，作为绝大多数发行版默认的交互 shell。

由于 `bash` 默认补全较基础，且通常无语法高亮。在**中后期**（不是现在），当我们需要更舒适的命令行体验，可以考虑更换默认 shell。更换默认 shell 用 `chsh`，不要手改 `/etc/passwd`。

`zsh`（Z Shell）被誉为“终极交互 Shell”，融合了包括 `bash` `ksh` `tcsh` 等诸多 shell 的优点并加入大量原创特性。交互体验顶级、高度可定制、兼容大部分 `bash` 语法。但代价是比 `bash` 稍慢（多数情况下难以察觉），且丰富的功能带来复杂的配置。好在社区上已经有了让 `zsh` 更加亲民的项目 `oh my zsh`，通过简单的下载和配置即可获得完整成熟的体验。

`fish` (Friendly Interactive Shell）主打一个开箱即用，无需任何配置就能自带语法高亮、基于历史的智能补全和极友好的提示，对新手极其友好，但是它**不遵循 POSIX 标准**，语法独特，脚本通常无法直接在 `bash` `zsh` 上运行。

# 用户组与 `sudo`

本节对应 [3.4. Users and Groups ：sudo 节](https://docs.voidlinux.org/config/users-and-groups.html) 。

这里重点提示请求高权限 `sudo` 的相关内容。正常使用时，一直保持高权限运行是**极其不推荐**的，会带来显而易见的安全隐患。因此，我们采用“半个管理员权限”的隔离方式：平时低权限，在需要的时候使用 `sudo` 临时提高权限，默认情况下会要求用户输入其密码，带来比较可靠的安全保障。

`sudo` 会根据 **授权规则表** `/etc/sudoers` 来判断一个用户是否有权利申请高权限。但有一个 **致命的新手陷阱** ，如果文件里有一处语法错误，`sudo` 会**拒绝所有提权请求**，包括你用来修复错误的那个 `sudo` 命令本身。在禁用了 `root` 密码登录的服务器上，这意味着你可能会把自己彻底锁在门外，只能通过控制台救援。

`visudo` 就是为解决这个问题而存在的：它在保存前会强制检查语法，发现错误就不让存盘，并提示你出错的行号。所以：**只要改 sudoers，就必须用 `visudo`。它会在你保存时“兜底”，防止一个笔误让整个系统无法提权。**

> `sudo` 在没有 NOPASSWD 设置下提权时会让用户输入登录密码，在输入时，它默认是不显示密码的，体现为敲击键盘什么反应都没有。有一个选项可以将输入通过 `*` 反馈出来的选项：在 `sudoers` 中添加设置
> 
> ```text
> Defaults pwfeedback    # （个人建议）独立一行；也可以添加在其它 Defaults 后
> ```

Linux 使用**用户组**来管理权限，比如 `wheel` 用户组一般用来授予 `sudo` 的权限（注意这也是一种约定的习惯，比如 Void、Arch、Fedora 等常用 `wheel`；Debian/Ubuntu 默认常用 `sudo` 组）。正如 [Void 文档中关于 sudo](https://docs.voidlinux.org/config/users-and-groups.html#sudo) 的介绍，**使用 visudo** 授予 `wheel` 用户组 `sudo` 权限，并通过 `usermod -aG wheel 用户名` 将用户加入 `wheel` 组中，该用户就可以使用 `sudo` 来提权了。在这里 `-a` 指 `add` ，否则就是替换成指定组； `-G` 就是 `group` 的意思。

# 你需要记住什么

- 按 `--help` → `man` → `/usr/share/doc/` → `/usr/share/examples/` 的顺序查找本地帮助。
- `man` 可能有多章节同名页面，必要时用 `man 1 xxx`、`man 5 xxx` 指定章节；默认只显示第一个匹配项。
- `man` 默认用 `less` 浏览： `q` 退出、`j/k` 上下行、`/` 查找、`n/N` 下一个/上一个。
- 微码更新是底层安全保障。按 CPU/GPU 品牌安装对应微码包；保持内核和微码更新、让默认缓解措施生效，是个人和服务器场景下安全与性能的稳妥平衡。
- 安装阶段不要全局设置中文 locale，TTY 通常缺少中文字形。
- 默认 shell 是 `bash`，但不必急着换。换默认 shell 用 `chsh`，不要手改 `/etc/passwd`。
- 平时保持低权限，需要时用 `sudo`，不要长期以 root 运行。
- **改 `/etc/sudoers` 必须用 `visudo`**。

---

# 下一步

下一部分的指引认为你跟随 [Void 的官方文档](https://link.zhihu.com/?target=https%3A//docs.voidlinux.org/) 至少推进到了 [3.5. Services and Daemons - runit](https://docs.voidlinux.org/config/services/index.html) ，讲解与服务和日志的相关内容。