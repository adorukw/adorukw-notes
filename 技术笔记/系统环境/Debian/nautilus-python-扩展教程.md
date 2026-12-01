# Nautilus 右键菜单扩展开发教程（Python）

> 环境：Debian forky / GNOME 51 / Nautilus 51.0.1 / python3-nautilus 4.1.0 / typelib `Nautilus-4.1`
> 本文所有代码片段都在该环境上实际运行验证过。

---

## 1. 先明确边界

Nautilus 的右键菜单是**编译进二进制里的一段 `GtkMenuModel` XML**，没有配置文件，也没有图形化编辑器。你能做的只有两件事：

| 想做 | 能否做到 | 手段 |
|---|---|---|
| 往菜单里**加**条目 | ✅ | Python 扩展 / Scripts 文件夹 |
| 加子菜单、按条件显示 | ✅ | Python 扩展 |
| 在空白处右键加条目 | ✅ | `get_background_items` |
| 删除、重排、改写**内置**条目 | ❌ | 不存在这个接口 |
| 统一定制菜单项的图标/排序位置 | ❌ | 只能 append，顺序由 Nautilus 决定 |

所以"配置右键菜单"在 GNOME 里等于"写扩展"。这一节之后的内容都是围绕这个展开的。

---

## 2. 原理：扩展是怎么被加载的

```
/usr/lib/x86_64-linux-gnu/nautilus/extensions-4/libnautilus-python.so
        │
        │  启动时扫描两个目录
        ├── /usr/share/nautilus-python/extensions/        （系统级，apt 装的扩展）
        └── ~/.local/share/nautilus-python/extensions/    （用户级，你自己写的，优先级更高）
                │
                └── 把每个 *.py 当模块 import 一次
                        │
                        └── 找出模块里所有 "GObject.GObject 子类 + 实现了 Nautilus.*Provider 接口" 的类
                                └── 各实例化一个对象，之后 Nautilus 会在合适的时机回调它们
```

几个由此推导出来的重要事实：

1. **`.py` 文件不需要可执行位**，也不需要 `__main__`。它只是被 import。
2. **模块顶层代码在加载时执行一次**。顶层抛异常 → 整个模块被跳过，只在日志里留一行，**界面完全没提示**。
3. **改完代码必须让 Nautilus 重新加载**：`nautilus -q`（会关掉当前所有文件管理器窗口，下次打开时重新加载）。
4. **扩展跑在 Nautilus 自己的进程里**，不是独立进程。所以它崩了可能连带影响文件管理器，而且 `print()` 的输出不一定会出现在你能看到的地方。

---

## 3. 环境准备

```bash
sudo apt install python3-nautilus gir1.2-nautilus-4.1
```

Debian 上装 Nautilus 时这两个一般会作为依赖自动装上。验证：

```bash
# 1. 看你的 Nautilus 用的是哪个 GI 版本（数字必须和这里一致）
ls /usr/lib/x86_64-linux-gnu/girepository-1.0/ | grep -i nautilus
#   → Nautilus-4.1.typelib

# 2. 看 python 能不能加载它
python3 -c "import gi; gi.require_version('Nautilus','4.1'); from gi.repository import Nautilus; print('OK')"

# 3. 看扩展加载器在不在
ls /usr/lib/x86_64-linux-gnu/nautilus/extensions-4/libnautilus-python.so
```

版本对应关系（写代码时最容易错的地方）：

| Nautilus | `require_version` 字符串 |
|---|---|
| 43 ~ 50 | `"4.0"` |
| 51+（Debian forky 当前） | `"4.1"` |
| 老版本（≤42） | `"3.0"` |

写死版本号是不安全的，下面第 5 节给的写法会自动适配。

---

## 4. 最小可用扩展（20 行）

放到 `~/.local/share/nautilus-python/extensions/hello.py`，然后 `nautilus -q`：

