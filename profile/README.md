<p align="center">
  <img src="assets/mark.svg" width="88" height="88" alt="" />
</p>

<h1 align="center">TizenShelf</h1>

<p align="center">
  <b>Open-source apps on your Samsung TV, installed from the remote.</b>
</p>

<p align="center">
  <a href="https://github.com/tizenshelf/tizenshelf/releases/latest">Download</a> ·
  <a href="https://tizenshelf.github.io/tizenshelf/">Website</a> ·
  <a href="https://tizenshelf.github.io/tizenshelf/apps.html">Apps</a> ·
  <a href="https://tizenshelf.github.io/tizenshelf/safety.html">How your TV stays safe</a> ·
  <a href="https://github.com/tizenshelf/tizenshelf/blob/main/CONTRIBUTING.md">Contribute</a> ·
  <a href="https://github.com/tizenshelf/tizenshelf/discussions">Discussions</a>
</p>

<p align="center">
  <img src="assets/hero.webp" width="800" alt="The TizenShelf mark and name, the icons of the apps in its catalog, and My apps on a TV." />
</p>

TizenShelf is a free app store for Samsung TVs with Tizen. Pick TizenTube,
Nuvio and more with the remote. Each app gets its own tile on the
home screen. You need a computer once. After that, the TV installs and updates
apps itself. No account and no telemetry.

## Projects

| Repository                                                             | What it is                                                                                           | Licence |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------- |
| [tizenshelf](https://github.com/tizenshelf/tizenshelf)                 | The store on the TV, its service, the installers for Android, Linux, macOS and Windows, and the CLI. | GPL-3.0 |
| [tizenshelf-catalog](https://github.com/tizenshelf/tizenshelf-catalog) | The signed list of apps: one JSON file per app, pinned to one version and its SHA-256.               | CC0 1.0 |
| [tv-harness](https://github.com/tizenshelf/tv-harness)                 | Runs a TV web app on a laptop the way a given TV runs it. We test TizenShelf with it.                | MIT     |

## How your TV stays safe

<img src="assets/trust.webp" width="100%" alt="The checks between an app's source and your TV." />

- Every app version is pinned by its SHA-256 and size.
- Every version is scanned: ClamAV, VirusTotal, YARA rules, OSV and a run in a
  TV emulator. Listed apps are scanned again every week.
- Apps with the Reviewed badge (TizenTube and Nuvio today) were read by a
  person. The others are scanned, marked Community and hidden by default.
- The catalog is signed with Sigstore by its own workflow, with no keys to
  steal. Each signature is in the public Rekor log.
- The TV checks every signature and hash before it installs anything.

Read more: [security model](https://github.com/tizenshelf/tizenshelf/blob/main/docs/security-model.md).
Report a vulnerability privately: [security policy](https://github.com/tizenshelf/tizenshelf/security/policy).

## Help us

You don't need to write code to help:

- Translate the store into your language.
- Propose an app for the catalog.
- Test TizenShelf on your TV model and report what you see.
- Pick an issue marked
  [good first issue](https://github.com/tizenshelf/tizenshelf/labels/good%20first%20issue).

Start with the [contribution guide](https://github.com/tizenshelf/tizenshelf/blob/main/CONTRIBUTING.md).
Questions go to [Discussions](https://github.com/tizenshelf/tizenshelf/discussions).

<sub>Maintained by [voidnpe](https://github.com/voidnpe). Not affiliated with Samsung.</sub>
