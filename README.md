# Motiv

A private meeting assistant for Mac, Windows and Linux. Motiv records your meetings, transcribes them on your computer, and writes summaries with the AI model you choose, on your computer or in the cloud.

This repository holds Motiv's installers and policies. The source code is private.

## Download

Get the latest version from [emruz.com](https://emruz.com/motiv/download), which picks the right file for your computer, or from [Releases](https://github.com/Emruz/motiv-releases/releases/latest):

| Platform | File | Install |
| --- | --- | --- |
| Mac (Apple Silicon) | `Motiv_<version>_aarch64.dmg` | Open it and drag Motiv to Applications. |
| Mac (Intel) | `Motiv_<version>_x64.dmg` | Open it and drag Motiv to Applications. |
| Windows 10 and 11 (64-bit) | `Motiv_<version>_x64-setup.exe` (or the `.msi`) | Run it. |
| Linux, Ubuntu or Debian (64-bit) | `Motiv_<version>_amd64.deb` | `sudo apt install ./Motiv_<version>_amd64.deb` |
| Linux, other distributions (64-bit) | `Motiv_<version>_amd64.AppImage` | `chmod +x Motiv_<version>_amd64.AppImage`, then run it. |

- **Mac:** signed by Shahin Pirooz and notarized by Apple, so it opens normally.
- **Windows:** the installer and the app are signed by Shahin Pirooz. SmartScreen may still warn for a while, until the new signature builds a reputation. Check that the publisher is Shahin Pirooz, then choose **More info → Run anyway**.
- **Linux:** some distributions need `libfuse2` installed to run AppImages.

## System requirements

| | Minimum | Recommended |
| --- | --- | --- |
| Memory (RAM) | 8 GB | 16 GB |
| Free disk | 5 GB | 15 GB |
| Summary model on this computer | Qwen 3.5 2B or 4B | Qwen 3.5 9B |

- macOS 14.2 or later, Apple Silicon or Intel
- Windows 10 or 11, 64-bit (x64)
- Linux x64: Ubuntu 22.04, Debian 12 or another distribution from 2022 or later, with PulseAudio or PipeWire

The minimum covers transcription (Parakeet, about 0.7 GB) and one summary model, which load at different times. Below the minimum, summary models on your computer (built-in and Ollama) are unavailable and cloud providers still work. **Settings > Getting started > System check** compares your computer with these.

## Updates

Motiv updates itself: it downloads a signed update in the background and installs it when you click **Restart to update**. **About > Check for Updates** checks now.

Versions up to 0.37.4 can't update themselves. Install the latest version once; your meetings and settings stay.

## Check a download

Each release has `SHA256SUMS.txt`, signed with the Motiv release key (`SHA256SUMS.txt.asc`). With [GnuPG](https://gnupg.org) installed, put your download, both files and [motiv-release-key.asc](motiv-release-key.asc) in one folder and run:

```
gpg --import motiv-release-key.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
```

`gpg` should say "Good signature from Shahin Pirooz (Motiv releases)" with key fingerprint `131A 2571 816F 5C60 0F5B 75FC 1511 0610 DE8A 204F`. On Linux, use `sha256sum` in place of `shasum -a 256`.

On Windows, run `Get-FileHash Motiv_<version>_x64-setup.exe` in PowerShell and compare the result with the matching `.sha256` file.

## Help

- **Using Motiv:** **Settings > Getting started** has help topics, the setup wizard and a tour of using Motiv in a meeting.
- **Calendars:** **Settings > Calendars > How to connect**.
- **Problems and ideas:** **Report a problem** or **Suggest a feature** in **Settings > Beta**. You don't need a GitHub account.
- **Security issues:** see the [security policy](SECURITY.md). Please don't open a public issue.

[License](LICENSE.md) · [Privacy policy](PRIVACY_POLICY.md) · [Third-party notices](THIRD-PARTY-NOTICES.md)
