# Arch Linux 开发环境搭建指南

> 适用系统：Arch Linux（滚动更新）
> 更新日期：2026-11-30
> 说明：命令默认在普通用户下执行，需要提权的地方已写 `sudo`。文中软件版本为写作时的仓库版本，滚动更新后可能更新，命令不变。

---

## 目录

1. 安装原则
2. 系统更新与基础工具
3. 编辑器
4. 语言与构建工具
5. Node / pnpm 的版本管理（fnm + corepack）
6. 数据库、容器与虚拟化
7. fastfetch：显示开发环境版本与是否缺失
8. 装完自检
9. 常见问题

---

## 1. 安装原则

1. **优先用官方仓库**（`core` / `extra`），AUR 只在前者没有时用。
2. **不要 `sudo npm i -g`**。全局包会装到 `/usr/lib/node_modules`，和 pacman 冲突、需要 sudo、版本锁死。用版本管理器（第 5 节）。
3. **语言运行时尽量用版本管理器**（fnm、rustup、uv），不要全部依赖系统包。
4. **保持系统更新**，Arch 不支持"部分升级"，不要只 `pacman -Sy` 装单个包。

AUR 助手（你已装 `yay`，没有的话）：

```bash
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/yay.git /tmp/yay
cd /tmp/yay && makepkg -si
```

---

## 2. 系统更新与基础工具

```bash
sudo pacman -Syu
```

基础工具（`--needed` 会跳过已安装的包）：

```bash
sudo pacman -S --needed base-devel git curl wget openssh \
    man-db man-pages ripgrep fd fzf tree btop unzip zip less which
```

`base-devel` 包含 gcc、make 等编译工具，是编译 AUR 包的前提，必装。

---

## 3. 编辑器

```bash
sudo pacman -S --needed neovim code
```

- `code` 是 VS Code 的开源版本（Code - OSS），扩展市场可用。
- 需要微软官方版、登录同步设置：`yay -S visual-studio-code-bin`。
- JetBrains 系列没有官方仓库包，用 JetBrains Toolbox（AUR：`jetbrains-toolbox`）。

---

## 4. 语言与构建工具

### 4.1 C / C++

`base-devel` 已带 `gcc`、`make`。补齐常用工具链：

```bash
sudo pacman -S --needed clang cmake ninja gdb lldb valgrind
```

### 4.2 Python

```bash
sudo pacman -S --needed python python-pip python-virtualenv uv pipx
```

- `uv` 现在官方仓库就有，装依赖比 pip 快很多。
- 项目隔离用 `python -m venv .venv` 或 `uv venv`。
- 命令行工具用 `pipx install <工具>`，不要往系统 Python 里塞包。

### 4.3 Java

```bash
sudo pacman -S --needed jdk-openjdk        # 当前默认版本
# 需要特定版本时：
sudo pacman -S --needed jdk17-openjdk jdk21-openjdk
```

多版本切换：

```bash
archlinux-java status
sudo archlinux-java set java-21-openjdk
```

### 4.4 Rust

```bash
sudo pacman -S --needed rustup
rustup default stable
```

确认 `~/.cargo/bin` 在 PATH（fnm 的配置里一并处理）：

