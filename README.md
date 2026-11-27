# Localization Manager

**Translate Minecraft Java mods on your own computer, for free and offline.**

[Русская версия](README_RU.md) · [Download](https://github.com/BerserkStoPudovo/Localization-Manager/releases/latest) · [Security](SECURITY.md) · [License](LICENSE)

Drop a mod `.jar` into the window, pick the languages, press one button. A neural network running on your computer translates the texts and builds a new mod file or a resource pack. The original mod is never changed.

## ⬇️ Download version 3.0.0

Click the link for your system, and the download starts.

| Your system | Download |
|---|---|
| **Windows** 10 / 11 | **[⬇️ Windows installer (.exe, 38 MB)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Windows-Setup.exe)** · [without installation (.zip, 51 MB)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Windows-portable.zip) |
| **Linux** x86_64, Ubuntu 22.04 or newer | **[⬇️ Linux (.tar.gz, 83 MB)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Linux-x86_64.tar.gz)** |
| **macOS** with Apple Silicon (M1 and newer) | **[⬇️ macOS Apple Silicon (.zip, 38 MB)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-macOS-AppleSilicon.zip)** |
| **macOS** with Intel | **[⬇️ macOS Intel (.zip, 41 MB)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-macOS-Intel.zip)** |

The green **Code** button and the "Source code" archives do **not** contain the program. [Checksums](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/SHA256SUMS.txt) · [All versions](https://github.com/BerserkStoPudovo/Localization-Manager/releases)

The builds are not code-signed, so your system will warn you the first time. Check the download first: its SHA-256 must match the line in `SHA256SUMS.txt`.

## Features

- Translates language files and standard Patchouli guide books.
- **20 languages**, any direction: English, Chinese (Simplified), Hindi, Spanish, Arabic, French, Portuguese (Brazil and Portugal), Russian, Indonesian, German, Japanese, Vietnamese, Turkish, Tamil, Korean, Ukrainian, Polish, Italian, Dutch. The interface is translated into all of them.
- Local models, including Tencent **Hy-MT3**.
- Editor, glossary, translation memory, quality checks and improvement suggestions in Advanced mode. Your manual edits are never overwritten.
- Hardened against hostile mod files and tampered downloads — see [SECURITY.md](SECURITY.md).

## Install

### Windows

1. Run `…-Windows-Setup.exe`. It installs for your user only and needs no administrator rights.
2. If SmartScreen appears: **More info → Run anyway**.
3. Start **Localization Manager** from the Start menu.

Check the hash in PowerShell:

```powershell
Get-FileHash .\LocalizationManager-3.0.0-Windows-Setup.exe -Algorithm SHA256
```

Portable version: unzip anywhere you can write to and run `Localization Manager.exe`.

### Linux

```bash
tar -xzf LocalizationManager-*-Linux-x86_64.tar.gz
cd LocalizationManager
./install.sh
```

This copies the program to `~/.local/opt/LocalizationManager` and adds a menu entry. You can also just run `./LocalizationManager`. On a minimal system install the Qt and Vulkan libraries first:

```bash
sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libegl1 libgl1 libfontconfig1 libdbus-1-3 libvulkan1
```

### macOS

1. Unzip and drag **Localization Manager.app** to Applications.
2. The app is not notarized. Open it once, then go to **System Settings → Privacy & Security → Open Anyway**.

If macOS says the app is damaged, remove the download mark:

```bash
xattr -dr com.apple.quarantine "/Applications/Localization Manager.app"
```

## First start

1. Click **Install…** and choose a model. It downloads once; after that no internet is needed.
2. Drop a mod `.jar` into the window.
3. Choose the source and target languages.
4. Click **Translate and build**.
5. Put the result into `mods` instead of the original (or the resource pack into `resourcepacks`).

## Models

| Model | Download | Memory needed (RAM + video) | Good for | Systems |
|---|---|---|---|---|
| Hy-MT3 1.8B | 1.3 GB | about 4 GB | modest computers | all |
| **Hy-MT3 7B** (default) | 4.8 GB | about 8 GB | the usual choice | all |
| Hy-MT3 30B-A3B | 18 GB | about 24 GB | best quality, slow | all |
| Hy-MT2 7B | 4.3 GB | about 8 GB | previous generation | all |
| TranslateGemma 4B / 12B / 27B | 3–17 GB | 6–24 GB | alternative | Windows |

A graphics card is optional but makes a large difference. On Windows, NVIDIA cards are supported through CUDA; on Linux the engine uses Vulkan; on Apple Silicon it uses Metal.

Hy-MT3 supports 102 languages; this program offers the 20 listed above, which are available in Minecraft.

## Where your data is

| System | Translations, models, engine |
|---|---|
| Windows | `Data`, `Models`, `Runtime` next to the program |
| Linux | `~/.local/share/LocalizationManager` |
| macOS | `~/Library/Application Support/LocalizationManager` |

Uninstalling keeps these folders. Delete them yourself if you no longer need them.

## Limits

- Texts written into Java code, NBT data and custom quest formats are not translated for ordinary mods. A dedicated adapter exists only for TBATEC (NeoForge 1.21.1, English to Russian).
- Machine translation makes mistakes, especially in short item names. Review the result in the game.
- A signed JAR can only be released as a resource pack.

## License

Free to use and to share unchanged. Modification and redistribution of modified versions are not allowed. See [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md).
