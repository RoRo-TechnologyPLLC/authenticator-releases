# Blocksfinity Authenticator — releases

Built installers for the **Blocksfinity Authenticator**, an Antelope
authenticator and signer.

This repository holds **no source code**. It exists so that every published
build has a permanent address:

```
https://github.com/RoRo-TechnologyPLLC/authenticator-releases/releases/latest/download/<file>
```

`releases/latest` always resolves to the newest published release, which is what
[www.blocksfinity.com/download](https://www.blocksfinity.com/download) and the
printed owner key certificate point at.

## Downloads

Get the app from **https://www.blocksfinity.com/download** — it picks the right
file for your platform.

| File | Runs on |
|---|---|
| `Blocksfinity-Authenticator-mac-arm64.dmg` | macOS, Apple silicon |
| `Blocksfinity-Authenticator-mac-x64.dmg` | macOS, Intel |
| `Blocksfinity-Authenticator-win-x64.exe` | Windows 10 and 11 |
| `Blocksfinity-Authenticator-linux-x86_64.AppImage` | Linux |
| `Blocksfinity-Authenticator-linux-amd64.deb` | Debian / Ubuntu |

## Verifying what you downloaded

Every release includes `SHA256SUMS.txt`. Check your download against it before
installing:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

On macOS use `shasum -a 256` and compare the line for your file.

This matters: the Authenticator holds the keys to your accounts. Only ever
install a build you got from this repository or from
www.blocksfinity.com/download.

## Reporting a problem

Issues belong on the product site rather than here — this repository is a
distribution point, not a tracker.
