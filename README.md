# Heliopsy Scoop bucket

[Scoop](https://scoop.sh) manifests for [scrim](https://github.com/Heliopsy/scrim) and
[tix](https://github.com/Heliopsy/tix) on Windows.

| Manifest | What it installs | Architectures | Licence |
| --- | --- | --- | --- |
| `scrim` | Keeps secret values away from LLM providers while AI agents keep working. [heliopsy.cc/scrim](https://heliopsy.cc/scrim/) | x86-64, arm64 | AGPL-3.0-only |
| `tix` | Task management for humans and LLM agents. [tix.red](https://tix.red) | x86-64 | AGPL-3.0-or-later |

## Install

```powershell
scoop bucket add heliopsy https://github.com/Heliopsy/scoop-bucket
scoop install heliopsy/scrim
scoop install heliopsy/tix
```

Upgrade with `scoop update scrim tix` (or `scoop update *`). Use Scoop for updates rather than
`scrim update` or `tix update`: a binary they replace in place no longer matches what Scoop
recorded.

scrim on Windows supports less than on Linux and macOS; see
[Windows](https://github.com/Heliopsy/scrim/blob/main/docs/install.md#windows) in its install
guide.

## How the manifests are updated

Each manifest installs the Windows archive published on GitHub by the project's own release
workflow, pinned by the sha256 that release lists in its signed `checksums.txt`. When scrim or tix
publishes a release, its release workflow updates the manifest here. Each manifest also carries
`checkver` and `autoupdate`, so Scoop's `checkver.ps1 -Update` can move it to the latest release,
taking the new hashes from that release's `checksums.txt`.

CI validates every manifest against Scoop's manifest schema, installs and runs it with Scoop on
Windows x86-64 and arm64, and checks that `autoupdate` reproduces it.

## Issues

Bugs in scrim or tix belong in their repositories:
[scrim issues](https://github.com/Heliopsy/scrim/issues),
[tix issues](https://github.com/Heliopsy/tix/issues). Open an issue here only for a problem with a
manifest: it fails to install, points at the wrong release, or lags behind one.
Vulnerabilities: see [SECURITY.md](SECURITY.md).

## Licence

The files in this repository are under the [MIT licence](LICENSE), as Scoop's own buckets are. That
covers the manifests only. The programs they install keep their own licences: scrim is
AGPL-3.0-only and tix is AGPL-3.0-or-later.
