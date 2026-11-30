# Debian 开发环境搭建指南

> 适用系统：Debian 13（trixie）为主，Debian 12（bookworm）差异会单独标注
> 更新日期：2026-11-30
> 说明：命令默认在普通用户下执行，需要提权的地方已写 `sudo`。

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
9. Debian 与 Arch 的主要差异
10. 常见问题

---

## 1. 安装原则

1. **优先用 `apt` 官方仓库**，版本旧但稳定，适合课程和日常开发。
2. **不要 `sudo npm i -g`**。全局包会装到 `/usr/lib/node_modules`，和 apt 冲突、需要 sudo、版本锁死。用第 5 节的版本管理器。
3. **语言运行时尽量用版本管理器**（fnm、rustup、uv），Debian 仓库的版本通常偏旧。
4. **不要混用第三方源和官方源装同一个包**，升级时容易冲突。
5. Debian 默认**不装 sudo** 的极简安装，需要先 `su -` 然后：

```bash
apt update && apt install sudo
usermod -aG sudo 你的用户名
```

重新登录后才有 sudo 权限。

---

## 2. 系统更新与基础工具

```bash
sudo apt update
sudo apt full-upgrade
```

基础工具：

```bash
sudo apt install -y build-essential git curl wget ca-certificates openssh-client \
    man-db manpages ripgrep fd-find fzf tree btop unzip zip less
```

说明：

- `build-essential` 包含 gcc、g++、make、libc 开发头文件，是编译的前提。
- Debian 的 `fd-find` 装出来的命令叫 **`fdfind`**（避免和别的包冲突）。想用 `fd` 这个名字：

```bash
mkdir -p ~/.local/bin
ln -sf "$(command -v fdfind)" ~/.local/bin/fd
```

- Debian 的 `bat` 包命令叫 `batcat`，需要的话同理做软链。

---

## 3. 编辑器

```bash
sudo apt install -y neovim
```

VS Code 不在 Debian 主仓库，用官方源（`extrepo` 方式最省事）：

```bash
sudo apt install -y extrepo
sudo extrepo enable vscode
sudo apt update
sudo apt install -y code
```

或者去官网下载 `.deb` 后 `sudo apt install ./code_*.deb`。

JetBrains 系列用 JetBrains Toolbox 官方脚本安装。

---

## 4. 语言与构建工具

### 4.1 C / C++

```bash
sudo apt install -y clang cmake ninja-build gdb lldb valgrind
```

`build-essential` 已带 gcc / g++ / make，这里补齐 clang 和现代构建工具。

### 4.2 Python

```bash
sudo apt install -y python3 python3-pip python3-venv pipx
```

`uv` 用官方安装脚本（比 apt 版本新）：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

> **Debian 12+ 的重要变化（PEP 668）**：系统 Python 被标记为 "externally managed"，直接 `pip install xxx` 会被拒绝。
>
> 正确做法：
>
> ```bash
> python3 -m venv .venv && source .venv/bin/activate
> pip install 包名
> ```
>
> 或者用 `uv venv` / `uv pip install`；命令行工具用 `pipx install 工具名`。
>
> 实在要全局装（不推荐）：`pip install --break-system-packages 包名`。

### 4.3 Java

```bash
sudo apt install -y default-jdk          # Debian 13 为 OpenJDK 21
# 需要特定版本：
sudo apt install -y openjdk-17-jdk openjdk-21-jdk
```

多版本切换：

```bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

### 4.4 Rust

Debian 仓库的 rustc 版本通常较旧，推荐用 rustup：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
rustc -V && cargo -V
```

`~/.cargo/bin` 要进 PATH（安装脚本会自动写入 `~/.profile`，bash 用户确认一下）：

