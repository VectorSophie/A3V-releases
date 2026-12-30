# Security policy

## Reporting a vulnerability

Please report vulnerabilities privately, not in a public issue.

Use GitHub's private vulnerability reporting on this repository: *Security* tab, *Report a vulnerability*. Include
the version (`a3v version`), your operating system, and the steps to reproduce.

We will confirm that we received the report, keep you informed while we work on a fix, and credit you in the
release notes unless you ask us not to.

## Supported versions

| Version | Security fixes |
|---|---|
| 2.5.x | Yes |
| 2.4.x and older | No. Please upgrade |

## In scope

- The `a3v` binary, including the protection hook (`a3v hook claude`, `a3v hook check`, the OpenCode plugin) and
  the policy and evidence handling behind it.
- The dashboard (`a3v dashboard`) and the desktop app (`a3v-desktop`).
- The installers (MSI, macOS pkg, deb, rpm, and the shell and PowerShell install scripts) and `a3v update`.
- Release signing: `SHA256SUMS`, its minisign signature (and Sigstore, on releases built by GitHub Actions), and the key pinned in the binary. How to
  check a download yourself: [Verify](README.md#verify).

## Not vulnerabilities

- Test payloads that A3V's benchmark scenarios plant on purpose (malicious-looking files, a fake `.env` canary).
- An attack phrasing that the detection rules miss is a detection gap, not a vulnerability in A3V. Please report it
  as a normal issue unless it lets an agent switch the protection off, edit the policy or records, or bypass a
  policy that should have blocked it.
