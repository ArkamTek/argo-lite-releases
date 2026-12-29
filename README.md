# Argo Lite — Releases

Public download repository for **Argo Lite** (AutoHub Lite), the desktop application for managing mission orders, vehicle fleets, drivers, guides, occasional transport and bus rentals.

> The source code is maintained in a private repository. This repository is used only to publish public installers and release notes.

## Download

Go to the [Releases](../../releases) page and download the package for your system:

| Platform | Files |
| --- | --- |
| Windows (x64) | `Argo-Lite-Setup-<version>-win-x64.exe` (installer) and `Argo-Lite-Portable-<version>-win-x64.exe` (portable) |
| Linux (x64) | `Argo-Lite-<version>-linux-x86_64.AppImage` and `Argo-Lite-<version>-linux-amd64.deb` |

Each release also includes `SHA256SUMS.txt` to verify the downloaded files:

```bash
sha256sum -c SHA256SUMS.txt
```

## Activation

Argo Lite requires a lifetime license key issued by ArkamTek. On first launch, enter your key in the activation screen. The application verifies the key online against:

`https://licences.arkamtek.com`

One key is bound to one machine. If the license server cannot be reached, the app stays usable for a limited offline grace period.

To request a key, contact ArkamTek with your organization name and machine details.

## Notes

- Windows builds are not code-signed; if SmartScreen shows a warning, choose **More info → Run anyway**.
- Linux `.deb` installation: `sudo apt install ./Argo-Lite-<version>-linux-amd64.deb`
- Data is stored locally in the application data folder (`missions.sqlite` and uploads) on each computer.
- Keep regular backups of your local data.

## Support

For license issues, machine transfers or bug reports, contact ArkamTek and include:

- the Argo Lite version from the release tag;
- your operating system and architecture;
- the last 4 characters of your license key (never share the full key);
- the error message or a screenshot.
