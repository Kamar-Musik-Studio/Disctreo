# Privacy Policy

Disctreo is a local Windows tool. It has no account system, no analytics and no
telemetry.

## Data it reads and writes locally

| What | Where | Why |
| --- | --- | --- |
| App settings | `%LOCALAPPDATA%\DisctreoInjector\` (`consent.txt`, `language.txt`) | Remember that you accepted the risk notice and which language you chose |
| Backups | `%LOCALAPPDATA%\DisctreoInjector\backups\` | Copies of Discord's original `discord_voice` module so `RESTORE` can put it back |
| Cache | `%LOCALAPPDATA%\DisctreoInjector\cache\` | Downloaded payload zip, original module zip, and update file |
| Patched module | `%LOCALAPPDATA%\Discord*\app-*\modules\discord_voice-*\discord_voice\` | The stereo patch itself |

No other files are read or written by Disctreo.

## Network connections

Disctreo connects only to GitHub (`github.com` / `api.github.com`):

| When | Address | What is sent |
| --- | --- | --- |
| At startup | `https://api.github.com/repos/Kamar-Musik-Studio/Disctreo/releases/latest` | A plain HTTPS GET for the latest version (`User-Agent: Disctreo-Updater`). No account or device data. |
| When you click `UPDATE` | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/<version>/DisctreoInjector.exe` | A plain HTTPS GET of the new injector |
| When you click `PATCH` | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/payload/discord_voice.zip` | A plain HTTPS GET of the voice module payload |
| When `RESTORE` needs the original | `https://github.com/Kamar-Musik-Studio/Disctreo/releases/download/payload/discord_voice_original.zip` | A plain HTTPS GET of Discord's original module |

No audio, Discord messages, account data or files are uploaded anywhere. The
downloaded payload is checked against a SHA-256 hash pinned inside Disctreo
before it is installed.

As with any download from GitHub, GitHub itself sees the IP address of the
connection; see GitHub's own privacy statement for that.

## How to remove your data

1. Run `RESTORE` in Disctreo to put Discord's original module back.
2. Delete `DisctreoInjector.exe` and the folder
   `%LOCALAPPDATA%\DisctreoInjector`.

## Contact

Privacy questions: open an issue at
https://github.com/Kamar-Musik-Studio/Disctreo/issues or ask in
https://discord.gg/CVN2e4H54A. Security reports: see [SECURITY.md](SECURITY.md).