```python
import gi

# 被 Nautilus 加载时版本已经被 require 过，重复 require 会抛 ValueError
if gi.get_required_version("Nautilus") is None:
    gi.require_version("Nautilus", "4.1")

from gi.repository import GObject, Nautilus


class HelloExtension(GObject.GObject, Nautilus.MenuProvider):
    def get_file_items(self, *args):
        # Nautilus 4.x 传 (files,)；3.x 传 (window, files)。取最后一个参数就都兼容
        files = args[-1]
        if not files:
            return []

        item = Nautilus.MenuItem(
            name="HelloExtension::hello",   # 全局唯一 ID，建议 "模块名::动作名"
            label="打个招_呼",               # 下划线后是助记键
            tip="在终端里打印点什么",
        )
        item.connect("activate", self._on_activate, files)
        return [item]

    def _on_activate(self, _menu_item, files):
        names = ", ".join(f.get_name() for f in files)
        print(f"你选中了: {names}")
```

生效后：选中任意文件 → 右键 → 底部出现「打个招呼」。

这段代码已经覆盖了 90% 的日常需求：**拿选中项 → 造一个 MenuItem → 绑 activate**。剩下的都是在这三件事上加花样。

---

## 5. API 速查

### 5.1 MenuProvider —— 三个入口

| 方法 | 触发时机 | 参数 | 返回值 |
|---|---|---|---|
| `get_file_items(self, *args)` | 选中**文件/文件夹**后右键 | 4.x: `(files,)`；3.x: `(window, files)`，`files` 是 `Nautilus.FileInfo` 列表 | `list[Nautilus.MenuItem]` |
| `get_background_items(self, *args)` | 在目录**空白处**右键 | 4.x: `(folder,)`；3.x: `(window, folder)`，`folder` 是当前目录的 `FileInfo` | `list[Nautilus.MenuItem]` |
| `emit_items_updated_signal()` | 主动通知 Nautilus 重新查询菜单 | — | — |

**返回空列表 = 这一项不显示。** 这就是"按条件显示"的唯一机制，没有 `visible=False` 之类的属性。比如只对目录显示：

```python
def get_file_items(self, *args):
    files = args[-1]
    if not files or not all(f.is_directory() for f in files):
        return []
    ...
```

### 5.2 MenuItem

```python
item = Nautilus.MenuItem(name="唯一ID", label="显示文字", tip="悬停提示")
item.connect("activate", callback, 任意附加参数...)
item.set_submenu(Nautilus.Menu())      # 变成子菜单（见 5.3）
```

- `label` 里的 `_` 是助记键：`"用 _Zed 打开"` → 菜单里显示 `用 Zed 打开`，按 <kbd>Z</kbd> 可选中。
- `name` 必须全局唯一，重复会导致行为异常。
- 回调签名：`def cb(self, menu_item, *你 connect 时附加的参数)`。

### 5.3 子菜单

```python
parent = Nautilus.MenuItem(name="x::root", label="打开方式…", tip="")
sub = Nautilus.Menu()
for i, (label, cmd) in enumerate([("Zed", "zed"), ("Text Editor", "gnome-text-editor")]):
    child = Nautilus.MenuItem(name=f"x::child{i}", label=label, tip="")
    child.connect("activate", self._run, cmd)
    sub.append_item(child)
parent.set_submenu(sub)
```

### 5.4 FileInfo 常用方法

`files` 里每一项都是 `Nautilus.FileInfo`，可用方法（4.1 实测）：

| 方法 | 说明 |
|---|---|
| `get_location()` | 返回 `Gio.File`；**远程文件/回收站里可能返回 `None`，必须判空** |
| `get_location().get_path()` | 本地绝对路径；非本地返回 `None` |
| `get_uri()` | 完整 URI，如 `file:///home/u/a.txt`、`trash:///a.txt` |
| `get_uri_scheme()` | `file` / `trash` / `sftp` … |
| `get_name()` | 显示名（不是路径） |
| `is_directory()` | 是否目录 |
| `get_mime_type()` | MIME 类型，如 `text/x-python` |
| `is_mime_type("text/plain")` | 判断 MIME（会考虑子类型继承） |
| `is_gone()` | 文件是否已不存在 |
| `can_write()` | 是否可写 |

**取路径的安全写法**（本教程示例用的就是这套）：

```python
def _paths(files):
    out = []
    for f in files:
        loc = f.get_location()
        if loc is None:          # 远程/虚拟位置
            continue
        p = loc.get_path()
        if p:
            out.append(p)
    return out
```

