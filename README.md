# Web File Manager

> A single-file, browser-based file manager that reads and writes **real files on your disk** — no server, no build step, no data leaves your machine.

> 一个纯前端、单文件的本地文件管理器。基于浏览器原生的 **File System Access API**，直接读写你电脑磁盘上的真实文件，不经过任何服务器，数据不会离开你的设备。打开一个文件夹，就能像在系统资源管理器里一样编辑、搜索、重命名、删除文件。

## English

### Features

#### Browsing
- **Directory tree sidebar** — lazy-loaded on expand, current folder highlighted
- **Breadcrumb navigation** — click any level to jump
- **List / Grid view** — toggle with one click, preference remembered
- **Sorting** — by name, modified time, or size (folders always on top)

#### File Operations

| Action | Description |
| --- | --- |
| New file | Prompts for a name; auto-numbers on conflict |
| New folder | Same as above |
| Edit | Double-click a text file, `Ctrl+S` saves to disk |
| View | Right-click → View, opens read-only |
| Save As | System save dialog, choose any location |
| Rename | Right-click → Rename; asks before overwriting |
| Copy / Cut / Paste | Works on folders too, recursive |
| Delete | Recursive for folders, always confirmed |
| Download | Saves to browser download folder |
| Upload | Imports files from your machine into the current folder |
| Properties | Name, type, size, modified time, full path |

#### Search
- Top search box, matches **file names** and **text contents**
- Recursively walks the whole directory tree
- Results display each file's relative path
- Skips files over 1MB and binary files to stay responsive
- Caps at 300 results and depth 8 to avoid hanging on huge trees

#### Editor
- Monospace text editor with live character / line counts
- Detects binary files (NUL byte) and refuses to open as text
- Files over 10MB prompt you to download and open externally

#### Interface
- Light / dark theme toggle
- Hand-crafted SVG icons, no external icon fonts
- Right-click context menus, toast notifications, custom dialogs
- Empty-state onboarding screen

### Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + S` | Save the file being edited |
| `Ctrl + F` | Focus the search box |
| `Ctrl + V` | Paste clipboard files (when not typing) |
| `F2` | Rename selected item |
| `Delete` | Delete selected item |
| `Enter` | Open selected item |
| `Esc` | Close menu / dialog / exit search |

### Quick Start

1. Open `index.html` in Chrome or Edge
2. Click **Open Folder** and pick a directory
3. Grant read/write permission — you're in


# 中文

### ✨ 功能特性

### 文件浏览
- **目录树侧栏**：懒加载展开子文件夹，当前目录高亮，更直观
- **面包屑导航**：点击任意层级快速跳转
- **列表 / 网格视图**：一键切换，偏好自动记忆
- **排序**：按名称、修改时间、文件大小排序（文件夹始终置顶）

### 文件操作
| 操作 | 说明 |
| --- | --- |
| 新建文件 | 支持输入文件名，重名自动加序号 |
| 新建文件夹 | 同上 |
| 编辑 | 双击文本文件进入编辑器，`Ctrl+S` 直接写回磁盘 |
| 查看 | 右键 → 查看，只读模式打开 |
| 另存为 | 调用系统保存对话框，存到你指定的位置 |
| 重命名 | 右键 → 重命名，重名时询问是否覆盖 |
| 复制 / 剪切 / 粘贴 | 文件夹也支持，递归复制子项 |
| 删除 | 文件夹递归删除，操作前二次确认 |
| 下载 | 把文件保存到浏览器下载目录 |
| 上传 | 从本机选择文件导入当前目录 |
| 属性 | 查看名称、类型、大小、修改时间、完整路径 |

### 搜索
- 顶部搜索框，同时匹配 **文件名** 和 **文本内容**
- 递归遍历整个目录树，结果中显示每个文件的相对路径
- 自动跳过超过 1MB 的文件和二进制文件，避免卡顿
- 结果上限 300 条、递归深度上限 8 层，防止超深目录拖慢界面

### 编辑与查看
- 内置等宽字体文本编辑器，实时显示字符数和行数
- 自动检测二进制文件（含 `\0` 字节）并拒绝以文本方式打开
- 超过 10MB 的文件提示改用下载 + 外部工具打开

### 界面
- 浅色 / 深色主题一键切换
- 全自制 SVG 图标，无外部依赖
- 右键上下文菜单、Toast 提示、自定义对话框
- 空状态引导页

---

### ⌨️ 快捷键

| 快捷键 | 作用 |
| --- | --- |
| `Ctrl + S` | 保存当前编辑的文件 |
| `Ctrl + F` | 聚焦搜索框 |
| `Ctrl + V` | 粘贴剪贴板中的文件（非输入状态） |
| `F2` | 重命名选中项 |
| `Delete` | 删除选中项 |
| `Enter` | 打开选中项（文件夹进入 / 文件编辑） |
| `Esc` | 关闭菜单 / 弹窗 / 退出搜索 |

---

### 🚀 使用方法

1. 用 Chrome 或 Edge 打开 `index.html`
2. 点击「打开文件夹」，在系统对话框中选择要管理的目录
3. 授予读写权限后即可开始使用
