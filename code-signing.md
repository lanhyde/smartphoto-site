---
layout: default
title: SmartPhoto code signing policy
lang: en
---

# Code signing policy

Free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org)

*Status: SmartPhoto has applied for free code signing for open-source projects. Until the application is approved, releases are not signed; see the [download page]({{ site.baseurl }}/download/en.html) for how to check a download.*

## What is signed

- The Windows installer (`SmartPhoto-<version>.msi`) and the SmartPhoto program files inside it, published on the [GitHub Releases page](https://github.com/{{ site.source_repo }}/releases) of the SmartPhoto repository.
- Only files built by the project's automated build ([GitHub Actions](https://github.com/{{ site.source_repo }}/actions)) from the source code in the public repository [{{ site.source_repo }}](https://github.com/{{ site.source_repo }}) are signed. The build scripts and workflow files are part of that repository.
- Third-party open-source libraries included in the installer keep their original signatures, or none. Their licenses are listed in `Assets/THIRD-PARTY-NOTICES.txt` in the repository and on the About page of the app.

## Team roles

SmartPhoto is maintained by one person.

| Role | Members |
| --- | --- |
| Committers and reviewers | [lanhyde](https://github.com/lanhyde) (repository owner) |
| Approvers | [lanhyde](https://github.com/lanhyde) (repository owner) |

- **Committers** may change the source code directly.
- **Reviewers**: every change from anyone else (for example, a pull request) is reviewed by a committer before it is merged.
- **Approvers**: every release is approved manually before it is signed.

All team members use multi-factor authentication for GitHub and SignPath.

## Privacy

SmartPhoto does not collect usage statistics or crash reports and does not upload your photos. It connects to other services only for features you turn on or start yourself, such as downloading AI models, the online map, LocalSend and Spotify. The details are in the [privacy policy]({{ site.baseurl }}/privacy/en.html).

## Installing and uninstalling

The installer installs SmartPhoto for the current user only and does not need administrator rights. To uninstall, use Windows Settings › Apps › Installed apps. See the [download page]({{ site.baseurl }}/download/en.html) for where your library data is kept and how to remove it.

## Reporting a problem

If you think a signed SmartPhoto file has been misused or does not come from this project, contact {{ site.support_email }} or open an issue in the [repository](https://github.com/{{ site.source_repo }}/issues).

---

[Home]({{ site.baseurl }}/) · [Download]({{ site.baseurl }}/download/en.html) · [Privacy policy]({{ site.baseurl }}/privacy/en.html)