```bash
echo 'export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 4.5 Go / .NET / PHP / Ruby / Lua

```bash
sudo pacman -S --needed go dotnet-sdk php ruby lua
```

- `.NET`：`dotnet-sdk` 是开发包；只装 `dotnet-runtime` 只能跑不能编译。
- 验证：`go version`、`dotnet --version`、`php -v`、`ruby -v`、`lua -v`。

---

## 5. Node / pnpm 的版本管理（fnm + corepack）

### 5.1 为什么不用 sudo npm

`sudo npm i -g pnpm` 会把包装进 `/usr/lib/node_modules`：

- 与 pacman 管理的文件混在一起，升级/卸载容易冲突；
- 需要 sudo，容易产生 root 拥有的文件；
- Node 版本和全局包版本被锁死，换项目很痛苦。

正确做法是两层：

- **Node 本身**：用 `fnm`（或 `nvm`）管多版本；
- **pnpm / yarn**：用 `corepack` + 项目里的 `packageManager` 字段管版本。

### 5.2 安装 fnm

`fnm` 在官方 `extra` 仓库：

```bash
sudo pacman -S --needed fnm
```

在 `~/.bashrc` 末尾加：

```bash
eval "$(fnm env --use-on-cd --version-file-strategy recursive --shell bash)"
```

让 PATH 同时包含 cargo 和用户本地 bin（可放在同一处）：

```bash
export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"
```

重新加载：

```bash
source ~/.bashrc
```

### 5.3 安装并使用 Node

```bash
fnm install --lts
fnm default lts-latest
fnm list
node -v
npm -v
```

常用命令：

```bash
fnm install 22     # 装某个大版本
fnm use 22         # 当前 shell 切到 22
fnm default 22     # 设为默认
fnm list           # 查看已安装
```

### 5.4 项目级锁定 Node 版本

在项目根目录：

```bash
echo "22" > .node-version
```

因为配置了 `--use-on-cd`，`cd` 进目录会自动切换；版本没装会提示 `fnm install`。`.nvmrc` 同样支持。`--version-file-strategy recursive` 让子目录也能找到上层版本文件。

> **关键点**：用了 fnm 就不要再 `sudo pacman -S nodejs npm`。fnm 的 Node 全在用户目录，不需要 sudo。若系统里已经装了 nodejs，建议 `sudo pacman -Rns nodejs npm`，避免 `which node` 指向 `/usr/bin/node`。

### 5.5 pnpm 的版本控制

Node 22/24 LTS 自带 corepack（Node 25+ 不再内置），可以直接：

```bash
corepack enable                 # 在 fnm 的 node bin 目录生成 shim，无需 sudo
corepack use pnpm@latest        # 在项目里执行，写入 package.json
```

`package.json` 会多出：

```json
"packageManager": "pnpm@10.4.1+sha512...."
```

以后任何人（包括 CI）进项目都会自动使用这个 pnpm 版本。换版本：

```bash
corepack use pnpm@10.4.1
```

如果 `corepack` 不存在（Node 25+）：

```bash
npm i -g corepack
```

或者最省事：在 fnm 的 Node 下直接装（**不加 sudo**），每个 Node 版本各自隔离：

```bash
npm i -g pnpm
```

### 5.6 fnm / nvm / volta 对比

| 工具 | 来源 | 特点 | 适合 |
|---|---|---|---|
| **fnm** | `extra` | Rust 编写，启动快，`--use-on-cd` 自动切换 | 推荐，日常省心 |
| **nvm** | `extra` | 老牌，shell 函数实现，稍慢 | 教程多，习惯 nvm |
| **volta** | AUR | 按项目自动切 node/npm/yarn | 团队固定工具链 |

用 nvm 的话：

```bash
sudo pacman -S --needed nvm
# ~/.bashrc 中：
source /usr/share/nvm/init-nvm.sh
# 用法：
nvm install --lts
nvm use 22
```

---

## 6. 数据库、容器与虚拟化

### 6.1 数据库

```bash
sudo pacman -S --needed sqlite mariadb postgresql redis
```

MariaDB 首次使用需要初始化：

```bash
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
sudo systemctl enable --now mariadb
sudo mariadb-secure-installation
```

PostgreSQL 首次使用需要初始化数据目录：

```bash
sudo -u postgres initdb -D /var/lib/postgres/data
sudo systemctl enable --now postgresql
```

Redis：

```bash
sudo systemctl enable --now redis
```

按需开启，不用时 `sudo systemctl disable --now <服务名>`。

### 6.2 容器

Docker：

```bash
sudo pacman -S --needed docker docker-compose
sudo systemctl enable --now docker
sudo usermod -aG docker $USER      # 重新登录后生效
```

验证：

```bash
docker run --rm hello-world
```

不想用守护进程可以用 Podman：

```bash
sudo pacman -S --needed podman
podman run --rm hello-world
```

### 6.3 虚拟化

```bash
sudo pacman -S --needed qemu-full virt-manager libvirt edk2-ovmf
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt,kvm $USER    # 重新登录后生效
```

### 6.4 调试与网络

```bash
sudo pacman -S --needed strace ltrace tcpdump nmap wireshark-qt
sudo usermod -aG wireshark $USER      # 抓包不用 root，重新登录后生效
```

---

## 7. fastfetch：显示开发环境版本与是否缺失

Arch 官方仓库直接有：

```bash
sudo pacman -S --needed fastfetch
```

目标效果（`未安装` 在终端里为红色，`仅运行时` 为黄色）：

```
      /\          adorukw@Adorukw-AURORAX
     /  \         OS  Arch Linux x86_64
    /    \        Kernel  Linux 7.3.6-arch1-1
   /      \       Shell  bash 5.3.20
  /   ,,   \      Desktop Environment  KDE Plasma 6.8.3
 /   |  |   \     CPU  AMD Ryzen 7 5700X (16) @ 4.67 GHz
