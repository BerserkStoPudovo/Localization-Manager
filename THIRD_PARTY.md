# Third-party components

Localization Manager uses only free, local components. No translation is ever sent to a paid or online API.

## Shipped inside the release builds

| Component | License | Source |
|---|---|---|
| Python 3.12 | PSF License | https://www.python.org |
| Qt 6.12, PySide6-Essentials, shiboken6 | LGPL v3 | https://code.qt.io/cgit/pyside/pyside-setup.git |
| pyspellchecker 0.9.1 | MIT | https://github.com/barrust/pyspellchecker |
| certifi (Linux and macOS builds) | MPL 2.0 | https://github.com/certifi/python-certifi |
| PyInstaller 6.22.3 bootloader | GPL v2 with bootloader exception | https://github.com/pyinstaller/pyinstaller |
| SQLite | Public domain | https://sqlite.org |

The Qt libraries are separate files in the `_internal` folder (inside the app bundle on macOS), so you can replace them with your own builds. License texts are in the `Licenses` folder of each release.

## Downloaded on your computer when you press "Install" (not shipped by this project)

| Component | Version | License | Source |
|---|---|---|---|
| Ollama runtime (Windows) | v0.40.12 | MIT | https://github.com/ollama/ollama |
| llama.cpp server (Linux, macOS) | b12774 | MIT | https://github.com/ggml-org/llama.cpp |
| Hy-MT3 1.8B / 7B / 30B-A3B | Q4_K_M | Apache 2.0 | https://huggingface.co/collections/tencent/hy-mt3 |
| Hy-MT2 7B | Q4_K_M (unsloth GGUF) | Apache 2.0 | https://huggingface.co/tencent/Hy-MT2-7B |
| TranslateGemma 4B / 12B / 27B (Windows) | Ollama library | Gemma Terms of Use | https://ollama.com/library/translategemma |

Every download is checked against a SHA-256 hash that is written into the program.

## Not affiliated

This project is not affiliated with Mojang, Microsoft, Tencent, Google, or the authors of any mod. Minecraft is a trademark of Mojang. The optional TBATEC adapter works only with a copy of that mod that you already have; no mod files or glossaries are included.