```bash
echo 'export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### 4.5 Go / .NET / PHP / Ruby / Lua

```bash
sudo apt install -y golang-go php-cli ruby-full lua5.4
```

`.NET` 需要微软源（Debian 13）：

```bash
wget https://packages.microsoft.com/config/debian/13/packages-microsoft-prod.deb -O /tmp/ms-prod.deb
sudo dpkg -i /tmp/ms-prod.deb
sudo apt update
sudo apt install -y dotnet-sdk-8.0
```

Debian 12 把上面的 `13` 换成 `12`。只装 `dotnet-runtime-8.0` 只能运行、不能编译，开发要装 `dotnet-sdk`。

---

## 5. Node / pnpm 的版本管理（fnm + corepack）

### 5.1 为什么不用 Debian 的 nodejs / sudo npm

- Debian 13 仓库的 Node.js 是 20.x，Debian 12 是 18.x，都比较旧，而且不能多版本共存。
- `sudo npm i -g` 会把包装进 `/usr/lib/node_modules`，与 apt 冲突、需要 sudo、版本锁死。

正确做法：

- **Node 本身**：用 `fnm`（或 `nvm`）管多版本；
- **pnpm / yarn**：用 `corepack` + 项目里的 `packageManager` 字段管版本。

### 5.2 安装 fnm

Debian 仓库没有 fnm，用官方安装脚本（装到用户目录，不需要 sudo）：

```bash
curl -fsSL https://fnm.vercel.app/install | bash
```

安装完成后重开终端，或在 `~/.bashrc` 里手动加：

```bash
eval "$(fnm env --use-on-cd --version-file-strategy recursive --shell bash)"
```

并确保 PATH 包含 cargo 和用户本地 bin：

```bash
export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"
```

```bash
source ~/.bashrc
fnm --version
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

> 如果系统里已经用 apt 装过 `nodejs`，建议卸载，避免 `which node` 指向 `/usr/bin/node`：
>
> ```bash
> sudo apt remove --purge nodejs npm
> ```

### 5.4 项目级锁定 Node 版本

```bash
echo "22" > .node-version
```

配置了 `--use-on-cd` 后，进入目录会自动切换；版本没装会提示 `fnm install`。`.nvmrc` 同样支持。

### 5.5 pnpm 的版本控制

Node 22/24 LTS 自带 corepack（Node 25+ 不再内置）：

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

如果 `corepack` 不存在：

```bash
npm i -g corepack
```

或者直接装 pnpm（**不加 sudo**，每个 Node 版本隔离）：

```bash
npm i -g pnpm
```

### 5.6 备选：NodeSource 源

不想用版本管理器、只需要一个较新的 Node，可以用 NodeSource：

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

缺点：只有一个版本，升级要换源，不如 fnm 灵活。

### 5.7 fnm / nvm / volta 对比

| 工具 | 来源 | 特点 | 适合 |
|---|---|---|---|
| **fnm** | 官方脚本 | Rust 编写，启动快，`--use-on-cd` 自动切换 | 推荐 |
| **nvm** | 官方脚本 | 老牌，shell 函数实现，稍慢 | 教程多，习惯 nvm |
| **volta** | 官方脚本 | 按项目自动切 node/npm/yarn | 团队固定工具链 |

nvm：

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/HEAD/install.sh | bash
source ~/.bashrc
nvm install --lts
nvm use 22
```

---

## 6. 数据库、容器与虚拟化

### 6.1 数据库

```bash
sudo apt install -y sqlite3 mariadb-server postgresql redis-server
```

Debian 安装时已经自动初始化数据目录，直接启用即可：

```bash
sudo systemctl enable --now mariadb
sudo mysql_secure_installation

sudo systemctl enable --now postgresql