/_-''    ''-_\    Memory  4.37 GiB / 31.25 GiB (14%)

                  ── 编译 / 语言 ──
                  C/C++  16.2.1
                  Clang  23.1.5
                  Python  3.14.10
                  Node.js  未安装
                  Java  未安装
                  Rust  未安装
                  Go  1.27.4
                  C#  仅运行时（无 SDK）
                  PHP  8.5.13
                  Ruby  未安装
                  Lua  5.5.1
                  ── 构建 / 包管理 ──
                  pip  未安装
                  npm  未安装
                  pnpm  未安装
                  cargo  未安装
                  CMake  4.5.1
                  Make  4.4.1
                  Ninja  未安装
                  ── 工具 / 容器 ──
                  Git  2.56.1
                  Docker  未安装
                  Neovim  未安装
                  VS Code  未安装
```

### 7.1 原理

fastfetch 的 `command` 模块会执行一条命令，把输出当作这一行的值：

```jsonc
{ "type": "command", "key": "Rust", "text": "bash ~/.config/fastfetch/dev-env.sh rustc" }
```

`dev-env.sh` 先用 `command -v` 判断工具是否存在：

- 存在 → 提取版本号；
- 不存在 → 输出红色「未安装」，而不是让 shell 报错。

### 7.2 检查脚本

保存为 `~/.config/fastfetch/dev-env.sh`，并 `chmod +x`：

```bash
#!/usr/bin/env bash
# ~/.config/fastfetch/dev-env.sh
# 用法: dev-env.sh <二进制名>
# 新增工具：在 config.jsonc 里复制一个 command 模块，改 key 和二进制名；
# 版本号格式特殊时，在下面的 case 里加一条，否则回退到 "<命令> --version"。

red=$'\e[31m'
yellow=$'\e[33m'
reset=$'\e[0m'

bin=${1:?用法: dev-env.sh <二进制名>}

if ! command -v "$bin" >/dev/null 2>&1; then
    printf '%s未安装%s\n' "$red" "$reset"
    exit 0
fi

get_version() {
    case $bin in
        gcc)      gcc -dumpfullversion ;;
        clang)    clang --version | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' | head -n1 ;;
        python3)  python3 -V 2>&1 | awk '{print $2}' ;;
        node)     node -v | sed 's/^v//' ;;
        javac)    javac -version 2>&1 | awk '{print $2}' ;;
        rustc)    rustc -V | awk '{print $2}' ;;
        go)       go version | awk '{print $3}' | sed 's/^go//' ;;
        dotnet)   dotnet --version 2>/dev/null \
                      || printf '%s仅运行时（无 SDK）%s' "$yellow" "$reset" ;;
        php)      php -v 2>/dev/null | head -n1 | awk '{print $2}' ;;
        ruby)     ruby -v | awk '{print $2}' ;;
        lua)      lua -v 2>&1 | awk '{print $2}' ;;
        pip)      pip --version | awk '{print $2}' ;;
        npm)      npm -v ;;
        pnpm)     pnpm -v ;;
        cargo)    cargo -V | awk '{print $2}' ;;
        cmake)    cmake --version | head -n1 | awk '{print $3}' ;;
        make)     make --version | head -n1 | awk '{print $3}' ;;
        ninja)    ninja --version ;;
        git)      git --version | awk '{print $3}' ;;
        docker)   docker --version | grep -oE '[0-9]+\.[0-9]+\.[0-9]+' ;;
        nvim)     nvim --version | head -n1 | awk '{print $2}' ;;
        code)     code --version | head -n1 ;;
        *)        "$bin" --version 2>&1 | head -n1 ;;
    esac
}

