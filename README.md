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
| Kernel & Loaders | kstuff-ng, elfldr, PS5 Unified Autoloader |
| Networking | FTP Server (ftpsrv), Web Server (websrv), nanoDNS, nanoDNS Encore |
| File Management | PS5 Web File Manager, BFpilot, Haul, Disk Space Analyzer |
| Game Mounting | Kraken Mount, ShadowMountPlus, ps4mount |
| Cheats & Modding | CheatRunner, CheatSpecter, GTA VI Web Menu, Grand Theft Menu (two loaders) |
| Dumping & Backup | PS5 Dump Forge, Garlic Save Manager |
| Debugging | ps5debug-NG |
| PSN & Accounts | NP Fake Signin, PS5 Account Activator |
| Utilities | HearBridge, PrefBar, Hush, Orbit Play |

## Notes

- No binaries are hosted here. Every `url` points at a pinned upstream GitHub release asset, and every `checksum` is the SHA-256 digest GitHub reports for that asset.
- Versions are pinned, so entries must be bumped when upstream publishes a new release (the checksum changes with it).
- Payloads belong to their respective authors and licenses. Use only on hardware you own, and trust the sources you add.