sudo systemctl enable --now redis-server
```

按需开启，不用时 `sudo systemctl disable --now <服务名>`。

### 6.2 容器

Docker（Debian 仓库版本）：

```bash
sudo apt install -y docker.io docker-compose
sudo systemctl enable --now docker
sudo usermod -aG docker $USER      # 重新登录后生效
```

需要更新的 Docker / Compose v2，用官方源：

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/debian $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

验证：

```bash
docker run --rm hello-world
```

Podman：

```bash
sudo apt install -y podman
podman run --rm hello-world
```

### 6.3 虚拟化

```bash
sudo apt install -y qemu-system-x86 virt-manager libvirt-daemon-system libvirt-clients bridge-utils
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt,kvm $USER    # 重新登录后生效
```

### 6.4 调试与网络

```bash
sudo apt install -y strace ltrace tcpdump nmap wireshark
sudo dpkg-reconfigure wireshark-common     # 选择“是”，允许非 root 抓包
sudo usermod -aG wireshark $USER           # 重新登录后生效
```

---

## 7. fastfetch：显示开发环境版本与是否缺失

### 7.1 安装

**Debian 13（trixie）**：官方仓库自带。

```bash
sudo apt install -y fastfetch
```

**Debian 12（bookworm）**：仓库没有，二选一。

方案 A：GitHub Release 的 deb 包（简单可靠）

```bash
# 去 https://github.com/fastfetch-cli/fastfetch/releases 下载最新的 fastfetch-linux-amd64.deb
sudo apt install ./fastfetch-linux-amd64.deb
```

方案 B：加 bookworm-backports（如果有该包）

```bash
echo "deb http://deb.debian.org/debian bookworm-backports main" | \
    sudo tee /etc/apt/sources.list.d/backports.list
sudo apt update
sudo apt install -t bookworm-backports fastfetch
```

安装后确认版本：

```bash
fastfetch --version
```

> 本文配置需要 fastfetch 2.x 的 `command` 模块，Debian 13 仓库版本满足要求。

### 7.2 目标效果

（`未安装` 在终端里为红色，`仅运行时` 为黄色）

```
      /\          user@debian
     /  \         OS  Debian GNU/Linux 13 x86_64
    /    \        Kernel  Linux 6.12.x-amd64
   /      \       Shell  bash 5.2.37
  /   ,,   \      Desktop Environment  KDE Plasma
 /   |  |   \     CPU  Intel Core i5
/_-''    ''-_\    Memory  3.1 GiB / 15.5 GiB

                  ── 编译 / 语言 ──
                  C/C++  14.2.0
                  Clang  19.1.7
                  Python  3.13.5
                  Node.js  未安装
                  Java  未安装
                  Rust  未安装
                  Go  1.24.4
                  C#  未安装
                  PHP  8.4.11
                  Ruby  未安装
                  Lua  5.4.7
                  ── 构建 / 包管理 ──
                  pip  未安装
                  npm  未安装
                  pnpm  未安装
                  cargo  未安装
                  CMake  3.31.6
                  Make  4.4.1
                  Ninja  未安装
                  ── 工具 / 容器 ──
                  Git  2.47.3
                  Docker  未安装
                  Neovim  未安装
                  VS Code  未安装
