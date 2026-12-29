# Security Policy

## Supported versions

Only the latest published release of Disctreo (`DisctreoInjector.exe` from the
[Releases](https://github.com/Kamar-Musik-Studio/Disctreo/releases) page) gets
security fixes. The Disctreo application is proprietary and its source code is
not published (see [NOTICE](NOTICE)).

## Reporting a vulnerability

Please report security problems **privately** instead of opening a public issue:

1. Use GitHub's private vulnerability reporting on this repository:
   **Security → Report a vulnerability**
   (https://github.com/Kamar-Musik-Studio/Disctreo/security/advisories/new), or
2. Contact the author on the Discord server: https://discord.gg/CVN2e4H54A

Please include:

- the Disctreo version (shown in the footer) and your Windows version,
- what the problem is and what you expected to happen,
- steps to reproduce, and any log lines from the app (`COPY LOG`).

**Do not include** your Discord token, password, cookies, local storage or any
other personal or account data. Redact personal paths and names. See
[PRIVACY.md](PRIVACY.md) for what Disctreo stores locally.

## What Disctreo does (and does not do)

- It does not read, store or send your Discord token, password or account data.
- It has no telemetry. The only network connections are the GitHub requests
  listed in the README under "Network connections".
- It replaces Discord's `discord_voice` module with a SHA-256 pinned payload and
  keeps a backup; `RESTORE` puts the original module back.
- It runs without administrator rights (`asInvoker`).

## Known limitations and risks

- Modifying the Discord client may violate Discord's Terms of Service and
  account sanctions are possible. Disctreo is use-at-your-own-risk software.
- Unsigned builds may trigger antivirus heuristics. Only run builds from this
  repository's Releases page.
- Discord updates can replace the patched module; run `PATCH` again after an
  update.

## Out of scope

Issues that require an already compromised or heavily modified machine, social
engineering, or Discord-side account actions are out of scope.
