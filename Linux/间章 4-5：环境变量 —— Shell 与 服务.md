本章围绕环境变量进行讨论，这些内容在 Void 文档中基本没有涉及，因为它们属于 Linux 层次的知识。以下内容假定读者对 Shell 及其语法至少有初步认知，否则阅读体验几乎~~一定~~会非常糟糕。

---

# 环境变量

环境变量多用于传递接口配置和全局设置。桌面环境、XDG 路径、Shell 状态、Qt 主题、鼠标大小与主题、`DISPLAY`、`EDITOR`，这些都经常通过环境变量传递。然而这种传递的方式并不精妙，甚至可以说非常简单粗暴：**子进程继承父进程的环境**。对普通进程而言，主要传递途径是父子继承；服务管理器/PAM 等会在启动阶段额外注入。

问题在于，Linux 上“父进程”在不同启动路径下是不同的。从 tty 登录、从显示管理器进桌面、用`sv` 拉起一个服务，每一条路径上变量被设置和重置的方式都不一样。比如我在桌面中打开了一个网络代理，它导出了 `https_proxy` 变量（许多软件会检测环境中的这个变量而自动使用网络代理），而这通常只是简单的修改用户级 rc 文件，此时我们从另外的途径——比如使用一种叫启动器的图形化软件启动工具，一般和桌面同步启动隐藏在后台并按需弹出窗口——打开浏览器，浏览器的环境是**没有**这个 `https_proxy` 的，因为启动器在被桌面启动的时候 `https_proxy` 根本不存在，而此时浏览器又只会继承启动器的环境。即便我们有五花八门的途径注入环境变量，我们无论如何**无法通过常规手段向一个正在运行的程序插入环境变量**。

## 登录 Shell 的启动文件

终端里的 Shell 会话变量通常由 Shell 启动文件设置； Shell 启动之前会执行特定名称的脚本，我们在其中导出会用到的环境变量。配置文件里面可以讲的就非常庞杂了，况且大多数 Shell 除了 POSIX 标准外还自定义了一堆扩展功能，这点和专栏的主线就没什么关系了。

在深入文件列表前，需要先明确 Shell 的两种属性：

- **登录 Shell (Login)**：通过 `ssh` 登录、TTY 控制台登录，或执行 `bash -l` / `zsh -l` 启动。通常是你**第一次**进入系统时的会话。
- **非登录 Shell (Non-login)**：在已登录的会话中再启动一个子 Shell，或在图形界面（GUI）中打开终端模拟器（如 gnome-terminal ；foot；konsole 等）时启动的 Shell。
- **交互式 Shell (Interactive)**：有命令提示符，等待并读取你的输入。
- **非交互式 Shell (Non-interactive)**：执行脚本或自动化命令时使用，不与用户交互。

这些属性和启动情景就能组合成我们能遇到的实际情况：

- **交互式登录 Shell (Interactive Login Shell)**：通过文本界面登录后，即使用 `ssh` 登录后的典型场景。
- **交互式非登录 Shell (Interactive Non-login Shell)**：在图形终端里打开窗口时最常见的情况。
- **非交互式登录 Shell (Non-interactive Login Shell)**：带登录语义但不与用户交互，例如 `bash -l script.sh`、`bash --login -c '...'`。它没有交互提示符，但仍可能读取登录 Shell 的启动文件。
- **非交互式非登录 Shell (Non-interactive Non-login Shell)**：执行脚本或自动化命令时使用，例如 `bash script.sh`、`sh -c '...'`。典型特征是无提示符，也不是登录 Shell。
- 登录 Shell 退出阶段：这不是一种独立的 Shell 类型，而是登录 Shell 退出时触发的脚本加载阶段。

坏消息是，在执行层面并没有完整的统一标准（只规定了几个后备兼容文件），每个 Shell 都有自己的行为，而且它们的差异往往还不小，全部介绍就显得极其冗余而且没有什么实用价值，这里就只介绍最常见的两个： `bash` 和 `zsh` 。

## Bash 的启动文件加载逻辑

Bash 的加载规则相对“吝啬”，会根据“是否登录”和“是否交互”两个轴选择文件。

**1. 登录 Shell：交互式登录，或非交互式带 `--login`**

Bash 被作为**交互式登录 Shell**启动，或作为**非交互式 Shell 带 `--login` 选项**启动时，加载逻辑相同：