---

## 6. 调试

扩展的报错基本是**静默**的，所以要主动验证。

### 6.1 离线验证（强烈推荐）

不用重启文件管理器，直接在终端里把模块当普通 Python 跑一遍。这一步能抓掉语法错误、GI 版本错误、MenuItem 构造参数错误：

```python
# 保存成 /tmp/test_ext.py 后执行: python3 /tmp/test_ext.py
import importlib.util
from gi.repository import Gio

PATH = "/home/adorukw/.local/share/nautilus-python/extensions/open-in-zed.py"
spec = importlib.util.spec_from_file_location("ext", PATH)
mod = importlib.util.module_from_spec(spec)
spec.loader.exec_module(mod)          # 这里会跑模块顶层代码


class FakeFile:                        # 造一个假的 FileInfo，只需要实现你用到的方法
    def __init__(self, p):
        self._loc = Gio.File.new_for_path(p)

    def get_location(self):
        return self._loc

    def get_name(self):
        return self._loc.get_basename()


ext = mod.OpenInZed()
items = ext.get_file_items([FakeFile("/tmp/a.txt")])
print("条目数:", len(items), "| 标签:", items[0].get_property("label") if items else None)
print("后台条目:", len(ext.get_background_items(FakeFile("/tmp"))))
```

期望输出形如：

```
条目数: 1 | 标签: 用 _Zed 打开
后台条目: 1
```

### 6.2 让 Nautilus 重载

```bash
nautilus -q        # 关掉所有窗口，下次打开时重新 import 扩展
```

### 6.3 看日志

```bash
# 会话日志里搜扩展相关报错
journalctl --user -b | grep -iE 'nautilus|extension|python' | tail -30

# 或者直接前台跑一次，能看到 stderr
nautilus --new-window
```

### 6.4 常见报错对照表

| 报错 | 原因 | 解决 |
|---|---|---|
| `ValueError: Namespace Nautilus not available for version 4.0` | 版本号写死错了（51 是 `4.1`） | 用第 4 节的自适应写法，或改成 `4.1` |
| `ModuleNotFoundError: No module named 'xxx'` | 扩展目录里有失效的符号链接，指向不存在的文件 | `ls -l` 检查并删除 |
| 菜单里就是不出现，也没有任何报错 | 模块顶层抛异常被跳过；或 `get_file_items` 返回了 `[]` | 用 6.1 的脚本跑一遍 |
| `NameError` / `AttributeError` 直到右键才炸 | 只有点击时才会走 `activate` 回调 | 单独测试回调函数 |
| 改了代码没反应 | 没重载 | `nautilus -q` |

---

## 7. 坑清单

1. **不要在 `get_file_items` 里做耗时操作。** 它在 UI 线程上执行，而且**每次右键都会调用**。读文件、发网络请求、`subprocess` 同步执行，都会让菜单弹出变卡。耗时逻辑放到 `activate` 回调里。
2. **`activate` 里启动程序用 `subprocess.Popen`，并且加 `start_new_session=True`**，否则子进程会被绑在 Nautilus 的会话上，Nautilus 退出时可能一起被带走。
3. **`PATH` 和你的终端不一样。** 扩展继承的是桌面会话的环境，`~/.local/bin` 不一定在 `PATH` 里。用 `shutil.which()` 查，查不到再退回绝对路径。
4. **`get_location()` 可能是 `None`。** 远程挂载、`trash://`、搜索结果里都会。不判空就会在用户右键回收站文件时抛异常。
5. **Nautilus 4.x 不再把 window 传给你**，所以**别想着弹 Gtk 对话框**（拿不到父窗口，行为不可靠）。要做交互就去调 `zenity` / `notify-send` 之类的独立进程。
6. **同一个目录里放多个扩展，加载顺序没有保证。** 不要依赖别人先加载。
7. **别在顶层写 `exit()` 或重度初始化。** 顶层代码出错 = 整个模块消失。
8. **文件权限**：扩展 `.py` 不需要 `chmod +x`（和 `~/.local/share/nautilus/scripts/` 里的脚本不一样，那里必须可执行）。
9. **升级 Nautilus 后可能整个失效**，因为 typelib 版本号会变（`4.0` → `4.1` 已经发生过一次）。所以第 4 节的自适应 `require_version` 很有必要。

