# Kindle Paperwhite 2 MessageBoard & Wi-Fi Todo

**简体中文** | [English](README_EN.md)

[![Version](https://img.shields.io/badge/version-v1.0.2-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20%2B%20KOReader-lightgrey.svg)](#核心交付物)

![Kindle-PW2-MessageBoard-Todo 效果示意图](assets/preview.svg)

将 **Kindle Paperwhite 2（5.12.2.2）** 变成支持 **Wi-Fi 直接更新** 的休眠封面留言板与可点击 **KOReader 离线待办清单**：
- **休眠封面留言板**：支持可调排版（1–30 行、本机字体、12–120 px、纵横方向），可通过 **Wi-Fi 无线发送** 或 **USB 存储盘** 更新静态休眠屏保，并支持一键恢复原封面。
- **KOReader 离线待办插件**：在 Kindle 上直接触摸点击勾选完成（删除线）与撤销；电脑端通过同一 Wi-Fi 点击 **“推送待办”** 即可追加事项并完整保留原有完成状态，之后可离线使用。

> 本仓库是从原综合仓库独立拆分出的 **Paperwhite 2 留言板与 Wi-Fi 离线待办项目**。如需 Kindle DX 相关工具，请前往对应独立仓库：
> - **Kindle DX 独立扩展屏**：[Kindle-DX-Monitor](https://github.com/hanzhongyuan/Kindle-DX-Monitor)
> - **Kindle DX 休眠封面留言板**：[Kindle-DX-MessageBoard](https://github.com/hanzhongyuan/Kindle-DX-MessageBoard)

## 核心交付物

| 文件 | 用途 |
| --- | --- |
| **`KindlePaperwhite2MessageBoard.exe`** | Windows 桌面端：编辑留言/待办、预览封面、USB/Wi-Fi 发送封面、Wi-Fi 推送待办、恢复封面 |
| **`KindlePaperwhite2Todo.zip`** | Kindle 端 KOReader 插件包（`kindletodo.koplugin`），支持触摸勾选、精简模式与无线收件 |

## 第一次使用

1. 点击本页 **Code → Download ZIP** 并“全部提取”（请使用完整目录，不要只复制单个 EXE）。
2. 先看 [PW2 休眠封面留言板指南](docs/PAPERWHITE2_MESSAGEBOARD.zh-CN.md) 完成设备越狱、linkss 屏保插件及（可选的）首次 Wi-Fi 无线配对。
3. 如需在 Kindle 上直接点击勾选待办，再看 [PW2 离线待办插件指南](docs/PAPERWHITE2_TODO.zh-CN.md) 安装 KOReader 与 `KindlePaperwhite2Todo.zip`。

> 提示：本工具不需要虚拟显示驱动、TightVNC、PowerShell 7 或 Kindle VNC 客户端。

## 日常操作

### 1. Wi-Fi / USB 更新休眠封面留言板

打开 **`KindlePaperwhite2MessageBoard.exe`**，设置行数（1–30 行）、字体、字号（12–120 px）与方向（纵向 `758×1024` / 横向预览 `1024×758`），编辑并预览：
- **无线发送**：手动唤醒 Kindle，确认电脑与 Kindle 连接同一 Wi-Fi 并拔掉 USB。确认窗口中的 Kindle IP 地址后点击 **“无线发送”**，等待书库恢复后短按电源显示新封面。
- **USB 发送**：接线并确认 Kindle 存储盘出现后点 **“USB发送”**，完成后安全弹出拔线，等待约十秒重载后短按电源查看。
- **恢复封面**：点击 **“USB恢复封面”** 或 **“无线恢复封面”** 即可还原接管前的原始屏保图片，不卸载 linkss。

### 2. 通过 Wi-Fi 推送可点击的离线待办

1. 在 Kindle 上安装 `KindlePaperwhite2Todo.zip` 并完成一次 PW2 无线配对。
2. 唤醒 Kindle，确认电脑与 Kindle 连接同一 Wi-Fi、拔掉 USB。
3. 在 **`KindlePaperwhite2MessageBoard.exe`** 编辑框中每行写一项待办，点击 **“推送待办”**（每批最多 200 项、每项最多 300 字，不受封面行数或字号限制）。
4. 在 Kindle 的 KOReader 中进入 **工具 → 更多工具 → 离线待办** 自动接收（已打开时约 5 秒自动刷新），原有事项与完成状态全部保留。
5. 待办按次追加：连续重发相同草稿自动去重；修改草稿再推送会把整份草稿作为新一批追加。

> 无线功能仅在用户主动操作时连接局域网设备，不提供远程唤醒、后台常在线或外网发送。

## 更新时保留本机内容

关闭程序，备份旧目录后用新版覆盖，务必完整保留 `runtime/paperwhite2/` 目录（包含草稿 `messageboard-draft.txt`、排版 `messageboard-layout.json`、无线配对 `wireless.json`、封面备份归属记录与日志）以及 Kindle 端的 `linkss/pw2-messageboard-backup`。

安装或更新 Python 依赖：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 源码与构建

- `app/KindlePaperwhite2MessageBoard.cs`：Windows GUI 程序源码（C# / WinForms）。
- `scripts/kindle-pw2-messageboard.py`：PW2 USB/Wi-Fi 封面安装与恢复后台。
- `scripts/pw2_wireless.py`、`scripts/pw2-wireless-setup.py`：PW2 无线配对与安全 SSH/SFTP 会话层。
- `scripts/pw2-todo-send.py`：Wi-Fi 待办批次推送脚本。
- `device/pw2-todo/koreader/plugins/kindletodo.koplugin/`：KOReader 离线待办插件 Lua 源码。

构建桌面端 EXE 与 KOReader 插件包：

```powershell
.\scripts\build-windows-app.ps1
.\scripts\build-pw2-todo.ps1
```

运行离线测试：

```powershell
# Python 离线测试
.\.venv\Scripts\python.exe -m unittest discover -s scripts -p 'test_*.py' -v

# Windows 排版、UI 与待办推送离线检查
.\scripts\test-messageboard-layout.ps1
```

## 第三方项目

- [NiLuJe Kindle 5 ScreenSavers Hack (linkss)](https://www.mobileread.com/forums/showthread.php?t=195474)
- [KOReader](https://github.com/koreader/koreader)
- [Paramiko](https://www.paramiko.org/)
- [Pillow](https://pillow.readthedocs.io/)
