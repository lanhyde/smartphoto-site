---
layout: default
title: 下载 SmartPhoto
lang: zh-Hans
---

{% include langs.html kind="download" only="zh-Hans,ja,en" %}

# 下载 SmartPhoto

## 安装包（MSI）

{% if site.msi_version != "" %}
**[下载 SmartPhoto {{ site.msi_version }}](https://github.com/{{ site.source_repo }}/releases/download/v{{ site.msi_version }}/SmartPhoto-{{ site.msi_version }}.msi)**（{{ site.msi_size_mb }} MB）

SHA-256：`{{ site.msi_sha256 }}`
{% else %}
尚未发布。
{% endif %}

- 系统要求：Windows 11（64 位）。
- 只为当前用户安装，不需要管理员权限。安装位置：`%LOCALAPPDATA%\Programs\SmartPhoto`。
- 已包含运行所需的全部组件，无需另外安装。

### 「Windows 已保护你的电脑」

安装包目前没有代码签名，下载后首次打开时 Windows 可能会显示这个提示。请确认文件是从本页下载的（可以核对上面的 SHA-256），然后点「更多信息」→「仍要运行」。

核对 SHA-256：在 PowerShell 中运行 `Get-FileHash SmartPhoto-*.msi`，结果应与上面一致。

代码签名：SmartPhoto 已申请由 [SignPath Foundation](https://signpath.org) 为开源项目提供的免费代码签名（签名服务由 [SignPath.io](https://about.signpath.io) 提供）。申请通过后，安装包将带有签名。详见[代码签名政策（Code signing policy）]({{ site.baseurl }}/code-signing.html)。

### 更新

安装包版本不会自动更新。在 SmartPhoto「设置 › 关于」中点「检查新版本」会打开本页；下载新版本的安装包直接安装即可，图库数据保持不变。

### 卸载

在 Windows「设置 › 应用 › 已安装的应用」中卸载 SmartPhoto。卸载不会删除照片，也不会删除图库数据（收藏、相簿、人物的名字等，保存在 `%LOCALAPPDATA%\SmartPhoto`），重新安装后仍可使用。如需彻底删除，请在卸载后手动删除这个文件夹。


SmartPhoto 免费使用，没有广告。如果它对您有帮助，欢迎[在 GitHub Sponsors 上赞助开发]({{ site.sponsor_url }})。

---

[隐私政策]({{ site.baseurl }}/privacy/zh-Hans.html) · [支持]({{ site.baseurl }}/support/zh-Hans.html) · [源代码（GPL-3.0）](https://github.com/{{ site.source_repo }}) · [代码签名政策（Code signing policy）]({{ site.baseurl }}/code-signing.html)