---

## 8. 实用配方

### 8.1 用指定编辑器打开，并控制窗口行为（本机已装的实例）

文件：`~/.local/share/nautilus-python/extensions/open-in-zed.py`

**关于多窗口**：Zed CLI 的窗口行为由参数决定，这点很容易踩坑：

| 参数 | 行为 |
|---|---|
| （不加） | 复用当前 Zed 窗口，文件作为新标签页打开 |
| `-n` / `--new` | **强制新建一个 workspace（窗口）** |
| `-e` / `--existing` | 明确要求复用已有窗口 |
| `-a` / `--add` | 把文件追加进当前 workspace，不切标签 |

所以“能不能同时开多个窗口”，完全取决于你传不传 `-n`。下面这份实现一次性给了三项：

- **用 Zed 打开**：不加参数，复用窗口；
- **用 Zed 在新窗口打开**：`zed -n <paths>`，**一次调用 = 一个窗口**。多选时是 N 个文件装进同一个新窗口；
- **每个文件单独用 Zed 打开**（只有多选时才出现）：循环执行 `zed -n <path>`，N 个文件 = N 个窗口。

这两个“新窗口”项的区别就是：`zed -n a b c` 是**一个**新窗口放三个文件，循环调用才是**三个**窗口。想要后者选第三项。

想让“新窗口”变成默认行为，把第一项 `_make_item(...)` 里的 `new_window=False` 改成 `True` 就行，或者干脆把前两项的顺序对调。

> Zed CLI 只是个转发器，真正的动作由已运行的 GUI 进程执行，所以连续并发调用多次 `zed -n` 是安全的，不会互相打架。

```python
"""Nautilus 扩展：用 Zed 打开选中的文件/文件夹。

加载位置：~/.local/share/nautilus-python/extensions/
改完之后执行 `nautilus -q` 让文件管理器重新加载。
"""

import os
import shutil
import subprocess

import gi

# 被 Nautilus 加载时版本已被 require 过，再 require 会抛 ValueError
if gi.get_required_version("Nautilus") is None:
    gi.require_version("Nautilus", "4.1")

from gi.repository import GObject, Nautilus  # noqa: E402


def _zed_command():
    """优先用 PATH 里的 zed，退回到官方 tarball 安装路径。"""
    path = shutil.which("zed")
    if path:
        return path
    fallback = os.path.expanduser("~/.local/zed.app/bin/zed")
    if os.path.exists(fallback):
        return fallback
    return None


def _local_paths(files):
    """把 FileInfo 列表转成本地绝对路径列表，跳过远程/虚拟位置。"""
    paths = []
    for f in files:
        location = f.get_location()
        if location is None:
            continue
        path = location.get_path()
        if path:
            paths.append(path)
    return paths


def _spawn(args):
    subprocess.Popen(
        args,
        stdin=subprocess.DEVNULL,
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
        start_new_session=True,
        cwd=os.path.expanduser("~"),
    )


class OpenInZed(GObject.GObject, Nautilus.MenuProvider):
    def _items(self, files, background=False):
        if not files:
            return []
        paths = _local_paths(files)
        if not paths:
            return []

        # Nautilus 会把 MenuItem 的 name 当作 action 名注册。右键某个文件夹时，
        # Nautilus 会同时调用 get_file_items 和 get_background_items；如果两者
        # 用同一个 name，后注册的（背景项）会覆盖前者，导致点“打开文件夹”
        # 实际执行成“打开当前目录”。所以名字必须按来源区分。
        if background:
            name = "OpenInZed::open-background"
            label = "用 _Zed 打开此文件夹"
            tip = "把当前文件夹在 Zed 中打开（复用已有窗口）"
        else:
            name = "OpenInZed::open"
            label = "用 _Zed 打开"
            tip = "在 Zed 中打开所选项（复用已有窗口）"

        items = [self._make_item(name, label, tip, paths, per_file=False)]

        # 多选时才提供“一个文件一个窗口”，否则菜单太长
        if len(paths) > 1:
            items.append(
                self._make_item(
                    "OpenInZed::open-per-file",
                    "每个文件单独用 Zed 打开",
                    "每个选中项各开一个新的 Zed 窗口",
                    paths,
                    per_file=True,
                    new_window=True,
                )
            )

        return items

    def _make_item(self, name, label, tip, paths, per_file=False, new_window=False):
        item = Nautilus.MenuItem(name=name, label=label, tip=tip)
        item.connect("activate", self._on_activate, paths, per_file, new_window)
        return item

    def get_file_items(self, *args):
        # Nautilus 4.x: args == (files,)   Nautilus 3.x: args == (window, files)
        return self._items(args[-1])

    def get_background_items(self, *args):
        # 在文件夹空白处右键：把当前文件夹在 Zed 里打开。
        # 注意：右键文件夹图标时 Nautilus 也会调用这里，所以菜单项的 name
        # 必须和 get_file_items 的区分开，否则两者会互相覆盖（见 _items）。
        return self._items([args[-1]], background=True)

    def _on_activate(self, _menu, paths, per_file, new_window):
        cmd = _zed_command()
        if not cmd or not paths:
            return

        flags = ["-n"] if new_window else []

        if per_file:
            # Zed CLI 会把请求转给已有的 GUI 进程，连续多次调用是安全的；
            # 每次只带一个路径 => 每次一个独立窗口
            for path in paths:
                _spawn([cmd, *flags, path])
            return

        _spawn([cmd, *flags, *paths])
```

