# Security

## What the program does to protect you

**Untrusted mod files**

- Archives are checked before reading: size (2 GB), unpacked size (4 GB), number of files, suspicious compression ratios (ZIP bombs), duplicate or unsafe paths, CRC.
- JSON is limited in size and nesting depth; NBT in depth and number of values.
- Each text is limited to 16,000 characters, and a mod to 100,000 texts. The text patterns are written so that a crafted string cannot freeze the program.
- Code inside a mod is never executed.
- `.tbmemory` bundles are validated with the same limits before anything is imported.

**Downloads and programs that get started**

- Downloads use HTTPS only (TLS 1.2 or newer), including redirects, and stop if the file is larger than expected or the disk is too full.
- The engine and every model are checked against SHA-256 hashes written into the program.
- Before the engine starts, all its files are compared with the original release. A replaced binary or an extra library in its folder stops the start. "Install" moves the damaged folder aside and restores a clean copy.
- Model files are hashed again whenever their size or modification time changes.
- The model server listens on `127.0.0.1` only, requires a random key (TranslateGemma through Ollama on Windows: loopback only, no key), and starts with a cleaned environment.
- On Windows the server is tied to the program: if the program closes or crashes, the server is stopped.
- No auto-update, no telemetry, no background service, no autostart.

## What it cannot do

- It is not an antivirus. It cannot protect a computer that already runs malware, and it does not scan your mods for viruses before you put them into the game.
- Someone who can already change files in the program folder can also change the program itself.
- Release builds are not code-signed. Compare the SHA-256 of your download with `SHA256SUMS.txt`.

## Reporting a problem

Open a GitHub issue. For something that should not be public, use "Report a vulnerability" on the Security tab of the repository, if it is enabled.
