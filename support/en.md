---
layout: default
title: SmartPhoto Support
lang: en
---

{% include langs.html kind="support" only="zh-Hans,ja,en" %}

# SmartPhoto Support

## System requirements

- Windows 11 (64-bit).
- If a graphics card is available, features such as people recognition and Search by content use it for acceleration (DirectML). They also work without a graphics card, but more slowly.
- The first time you use Search by content, Retouch, Cut out subject, or Auto colorize, an internet connection is required to download the AI model (about 100–500 MB each).

## Frequently asked questions

**HEIC photos or videos taken on an iPhone don't display**

Install "HEIF Image Extensions" and "HEVC Video Extensions" from the Microsoft Store, then restart SmartPhoto.

**Text in photos isn't recognized**

Text recognition uses the "Optical character recognition" feature built into Windows. In Windows "Settings › Time & language › Language & region", install "Optical character recognition" for the languages you want to recognize, then restart SmartPhoto.

**The AI model download fails**

Check your internet connection and try again; the download resumes from where it stopped. If you cannot connect to Hugging Face (huggingface.co), you can download the model package on another PC and then choose "Import from file…" in Settings.

**Where is my data stored?**

Your photos remain in the folders you choose. The index, recognition results, and settings are stored in SmartPhoto's data folder, which you can open from "Settings › Diagnostics". For details, see the [Privacy Policy]({{ site.baseurl }}/privacy/en.html).

**What should I know before uninstalling?**

Uninstalling SmartPhoto does not delete your photos or your library data (favorites, albums, people's names, edit history, and so on, stored in `%LOCALAPPDATA%\SmartPhoto`), so it is all still there if you reinstall. To remove everything, delete this folder manually after uninstalling. When moving to a new PC, use "Backup" and "Restore".

## Reporting a problem

Please send the following to {{ site.support_email }}:

- What happened, on which page, and what you were doing.
- The version number shown in "Settings › About".
- If the app showed an error or closed: the crash.log from "Settings › Diagnostics". It contains error information and may include the file paths of photos, but not the photos themselves; you can open it to check before sending.

We will reply as soon as we can, but we cannot guarantee a response time.
