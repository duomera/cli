# duomera

The command line for [Duomera](https://duomera.com), Odoo hosting: builds, logs, backups, rollbacks, environment variables
and SSH, from a terminal, a script or CI.

**macOS and Linux**

```sh
curl -fL "https://github.com/duomera/cli/releases/latest/download/duomera-$(uname -s)-$(uname -m).tar.gz" | tar -xz duomera
sudo install -d /usr/local/bin && sudo install duomera /usr/local/bin/
```

**Windows** (PowerShell)

```powershell
curl.exe -fLO https://github.com/duomera/cli/releases/latest/download/duomera-Windows-x86_64.zip
Expand-Archive duomera-Windows-x86_64.zip -DestinationPath "$HOME\duomera"
```

Then make an API token in the dashboard (**API tokens** in the account menu) and sign in:

```sh
duomera login --url https://paas.duomera.com
duomera projects
```

How to use it: [the duomera command](https://paas.duomera.com/docs/cli) in Duomera's docs, or `duomera --help`.

## Releases

Each [release](https://github.com/duomera/cli/releases) has the program for macOS (Apple silicon and Intel), Linux (x86-64
and arm64, any distribution) and Windows (x86-64), and their checksums in `SHA256SUMS`:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

This repository has the releases, not the source code. Questions, problems: support@duomera.com.
