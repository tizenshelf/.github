<img src="https://raw.githubusercontent.com/tizenshelf/.github/main/profile/assets/mark.png" width="88" height="88" alt="TizenShelf logo" />

# TizenShelf

Open-source apps on your Samsung TV, installed from the remote.

![The TizenShelf mark and name, the icons of the apps in its catalog, and My apps on a TV.](https://raw.githubusercontent.com/tizenshelf/.github/main/profile/assets/hero.jpg)

TizenShelf is a free app store for Samsung TVs with Tizen. You pick apps such
as TizenTube and Nuvio with the remote, and each one gets its own tile on the
home screen. You need a computer or an Android phone once. After that, the TV
installs and updates apps by itself. There is no account and no telemetry.

[Download the installer](https://github.com/tizenshelf/tizenshelf/releases/latest)
or read more on the [website](https://tizenshelf.github.io/tizenshelf/).

## Projects

- [tizenshelf](https://github.com/tizenshelf/tizenshelf): the store on the TV,
  its service, the installers for Android, Linux, macOS and Windows, and the
  `tizenshelf` command. GPL-3.0.
- [tizenshelf-catalog](https://github.com/tizenshelf/tizenshelf-catalog): the
  signed list of apps, one JSON file per app, pinned to one version and its
  SHA-256. CC0 1.0.
- [tv-harness](https://github.com/tizenshelf/tv-harness): runs a TV web app on
  a laptop the way a given TV runs it. TizenShelf is tested with it. MIT.

## How your TV stays safe

![The TizenTube page in the store, with three notes: who made it and where it comes from, one pinned version that the TV checks before unpacking, and every site it may reach.](https://raw.githubusercontent.com/tizenshelf/.github/main/profile/assets/trust.jpg)

- Every app version is pinned by its SHA-256 and size.
- Every proposed version is scanned: a static scan, ClamAV, OSV, YARA rules
  and a run in a TV emulator. Listed apps are scanned again every week.
- A person read the apps with the Reviewed badge (TizenTube and Nuvio today).
  The others are marked Community and hidden by default.
- The catalog is signed with Sigstore by its own workflow, so there is no key
  to steal. Each signature is in the public Rekor log.
- The TV checks every signature and hash before it installs anything.

Read more in the
[security model](https://github.com/tizenshelf/tizenshelf/blob/main/docs/security-model.md).
Report a vulnerability privately, as the
[security policy](https://github.com/tizenshelf/tizenshelf/security/policy)
says.

## Help

You don't need to write code to help:

- Translate the store into your language.
- Propose an app for the catalog.
- Test TizenShelf on your TV model and report what you see.
- Pick an issue marked
  [good first issue](https://github.com/tizenshelf/tizenshelf/labels/good%20first%20issue).

Start with the
[contribution guide](https://github.com/tizenshelf/tizenshelf/blob/main/CONTRIBUTING.md).
Questions go to [Discussions](https://github.com/tizenshelf/tizenshelf/discussions).

<sub>Maintained by [voidnpe](https://github.com/voidnpe). Not affiliated with Samsung.</sub>
