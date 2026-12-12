---
layout: default
title: SmartPhoto Privacy Policy
lang: en
---

{% include langs.html kind="privacy" %}

# SmartPhoto Privacy Policy

Effective date: December 13, 2026

SmartPhoto is an app for organizing, viewing, and editing photos on Windows. This policy explains how SmartPhoto handles your data. In the event of any discrepancy between language versions, the Simplified Chinese version prevails.

## Summary

- Photos, faces, places, and recognition results are stored only on your PC and are never uploaded.
- There are no accounts, no usage statistics are collected, and there are no ads.
- SmartPhoto connects to the internet only in the cases listed under "Features that use the internet" below, and none of them sends your photos.

## Data stored on your PC

SmartPhoto stores the following data on your PC in order to organize and search your photos:

- A photo index: file locations, dates taken, places, dimensions, and similar information, as well as thumbnails.
- Recognition results: text in photos, the results of content analysis, groupings of faces and pets, and the names you assign.
- Your actions: favorites, albums, edit history, settings, and similar.

This data is stored in SmartPhoto's data folder (which you can open from "Settings › Diagnostics"). It is not written into your photo files and is not included when you export or share photos. If you installed SmartPhoto from the Microsoft Store, Windows deletes this folder when the app is uninstalled.

The photo files themselves remain in the folders you choose. SmartPhoto changes photo files only when you edit, delete, move, or perform similar operations on them; deleted photos are first moved to "Recently deleted".

**Face recognition**: Performed on your PC. You can turn it off in "Settings › People and pets". Turning it off deletes all face and pet data and the names you assigned. Photos in the Private album are not analyzed.

**Private album**: Photos are encrypted and stored in a folder you choose (by default "Documents\SmartPhoto Private"). SmartPhoto does not store your password; if you forget the password and do not have the recovery key, no one can open the photos.

**Backup**: Written only to a folder you choose yourself.

## Features that use the internet

SmartPhoto connects to the internet in the following cases. Apart from these, SmartPhoto's organizing, recognition, and editing all take place on your PC and do not require an internet connection.

| Feature | Service contacted | What is sent |
| --- | --- | --- |
| Downloading AI models (Search by content, Visual look up, Retouch, Cut out subject, Auto colorize; when you turn the feature on or first use it) | Hugging Face (huggingface.co) | An ordinary file download request. No photos are sent. |
| Online map (you are asked the first time you open the map; can be turned off in Settings) | OpenFreeMap (tiles.openfreemap.org) | The map area you are viewing. Neither photos nor photo locations are sent. |
| Receive via LocalSend (off by default) | Devices on the same local network | Files sent by other devices are received only within the local network, without going through the internet. |
| Spotify music (only when you enter your own Client ID and sign in) | Spotify (accounts.spotify.com, api.spotify.com) | Sign-in is handled by Spotify's web page; SmartPhoto reads the tracks in the playlists you specify. Sign-in credentials are stored in Windows Credential Manager. |
| Opening web pages (for example, "View on Wikipedia" in Visual look up, or extension pages in the Microsoft Store) | The website your browser opens | Opened by your browser; that website's own privacy policy applies. |

When SmartPhoto connects to the services above, they see your IP address and similar information, as with any ordinary network request, and each service's own privacy policy applies.

## What we don't do

- We do not upload photos, face data, or location information.
- We do not collect usage statistics or crash reports. The crash.log generated when an error occurs is stored only on your PC; we see it only if you send it to us yourself.
- We do not show ads, and we do not share or sell data to third parties.

## Microsoft Store

When you install and update SmartPhoto through the Microsoft Store, Microsoft processes the related data (such as download and purchase records) in accordance with its own privacy statement. SmartPhoto cannot access this data.

## Children

SmartPhoto does not collect personal information from anyone, including children.

## Changes to this policy

When this policy changes, we will update this page and revise the effective date.

## Contact us

If you have any questions, please email {{ site.support_email }}.
