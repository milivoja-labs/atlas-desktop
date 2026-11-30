# ATLAS Desktop v0.6.2 — Windows Alpha (v0.6.2-alpha)

**Public alpha · Windows 10/11 · pre-release · not code-signed**

A small update to the 0.6 alpha. It makes it easier to tell us how setup went, lets ATLAS tell you when a new version is out, and fixes a few known issues.

## Download

| File | What it is |
|---|---|
| `ATLAS_Setup_0.6.2_Alpha.exe` | The installer (about 25 MB). A new install downloads about 12 GB more during setup. |
| `SHA256SUMS.txt` | SHA-256 checksum of the installer. Verify before running: [INSTALLATION.md](https://github.com/milivoja-labs/atlas-desktop/blob/main/INSTALLATION.md#2-verify-the-download). |

The installer is **not code-signed yet**, so Windows or your browser may warn that it's unrecognised. It now carries our company name, product name and version in its file details (right-click → Properties → Details).

## Already have 0.6.1?

Run the 0.6.2 Setup and install to the same folder. Your account, memory and settings live in a separate folder (`%LOCALAPPDATA%\AtlasOS`) that Setup doesn't touch, and Setup skips the parts that are already installed, such as the AI models. Upgrading from 0.6.1 hasn't been tested on many PCs yet: please [tell us how it went](https://github.com/milivoja-labs/atlas-desktop/issues/1).

## What's new

- **Tell us how setup went.**
  - If a Setup step fails, **Report this problem** opens a GitHub issue that's already filled in: Windows version, graphics card, memory, free space, the step that failed and its error. Folder paths and your Windows user name are removed. Nothing is sent until you read it and press Submit yourself (you need a GitHub account).
  - When setup finishes, **Tell us it worked** opens the installation reports thread.
- **New-version notice.** Once a day ATLAS checks GitHub for a newer release and, if there is one, tells you in Settings → About. Nothing about you is sent, and nothing downloads or installs by itself. Turn it off in Settings → About → **Check for new versions**. See [PRIVACY.md](https://github.com/milivoja-labs/atlas-desktop/blob/main/PRIVACY.md).
- **Wi-Fi with Windows Location off.** ATLAS now says that Windows needs Location on to list Wi-Fi networks, instead of showing an empty list.
- **File details.** Setup and ATLAS now show the company, product and version in Windows.
- **No hidden PowerShell in Setup or the launcher.** They now use Windows' own functions to check signatures, find running programs, create shortcuts and free ATLAS's ports. Antivirus software watches programs that run hidden PowerShell, and the native calls are faster.

## Known issues

Unchanged from 0.6.1 apart from the Wi-Fi message: see [KNOWN_ISSUES.md](https://github.com/milivoja-labs/atlas-desktop/blob/main/KNOWN_ISSUES.md).

## Feedback

- Installed it? Add your graphics card and how setup went to the [installation reports thread](https://github.com/milivoja-labs/atlas-desktop/issues/1).
- Bugs and ideas: [GitHub Issues](https://github.com/milivoja-labs/atlas-desktop/issues/new/choose), or chat with us on [Discord](https://discord.gg/atkUBQFAC).

ATLAS Desktop is an app that runs on Windows; it does not replace Windows. Use is governed by the [LICENSE](https://github.com/milivoja-labs/atlas-desktop/blob/main/LICENSE).
