# Installing MarkerShuttle

## Requirements

- Adobe® Premiere® (formerly Premiere Pro) **25.6 or newer** (Creative Cloud)
- Creative Cloud Desktop, installed and signed in
- Windows or macOS

## Get the installer

After you [buy MarkerShuttle](https://store.flyz.dev/pricing/), Dodo Payments emails you a download link for `MarkerShuttle-v1.3.1.ccx`. If the link has expired, download the file again from the Dodo Payments customer portal.

## Install

1. Quit Premiere.
2. Double-click `MarkerShuttle-v1.3.1.ccx`. Creative Cloud Desktop opens and asks you to confirm the install.
   Because the package comes from outside the Adobe Marketplace, Creative Cloud shows an extra warning. Confirm to continue.
3. Start Premiere and open **Window > UXP Plugins > MarkerShuttle**.

On Windows, installing does not need Adobe UXP Developer Mode (tested with an earlier MarkerShuttle version on Premiere 26.5.2). On macOS, the double-click install and installing without Developer Mode are not yet verified. If the install does not finish on your Mac, please [open an issue](https://github.com/Flyziken/markershuttle/issues/new?template=bug_report.yml).

## Verify the download (optional)

- macOS: `shasum -a 256 MarkerShuttle-v1.3.1.ccx`
- Windows (PowerShell): `Get-FileHash .\MarkerShuttle-v1.3.1.ccx -Algorithm SHA256`

Expected SHA-256 for 1.3.1:

```
4ff358d43bcfc0e7ed23cc8b45cd1e2d5815b0b5fdbac996f96f626119908c9d
```

## Update

Install the newer `.ccx` the same way. It replaces the previous version. Your Premiere projects are not modified by updating. If you imported markers with an older version, see [Markers from an older version](CHANGELOG.md#markers-from-an-older-version).

## Uninstall

Creative Cloud Desktop > **Stock & Marketplace > Plugins > Manage plugins** > MarkerShuttle > **Uninstall**.

## Troubleshooting

- **Double-click does nothing:** make sure Creative Cloud Desktop is running and up to date, then try again.
- **Panel not in the Window menu:** restart Premiere after installing; check the plugin is enabled under *Manage plugins*.
- **Still stuck:** [open an issue](https://github.com/Flyziken/markershuttle/issues/new?template=bug_report.yml) with your OS, Premiere version and the exact error text.

Adobe and Adobe Premiere are either registered trademarks or trademarks of Adobe in the United States and/or other countries.
