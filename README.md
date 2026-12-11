# GabbroOS

***A Linux desktop that feels whole.*** A desktop operating system on the Linux kernel that works and feels like a Mac, by [RawData Studio](https://rawdatastudio.com).

GabbroOS is for anyone who has wanted to leave Windows or macOS for Linux and met the old problems instead: an update that breaks the machine, a printer or a second display that means an evening in a terminal, system tools that feel like separate programs installed side by side. It is one system, on arm64 and x86_64 computers, that an ordinary person can install, update and plug things into without anything breaking and without ever opening a terminal.

**At the very beginning** · no build to download yet

> This repository is GabbroOS's public home: progress, screenshots as they come, and a place for your questions and ideas. The system's source code is private for now.

## The Idea
- **One system**: its own interface and services built as one compiled whole, not scripts glued together
- **Nothing breaks**: an update installs as one piece and goes back by itself if the new version fails to start. Your files are never touched by a system update
- **No terminal, ever**: Wi-Fi, displays, printers, sound, updates and recovery are all done in the system's own interface
- **Hardware proven first**: every machine and device is tested in a lab of virtual hardware before we say it works, and hardware that is not supported is told so, not left half-working
- **Private by design**: no accounts, no analytics, no telemetry. Nothing leaves your computer without your say

## What's Built So Far
- **The research**: why Linux desktops break and feel piecemeal, and what earlier attempts to fix it (elementary OS, Pop!_OS, Fedora Silverblue, Endless OS, ChromeOS, SteamOS and others) solved and where they stopped
- **The foundations chosen**: a system image built from Debian or Fedora packages, updates that swap the whole system and fall back by themselves, and Rust for everything GabbroOS writes
- **The hardware lab's tools**: virtual machines that stand for real hardware (firmware, graphics, displays, disks, Secure Boot and TPM), ready to boot the first images

## Roadmap
| Phase | Status |
| --- | --- |
| Reality and research | Under way · December 2026: the research, the name and the foundations done; the hardware lab proven next |
| The foundation boots | Planned: an image built from source that boots to a desktop on arm64 and x86_64, with updates that roll back |
| The system's own interface | Planned: the shell, Settings, first-boot set-up, the installer |
| Hardware without a terminal | Planned: displays, Wi-Fi, Bluetooth, sound, printers and power, all set up from the interface |
| Apps | Planned: installing and running apps, the ones people already use among them |
| Release | Planned: a public preview |

## Get Involved
- **Questions, ideas, or just want to say hi?** Start a thread in [Discussions](../../discussions).
- **Feedback on something you've seen?** Open an [issue](../../issues/new/choose).
- **Follow along** at [rawdatastudio.com](https://rawdatastudio.com).
