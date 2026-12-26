# Security

This repository is a GPL-3.0 fork of [fursonek/smooth](https://github.com/fursonek/smooth). It keeps the original
license and source history. The 0.5.1 fork changes release metadata and integrity checks; it does not remove the
Windows shell, keyboard, clipboard, update, or optional Claude Code integrations.

## What the application does

- It uses Windows APIs to draw a desktop shell, handle hotkeys, inspect windows, and manage the taskbar.
- A small guard process watches the main process so it can restore the Windows taskbar after a crash.
- Autostart changes the current user's `Run` registry entry only when enabled in settings.
- The optional Claude Code status-line integration stores the previous status-line command and runs it through
  the user's configured shell to preserve its output. Do not enable this integration if you do not trust that
  existing command.
- Update checks contact this repository's GitHub Releases. Weather, calendar, and custom feeds contact their
  configured services only when those features are enabled.
- Clipboard history, screenshots, settings, and usage data are stored locally. The program does not encrypt them.

These behaviors are part of the source and are not hidden. The release binary is not Authenticode-signed.

## Release verification

Each release contains `smooth.exe` and `SHA256SUMS.txt`. Compare the file hash with that checksum before running it.
GitHub also publishes a provenance attestation for the executable. The checksum detects file changes; the attestation
links the binary to its GitHub Actions build. Neither proves that the program is harmless or replaces antivirus review.

Build from the reviewed source with:

```powershell
cargo build --locked --release -p smooth-shell
Get-FileHash target/release/smooth.exe -Algorithm SHA256
```

## Defender detections

The upstream 0.5.0 release received multiple Windows Defender Trojan reports, including
[Trojan:Script/Wacatac.B!ml](https://github.com/fursonek/smooth/issues/438). The reported release hash was
`021c7aa1c31902a1327bb6ffe1932b7f3e88d5820c7375cbc1104b5bf909d2e5`. Community reports suggested a possible
machine-learning false positive, but I found no final Microsoft verdict. This fork does not claim that the detection
is resolved. Do not disable Defender or add an exclusion to run it.

If Defender flags a release, keep the file quarantined and report the exact detection name, version, SHA-256, and
Defender signature version. Do not upload private configuration, clipboard data, or credentials to an issue.
