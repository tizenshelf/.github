<div align="center">

<img src="https://raw.githubusercontent.com/tizenshelf/.github/main/profile/assets/mark.png" width="88" height="88" alt="TizenShelf logo" />

# TizenShelf

Open-source apps for Samsung TVs, installed and updated by the TV itself.

[![Latest release](https://img.shields.io/github/v/release/tizenshelf/tizenshelf?label=release)](https://github.com/tizenshelf/tizenshelf/releases/latest)
[![Release date](https://img.shields.io/github/release-date/tizenshelf/tizenshelf?label=released)](https://github.com/tizenshelf/tizenshelf/releases/latest)
[![Installer downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Ftizenshelf.github.io%2Ftizenshelf%2Fdownloads.json)](https://github.com/tizenshelf/tizenshelf/releases)

</div>

![The TizenShelf store on a TV, showing TizenTube on its home screen, next to a phone whose installer says TizenShelf is on your TV.](https://raw.githubusercontent.com/tizenshelf/.github/main/profile/assets/hero.jpg)

TizenShelf is a free app store for Samsung TVs with Tizen. You set it up once
from a computer or an Android phone. After that you browse, install and update
apps such as TizenTube and Nuvio with the remote, and each one gets its own
tile on the home screen. There is no account and no telemetry. Every app
version is pinned by its hash, scanned and signed in public, and the TV checks
it before it installs anything.

Download the installer for the phone or computer you will use:

- **Android phone**: [Download](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-android.apk)
- **Windows**: [Most PCs](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-x64.exe) or
  [Arm](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-arm64.exe)
- **Mac**: [Apple silicon](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-arm64.tar.gz) or
  [Intel](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-x64.tar.gz)
- **Linux**: [Most PCs](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-x64.tar.gz) or
  [Arm](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-arm64.tar.gz)

The [website](https://tizenshelf.github.io/tizenshelf/) shows the steps that follow.

## Projects

- [tizenshelf](https://github.com/tizenshelf/tizenshelf): the store on the TV,
  the installers for Android, Windows, Mac and Linux, and the `tizenshelf`
  command for app authors.
- [tizenshelf-catalog](https://github.com/tizenshelf/tizenshelf-catalog): the
  signed list of apps, one file per app, pinned to one version.
- [tv-harness](https://github.com/tizenshelf/tv-harness): runs a TV web app on
  a laptop the way a given TV runs it. TizenShelf is built and measured with
  it.

## Help

You don't need to write code to help: translate the store, propose an app, or
test TizenShelf on your TV model. Start with the
[contribution guide](https://github.com/tizenshelf/tizenshelf/blob/main/CONTRIBUTING.md).
Questions go to
[Discussions](https://github.com/tizenshelf/tizenshelf/discussions), and
vulnerabilities to the
[security policy](https://github.com/tizenshelf/tizenshelf/security/policy).

<sub>Maintained by [voidnpe](https://github.com/voidnpe). Not affiliated with Samsung.</sub>