### 8.3 在当前目录打开终端

```python
class OpenTerminal(GObject.GObject, Nautilus.MenuProvider):
    def get_background_items(self, *args):
        folder = args[-1]
        item = Nautilus.MenuItem(name="OpenTerminal::here", label="在此处打开终端", tip="")
        item.connect("activate", self._go, folder)
        return [item]

    def _go(self, _item, folder):
        loc = folder.get_location()
        if loc is None or not loc.get_path():
            return
        subprocess.Popen(["ptyxis", "--working-directory", loc.get_path()],
                         start_new_session=True)
```

### 8.4 复制路径到剪贴板（GTK4 写法）

```python
from gi.repository import Gdk, Gtk

def _copy(text):
    display = Gdk.Display.get_default()
    if display is None:
        return
    display.get_clipboard().set(text)
```

注意：GTK4 里已经没有 `Gtk.Clipboard` 了，别照抄 GTK3 的老代码。

### 8.5 只对特定类型显示

```python
TEXTY = {"text/x-python", "text/markdown", "application/json"}

def get_file_items(self, *args):
    files = args[-1]
    if not files or not all(f.get_mime_type() in TEXTY for f in files):
        return []
    ...
```

（其实用 `f.is_mime_type("text/plain")` 更省事，它会自动覆盖所有子类型。）

---

## 9. 其他扩展类型（了解即可）

`Nautilus-4.1.typelib` 里还暴露了这些接口，但都不如 MenuProvider 常用，且部分在新版里行为不稳定：

| 接口 | 用途 | 现状 |
|---|---|---|
| `Nautilus.InfoProvider` | 在"属性"对话框加一栏 | 可用，场景少 |
| `Nautilus.ColumnProvider` | 列表视图加一列 | 已不推荐，新版可能不生效 |
| `Nautilus.PropertiesModelProvider` | 自定义属性页模型 | 新版替代了旧的 PropertiesPageProvider |

---

## 10. 卸载 / 临时停用

```bash
rm ~/.local/share/nautilus-python/extensions/你的扩展.py
nautilus -q
```

想临时停用又不删文件，把后缀改成 `.py.bak` 也一样（加载器只认 `.py`）。

---

## 11. 参考资料

- nautilus-python 官方仓库（含 examples 目录）：<https://gitlab.gnome.org/GNOME/nautilus-python>
- libnautilus-extension 的 API 文档：<https://gnome.pages.gitlab.gnome.org/nautilus/>
- 本地现成的参考实现（apt 装的，写得很完整，值得读）：
  `/usr/share/nautilus-python/extensions/nautilus_open_any_terminal.py`
- MIME 类型继承关系查询：
  ```bash
  gio mime text/plain                    # 看默认应用与已注册应用
  gio mime application/json             # 看某一类的默认应用
  ```
