---
layout: default
title: Download SmartPhoto
lang: en
---

{% include langs.html kind="download" only="zh-Hans,ja,en" %}

# Download SmartPhoto

{% if site.store_url != "" %}
## Get it from the Microsoft Store (recommended)

[Open in the Microsoft Store]({{ site.store_url }}). The Store version updates automatically.
{% endif %}

## Installer (MSI)

{% if site.msi_version != "" %}
**[Download SmartPhoto {{ site.msi_version }}](https://github.com/lanhyde/smartphoto-site/releases/download/v{{ site.msi_version }}/SmartPhoto-{{ site.msi_version }}.msi)** ({{ site.msi_size_mb }} MB)

SHA-256: `{{ site.msi_sha256 }}`
{% else %}
Not released yet.
{% endif %}

- Requires Windows 11 (64-bit).
- Installs for the current user only; no administrator rights needed. Location: `%LOCALAPPDATA%\Programs\SmartPhoto`.
- Everything it needs is included; nothing else to install.

### "Windows protected your PC"

The installer isn't code-signed yet, so Windows may show this message the first time you open it. Make sure you downloaded the file from this page (you can check the SHA-256 above), then select "More info" → "Run anyway".

To check the SHA-256, run `Get-FileHash SmartPhoto-*.msi` in PowerShell; the result should match the value above.

### Updates

The installer version doesn't update itself. In SmartPhoto, "Settings › About › Check for updates" opens this page; download the new installer and run it. Your library is kept.

### Uninstall

Uninstall SmartPhoto in Windows "Settings › Apps › Installed apps". Your photos are never deleted, and neither is your library data (favorites, albums, people's names and so on, stored in `%LOCALAPPDATA%\SmartPhoto`), so it's still there if you reinstall. To remove it completely, delete that folder after uninstalling.

### Differences from the Microsoft Store version

Both have the same features, but they keep separate data. To move from one to the other, use "Backup" and "Restore".

---

[Privacy policy]({{ site.baseurl }}/privacy/en.html) · [Support]({{ site.baseurl }}/support/en.html)
