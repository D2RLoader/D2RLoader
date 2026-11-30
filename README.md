# D2RLoader

D2RLoader is a mod loader for Diablo II: Resurrected. It brings back TCP/IP games with friends, lets you choose a mod in the game, and gives mod creators plugins and developer tools.

This repository holds the D2RLoader releases. It has no source code.

## Download

Get the latest version from the [download page](https://d2rloader.net/download.html) or from [Releases](https://github.com/D2RLoader/D2RLoader/releases/latest).

- **Installer (recommended):** the [D2RLoader Installer](https://github.com/D2RLoader/Installer/releases/latest) finds your game folder, downloads D2RLoader, and keeps it up to date.
- **Manual:** download `D2RLoader-<version>.zip` from the release and follow the [guide](https://d2rloader.net/docs.html).

Each release also has the single files `D2RLoader.exe`, `D2RCore.dll`, `d2rloader.mpq`, and `d2rloader.toml`. The installer uses them. For a manual install, use the ZIP.

You must own Diablo II: Resurrected on Battle.net or Steam.

## Check a download

The release page shows the SHA-256 checksum of each file. To get the checksum of your file, run this in PowerShell:

```powershell
Get-FileHash .\D2RLoader-1.4.0-beta.zip -Algorithm SHA256
```

If the checksums match, the file is the official file.

`D2RLoader.exe` and `D2RCore.dll` are signed with the D2RLoader certificate. The release notes give its thumbprint. Windows does not know this certificate, so Windows can still show a warning.

The files of a published release cannot change. With the GitHub CLI, you can check a release:

```powershell
gh release verify v1.4.0-beta --repo D2RLoader/D2RLoader
```

## Antivirus warnings

Some antivirus programs flag `D2RLoader.exe`. D2RLoader starts the game and changes how it runs, and antivirus programs often flag programs that do this. Download D2RLoader only from this page or from d2rloader.net, and check the checksum. If the checksum matches, you can ask your antivirus vendor to review the detection.

## Help

- **Questions and help with the setup:** ask in the [D2RLoader Discord](https://discord.gg/eEHT2kcBMf).
- **Bugs and crashes:** [open a bug report](https://github.com/D2RLoader/D2RLoader/issues/new/choose). You can also report them on Discord.
- **Security problems:** [report them privately](https://github.com/D2RLoader/D2RLoader/security/advisories/new). Do not open a public issue for them.

## Links

- Website: <https://d2rloader.net>
- Wiki: <https://wiki.d2rloader.net>
- Plugin SDK: <https://github.com/D2RLoader/PluginSDK>
- Installer source: <https://github.com/D2RLoader/Installer>

D2RLoader is not affiliated with Blizzard Entertainment.
