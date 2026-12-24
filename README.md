# StorePack Builder

**Turn your PWA URL or Windows program folder into an MSIXBUNDLE / MSIX for the Microsoft Store, or into a Setup.exe installer. No command line.**

[**Download from the Microsoft Store**](https://apps.microsoft.com/detail/9NWLJHW5FCKM) · [Website](https://www.koner.app/storepackbuilder.html) · [Help guide](https://www.koner.app/storepackbuilder-help.html)

```
winget install --id 9NWLJHW5FCKM --source msstore
```

![StorePack Builder main window](screenshot.png)

## Features

- **MSIX or MSIXBUNDLE** with a selectable package language
- **Setup.exe installer** with shortcuts, uninstaller and optional code signing
- **Import PWA:** paste your web app address and get a folder ready for packaging
- **Automatic AppxManifest.xml**
- **Manifest options:** file types ("Open with"), link protocol, terminal alias and start at sign-in. Your program must handle the command line argument itself
- **Logos from one picture:** choose a PNG, ICO, JPG or BMP (ideally 512x512 or larger) and get all three package logos
- **Version and architecture** settings for your package
- **Run WACK:** test the finished package with the Windows App Certification Kit and read the report in your browser (requires administrator rights)
- **Package check** for the executable, Windows SDK, manifest and logo sizes before you build
- **Private:** no account, no ads, no analytics, packages are built on your computer

## Quick start

1. Click **Import PWA** and enter your https address, or choose your program folder.
2. For MSIX, reserve your app name in Microsoft Partner Center and enter the four identity values.
3. Click **Build package**.

For a Setup.exe, check **Create .exe installer**. Partner Center values are not needed.

## Requirements

- Windows 10 (1809 or later) or Windows 11, 64-bit
- Microsoft Visual C++ Runtime (x64)
- Windows 10/11 SDK for MSIX packages and signing
- For imported web apps: Microsoft Edge WebView2 Runtime

## Guides

- [How to build an MSIX package for the Microsoft Store](https://www.koner.app/guide-msix-package-microsoft-store.html)
- [PWABuilder Windows package failed? Fixes and a local alternative](https://www.koner.app/guide-pwabuilder-windows-package-failed.html)

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

---

This repository holds documentation and issue tracking. © Koner Software
