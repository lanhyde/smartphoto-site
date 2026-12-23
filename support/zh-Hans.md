---
layout: default
title: SmartPhoto 支持
lang: zh-Hans
---

{% include langs.html kind="support" only="zh-Hans,ja,en" %}

# SmartPhoto 支持

## 系统要求

- Windows 11（64 位）。
- 有显卡时，人物识别、按内容搜索等功能会使用显卡加速（DirectML）；没有显卡也能使用，速度较慢。
- 首次使用按内容搜索、修补、提取主体、自动上色时，需要联网下载 AI 模型（每个约 100–500 MB）。

## 常见问题

**HEIC 照片或 iPhone 拍的视频无法显示**

请从 Microsoft Store 安装「HEIF 图像扩展」和「HEVC 视频扩展」，然后重新启动 SmartPhoto。

**照片中的文字识别不出来**

文字识别使用 Windows 自带的「光学字符识别」。请在 Windows「设置 › 时间和语言 › 语言和区域」中为需要识别的语言安装「光学字符识别」，然后重新启动 SmartPhoto。

**AI 模型下载失败**

请检查网络连接后重试，下载会从中断的地方继续。无法连接 Hugging Face（huggingface.co）时，可以在其他电脑上下载模型包，再在设置中选择「从文件导入…」。

**我的数据保存在哪里？**

照片保留在您选择的文件夹中。索引、识别结果和设置保存在 SmartPhoto 的数据文件夹中，可在「设置 › 诊断」中打开。详见[隐私政策]({{ site.baseurl }}/privacy/zh-Hans.html)。

**卸载前需要注意什么？**

卸载 SmartPhoto 不会删除照片，也不会删除图库数据（收藏、相簿、人物的名字、编辑记录等，保存在 `%LOCALAPPDATA%\SmartPhoto`），重新安装后仍可使用。如需彻底删除，请在卸载后手动删除这个文件夹。换电脑时请使用「备份」和「恢复」。

## 报告问题

请将以下内容发送至 {{ site.support_email }}：

- 发生了什么、在哪个页面、做了什么操作。
- 「设置 › 关于」中显示的版本号。
- 如果应用出错或关闭：「设置 › 诊断」中的 crash.log。其中是错误信息，可能包含照片的文件路径，不包含照片本身；发送前可以打开确认。

我们会尽快回复，但无法保证回复时间。