v=$(get_version | head -n1)
printf '%s\n' "${v:-?}"
```

```bash
chmod +x ~/.config/fastfetch/dev-env.sh
```

单独测试某个工具：

```bash
bash ~/.config/fastfetch/dev-env.sh rustc
```

### 7.3 fastfetch 主配置

保存为 `~/.config/fastfetch/config.jsonc`：

```jsonc
{
    "$schema": "https://github.com/fastfetch-cli/fastfetch/raw/dev/doc/json_schema.json",
    "logo": {
        "type": "small",
        "padding": { "right": 4 }
    },
    "display": {
        "separator": "  "
    },
    "modules": [
        "title",
        "os",
        "kernel",
        "uptime",
        "packages",
        "shell",
        "de",
        "cpu",
        "memory",
        { "type": "break" },

        // ── 开发环境：已安装显示版本，未安装显示红色“未安装” ──
        // 增删条目只需复制一个 command 模块，改 key 和最后的二进制名
        { "type": "custom", "format": "{#bright_black}── 编译 / 语言 ──" },
        { "type": "command", "key": "C/C++",   "text": "bash ~/.config/fastfetch/dev-env.sh gcc" },
        { "type": "command", "key": "Clang",   "text": "bash ~/.config/fastfetch/dev-env.sh clang" },
        { "type": "command", "key": "Python",  "text": "bash ~/.config/fastfetch/dev-env.sh python3" },
        { "type": "command", "key": "Node.js", "text": "bash ~/.config/fastfetch/dev-env.sh node" },
        { "type": "command", "key": "Java",    "text": "bash ~/.config/fastfetch/dev-env.sh javac" },
        { "type": "command", "key": "Rust",    "text": "bash ~/.config/fastfetch/dev-env.sh rustc" },
        { "type": "command", "key": "Go",      "text": "bash ~/.config/fastfetch/dev-env.sh go" },
        { "type": "command", "key": "C#",      "text": "bash ~/.config/fastfetch/dev-env.sh dotnet" },
        { "type": "command", "key": "PHP",     "text": "bash ~/.config/fastfetch/dev-env.sh php" },
        { "type": "command", "key": "Ruby",    "text": "bash ~/.config/fastfetch/dev-env.sh ruby" },
        { "type": "command", "key": "Lua",     "text": "bash ~/.config/fastfetch/dev-env.sh lua" },

        { "type": "custom", "format": "{#bright_black}── 构建 / 包管理 ──" },
        { "type": "command", "key": "pip",     "text": "bash ~/.config/fastfetch/dev-env.sh pip" },
        { "type": "command", "key": "npm",     "text": "bash ~/.config/fastfetch/dev-env.sh npm" },
        { "type": "command", "key": "pnpm",    "text": "bash ~/.config/fastfetch/dev-env.sh pnpm" },
        { "type": "command", "key": "cargo",   "text": "bash ~/.config/fastfetch/dev-env.sh cargo" },
        { "type": "command", "key": "CMake",   "text": "bash ~/.config/fastfetch/dev-env.sh cmake" },
        { "type": "command", "key": "Make",    "text": "bash ~/.config/fastfetch/dev-env.sh make" },
        { "type": "command", "key": "Ninja",   "text": "bash ~/.config/fastfetch/dev-env.sh ninja" },

        { "type": "custom", "format": "{#bright_black}── 工具 / 容器 ──" },
        { "type": "command", "key": "Git",     "text": "bash ~/.config/fastfetch/dev-env.sh git" },
        { "type": "command", "key": "Docker",  "text": "bash ~/.config/fastfetch/dev-env.sh docker" },
        { "type": "command", "key": "Neovim",  "text": "bash ~/.config/fastfetch/dev-env.sh nvim" },
        { "type": "command", "key": "VS Code", "text": "bash ~/.config/fastfetch/dev-env.sh code" },

        { "type": "break" },
        "colors"
    ]
}
```

配置好之后直接运行：

```bash
fastfetch
```

### 7.4 增删工具

在 `config.jsonc` 里复制一行，改 `key` 和最后的二进制名：

```jsonc
{ "type": "command", "key": "Zig", "text": "bash ~/.config/fastfetch/dev-env.sh zig" }
```

如果版本号格式特殊，在 `dev-env.sh` 的 `case` 里加分支；不加也能用，会回退到 `zig --version`。

### 7.5 注意 PATH

脚本用 `command -v` 判断，所以：

- `rustup` 装的 Rust 在 `~/.cargo/bin`；
- fnm 装的 Node 在 `~/.local/share/fnm/...`；
- `pipx` / `uv` 装的东西在 `~/.local/bin`。

这三处都要在 PATH 里，否则会误报「未安装」：

```bash
export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"
eval "$(fnm env --use-on-cd --version-file-strategy recursive --shell bash)"
```

### 7.6 可选：打开终端自动显示

放到 `~/.bashrc` 末尾（只对交互式 shell 生效）：

```bash
[[ $- == *i* ]] && fastfetch
```

不想要就删掉这一行。

---

## 8. 装完自检

```bash
# 系统
uname -r
# 编译与语言
gcc --version | head -1
clang --version | head -1
python3 -V
node -v && npm -v && pnpm -v
java -version
rustc -V && cargo -V
go version
dotnet --version
# 工具
git --version
cmake --version | head -1
docker --version
# 最终验收
fastfetch
```

`which node` 应指向 `~/.local/share/fnm/...`，而不是 `/usr/bin/node`。

---

## 9. 常见问题

**Q：`sudo pacman -S` 报 "failed to commit transaction (conflicting files)"？**
先完整升级 `sudo pacman -Syu`，不要只装单个包。文件冲突时用 `pacman -Qo <文件路径>` 查归属。

**Q：`fnm: command not found`？**
`~/.bashrc` 里的 `eval "$(fnm env ...)"` 没生效，确认已 `source ~/.bashrc` 或重开终端。

**Q：`which node` 还是 `/usr/bin/node`？**
系统装过 nodejs，且 PATH 顺序不对。卸载系统 Node（`sudo pacman -Rns nodejs npm`），并确保 fnm 初始化在 PATH 设置之后执行。

**Q：每次 `cd` 提示 Node 版本未安装？**
项目里的 `.node-version` 要求的版本没装，`fnm install` 即可。

**Q：fastfetch 报 `invalid color code`？**
颜色名要写完整，比如 `{#bright_black}`，不能写 `{#dim}`。

**Q：fastfetch 里「未安装」不显示红色？**
说明当前终端不支持 ANSI 颜色，或者用了 `fastfetch --pipe`。正常终端下没问题。

**Q：Docker 提示 permission denied？**
`sudo usermod -aG docker $USER` 后要**重新登录**（或 `newgrp docker`）才生效。

**Q：MariaDB / PostgreSQL 启动失败？**
先确认执行过第 6.1 节的初始化命令，再 `systemctl status <服务名>` 看日志。

**Q：pacman 和 AUR 包版本冲突？**
AUR 包会覆盖仓库包，升级时容易冲突。尽量优先仓库包，AUR 只用于仓库没有的软件。
