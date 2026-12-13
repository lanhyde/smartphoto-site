---
layout: default
title: SmartPhoto のダウンロード
lang: ja
---

{% include langs.html kind="download" only="zh-Hans,ja,en" %}

# SmartPhoto のダウンロード

{% if site.store_url != "" %}
## Microsoft Store からインストール（おすすめ）

[Microsoft Store で開く]({{ site.store_url }})。Store 版は自動的に更新されます。
{% endif %}

## インストーラー（MSI）

{% if site.msi_version != "" %}
**[SmartPhoto {{ site.msi_version }} をダウンロード](https://github.com/lanhyde/smartphoto-site/releases/download/v{{ site.msi_version }}/SmartPhoto-{{ site.msi_version }}.msi)**（{{ site.msi_size_mb }} MB）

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

### 更新

インストーラー版は自動では更新されません。SmartPhoto の「設定 › このアプリについて」で「新しいバージョンを確認」を選ぶとこのページが開きます。新しいインストーラーをダウンロードしてそのまま実行してください。ライブラリのデータはそのまま残ります。

### アンインストール

Windows の「設定 › アプリ › インストールされているアプリ」から SmartPhoto をアンインストールします。写真は削除されず、ライブラリのデータ（お気に入り、アルバム、人物の名前など。`%LOCALAPPDATA%\SmartPhoto` に保存）も残るため、再インストールすればそのまま使えます。完全に削除したい場合は、アンインストール後にこのフォルダーを手動で削除してください。

### Microsoft Store 版との違い

機能は同じですが、データはそれぞれ別です。一方からもう一方に移るときは「バックアップ」と「復元」を使ってください。

---

[プライバシーポリシー]({{ site.baseurl }}/privacy/ja.html) · [サポート]({{ site.baseurl }}/support/ja.html)