```

### 7.3 原理

fastfetch 的 `command` 模块会执行一条命令，把输出当作这一行的值：

```jsonc
{ "type": "command", "key": "Rust", "text": "bash ~/.config/fastfetch/dev-env.sh rustc" }
```

`dev-env.sh` 先用 `command -v` 判断工具是否存在：存在就提取版本号，不存在就输出红色「未安装」，而不是让 shell 报错。

### 7.4 检查脚本

保存为 `~/.config/fastfetch/dev-env.sh`：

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

单独测试：

```bash
bash ~/.config/fastfetch/dev-env.sh rustc
```

### 7.5 fastfetch 主配置

保存为 `~/.config/fastfetch/config.jsonc`（与 Arch 版完全一致）：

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

运行：

```bash
fastfetch
```

### 7.6 增删工具

复制一行改 `key` 和二进制名：

```jsonc
{ "type": "command", "key": "Zig", "text": "bash ~/.config/fastfetch/dev-env.sh zig" }
```

版本格式特殊就在 `dev-env.sh` 的 `case` 里加分支，不加会回退到 `zig --version`。

### 7.7 注意 PATH

脚本靠 `command -v` 判断，下面这些目录必须在 PATH 里：

- `~/.cargo/bin`（rustup 装的 Rust）
- `~/.local/share/fnm/...`（fnm 装的 Node）
- `~/.local/bin`（pipx、uv、自己做的 `fd` 软链）

```bash
export PATH="$HOME/.cargo/bin:$HOME/.local/bin:$PATH"
eval "$(fnm env --use-on-cd --version-file-strategy recursive --shell bash)"
```

### 7.8 可选：打开终端自动显示

`~/.bashrc` 末尾：

```bash
[[ $- == *i* ]] && fastfetch
```

---

## 8. 装完自检

```bash
uname -r
gcc --version | head -1
clang --version | head -1
python3 -V
node -v && npm -v && pnpm -v
java -version
rustc -V && cargo -V
go version
dotnet --version
git --version
cmake --version | head -1
docker --version
fastfetch
```

`which node` 应指向 fnm 的目录（`~/.local/share/fnm/...`），而不是 `/usr/bin/node`。

---

## 9. Debian 与 Arch 的主要差异

| 项目 | Arch | Debian |
|---|---|---|
| 包管理 | `pacman -S` / AUR | `apt install` / 官方源 |
| 基础编译包 | `base-devel` | `build-essential` |
| fd 命令名 | `fd` | `fdfind`（需软链成 `fd`） |
| bat 命令名 | `bat` | `batcat`（需软链成 `bat`） |
| Python pip | 相对自由 | PEP 668 限制，必须 venv / pipx / uv |
| Node | 仓库较新 | 仓库偏旧（13 是 20.x），推荐 fnm |
| fastfetch | `extra` 仓库 | Debian 13 起官方仓库；12 用 deb 包 |
| VS Code | `code`（社区包） | 微软源 + `code` |
| Docker | `docker` 包 | `docker.io` 或官方源 |
| 服务管理 | systemd | systemd（相同） |
| 更新策略 | 滚动更新 | 固定版本 + 安全更新 |

---

## 10. 常见问题

**Q：`sudo: command not found`？**
极简安装没装 sudo，先 `su -`，然后 `apt install sudo && usermod -aG sudo 用户名`，重新登录。

**Q：`pip install` 报 `externally-managed-environment`？**
Debian 12+ 的 PEP 668 保护。用 venv、`uv` 或 `pipx`，不要 `--break-system-packages`（除非你清楚后果）。

**Q：`fd: command not found`？**
Debian 装的是 `fdfind`，按第 2 节做软链。

**Q：`apt update` 报 GPG / NO_PUBKEY 错误？**
第三方源（Docker、微软、VS Code）的 key 没导入或过期。按对应章节重新导入 key，或删掉 `/etc/apt/sources.list.d/` 里失效的源。

**Q：`fnm: command not found`？**
`~/.bashrc` 里没加载 fnm。确认有 `eval "$(fnm env ...)"`，然后 `source ~/.bashrc`。

**Q：`which node` 还是 `/usr/bin/node`？**
apt 装过 nodejs。`sudo apt remove --purge nodejs npm`，并确保 fnm 初始化在 PATH 设置之后。

**Q：每次 `cd` 提示 Node 版本未安装？**
项目里的 `.node-version` 要求版本没装，`fnm install` 即可。

**Q：fastfetch 报 `invalid color code`？**
颜色名写完整，比如 `{#bright_black}`，不能写 `{#dim}`。

**Q：Docker 提示 permission denied？**
`sudo usermod -aG docker $USER` 后必须重新登录（或 `newgrp docker`）。

**Q：Wireshark 普通用户抓不了包？**
`sudo dpkg-reconfigure wireshark-common` 选“是”，再把用户加入 `wireshark` 组，重新登录。

**Q：Debian 12 装不上 fastfetch？**
官方仓库没有，用第 7.1 节的 GitHub deb 包方案。
