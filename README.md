<div align="center">

<img src="assets/icon.png" width="32" alt="Disctreo icon" />

# Disctreo

**Discord Stereo** - real stereo voice in the regular Discord client.

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-1DE9B6?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-Stable%20%C2%B7%20PTB%20%C2%B7%20Canary%20%C2%B7%20Development-5865F2?style=flat-square&logo=discord&logoColor=white)](#)
[![Release](https://img.shields.io/github/v/release/Kamar-Musik-Studio/Disctreo?color=1DE9B6&style=flat-square&label=release)](https://github.com/Kamar-Musik-Studio/Disctreo/releases)

</div>

---

**Disctreo** patches Discord's voice module so your microphone keeps its
2-channel stereo instead of the mono downmix the client normally sends. It is
the sibling of [DPS](https://github.com/Kamar-Musik-Studio/DPS): DPS targets
**Discord Phoenix**, Disctreo targets the **regular Discord client**.

## What it does

- Patches the `discord_voice` module for Discord Stable, PTB, Canary and Development
- Keeps a backup of the original module and restores it with one click
- Small dark injector with a client picker, live log and `PATCH` / `RESTORE`
- Checks GitHub Releases for updates and updates itself

## Supported

| | |
| --- | --- |
| Client | **Discord** - Stable, PTB, Canary, Development |
| OS | Windows 10 / 11 x64 |

Not for Discord Phoenix - that is [DPS](https://github.com/Kamar-Musik-Studio/DPS).

macOS and Linux are not supported yet. See [PORTING.md](PORTING.md) for the
research notes and what a port would take.

## Download and use

1. Get `DisctreoInjector.exe` from the **[Releases](https://github.com/Kamar-Musik-Studio/Disctreo/releases)** page.
2. Run it and pick the target client (Discord, PTB, Canary or Development).
3. Press **PATCH**: Discord is closed, the payload is downloaded and installed,
   then Discord is reopened.
4. If voice breaks, press **RESTORE** to bring back the original module.

## Injector controls

| Control | What it does |
| --- | --- |
| `TARGET CLIENT` | Which Discord install to patch: Discord, PTB, Canary or Development |
| `BUILD VERSION` | The installed build of the selected client |
| `PATCH` | Closes Discord, installs the patched voice module, reopens it |
| `RESTORE` | Restores the original module from the backup |
| `Restart Discord after patch` | Reopens Discord automatically when checked |
| `UPDATE` | Appears when a newer release exists; downloads and restarts the injector |

## Notes

- Backups live in `%LOCALAPPDATA%\DisctreoInjector\backups`.
- The payload is fetched automatically from the Disctreo server.
- Only Discord's voice module is touched.
- Payload contents and integrity: see [PAYLOAD.md](PAYLOAD.md).

## Build from source

Requires Rust (MSVC toolchain) on Windows.

```powershell
cargo build --release --locked
```

Output: `target\release\DisctreoInjector.exe`.

## Security & verification

- **Pinned payload hash** - `PAYLOAD_SHA256` in [`src/engine.rs`](src/engine.rs); the app refuses to install a payload that does not match.
- **Verified updates** - the updater checks the new build against the SHA-256 digest published by GitHub for the release asset before installing it.
- **Signed original module** - when `RESTORE` has to download Discord's untouched module, its Authenticode signature is verified before installing.
- **Reproducible releases** - releases are built from this repository by GitHub Actions with build provenance attestations:

  ```powershell
  gh attestation verify DisctreoInjector.exe --repo Kamar-Musik-Studio/Disctreo
  ```

- The executable is currently not code-signed, so Windows SmartScreen may warn.

## FAQ

**Does it work with Discord Phoenix?**
No. Phoenix is covered by [DPS](https://github.com/Kamar-Musik-Studio/DPS);
Disctreo targets the regular Discord client.

**Do my friends need it too?**
No. Only the sender needs it. Listeners hear stereo if their device and
headset support it.

**Does it modify Discord files?**
Yes - it replaces the `discord_voice` module, which is why it keeps a backup.
`RESTORE` puts the original back.

**Will it survive Discord updates?**
A Discord update can replace the patched module. If stereo stops working, run
`PATCH` again.

**Why is it mono?**
The input device is mono. Set the Windows recording device to 2 channels /
48 kHz, then patch and retry.

## Troubleshooting

- **Discord won't start after patching** - run `RESTORE`, or reinstall Discord.
- **No stereo** - check the Windows recording device is 2ch/48 kHz.
- **Antivirus warns** - the injector replaces files inside Discord, so a
  warning is expected. Only allow it if you downloaded it from this repo's
  Releases page.

## Links

- GitHub: https://github.com/Kamar-Musik-Studio

## Credits

- **KM Studio Production** - publisher
- **F4R1S** - developer
## License

The documentation in this repository is MIT - see [LICENSE](LICENSE).
The Disctreo application itself is proprietary: its source code is not published.
See [NOTICE](NOTICE) for details.
