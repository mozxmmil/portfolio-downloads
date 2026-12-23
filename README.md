# Windows apps by Muzammil Ansari

These are the Windows x64 downloads for my [portfolio Inventory](https://www.muzammil.live/#inventory). Each app has its own version history. Open its release page for setup instructions, requirements and checksums.

| App | Download for Windows 10 or 11 |
| --- | --- |
| [Clipper](https://www.muzammil.live/projects/clipper/) turns long videos into captioned vertical clips. | [Installer and instructions](https://github.com/mozxmmil/portfolio-downloads/releases/tag/clipper-v0.1.2) |
| [Phone Screen Share](https://www.muzammil.live/projects/phone-screen-share/) mirrors an iPhone or Android screen on a PC. | [Portable ZIP and instructions](https://github.com/mozxmmil/portfolio-downloads/releases/tag/phone-screen-share-v1.1.0) |

## Check the download

Both packages are unsigned. Only run software from a publisher you trust. Choose the named installer or app ZIP under **Assets**. GitHub's automatic source archives contain this repository's documents and test workflow.

In PowerShell, open your download folder and run the command for the file you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Clipper-Setup-0.1.2.exe
Get-FileHash -Algorithm SHA256 -LiteralPath .\Phone-Screen-Share-1.1.0-x64.zip
```

Compare the result with the matching `.sha256.txt` file in the same release. If the values differ, do not open the file.

Clipper offers an optional component download and requires separate AI models or a configured provider. For Phone Screen Share, extract the full ZIP. Use a trusted network and only devices you own or have permission to mirror. Android support downloads the verified scrcpy archive on request.

Third-party licenses and notices are included in the packages. The Phone Screen Share release includes the corresponding UxPlay source and a library source list.
