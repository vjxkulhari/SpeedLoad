<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Header-Dark.png">
  <img width="100%" src="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Header-Light.png" alt="SpeedLoad — Video and audio downloads for Windows">
</picture>

<p align="center">
  <a href="https://github.com/vjxkulhari/SpeedLoad/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/vjxkulhari/SpeedLoad?style=flat-square&amp;label=Release&amp;color=8855d5"></a>
  <img alt="Windows 10 and 11 x64" src="https://img.shields.io/badge/Windows_10_%2F_11-x64-2672cb?style=flat-square">
  <a href="LICENSE"><img alt="Repository license MIT" src="https://img.shields.io/badge/Repository_license-MIT-238560?style=flat-square"></a>
</p>

<p align="center">
  <strong>Save a playlist, choose a video resolution, or keep just the audio.</strong><br>
  SpeedLoad brings format selection, download history and activity into one Windows app.
</p>

<p align="center">
  <a href="https://github.com/vjxkulhari/SpeedLoad/releases/latest/download/SpeedLoad-Setup.exe"><img height="36" alt="Download SpeedLoad for Windows" src="https://img.shields.io/badge/Download_for_Windows-Setup.exe-7544c7?style=for-the-badge&amp;labelColor=292339"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#quick-start">Quick start</a> &nbsp; · &nbsp;
  <a href="https://github.com/vjxkulhari/SpeedLoad/releases/latest">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/vjxkulhari/SpeedLoad/issues/new">Report an issue</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Home-Dark.png">
  <img width="100%" src="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Home-Light.png" alt="SpeedLoad Home with a search field, navigation sidebar and Activity &amp; Tools panel">
</picture>
<p align="center">
  View Home at full size &nbsp; · &nbsp;
  <a href="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Home-Dark.png">Dark mode</a> &nbsp; / &nbsp;
  <a href="https://raw.githubusercontent.com/vjxkulhari/SpeedLoad/screenshots/Home-Light.png">Light mode</a>
</p>

## Installation

1. Download [**SpeedLoad-Setup.exe**](https://github.com/vjxkulhari/SpeedLoad/releases/latest/download/SpeedLoad-Setup.exe) from the latest release.
2. Run the installer. Choose whether to add a desktop shortcut.
3. Open **SpeedLoad** from the Windows Start menu.

| Requirement | Details |
| --- | --- |
| Operating system | Windows 10 or 11, 64-bit |
| Runtime | Microsoft Edge WebView2 |
| Storage | Allow 400 MiB for the app, plus space for your downloads |
| Installation | Current Windows user |

<details>
<summary><strong>Verify the installer before running it</strong></summary>

The installer is unsigned. Open PowerShell in the download folder and run

```powershell
Get-FileHash .\SpeedLoad-Setup.exe -Algorithm SHA256
```

Compare the result with the SHA-256 checksum in the [release notes](https://github.com/vjxkulhari/SpeedLoad/releases/latest). If the values differ, discard the file and download it again from the official release.

</details>

## Quick start

| To do this | In SpeedLoad |
| --- | --- |
| Find a video | Press **Ctrl + K** on Home and paste a link or enter search keywords. |
| Save video | Select the highest available quality or choose a specific resolution and container. |
| Extract audio | Select audio only and choose the output format. |
| Save a playlist | Paste the playlist link and select the entries you want to download. |
| Review downloads | Open **History** for previous downloads or **Stats** for activity over time. |

SpeedLoad supports links from YouTube, Instagram, Reddit and Facebook. Available formats depend on the site and your access. Only download material you have permission to save.

## Updates and support

**SpeedLoad** · Select **Check for Updates** in **Activity & Tools**. When a newer stable version is available, choose **View Release** to open it on GitHub.

**Download engine** · Use **Check yt-dlp** to check the extraction engine separately.

<details>
<summary><strong>Already using the first v1.0.0 build?</strong></summary>

The smaller installer kept the same version number. Close SpeedLoad and run the refreshed installer in the same folder to get the new build. The installer uses Windows file compression on supported NTFS drives.

</details>

<details>
<summary><strong>Report a problem or uninstall</strong></summary>

[Open an issue](https://github.com/vjxkulhari/SpeedLoad/issues/new) with your Windows version, the affected site and steps to reproduce the problem. Remove cookies, private links and personal file paths from screenshots and logs.

To uninstall, open **Windows Settings → Apps**, select **SpeedLoad** and choose **Uninstall**.

</details>

## License and credits

[MIT License](LICENSE) · Copyright © 2026 Vishal Kulhari

The MIT license covers the original material in this repository. The Windows installer includes a desktop core adapted from work by Insider4x4 / Bhargav and third-party tools including [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org/), [MKVToolNix](https://mkvtoolnix.download/), [aria2](https://github.com/aria2/aria2) and [Deno](https://deno.com/). These components retain their own licenses. See `NOTICES.txt` in the installation folder for credits.

This repository distributes Windows releases. Application source code is not included.

---

<p align="center">
  Maintained by <a href="https://github.com/vjxkulhari"><strong>Vishal Kulhari</strong></a> &nbsp; · &nbsp;
  <a href="https://vjxkulhari.netlify.app/">Portfolio</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/vjxkulhari/">LinkedIn</a>
</p>
