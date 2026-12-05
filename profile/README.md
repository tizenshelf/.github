![The TizenShelf store on a Samsung TV, showing its apps as a grid. A phone beside it shows the installer's last step.](https://raw.githubusercontent.com/tizenshelf/tizenshelf/main/site/assets/screens/lockup-1600.jpg)

TizenShelf is a free app store for Samsung TVs. You install it once, from an
Android phone or a computer, and from then on you choose apps with the
remote. Each app gets its own tile on the TV's home screen, and the TV checks
every app against a signed, public catalog before it installs it. There is
no TizenShelf account and no telemetry.

Download the installer for the device you will use:

- **Android phone**: [Download](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-android.apk)
- **Windows**: [Most PCs](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-x64.exe) or
  [Arm](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-windows-arm64.exe)
- **Mac**: [Apple silicon](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-arm64.tar.gz) or
  [Intel](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-macos-x64.tar.gz)
- **Linux**: [Most PCs](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-x64.tar.gz) or
  [Arm](https://github.com/tizenshelf/tizenshelf/releases/latest/download/tizenshelf-installer-linux-arm64.tar.gz)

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
