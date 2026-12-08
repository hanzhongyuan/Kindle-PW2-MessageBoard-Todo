# 更新日志 (Changelog)

## v1.0.2 (2026-12-08)

- 新增高清矢量展示图 `assets/preview.svg` 并嵌入中英文 README 顶部。

## v1.0.1 (2026-12-08)

- 新增 MIT 开源许可证（`LICENSE`）。
- 新增英文版文档 `README_EN.md`，并在 `README.md` 顶部添加中英切换入口与版本/协议徽章。
- 同步发布 GitHub Release `v1.0.1` 并配置仓库 Topics 标签。

## v1.0.0 (2026-12-08)

- 从原综合仓库独立拆分出 Kindle Paperwhite 2 休眠封面留言板与 KOReader Wi-Fi 离线待办项目。
- 精简 `app/KindlePaperwhite2MessageBoard.cs` 与 `scripts/build-windows-app.ps1`，仅保留 PW2 留言板与待办推送桌面端。
- 完整保留 `device/pw2-todo/koreader/plugins/kindletodo.koplugin/` 插件源码、`scripts/build-pw2-todo.ps1` 可复现打包脚本、Wi-Fi 配对与推送脚本、测试集及中文使用指南。
