# Porting Disctreo to macOS and Linux - research notes

Status: **research only**. There are no macOS or Linux builds yet, and none can be
built or tested from the Windows machine this project is developed on.

## Where Disctreo stands

Disctreo is a Windows injector written in Rust (egui UI). It replaces Discord's
`discord_voice` native module with a payload from the Disctreo host, keeps a
backup and can restore the original module.

| Part | Platform dependency |
| --- | --- |
| Injector UI (`app.rs`) | Portable: egui/eframe run on all three OSes. |
| Module discovery, backup, restore (`engine.rs`) | Windows paths (`%LOCALAPPDATA%\Discord*`), Windows process handling, PE `.node` payloads. |
| Payload (`discord_voice.node`) | A native Node addon built for Windows x64. macOS and Linux need their own builds. |
| Host | Static zips, no platform dependency. |

## Target platforms

### Linux
- Discord runs as an Electron app (`.deb` / tar.gz), usually with PulseAudio or
  PipeWire through Chromium's audio service.
- The app bundle (`app.asar`) is not code-signed, so patching the client or its
  native modules is realistic.
- The voice module is an ELF `.node`; a Linux payload would have to be produced
  from Discord's Linux module.

### macOS
- Discord is a signed, hardened-runtime Electron app (universal Mach-O).
- Replacing a `.node` inside the bundle breaks the signature; the usual route is
  re-signing the app ad hoc, which is what asar-based mods do there.
- The voice module is a Mach-O `.node`.

## Strategy options

A. **Port the injector, reuse the payload approach**: make `engine.rs`
   cross-platform (per-OS Discord paths, process names, `.node` locations) and
   ship a platform payload for each OS. The egui UI needs little work.
B. **Client-side patch** (asar/JS): fewer native pieces, but tied to Discord's
   JS internals.
C. **Virtual device + DSP**: expose a virtual microphone and let Discord record
   from it. No Discord internals are touched, but it needs a CoreAudio HAL plugin
   on macOS and a PulseAudio/PipeWire module on Linux.

A is the natural continuation of the current design.

## Phased plan

- **Phase 0 - validate (blocked)**: needs a Mac and/or Linux machine. Confirm the
  mono problem, locate the installed `discord_voice` module and its build.
- **Phase 1 - cross-platform injector**: replace the Windows paths and process
  calls behind `#[cfg(windows)]` / `#[cfg(unix)]`, keep the egui UI as is.
- **Phase 2 - platform payloads**: build or obtain a patched `discord_voice.node`
  for Linux and macOS.
- **Phase 3 - packaging**: installers and auto-start per OS.

## Naming

Once real builds exist, release assets can be named `Disctreo-Win-x.y.z.exe`,
`Disctreo-Linux-x.y.z` and `Disctreo-Mac-x.y.z`.

## What is needed to continue

- A macOS machine and a Linux machine (or VMs) with Discord installed.
- A decision on how much fidelity is required: injector port vs asar patch vs
  virtual device.
