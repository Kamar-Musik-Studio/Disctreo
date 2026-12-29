<div align="center">

<img src="assets/icon.png" width="64" alt="Disctreo icon" />

# Disctreo - Discord Stereo

True stereo microphone for the regular Discord client on Windows.

[![Download DisctreoInjector.exe](https://img.shields.io/badge/download-DisctreoInjector.exe-1DE9B6?style=flat-square&logo=windows&logoColor=white)](https://github.com/Kamar-Musik-Studio/Disctreo/releases/latest/download/DisctreoInjector.exe)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-1DE9B6?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-Stable%20%C2%B7%20PTB%20%C2%B7%20Canary%20%C2%B7%20Development-5865F2?style=flat-square&logo=discord&logoColor=white)](#)
[![Release](https://img.shields.io/github/v/release/Kamar-Musik-Studio/Disctreo?color=1DE9B6&style=flat-square&label=release)](https://github.com/Kamar-Musik-Studio/Disctreo/releases)
[![License](https://img.shields.io/badge/license-docs%20MIT-8C8C8C?style=flat-square)](LICENSE)

</div>

---

**Disctreo** patches Discord's voice module so your microphone keeps its
2-channel stereo instead of the mono downmix the client normally sends. It is
the sibling of [DPS](https://github.com/Kamar-Musik-Studio/DPS): DPS targets
**Discord Phoenix**, Disctreo targets the **regular Discord client**.

## The problem

Discord captures the microphone as a single channel - even when the input
device has two. A stereo interface, a mixer, or a DAW chain gets folded down to
mono, and the stereo image is lost for music, instruments, ASMR and any stereo
effect.

## What it does

- Patches the `discord_voice` module for Discord Stable, PTB, Canary and Development
- Keeps a backup of the original module and restores it with one click
- Small dark injector with a client picker, live log and `PATCH` / `RESTORE`
- Detects **Discord Phoenix** and points you to [DPS](https://github.com/Kamar-Musik-Studio/DPS) instead - `PATCH` is disabled while Phoenix is installed for the selected client
- English / Indonesian interface switch (`EN` / `ID` in the footer)
- `COPY LOG` and `OPEN FOLDER` buttons for diagnostics and bug reports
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

1. Download **[`DisctreoInjector.exe` (latest)](https://github.com/Kamar-Musik-Studio/Disctreo/releases/latest/download/DisctreoInjector.exe)**,
   or pick a version from the **[Releases](https://github.com/Kamar-Musik-Studio/Disctreo/releases)** page.
2. Run it and pick the target client (Discord, PTB, Canary or Development).
3. Press **PATCH**: Discord is closed, the payload is downloaded and installed,
   then Discord is reopened.
4. If voice breaks, press **RESTORE** to bring back the original module.

## Updating

The injector checks GitHub Releases at startup. When a newer version exists an
`UPDATE` button appears in the footer: it downloads the new build, swaps the exe
and restarts the injector.

## Injector controls

| Control | What it does |
| --- | --- |
| `TARGET CLIENT` | Which Discord install to patch: Discord, PTB, Canary or Development |
| `BUILD VERSION` | The installed build of the selected client |
| `PATCH` | Closes Discord, installs the patched voice module, reopens it |
| `RESTORE` | Restores Discord's original module (from the backup, or from the Disctreo host when the backup is itself patched) |
| `Restart Discord after patch` | Reopens Discord automatically when checked |
| `UPDATE` | Appears when a newer release exists; downloads and restarts the injector |
| `COPY LOG` | Copies the log text to the clipboard |
| `OPEN FOLDER` | Opens `%LOCALAPPDATA%\DisctreoInjector` (backups, cache, settings) |
| `EN` / `ID` | Footer language switch for the interface; saved as `language.txt` |

## Notes

- Backups live in `%LOCALAPPDATA%\DisctreoInjector\backups`.
- The payload is fetched automatically from the Disctreo server.
- Only Discord's voice module is touched.
- The injector runs without administrator rights (`asInvoker`).

## Network connections

Disctreo has no telemetry and never uploads your files or audio. The
connections it makes are:

| When | Address | What is sent |
| --- | --- | --- |
| At injector startup | `https://api.github.com/repos/Kamar-Musik-Studio/Disctreo/releases/latest` | A plain HTTPS GET for the latest version. No account or device data. |
| When you click `UPDATE` | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/<version>/DisctreoInjector.exe` | A plain HTTPS GET of the new injector. |
| When you click `PATCH` | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/payload/discord_voice.zip` | A plain HTTPS GET of the voice module payload. |
| When `RESTORE` needs the original | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/payload/discord_voice_original.zip` | A plain HTTPS GET of Discord's original module. |

All connections go to GitHub - no third-party server is involved. No audio or
personal data is sent anywhere.

## Risks and removal

- **Discord account**: modifying the Discord client can be treated as a Terms
  of Service violation, and account sanctions are possible. Use it at your own
  risk.
- **Antivirus**: replacing files inside Discord can trigger heuristic
  warnings. Only run builds from this repository's Releases page.
- **Restoring**: `RESTORE` puts Discord's original module back. Backups are in
  `%LOCALAPPDATA%\DisctreoInjector\backups`.
- **Uninstalling**: run `RESTORE` first, then delete `DisctreoInjector.exe` and
  the `%LOCALAPPDATA%\DisctreoInjector` folder.

### Risk notice

This notice is shown before the first use, in English and Indonesian:

> This app is not designed to read, store or send your Discord token,
> password or account data. It modifies the Discord client (voice module
> replacement) and connects to the internet for updates or downloads.
> Modifying the client may violate Discord's Terms of Service, and your
> account could be restricted or blocked. Use at your own risk. Provided as
> is, without warranty, and not affiliated with Discord.

> Aplikasi ini tidak dirancang untuk membaca, menyimpan, atau mengirim token,
> kata sandi, atau data akun Discord Anda. Aplikasi ini memodifikasi klien
> Discord (penggantian modul suara) dan terhubung ke internet untuk pembaruan
> atau unduhan. Modifikasi klien dapat melanggar Ketentuan Layanan Discord,
> dan akun Anda bisa dibatasi atau diblokir. Gunakan atas risiko sendiri.
> Disediakan apa adanya, tanpa jaminan, dan tidak berafiliasi dengan Discord.

## FAQ

**Does it work with Discord Phoenix?**
No. Phoenix is covered by [DPS](https://github.com/Kamar-Musik-Studio/DPS);
Disctreo targets the regular Discord client. When Discord Phoenix is installed
for the selected client, Disctreo shows a notice and disables `PATCH`.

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

## Documents

- [SECURITY.md](SECURITY.md) - how to report a security problem privately
- [PRIVACY.md](PRIVACY.md) - what is stored locally and which connections are made
- [TERMS.md](TERMS.md) - terms of use

## Links

- Discord: https://discord.gg/CVN2e4H54A
- GitHub: https://github.com/Kamar-Musik-Studio

## License

The documentation in this repository is MIT - see [LICENSE](LICENSE).
The Disctreo application itself is proprietary: its source code is not published.
See [NOTICE](NOTICE) for details.
