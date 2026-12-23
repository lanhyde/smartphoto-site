# smartphoto-site

SmartPhoto 的隐私政策和支持页，用 GitHub Pages 发布：<https://lanhyde.github.io/smartphoto-site/>

- `privacy/<语言>.md`：隐私政策，11 种语言，以 `zh-Hans.md` 为准；改了中文要同步改其他语言。
- `support/<语言>.md`：支持页，简体中文、日文、英文。
- `download/<语言>.md`：下载页，简体中文、日文、英文；MSI 放在主仓库（`_config.yml` 的 `source_repo`）的 GitHub Releases（标签 `v<版本>`，文件名 `SmartPhoto-<版本>.msi`）。
- `_config.yml`：`msi_version`、`msi_sha256`、`msi_size_mb` 是下载页显示的版本，发布新版本时改。
- `code-signing.md`：代码签名政策（SignPath Foundation 的免费签名要求有这一页，首页和下载页要有「Code signing policy」链接），只有英文。
- `_config.yml`：`sponsor_url` 是赞助页（首页、下载页的链接）；Patreon 开好后可以在这两处再加一个链接。
- `_config.yml`：`support_email` 是支持邮箱，所有页面都从这里读。
- 应用里「设置 › 关于」按界面语言打开 `privacy/<语言>.html`、`support/<语言>.html`，文件名不要改。

发布：仓库设为公开，Settings › Pages 选 `main` 分支的根目录。
