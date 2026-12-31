# GodDancing's Repo

GodDancing 的开源 iOS 越狱插件源（支持 Rootless `iphoneos-arm64` 与 RootHide `iphoneos-arm64e`）。

- **源地址**：`https://goddancing.github.io/repo/`
- **一键添加到 Sileo**：打开上面的网址点击按钮，或在 Sileo 中手动添加。

## 目录结构

- `debs/synced/` — 由 GitHub Actions 自动从各插件仓库最新 Release 同步的 `.deb`
- `debs/manual/` — 手动上传本地 `.deb` 的目录（自动同步任务**不会**清理此目录）
- `depictions/<package>/info.json` — Sileo 原生详情页 JSON
- `Packages` / `Packages.bz2` / `Packages.gz` — 由 GitHub Actions 自动生成的 APT 索引

## 收录插件

- **CalculatorPlus** (`com.goddancing.calculatorplus`) — [GitHub](https://github.com/GodDancing/CalculatorPlus)
- **TransLyric Enhanced** (`com.goddancing.translyric`) — [GitHub](https://github.com/GodDancing/TransLyric-Enhanced)
- **AMCrossfade** (`com.goddancing.amcrossfade`) — [GitHub](https://github.com/GodDancing/AMCrossfade)
- **BoringSSLCertFix** (`com.icraze.boringsslcertfix`, 仅 RootHide) — [GitHub](https://github.com/GodDancing/SecurityFixes-RootHide) / [上游](https://github.com/iCrazeiOS/BoringSSLCertFix)
- **MobileBackupFix** (`com.icraze.mobilebackupfix`, 仅 RootHide) — [GitHub](https://github.com/GodDancing/SecurityFixes-RootHide) / [上游](https://github.com/iCrazeiOS/MobileBackupFix)
- **MuseFK** (`com.goddancing.musefk`) — [GitHub](https://github.com/GodDancing/MuseFK)
- **Hide2Sim** (`com.goddancing.hide2sim`) — 修改自搬运工源「隐藏副卡-Rootless」([byg.iosios.net](https://byg.iosios.net/))
- **Control18icon** (`com.goddancing.18icon`) — 仅将 iOS 16/17 控制中心图标替换为 iOS 18 风格（素材与方案参考自 [ControlCenter18](https://repo.ya-ebal.mom/#/package/com.evgeniy558.controlcenter18)）
- **HyperFloat** (`com.lf.hyperfloat`) — [GitHub](https://github.com/LF-Repo/HyperFloat)（与 LF 共创）

## 更新方式

- **开源插件自动更新**：在对应插件仓库推送 `v*` tag 或手动触发编译 Workflow，生成新 Release 后，在当前仓库手动运行 `Update APT Repo`（或等待每日定时同步）即可自动拉取新 `.deb` 并刷新索引。
- **手动添加其他插件**：将 `.deb` 放入 `debs/manual/` 并推送到 `main`，GitHub Actions 会自动重新生成索引。
