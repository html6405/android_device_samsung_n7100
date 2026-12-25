# N7100 changelog

## LineageOS 21 — 2026-12-25

Android 14 for the Samsung Galaxy Note II GT-N7100 (3G). Changes since the previous LineageOS 21 release include device-specific fixes and shared Exynos4 updates.

### Calls, Bluetooth and docking

- Fixed silent calls on tested Bluetooth earbuds by using narrowband CVSD for hands-free calls. Bluetooth music playback remains separate.
- Added analog dock output for media and phone calls. The Dialer offers Dock when a compatible analog dock is connected. Updated call routing when the dock is removed.
- Enabled dock and undock sounds by default and kept the current app in its existing UI mode during desk docking.
- Updated the Samsung radio compatibility layer and Bluetooth configuration. Handset, dock and Bluetooth calls, incoming and outgoing SMS, and EDGE data passed device tests.

### Camera and media

- Adjusted the FIMC camera and MFC codec memory reservations so the hardware video codec can initialize. Verified video recording and playback on a GT-N7100.
- Included shared Exynos AVC decoder fixes for cropped output and buffer handling after a flush.
- Updated legacy graphics buffer compatibility and codec configuration.

### Touch, USB and connectivity

- Added double-tap-to-wake for the Melfas touchscreen, including the wake key, power controls and SELinux rules.
- Switched to the shared legacy USB setup for MTP and ADB. Prepared Wi-Fi calibration before interface startup and updated GPS and Wi-Fi file labels.
- Switched to the shared Exynos4 NFC package. A tag was read successfully on the second test handset. The first handset failed to read it.
- Updated the Updater links to open the device's GitHub releases and issue tracker.

### Memory, storage and security

- Enabled 1 GiB of compressed swap (zRAM), selected the ondemand CPU governor at boot and set dirty-page expiration to five seconds.
- Enabled ext4 quotas for adopted microSD storage and included the shared encrypted-volume initialization fixes. Verified formatting and a read-write remount after reboot.
- Retained the standard 1.5 GiB SYSTEM image and selected block-based OTA updates.
- Updated SELinux partition labels for the GT-N7100 and restricted touch-key access to the relevant sysfs path. The signed release booted with SELinux Enforcing.
- Android security patch level remains August 5, 2024.

### Known issue

On one boot after flashing, the modem took over six minutes to come online and the phone remained out of service. A normal restart restored service. On the following cold boot with a SIM, the modem came online after 68 seconds and both voice and data registered. The cause of the initial delay is still open.
