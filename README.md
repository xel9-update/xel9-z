# XEL9-Zip

**Secure. Compress. Protect.**

XEL9-Zip is a file compression app for Windows, macOS and Linux. It opens almost any archive you receive (zip, 7z, rar, alz/egg, tar, iso and more) and keeps your sensitive files in an encrypted vault where nobody can see even the file names without the password. No ads, no prompts to pay.

![XEL9-Zip](https://raw.githubusercontent.com/wiki/xel9-update/xel9-z/images/home.png)

## Download

These links always give the latest version.

| System | Download |
|---|---|
| **Windows 10 and 11** (64-bit) | [XEL9-Zip installer (.exe)](../../releases/latest/download/XEL9-Z_x64-setup.exe) |
| **macOS 11 or later** (Apple Silicon and Intel) | [XEL9-Zip disk image (.dmg)](../../releases/latest/download/XEL9-Z_universal.dmg) |
| **Linux** (64-bit) | [.deb](../../releases/latest/download/XEL9-Z_amd64.deb) · [.rpm](../../releases/latest/download/XEL9-Z.x86_64.rpm) · [AppImage](../../releases/latest/download/XEL9-Z_amd64.AppImage) |

## Install

The app was called XEL9-Z before; the names of the files still say so.

- **Windows:** run the downloaded file and follow the steps. The publisher is shown as "1Pixel Inc."
- **macOS:** open the `.dmg` and drag XEL9-Zip into the **Applications** folder.
- **Linux:** double-click the `.deb` or `.rpm` to install it. The AppImage runs as it is once you make it executable.

## What it does

- **Extract:** double-click an archive, or choose "Extract here" from the right-click menu. It opens zip, 7z, rar, alz, egg, tar, iso and many more.
- **Compress:** pack files or folders into zip, 7z and other formats, with a password if you like.
- **Encrypted vault:** hides file names, sizes and the folder structure, not just the contents. Add the same folder again and only what changed is stored.
- **Stops dangerous archives:** archives that try to write outside the target folder, and zip bombs, are caught before anything is extracted.
- **Stays on your computer:** the app does not connect to the internet unless you turn on update checks.

## How to use it

The [wiki](../../wiki) has a user guide with pictures.

- [Installation and Updates](../../wiki/Installation-and-Updates)
- [Desktop App Guide](../../wiki/Desktop-App-Guide): compressing, extracting, vaults, settings, the right-click menu
- [Command-Line Guide](../../wiki/Command-Line-Guide): for people who work in a terminal

## Updating

Open **Settings → Updates** in the app to check for a new version and install it. Turn on "Check for updates at startup" to be told when one is out.

To do it by hand, download the latest file from the table above and install it over the existing app. Your settings and vaults stay as they are.

## Download safely

- Get XEL9-Zip **only from this page and https://www.xel9.com**.
- The Windows files are signed by "1Pixel Inc.", and the macOS app is notarized by Apple.
- The Linux files are signed with our package key (fingerprint `3091 148A C9E3 5E34 B658  D3DC C4B1 7B12 77B8 5EC9`, [public key](https://xel9downloads.blob.core.windows.net/apt/xel9-archive-keyring.asc)):
  ```bash
  curl -fsSL https://xel9downloads.blob.core.windows.net/apt/xel9-archive-keyring.asc | gpg --import
  gpg --verify SHA256SUMS-linux.asc SHA256SUMS-linux && sha256sum -c SHA256SUMS-linux --ignore-missing
  gpg --verify XEL9-Z_amd64.AppImage.asc XEL9-Z_amd64.AppImage
  rpm -K XEL9-Z.x86_64.rpm   # after: sudo rpm --import <public key URL above>
  ```
- To check that a download is intact, see [Installation and Updates](../../wiki/Installation-and-Updates).

## Contact

For questions and problem reports, use the contact details on the [website](https://www.xel9.com).

---

© 2026 XEL9 by 1Pixel Inc. All Rights Reserved.

XEL9-Zip is software of 1Pixel Inc. The files here are provided for installing and updating the app; modifying, redistributing or selling them without permission is not allowed. Licenses of the open-source components are listed in the app under **Settings → About**.
