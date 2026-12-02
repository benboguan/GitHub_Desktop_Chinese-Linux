# GitHub Desktop 3.6.10 Linux 汉化文件说明

## 文件清单

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| `main.js` | 主进程包，已汉化（菜单、对话框、错误提示） | 224 KB |
| `renderer.js` | 渲染进程包，已汉化（主界面、设置、差异视图、Copilot 等） | 3.2 MB |
| `汉化词表.json` | 本次使用的 2068 条英中对照词表，便于后续版本对照更新 | 144 KB |

两个 JS 文件与原始文件**代码结构完全一致**（仅字符串常量内容被替换），已通过 acorn 语法解析与逐字节骨架比对校验，可直接替换运行。

## 安装方法

1. 先备份原始文件：

```bash
# deb / rpm 安装版
sudo cp /usr/lib/github-desktop/resources/app/main.js      ~/main.js.bak
sudo cp /usr/lib/github-desktop/resources/app/renderer.js  ~/renderer.js.bak
```

2. 覆盖汉化文件：

```bash
sudo cp main.js      /usr/lib/github-desktop/resources/app/main.js
sudo cp renderer.js  /usr/lib/github-desktop/resources/app/renderer.js
```

3. 完全退出 GitHub Desktop（含托盘进程）后重新启动。

AppImage 用户替换 `<挂载目录>/resources/app/` 下的同名文件即可；若为只读挂载，可先解包 squashfs 再替换。

完成后界面
---
![](image/images/1.png)
![](image/images/2.png)

---

## 回滚

用第 1 步的 `~/main.js.bak`、`~/renderer.js.bak` 覆盖回去即可，无需重装。

## 覆盖范围

- 主菜单全部条目（文件 / 编辑 / 视图 / 仓库 / 分支 / 帮助）、子菜单与快捷键项
- 主窗口：更改列表、历史、提交框、分支栏、拉取/推送/获取、冲突与合并流程、变基、压缩合并
- 设置面板：账户、集成、Git、外观、通知、Copilot、提示词
- 各类对话框标题/正文/按钮、右键菜单、工具提示、空白页引导、欢迎向导、教程
- 发布仓库/分支、复刻（fork）向导、工作树增删、子模块、标签、暂存（stash）、强制推送确认
- 拉取/推送进度（接收对象、压缩对象、解析差异等）、冲突解决、Copilot 设置页
- 错误与警告提示、无障碍 aria-label
- 术语统一：仓库（非"存储库"）、撤销/重做、文件管理器、在 GitHub 上、GitHub 大小写规范

## 未译部分（有意保留）

- **逻辑值**：git 状态、操作类型、枚举、对象键、CSS 类名、DOM id（如 `modified`、`Rebase`、`ago`、`sandboxed-markdown-component`），翻译会导致功能异常，全部保持英文
- **品牌与专有名**：GitHub、GitHub Desktop、GitHub Copilot、Git LFS、GitHub Enterprise、Octicons 等
- **第三方库内部文案**：xterm.js、React、react-virtualized 等的调试日志与内部异常（正常使用不会出现）

如替换后界面仍有少量英文，多为上述第三方库或系统级提示，属预期范围。
