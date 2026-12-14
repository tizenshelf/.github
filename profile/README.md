<img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/site/assets/screens/lockup-1600.jpg" width="640" alt="The TizenShelf store on a Samsung TV, showing its apps as a grid. A phone beside it shows the installer's last step.">

TizenShelf is a free, open-source app store for Samsung Tizen TVs: install
it once from a phone or a computer, then choose apps with the remote. Every
app is checked against a signed, public catalog. No account, no telemetry.

[![Latest release](https://img.shields.io/github/v/release/tizenshelf/tizenshelf?label=release)](https://github.com/tizenshelf/tizenshelf/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/tizenshelf/tizenshelf/ci.yml?branch=main&label=CI)](https://github.com/tizenshelf/tizenshelf/actions/workflows/ci.yml)
[![OpenSSF Scorecard](https://img.shields.io/ossf-scorecard/github.com/tizenshelf/tizenshelf?label=OpenSSF%20Scorecard)](https://scorecard.dev/viewer/?uri=github.com/tizenshelf/tizenshelf)
[![Licence: GPL-3.0](https://img.shields.io/github/license/tizenshelf/tizenshelf?label=licence)](https://github.com/tizenshelf/tizenshelf/blob/main/LICENSE)
[![Signed with Sigstore](https://img.shields.io/badge/signed-Sigstore-informational)](https://tizenshelf.github.io/tizenshelf/docs/trust.html)

| System                                                                                                                                                     | Download                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| <img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/docs/assets/platform/android.svg" width="20" alt="Android phone"> **Android phone** | [Download][android]                                                                            |
| <img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/docs/assets/platform/windows.svg" width="20" alt="Windows"> **Windows**             | [Most PCs][windows-x64] · [Arm][windows-arm64]                                                 |
| <img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/docs/assets/platform/macos.svg" width="20" alt="Mac"> **Mac**                       | [Apple silicon][macos-arm64] · [Intel][macos-x64]                                              |
| <img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/docs/assets/platform/linux.svg" width="20" alt="Linux"> **Linux**                   | [Debian, Ubuntu][linux-x64-deb] · [Fedora][linux-x64-rpm] · [Flatpak][linux-x64-flatpak]       |
| <img src="https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/docs/assets/platform/linux.svg" width="20" alt="Linux"> **Linux on Arm**            | [Debian, Ubuntu][linux-arm64-deb] · [Fedora][linux-arm64-rpm] · [Flatpak][linux-arm64-flatpak] |

[android]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-android.apk
[windows-x64]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-x64.msi
[windows-arm64]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-arm64.msi
[macos-arm64]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-arm64.dmg
[macos-x64]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-x64.dmg
[linux-x64-deb]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-x64.deb
[linux-x64-rpm]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-x64.rpm
[linux-x64-flatpak]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-x64.flatpak
[linux-arm64-deb]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-arm64.deb
[linux-arm64-rpm]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-arm64.rpm
[linux-arm64-flatpak]: https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-arm64.flatpak

[Getting started](https://tizenshelf.github.io/tizenshelf/docs/getting-started.html)
walks through the rest, and the
[apps page](https://tizenshelf.github.io/tizenshelf/apps.html) shows what
you can install.

## Repositories

- [tizenshelf](https://github.com/tizenshelf/tizenshelf): the store on the
  TV, the installers, and the `tizenshelf` command for app authors.
- [tizenshelf-catalog](https://github.com/tizenshelf/tizenshelf-catalog): the
  signed list of apps, one file per app.
- [tv-harness](https://github.com/tizenshelf/tv-harness): runs a TV web app
  on a laptop the way a given TV runs it. The store is built and measured
  with it.

## Help

Translations, app proposals and reports from your TV model help as much as
code; the
[contribution guide](https://github.com/tizenshelf/tizenshelf/blob/main/CONTRIBUTING.md)
explains each. Ask questions in
[Discussions](https://github.com/tizenshelf/tizenshelf/discussions/categories/q-a)
and report vulnerabilities through the
[security policy](https://github.com/tizenshelf/tizenshelf/security/policy).
TizenShelf is not affiliated with Samsung.