1. 先读取并执行 `/etc/profile`（如果存在）。
2. 然后按顺序查找以下用户级文件，**只加载找到的第一个**：

    - `~/.bash_profile`
    - `~/.bash_login`
    - `~/.profile`

> **关键机制：互斥回退**。Bash 只会加载这三个文件中的一个。如果同时存在 `.bash_profile` 和 `.profile`，`.profile` 不会被读取，因为 `.bash_profile` 优先被找到。`.profile` 的设计初衷是作为兼容 POSIX sh 的通用后备文件。`--noprofile` 可以抑制这一整套加载。

**2. 交互式非登录 Shell**

用户级读取 `~/.bashrc`；系统级可能先读取 `/etc/bash.bashrc`，取决于编译和发行版配置。`--norc` 可以抑制这一行为。

> 这导致一个常见问题：在 `.bash_profile` 中设置的别名或函数，在图形终端里无法使用，因为图形终端通常启动的是**交互式非登录 Shell**，只读 `.bashrc`。常见做法是在 `.bash_profile` 中手动 `source ~/.bashrc`。

**3. 非交互式非登录 Shell**

默认不加载任何启动文件。但如果环境变量 `BASH_ENV` 被设置，Bash 会展开其值，并读取执行该值指向的文件。它的效果等价于：

```sh
if [ -n "$BASH_ENV" ]; then . "$BASH_ENV"; fi
```

> **语法小知识** 可以使用 `$VAR` 或 `${VAR}` 引用变量，Shell 会将这个字段展开为变量内容。（变量展开发生在 Shell 的未引用或双引号上下文中；单引号内不展开。`$VAR` 未加引号还可能发生分词和通配符展开）比如 `PATH="$PATH:/opt/foo/bin"` 可以理解为在 `PATH` 变量后追加字符。当然这只是最初级的引用语法，高级的、Shell 特异的语法请读者自行探索。

**4. 登录 Shell 退出阶段**

登录 Shell 退出时（包括非交互登录 Shell 正常结束），Bash 会读取并执行 `~/.bash_logout`（如果存在）。

---

## Zsh 的启动文件加载逻辑

Zsh 更适合按文件顺序列，因为它的加载顺序稳定：`zshenv → zprofile → zshrc → zlogin → zlogout`，读取时机也比较规整，这里直接一张表说明：

| 顺序  | 文件                   | 读取时机         | 说明                                     |
| --- | -------------------- | ------------ | -------------------------------------- |
| 1   | `/etc/zsh/zshenv`    | 所有 Zsh 实例    | **几乎总是读取**                             |
| 2   | `$ZDOTDIR/.zshenv`   | 所有 Zsh 实例    | `ZDOTDIR` 未设置时用 `~/.zshenv`；<br>建议保持精简 |
| 3   | `/etc/zsh/zprofile`  | 登录 Shell     | 在 `zshenv` 之后                          |
| 4   | `$ZDOTDIR/.zprofile` | 登录 Shell     | 同上                                     |
| 5   | `/etc/zsh/zshrc`     | 交互式 Shell    | 非交互式登录 Shell 不读                        |
| 6   | `$ZDOTDIR/.zshrc`    | 交互式 Shell    | 图形终端新开的 Zsh 通常走这里                      |
| 7   | `/etc/zsh/zlogin`    | 登录 Shell     | 交互式登录时在 `zshrc` 之后                     |
| 8   | `$ZDOTDIR/.zlogin`   | 登录 Shell     | 同上                                     |
| 9   | `$ZDOTDIR/.zlogout`  | 登录 Shell 退出时 | `exec` 替换进程而终止时不读取                     |
| 10  | `/etc/zsh/zlogout`   | 登录 Shell 退出时 | 同上                                     |

- `/etc/zsh/zshenv` 是第一个被读取的配置文件，不可能存在更早的配置跳过它（除了启动选项`-d` 跳过全局文件，`-f` 跳过所有 rc ），我们应该将该文件按照每次都会被执行对待它；
- 注意， Zsh 中 logout 是**用户级先于系统级**的，体现的是一种**对称的清理逻辑**。如果 Shell 是因为 `exec` 替换成另一个进程而终止，则不会读取 logout 文件。

> 在我的经历中，文章开头讲到的网络代理的例子，就是把相关变量塞进了 `.zshrc` 中。（还有 `dconf` ，一个 GNOME 搞出来的、和环境变量有点像但是可以动态广播的机制，这个等到以后再讲）

## 系统级环境：`/etc/profile` 与 `/etc/profile.d/`

