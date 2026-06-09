# GigBoox Automation — Releases

This is the **public release channel** for **GigBoox Automation**. It hosts the
official Windows installers so the desktop app can **update itself automatically**
— the same way Chrome and VS Code do.

> This repository contains **no source code**. The application source lives in a
> separate private repository. Only the built installer (`.exe`) and its update
> manifest (`latest.yml`) are published here, automatically, on each release.

---

## For users — you don't download anything by hand

Once GigBoox Automation is installed, it checks this repository on startup and
notifies you in-app when a newer version is available:

```
🚀 GigBoox vX.Y.Z is available   [Download]  [Later]
        ↓ Download
   …downloading 78%…
        ↓
✅ Update ready   [Restart now]  [Later]
```

Click **Download**, then **Restart now** — the app relaunches on the new version.
No reinstalling, no manual file downloads.

**Latest version:** see the [Releases page](../../releases/latest).

---

## How it works

Each release on the [Releases page](../../releases) contains:

| File | Purpose |
|------|---------|
| `GigBoox-Automation-Setup-X.Y.Z.exe` | the installer for that version |
| `latest.yml` | manifest the installed app reads to detect a newer version |
| `*.exe.blockmap` | enables faster, partial downloads |

These files are uploaded automatically by `electron-builder` when a new version
is published — nothing here is committed by hand.

Because this repository is **public**, the installed app can check for and
download updates without any authentication token.
