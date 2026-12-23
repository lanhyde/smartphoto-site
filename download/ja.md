---
layout: default
title: SmartPhoto のダウンロード
lang: ja
---

{% include langs.html kind="download" only="zh-Hans,ja,en" %}

# SmartPhoto のダウンロード

## インストーラー（MSI）

{% if site.msi_version != "" %}
**[SmartPhoto {{ site.msi_version }} をダウンロード](https://github.com/{{ site.source_repo }}/releases/download/v{{ site.msi_version }}/SmartPhoto-{{ site.msi_version }}.msi)**（{{ site.msi_size_mb }} MB）

SHA-256：`{{ site.msi_sha256 }}`
{% else %}
まだ公開していません。
{% endif %}

- 動作環境：Windows 11（64 ビット）。
- 現在のユーザーだけにインストールされ、管理者権限は不要です。インストール先：`%LOCALAPPDATA%\Programs\SmartPhoto`。
- 必要なコンポーネントはすべて含まれているため、別途インストールするものはありません。

### 「Windows によって PC が保護されました」

インストーラーにはまだコード署名がないため、初めて開くときにこのメッセージが表示されることがあります。このページからダウンロードしたファイルであることを確認し（上の SHA-256 と照合できます）、「詳細情報」→「実行」を選んでください。

SHA-256 の確認方法：PowerShell で `Get-FileHash SmartPhoto-*.msi` を実行し、結果が上の値と一致することを確かめます。

コード署名：SmartPhoto は、[SignPath Foundation](https://signpath.org) がオープンソース プロジェクト向けに提供する無料のコード署名（署名サービスは [SignPath.io](https://about.signpath.io)）を申請しています。承認後は、インストーラーに署名が付きます。詳しくは[コード署名ポリシー（Code signing policy）]({{ site.baseurl }}/code-signing.html)をご覧ください。

### 更新

インストーラー版は自動では更新されません。SmartPhoto の「設定 › このアプリについて」で「新しいバージョンを確認」を選ぶとこのページが開きます。新しいインストーラーをダウンロードしてそのまま実行してください。ライブラリのデータはそのまま残ります。

### アンインストール

Windows の「設定 › アプリ › インストールされているアプリ」から SmartPhoto をアンインストールします。写真は削除されず、ライブラリのデータ（お気に入り、アルバム、人物の名前など。`%LOCALAPPDATA%\SmartPhoto` に保存）も残るため、再インストールすればそのまま使えます。完全に削除したい場合は、アンインストール後にこのフォルダーを手動で削除してください。


SmartPhoto は無料で、広告もありません。お役に立てていましたら、[GitHub Sponsors で開発を支援]({{ site.sponsor_url }})していただけると幸いです。

---

[プライバシーポリシー]({{ site.baseurl }}/privacy/ja.html) · [サポート]({{ site.baseurl }}/support/ja.html) · [ソースコード（GPL-3.0）](https://github.com/{{ site.source_repo }}) · [コード署名ポリシー（Code signing policy）]({{ site.baseurl }}/code-signing.html)
