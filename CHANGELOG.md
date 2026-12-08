# 更新日志 (Changelog)

## v1.0.0 (2026-12-08)

- 从原综合仓库独立拆分出 Kindle Paperwhite 2 休眠封面留言板与 KOReader Wi-Fi 离线待办项目。
- 精简 `app/KindlePaperwhite2MessageBoard.cs` 与 `scripts/build-windows-app.ps1`，仅保留 PW2 留言板与待办推送桌面端。
- 完整保留 `device/pw2-todo/koreader/plugins/kindletodo.koplugin/` 插件源码、`scripts/build-pw2-todo.ps1` 可复现打包脚本、Wi-Fi 配对与推送脚本、测试集及中文使用指南。
