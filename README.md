<div align="center">

<img src="images/logo.png" width="88" alt="PaperCapsule 图标">

# PaperCapsule · 纸片与胶囊

把待办和 Markdown 笔记放在桌面边缘。用时展开，写完收起。

[![最新版本](https://img.shields.io/github/v/release/Ekko007-007/PaperCapsule?label=Release)](https://github.com/Ekko007-007/PaperCapsule/releases/latest)
![累计附件下载次数](https://img.shields.io/github/downloads/Ekko007-007/PaperCapsule/total?label=Downloads)
![Windows](https://img.shields.io/badge/Windows-10%201809%2B%20%7C%2011%20x64-0078D4)

[![安装版](https://img.shields.io/badge/下载安装版-EXE-116653?style=for-the-badge)](https://github.com/Ekko007-007/PaperCapsule/releases/latest/download/PaperCapsule-Setup-win-x64.exe)
[![免安装版](https://img.shields.io/badge/下载免安装版-ZIP-405D85?style=for-the-badge)](https://github.com/Ekko007-007/PaperCapsule/releases/latest/download/PaperCapsule-win-x64.zip)

[版本与更新日志](https://github.com/Ekko007-007/PaperCapsule/releases) · [问题反馈](https://github.com/Ekko007-007/PaperCapsule/issues/new)

</div>

## 第一次使用

安装版运行安装程序，免安装版解压后运行 `PaperCapsule.exe`。无需另装 .NET。启动后在 Windows 通知区域找到图标（可能藏在 `∧` 中），左键展开主纸片，右键新建待办或笔记。

## 在桌面上工作

| 暖白 · 待办 | 夜色 · Markdown 笔记 |
| :---: | :---: |
| ![待办纸片](images/todo.png) | ![笔记阅读](images/note.png) |

- **待办**：直接编辑、拖动排序、设置提醒。勾选后保留原位，也可隐藏已完成事项。
- **笔记**：在源码、实时排版和阅读间切换。Markdown 表格支持列对齐、粗体和行内代码，也可插入图片和任务列表。
- **胶囊**：贴边、分组、悬停预览，支持多显示器。可为每张纸片单独设置快捷键。
- **本地保存**：不需要账号。支持自动备份、回收站恢复和 TXT / Markdown 批量导出。

## 选择适合你的胶囊

![同一张待办纸片的四种显示方式：完整、精简、图标、智能悬停后](images/capsules.png)

想随时看清标题，选**完整**；想少占桌面空间，选**精简**或**图标**。**智能**模式平时只显示图标，鼠标悬停展开标题，移开后自动收回。贴边时仍会自动隐藏。

数字表示未完成的待办数，超过 99 显示 `99+`。全部完成时角标变成对勾，提醒到期时显示铃铛。

### 薄荷 · 设置

按 `Ctrl+Alt+S` 打开 **常规 → 纸片与胶囊 → 胶囊显示模式**。想让某张纸片始终显示标题？右键它的胶囊，选择 **显示模式 → 完整**，其他纸片不受影响。

<img src="images/settings.png" width="680" alt="薄荷主题的常规设置，胶囊显示模式已选智能 · 悬停展开">

## 默认快捷键

| 组合键 | 操作 |
| --- | --- |
| `Ctrl+Alt+T` | 展开或收起主纸片 |
| `Ctrl+Alt+D` / `Ctrl+Alt+N` | 新建待办 / 笔记 |
| `Ctrl+Alt+H` | 全部收起 |
| `Ctrl+Alt+S` / `Ctrl+Alt+E` | 设置 / 数据导出 |
| `Ctrl+Shift+E` / `Ctrl+W` | 在纸片窗口中导出 / 收起当前纸片 |

## 常见问题

**切换全局模式后，为什么有的胶囊没变？** 右键该胶囊，选择「显示模式 → 跟随全局设置」。从旧版升级时，如果之前开启了「缩短主胶囊」，主纸片会单独使用图标模式。

**快捷键没有反应？** 右键托盘图标打开「设置 → 快捷键」，查看占用提示，点击键帽换一个组合。

**数据在哪里？** 两个版本均使用 `%LOCALAPPDATA%\PaperCapsule`。迁移前先从托盘退出，再备份整个目录。导出仅保留文本和引用，不等同于完整备份。

**如何校验下载？** 从同一版本的 [发布页](https://github.com/Ekko007-007/PaperCapsule/releases/latest) 下载 `SHA256SUMS-v版本号.txt`，使用 PowerShell 的 `Get-FileHash` 比对文件。若系统提示未知发布者，请先确认来源。

**应该下载哪个文件？** 普通用户推荐安装版；不想安装请选择 ZIP。此仓库只用于软件分发，GitHub 自动生成的 Source code 不是应用程序。
