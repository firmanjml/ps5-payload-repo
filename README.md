# ps5-payload-repo

A custom payload repository for [PS5 Payload Manager](https://github.com/itsPLK/ps5-payload-manager), following the [custom repository format](https://github.com/itsPLK/ps5-payload-manager/blob/main/CUSTOM_REPOSITORIES.md).

## Add it to Payload Manager

1. Open the Payload Manager dashboard.
2. Go to **Settings → Manage Sources → Add Source**.
3. Paste this URL and press **Add**:

```
https://raw.githubusercontent.com/firmanjml/ps5-payload-repo/main/payloads.json
```

## What's inside

| Category | Payloads |
| :--- | :--- |
| Homebrew Enablers | etaHEN, nexHEN, onionHEN |
| Kernel & Loaders | kstuff-ng, elfldr, PS5 Unified Autoloader, PS5 Linux Loader, PSWloader, Lapy JB Daemon |
| Networking | FTP Server, nanoDNS, nanoDNS Encore, Web Server, zftpd, zftpd + HTTP, PS5 SMB Server, PS5 Home Assistant, Shell Server |
| File Management | PS5 Web File Manager, BFpilot, Haul, Disk Space Analyzer |
| Game Mounting | Kraken Mount, ShadowMountPlus, ps4mount |
| Cheats & Modding | CheatRunner, CheatSpecter, GTA VI Web Menu, Grand Theft Menu (GTA VI), Grand Theft Menu (GTA VI) + ViceTuner, Vice Mod Menu, VI Patch, LPZ Framegen, ViceTuner, PS5 MVFG (auto-launcher), PS5 MVFG (single launch), GK LZP LSFG, ps-patch-system |
| Dumping & Backup | PS5 Dump Forge, Garlic Save Manager, PS5 App Dumper |
| Debugging | ps5debug-NG, Klog Server, GDB Server |
| PSN & Accounts | NP Fake Signin, PS5 Account Activator |
| Utilities | HearBridge, PrefBar, Hush, Orbit Play, PS5Upload, PKG Manager, LZ4 Game Compressor, Elf Arsenal, PS5 Date & Time Sync, Web Browser Fullscreen, Web Browser Restore Layout |

## Notes

- No binaries are hosted here. Every `url` points at a pinned upstream GitHub release asset, and every `checksum` is the SHA-256 digest GitHub reports for that asset.
- Icons live in `icons.json` (referenced by `icons_url`), shrunk to the 12,288-character limit. They are each project's own logo or `icon0.png` where it has one, otherwise the author's GitHub avatar. Payloads without a usable image have no `icon_key` and use the manager's default icon.
- Versions are pinned, so entries must be bumped when upstream publishes a new release (the checksum changes with it).
- Payloads belong to their respective authors and licenses. Use only on hardware you own, and trust the sources you add.
