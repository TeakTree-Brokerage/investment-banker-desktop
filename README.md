# Investment Banker Desktop

Signed Windows installers and the automatic-update feed for the Investment Banker desktop edition.
This repository holds releases only; the source code is private.

## Install (first time, per PC)

1. Download `trust-cert.ps1` and `xlpro-codesign.cer` from the [latest release](https://github.com/TeakTree-Brokerage/investment-banker-desktop/releases/latest) into one folder.
2. Run `trust-cert.ps1` once as Administrator. The installers are signed with the xlPro certificate, which Windows does not know yet.
3. Run `InvestmentBanker-Desktop-<version>-x64-setup.exe` (or the `.msi` for managed deployment).

## Updates

Installed apps check `releases/latest/download/latest.json` and update themselves. Each update is
verified against the update-signing key compiled into the app before it is installed.

`SHA256SUMS.txt` in each release lists the checksum of every file.