前文提到的 `/etc/profile`  这里集中再展开一点：

- **Bash**：交互式登录 Shell 会直接读取 `/etc/profile`。
- **Zsh**：Zsh 原生读取的是 `/etc/zprofile`，但很多发行版的 `/etc/zprofile` 会 `source /etc/profile`，所以 Zsh 登录 Shell 可能**间接**执行 `/etc/profile`。

> 在我的 Void 发行版上， `zprofile` 位于 `/etc/zsh/zprofile` ，可见很多规矩并不是一成不变的。

`/etc/profile` 可以包含变量赋值、`export`、条件判断、循环等 Shell 逻辑。它通常还会遍历 `/etc/profile.d/` 下的脚本。

`/etc/profile.d/` 不是 Shell 自动直接读取的目录，而是通常由 `/etc/profile` 遍历并 `source` 其中的 `*.sh` 文件。

- 它是否生效，取决于 `/etc/profile` 是否被读取。
- Bash 登录 Shell 通常会读。
- Zsh 登录 Shell 是否读，取决于发行版的 `/etc/zprofile` 是否 `source /etc/profile`。
- 这些脚本由当前登录 Shell 直接 source，不是交给 `/bin/sh` 子进程执行。因此应按 **POSIX sh 兼容语法**编写，避免 Bash/Zsh 特有语法；否则换一个 Shell 加载时就可能报错。

所以 `/etc/profile.d/` 适合放**登录时执行的模块化配置**，例如设置 `PATH`、`JAVA_HOME`、工具初始化脚本等，但要保持 POSIX 兼容。注意，遍历 `profile.d` 只是 `profile` 的约定行为，并没有更深层次的约束，你完全可以把 `profile` 中遍历相关的内容删除，这并不会导致系统拒绝启动——即便你完全没有理由这么做。

> 当 `/etc/` 下某项配置需要由多个文件共同参与时，往往会将文件夹取名为 `*.d/` 的形式，这是一种约定俗成而非强制标准：`.d` 是 directory 的缩写，最初用于区分同名配置文件与目录，使不同软件包或管理员可以各自提供配置片段。

## `/etc/environment` 与 PAM

`/etc/environment` 走另一条路。它由 PAM 的 `pam_env` 模块在登录时读取，文件内容是简单的 `NAME=VALUE`，每行一对，**不支持 `$PATH` 这样的变量展开，也不是 Shell 脚本**。常见于登录会话的 PAM 配置中启用了 `pam_env` 模块，其在会话阶段就会读取 `/etc/environment` ，和 Shell 完全无关。

> **PAM** 全称 **Pluggable Authentication Modules**，中文常译作“**可插拔认证模块**”。它是 Linux/Unix 系统里的一套认证框架：`ssh`、`login`、`sudo`、`su`、图形登录界面等程序不自己硬编码“怎么验证用户”，而是把认证、账户检查、会话初始化等工作交给 PAM，由 PAM 按配置调用一个个模块完成。“**可插拔**”的意思是：想换认证方式，比如密码改成指纹、LDAP 等方式，不需要改动源码，只要换 PAM 配置里的模块。在会话阶段， `pam_env` 模块被调用，此时将设置最基本的环境变量。

因此 `/etc/environment` 适合放少数**真正系统级、与 Shell 无关的变量**。想在里面写 `PATH="$PATH:/opt/foo/bin"` 是行不通的（这样只会有个真正字面上的 `$PATH` 的无效值在里面，这显然不符合预期），必须把完整路径字面量写出来。改完之后需要**重新登录**才生效， Shell 无法做到等效于 PAM 的行为。

## Runit 系统服务的环境

runit 服务启动时，环境会被清到一个干净的状态。Void 官方文档明确，每个服务都获得干净进程环境，无论它是如何启动或重启的，都会以相同的环境变量启动。这跟登录 Shell 里层层积累变量是两回事。

给系统服务加环境变量，`runit` 有两种常用做法：

**`conf` 文件**。服务目录下可以放一个 `conf`，服务的 `run` 脚本通常约定 `[ -r ./conf ] && . ./conf`，由 `/bin/sh` source。不少 Void 服务目录里已经有 `conf`，里面常见 `OPTS="--value ..."` 这样的形式。可以直接在里面 `export` 自定义变量：

```sh
# /etc/sv/myservice/conf
export MY_VAR="something"
export PATH="/usr/local/bin" # 这里覆盖了原本可能存在的 PATH ，不是良好的习惯！
# 一般使用 /usr/local/bin:$PATH 进行追加，而非覆盖。
```

