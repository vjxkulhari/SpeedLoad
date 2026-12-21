<div align="center">

# SpeedLoad

**Video and audio downloads for Windows**

Choose a resolution, save a playlist, or extract audio from a link.

[![Download SpeedLoad Setup](https://img.shields.io/badge/Download%20for%20Windows-Setup.exe-7946CD?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Setup.exe)

**v1.0.0** &nbsp; · &nbsp; Windows 10 / 11 &nbsp; · &nbsp; x64 &nbsp; · &nbsp; 110 MiB

[Release notes](https://github.com/vjxkulhari/SpeedLoad/releases/tag/v1.0.0) &nbsp; · &nbsp; [Installation](#installation) &nbsp; · &nbsp; [Report an issue](https://github.com/vjxkulhari/SpeedLoad/issues/new)

</div>

## Get started

1. **Paste a link.** Use a video or playlist URL from YouTube, Instagram, Reddit, Facebook or another supported site.
2. **Choose the format.** Select the best available quality, pick a resolution or save audio only.
3. **Save to your PC.** Choose a folder, start the download and track it in History.

Site access and available formats vary. Only download content you have permission to save.

## Inside SpeedLoad

Switch between purple accents in dark mode and orange accents in light mode. The developer banner is included in the app and works offline.

| Dark mode | Light mode |
| :---: | :---: |
| [![Developer profile in dark mode](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Profile.png)](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Profile.png) | [![Developer profile in light mode](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Light.png)](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Light.png) |

*Select a screenshot to view it at full size.*

## Updates and storage

Select **Check for Updates** under **Activity & Tools** or in **Updates**. When a newer stable release is available, select **View Release** to open it on GitHub. The yt-dlp update check is separate.

The installer uses Windows file compression on supported NTFS drives. Disk use varies by drive. Allow at least 400 MiB of free space for the app, plus space for downloads.

## Installation

[Download SpeedLoad-Setup.exe](https://github.com/vjxkulhari/SpeedLoad/releases/download/v1.0.0/SpeedLoad-Setup.exe), run the installer and open **SpeedLoad** from the Start menu. Setup installs for the current Windows user and offers an optional desktop shortcut. Microsoft Edge WebView2 is required.

Already using the first v1.0.0 build? Close SpeedLoad and run the refreshed installer in the same folder to get the smaller installation, updated profile artwork and manual GitHub update check. The version number stays at v1.0.0.

<details>
<summary><strong>Verify the installer</strong></summary>

The installer is unsigned. In PowerShell, open the folder containing your download and run

```powershell
Get-FileHash .\SpeedLoad-Setup.exe -Algorithm SHA256
```

Compare the result with the SHA-256 value in the [release notes](https://github.com/vjxkulhari/SpeedLoad/releases/tag/v1.0.0).

</details>

<details>
<summary><strong>Uninstall SpeedLoad</strong></summary>

Open Windows Settings → Apps, select SpeedLoad and choose Uninstall.

</details>

## Support

[Open an issue](https://github.com/vjxkulhari/SpeedLoad/issues/new) with your Windows version, the affected site and steps to reproduce the problem. Remove private links, cookies and personal information from screenshots or logs.

---

Maintained by [vjxkulhari](https://github.com/vjxkulhari). The desktop core is adapted from work by Insider4x4 / Bhargav. Component credits are in the installed `NOTICES.txt`.

This is a release-only repository. GitHub’s automatic source archives contain the README. Use **SpeedLoad-Setup.exe** to install the app.
