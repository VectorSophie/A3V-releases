<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/a3v-lockup-horizontal-reversed.svg">
    <img src="branding/a3v-lockup-horizontal.svg" alt="A3V" width="360">
  </picture>
</p>

<h1 align="center">A3V releases</h1>

<p align="center">
  Installers, binaries and checksums for <b>A3V</b> (Agent Attack &amp; Abuse Adversarial Vaccine):
  security benchmarking and runtime protection for AI coding agents.
</p>

---

This repository holds **release artifacts only**. A3V's source is developed in a private repository; every release here is built and published by that repository's CI.

## Install

Starting with **v2.4.0**, each [release](https://github.com/VectorSophie/a3v-releases/releases) provides:

| Platform | Artifact |
|---|---|
| Windows x86_64 | `.msi` installer with the command line and, from 2.5.0, the desktop app (options page, silent install via `msiexec /qn`), and `a3v-installer.ps1` (command line only) |
| macOS (Apple silicon + Intel) | `.pkg` installer and `a3v-installer.sh` up to 2.4.1. 2.5.0 has no macOS build: use 2.4.1, or build from source |
| Linux x86_64 | `.deb`, `.rpm` and `a3v-installer.sh`; from 2.5.0 the desktop app is a separate `a3v-desktop` `.deb`/`.rpm` |
| All | Plain archives, `sha256.sum`, and from 2.5.0 a signed `SHA256SUMS` listing every file |

Without admin rights, from a terminal:

```powershell
# Windows
irm https://github.com/VectorSophie/a3v-releases/releases/latest/download/a3v-installer.ps1 | iex
```

```bash
# macOS / Linux
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/VectorSophie/a3v-releases/releases/latest/download/a3v-installer.sh | sh
```

After installing, run `a3v setup` to configure A3V (the MSI and pkg run it for you), and `a3v demo` to try it.

Release builds are not yet code-signed, so Windows SmartScreen and macOS Gatekeeper will warn before the first run. On Windows, choose *More info*, check that the publisher reads *Unknown publisher* and the file matches its published SHA-256 (below), then *Run anyway*. On macOS, open the `.pkg` from Finder with Control-click, *Open*. The MSI installs machine-wide and asks for administrator approval.

## Verify

Check a download before running it. The archives and the MSI are listed in `sha256.sum`; the `.pkg`, `.deb` and `.rpm` each have their own `.sha256` file next to them.

```bash
sha256sum -c sha256.sum --ignore-missing                  # archives, MSI
sha256sum -c a3v_<version>-1_amd64.deb.sha256              # a single package
```

From 2.5.0, `SHA256SUMS` lists every file of a release and `SHA256SUMS.minisig` signs it with the key that `a3v update` checks. With [minisign](https://jedisct1.github.io/minisign/):

```bash
minisign -Vm SHA256SUMS -P RWT+M0xo6DGGSh4Tpd2arkWf03mJT3mbalkH0djnFYt2qjTrMbokFWFH   # trusted comment: a3v v<version>
sha256sum -c SHA256SUMS --ignore-missing
```

```powershell
# Windows: compare with the matching .sha256 file
(Get-FileHash a3v-x86_64-pc-windows-msvc.msi -Algorithm SHA256).Hash.ToLower()
```

## License

MIT. See [LICENSE](LICENSE).