**`env` 目录**。`env/` 是 `envdir`/`chpst -e` 常用的目录形式，不是 `runit` 自动读取的约定；需要在 `run` 脚本中显式加载。这种方式适合由外部工具写入变量，文件权限和内容更接近“数据”而非脚本。

> **`envdir`** 是 `daemontools` 工具集中的一个实用程序，其核心功能是**通过一个目录中的文件来设置环境变量，然后在此环境下运行指定的另一个程序**。具体规则是：目录中的每个文件对应一个环境变量，**文件名即变量名**，读取**整个文件内容并去掉末尾换行作为变量内容**；若文件为空（0字节），则会**取消设置**该变量。这种机制实现了配置与代码的分离，尤其适合管理多套环境（如开发、测试、生产），只需切换不同的目录即可一键切换整套环境变量，避免了在代码中硬编码配置。

如果不想动软件包提供的服务目录，Void 文档的建议是把整个服务目录复制到新名字下再改，因为 `xbps-install` 可能覆盖原目录。复制之后在新目录里加 `conf` 或 `env/`，再把 `/var/service` 下的链接指向新目录。

## 用户服务与 `TURNSTILE_ENV_DIR`

用户级服务由 `turnstile` 管理时，变量传递有一个专门的机制。`turnstile` 在用户会话里维护一个 `envdir`，服务脚本里通过 `$TURNSTILE_ENV_DIR` 引用它，用 `chpst -e` 包裹 `exec` 行：

```sh
exec chpst -e "$TURNSTILE_ENV_DIR" foo
```

这样服务拿到的变量与当前用户会话一致。更新这个共享 envdir 的工具是 `turnstile-update-runit-env`，可以从当前环境复制 export 的变量，也可以直接赋 `VAR=val`。和 `runit` 的 `env` 不同， `turnstile` 中每个服务所看到的环境是统一的。

> 可以直接访问 `$TURNSTILE_ENV_DIR` 看看都有哪些变量。但是要注意，该变量通常只在 turnstile 管理的服务环境中可见，并未导出到外部 Shell 环境中。在我的 Void 中，它指向 `~/.config/service-env/` 。

## 桌面会话与 `XDG_RUNTIME_DIR`

尽管桌面中也涉及大量通过环境变量传递的信息，比如 XDG 和桌面往往使用大量环境变量， 但是相关内容完全超出了当前进度，甚至连会话本身也未曾集中展开。比如常用的 `XDG_RUNTIME_DIR` 涉及会话管理器`logind`/`elogind`。相关内容至少会在进入桌面部分后再行讨论。

# 获取一个干净的环境用于调试

有时候我们需要一个干净的 Shell 环境来观察某些程序到底依赖什么环境变量，比如我要写一个自动切换壁纸的脚本，然而由于环境变量的单向继承机制，这个程序很可能拿不到桌面完整启动后的环境。好消息是，如果我们知道这个程序需要某个变量，而它的值是固定的（比如 `XDG_RUNTIME_DIR` 在大多数桌面下都是 `/run/user/$UID` ），我们就可以把这个环境变量写死送给这个脚本。

写死环境变量很简单，直接在运行脚本的命令前将变量简单加上即可，比如（ `UID` 在单用户桌面中几乎总是 `1000` ，可以写死）：

```sh
$ XDG_RUNTIME_DIR=/run/user/1000 wpaperctl reload
```

问题是我们很难知道一个程序到底需要什么变量——在桌面里直接运行时由于环境完整没有报错，在后台周期运行时又无法直接看到输出（当然使用 `logger` 放到系统日志里也是可行的），而想要判断程序到底需要哪些变量最好的方式就是报错输出。此时创造一个干净的 Shell 环境就很便捷了，一个实用的开启空环境的命令如下：

```sh
env -i /bin/bash --noprofile --norc
```

大致意图很好理解，不展开描述，退出直接 `exit` 即可。

# 你需要记住什么

- 环境变量只沿父子继承，可以在启动链条中注入，但不能向运行中进程“广播”；
- Bash/Zsh 按“登录/交互”组合加载不同启动文件；
- `/etc/profile.d` 由当前登录 Shell source，需 POSIX 兼容；
- `/etc/environment` 由 PAM `pam_env` 读取，不做 Shell 展开；
- 改 `/etc/environment` 或 PAM 环境后要重新登录；
- 改 runit/turnstile 服务环境后要重启服务。
