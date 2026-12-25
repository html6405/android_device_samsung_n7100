# LineageOS 21 for Samsung Galaxy Note II (GT-N7100)

This tree targets the international 3G Galaxy Note II (GT-N7100, `n7100` / `t03g`). The LTE Galaxy Note II (GT-N7105, `t0lte`) uses a separate ROM.

- [ROM downloads and release notes](https://github.com/html6405/android_device_samsung_n7100/releases)
- [Changelog](CHANGELOG.md)
- [Report an issue](https://github.com/html6405/android_device_samsung_n7100/issues)

## Installation and updates

Back up your data and use a recovery built for the GT-N7100. Verify the model and SHA-256 checksum before flashing. The standard ZIP fits the stock 1.5 GiB SYSTEM partition and uses HIDDEN for vendor files. It does not repartition the phone. The built-in Updater checks the html6405 OTA server.

## microSD storage

Changing between portable and internal storage erases the card. Back it up first. Formatting as internal storage took several minutes on a test handset. The encrypted card mounted read-write again after a reboot.

## Mobile network

If the SIM is detected but the phone has no service after installation, try a normal restart. If the problem recurs, include the build number, carrier, and whether it followed a recovery flash, restart or cold boot in your issue report. Remove personal identifiers from logs before sharing them.
