# GodDancing's Repo 维护指南

源地址：`https://goddancing.github.io/repo/`  
仓库地址：`https://github.com/GodDancing/repo`  
支持架构：Rootless（`iphoneos-arm64`）、RootHide（`iphoneos-arm64e`）

---

## 一、目录结构

```text
repo/
├── .github/workflows/update-repo.yml   # 自动同步 Release .deb & 重建索引
├── Release                             # 源元数据（名称、描述、支持架构）
├── Packages / Packages.bz2 / .gz       # APT 索引（自动生成，勿手动改）
├── index.html                          # 极简「一键添加 Sileo」首页
├── debs/
│   ├── synced/                         # 3 个开源插件自动同步的 .deb
│   └── manual/                         # 手动上传本地 .deb 的目录（自动同步不会清理这里）
└── depictions/
    └── <package-id>/
        └── info.json                   # Sileo 原生详情页 JSON
```

---

## 二、日常发版流程

### 1. 三个已接入 CI 的开源插件
（`CalculatorPlus`、`TransLyric-Enhanced`、`AMCrossfade`）

1. 修改插件仓库里的 `control` 文件，**把 `Version` 往上调**（例如 `1.0.6` → `1.0.7`）。
2. 提交代码并推送一个 `v*` 标签：
   ```bash
   git tag v1.0.7
   git push origin main --tags
   ```
3. GitHub Actions（`.github/workflows/build.yml`）会自动：
   - 在 `macos-latest` 上安装 `roothide/theos` + `iPhoneOS16.5.sdk`
   - 编译 `rootless`（`iphoneos-arm64`）与 `roothide`（`iphoneos-arm64e`）
   - 创建 / 更新对应的 GitHub Release 并上传两个 `.deb`
4. 同步到 `GodDancing/repo`：
   - **自动**：每天北京时间 **12:00**（UTC `04:00`）自动拉取最新 Release 并重建索引
   - **立即生效**：打开 `GodDancing/repo` → **Actions** → **Update APT Repo** → **Run workflow**（保持 `sync_releases` 勾选）
5. 如果有新功能或修复说明，顺手更新：
   - 对应插件的 `depictions/<package-id>/info.json`（版本号 + 更新日志）
   - 首页 `index.html` 里的版本号和「更新日志」

> **提示**：你也可以直接在某个插件仓库的 **Actions → Build & Release Tweak → Run workflow** 手动触发编译，可选填 `release_tag` 把产物覆盖到指定 Release。

### 2. 手动添加其他本地插件

1. 编译好 `.deb`（确保 `control` 里的 `Package`、`Version`、`Architecture` 正确，如要详情页，加上 `SileoDepiction`）。
2. 把 `.deb` 放进 `debs/manual/` 目录并推送到 `main`。
3. `Update APT Repo` 会自动扫描 `debs/` 下全部 `.deb` 并刷新 `Packages` / `.bz2` / `.gz`。
4. 自动同步任务**只会替换** `debs/synced/` 下对应的插件目录，不会删除 `debs/manual/` 里的文件。

---

## 三、如何撰写 Sileo 原生详情页 (`info.json`)

每个插件的 `control` 文件里通过这一行指向详情页：

```text
SileoDepiction: https://goddancing.github.io/repo/depictions/<包名>/info.json
```

### 标准模板

```json
{
  "minVersion": "0.1",
  "headerImage": "https://raw.githubusercontent.com/GodDancing/<仓库名>/main/banner.png",
  "tintColor": "#007AFF",
  "class": "DepictionTabView",
  "tabs": [
    {
      "class": "DepictionStackView",
      "tabname": "详情",
      "views": [
        {
          "class": "DepictionMarkdownView",
          "markdown": "### 插件名称\n\n一句话介绍。\n\n#### 主要功能\n- 功能点 1\n- 功能点 2\n\n#### 安装后提示\n1. 执行 respring\n2. 在设置中开启插件\n\n#### 兼容范围\n- 最低系统：iOS 14.0\n- 支持架构：Rootless（`iphoneos-arm64`）、RootHide（`iphoneos-arm64e`）",
          "useSpacing": true
        },
        {
          "class": "DepictionSeparatorView"
        },
        {
          "class": "DepictionTableButtonView",
          "title": "GitHub 开源仓库",
          "action": "https://github.com/GodDancing/<仓库名>",
          "openExternal": true
        },
        {
          "class": "DepictionTableTextView",
          "title": "作者",
          "text": "GodDancing"
        },
        {
          "class": "DepictionTableTextView",
          "title": "最新版本",
          "text": "1.0.0"
        },
        {
          "class": "DepictionTableTextView",
          "title": "支持架构",
          "text": "Rootless / RootHide"
        }
      ]
    },
    {
      "class": "DepictionStackView",
      "tabname": "更新日志",
      "views": [
        {
          "class": "DepictionSubheaderView",
          "title": "1.0.0",
          "useBoldText": true,
          "useBottomMargin": false
        },
        {
          "class": "DepictionMarkdownView",
          "markdown": "- 初始版本发布",
          "useSpacing": true
        }
      ]
    }
  ]
}
```

### 常用字段说明

| 字段 | 作用 |
| :--- | :--- |
| `headerImage` | 详情页顶部横幅图（可选，没有可删掉该字段） |
| `tintColor` | 详情页主题色（十六进制，如 `#007AFF`、`#FA2D48`） |
| `markdown` | 支持标准 Markdown；JSON 里换行需写成 `\n` |
| `DepictionTableButtonView` | 可点击跳转的按钮（外链设置 `"openExternal": true`） |
| `DepictionTableTextView` | 左标题 + 右文字的信息行 |
| `DepictionSubheaderView` | 更新日志里的版本号小标题，**新版插在数组最前面** |

### 写完后怎么检查 JSON 合法性

在本地终端运行：

```bash
python3 -m json.tool depictions/<包名>/info.json > /dev/null && echo "OK"
```

---

## 四、常见问题排查

- **Sileo 显示「未命名的软件源」**：通常是 `Packages` / `Packages.bz2` / `Packages.gz` 缺失或 404，检查 `Update APT Repo` 是否跑绿，以及 GitHub Pages 是否部署完成。
- **插件发了新版但 Sileo 没提示更新**：
  1. 检查新 `.deb` 的 `Version` 是否严格高于旧版；
  2. 检查 `Update APT Repo` 是否已经把新 `.deb` 同步进 `debs/synced/`；
  3. 等 GitHub Pages 部署 1～2 分钟后在 Sileo 下拉刷新源。
- **Sileo 详情页没更新或还是旧文案**：Sileo 会缓存 `info.json`，杀掉 Sileo 重开或刷新源通常就会拉到最新内容。
- **Icons 不显示**：`control` 里的 `Icon:` 尽量写完整 `https://` 绝对地址（如 `https://raw.githubusercontent.com/.../icon.png`），不要只写相对路径 `icon.png`。
- **关于 `GITHUB_TOKEN`**：Workflow 里用的 `${{ github.token }}` 是 GitHub Actions 临时签发的一次性令牌，任务结束即失效，且权限已限制为最小（`contents: write`），不是个人 PAT，无泄露风险。
