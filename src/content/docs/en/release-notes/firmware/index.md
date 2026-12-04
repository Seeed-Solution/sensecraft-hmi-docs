---
title: Firmware Release Notes
description: Firmware version history and release notes for SenseCraft Seeedash devices.
last_update:
  date: 12/04/2026
lastUpdated: 2026-12-04
---

<a id="latest-update"></a>

## Latest Update

### reTerminal E1001-E1004 v2.0.1 Firmware Release Notes
Release time: 2026.11.19

This release includes all changes from the initial v2.0 firmware, plus the fixes listed at the end of this page.

#### Highlights
- Brings the reTerminal E1001-E1004 series into the SenseCraft Seeedash app: BLE provisioning, device binding without a pairing code, photo and design deployment, device status, settings, and firmware updates.
- Adds OTA updates from the Web platform and the app, with confirmation, progress display, and retry.
- Expands image storage and improves playlist download reliability, including offline-cached rotation.
- Adds low-battery handling, network error prompts, buzzer and key feedback, and cloud protocol 1.0.
- Retains the existing Web AP provisioning and pairing-code flow.

#### App and device support
- The E100x series is positioned as a content-display device in the app, with **Photos** and **Designs** as the two content types.
- The first phase of app integration covers **reTerminal E1002** and **reTerminal E1004**. Users can add a device, configure Wi-Fi, view status, deploy photos and designs, change basic settings, and update firmware from the app.
- Web-based device binding and content creation remain available for all compatible models.

#### Device status

| Mode | State | Meaning |
| --- | --- | --- |
| Low-Power | Online | Connected to the network and the cloud |
| Low-Power | Sleep | Sleeping under the low-power policy; syncs pending tasks after wake |
| Low-Power | Offline | Bound, but the network is unavailable or the heartbeat timed out; local content is retained |
| Always-On | Online | Connected to the network and the cloud |
| Always-On | Offline | Bound, but the network is unavailable or the heartbeat timed out; local content is retained |

#### Buttons and feedback
- **Up/down page keys**: a short press wakes the device and turns pages locally without contacting the cloud. Press and hold both keys to enter re-provisioning.
- **Refresh key**: downloads and applies content updates. If a new playlist is deployed, the device downloads the first image, validates it, then switches to the new playlist and continues downloading the remaining images in the background.
- Pages that are still downloading show **Downloading**. Failed pages show a download-failed message and can be retried by deploying or pulling again. Each image is attempted up to three times.
- If the first image of a new playlist fails to download, the current playlist is kept. Old images remain on the device until the new download completes, but they are no longer used for rotation.
- The buzzer sounds once on power-on and on key presses, and twice when provisioning completes, an image refresh finishes, or a playlist update completes.
- A Wi-Fi disconnected icon appears in the top-right corner when the network is unavailable.

#### Provisioning
- **Web**: the device creates an access point. The user connects to it, selects a 2.4 GHz network, enters the password, and binds the device with the one-time pairing code shown on screen.
- **App**: the app scans nearby 2.4 GHz networks over BLE, sends the Wi-Fi credentials to the device, and the device completes its first cloud heartbeat. The previous Wi-Fi credentials are kept until the new network is verified.
- Re-provisioning requires waking the device and holding both page keys. After re-provisioning, the device returns to its previous playlist.

#### OTA and device management
- The OTA screen shows Wi-Fi status and battery level. The refresh key confirms the update, and the page keys postpone it.
- The app can also queue an OTA update; the device enters the OTA flow after waking.
- After the update, the device reboots and resumes its previous playlist.
- Unbinding a device from the app clears local content and returns the device to the initial provisioning flow.

#### Content and playlist
- Only deployed content appears on the device. Saving a design does not change the display.
- Static content uses MQTT to check for playlist updates without pulling a manifest, reducing power use. Dynamic content pulls updated data from the cloud and can also receive pushed content.
- The daily 4:30 AM refresh runs locally and does not contact the network.

#### Storage and platform
- The partition layout was adjusted: each of the two OTA application partitions changed from 12 MiB to 7.5 MiB, and the LittleFS image storage partition grew from 6 MiB to 16 MiB.
- The cloud protocol was upgraded to 1.0, with improved device status reporting.
- A device command can enable or disable local log storage on the MicroSD card for debugging.

#### Other improvements
- Added device information queries and parameter settings over BLE.
- Updated the E1001-E1004 provisioning guidance and download-status screens.
- Added a binding-success welcome screen.
- Improved low-battery detection, image download behavior, and MicroSD access stability.

#### Fixes in v2.0.1
- Fixed an issue where destroying an Arduino Wi-Fi client instance could close file descriptor 0, causing images to be skipped.
- Long-pressing the refresh key for 3 seconds now blanks the screen, including in provisioning mode.
- The device no longer rotates content after entering low-battery mode.

Thank you for sharing your feedback! If you experience any issues, please let us know in our [Discord channel](https://discord.com/invite/Jj2CBXCjtf).

<a id="version-history"></a>

## Version History

### reTerminal E1001-E1004 v1.2.2 Stock Firmware
Release time: 2026.09.10

This firmware update focuses on more reliable screen refreshes, consistent update schedules, and reduced battery drain caused by refresh issues.

#### Bug Fixes
- Resolved occasional screen freezes during refresh and related battery drain.
- Automatic refresh schedules now stay on track after the daily 4:30 AM screen maintenance.
- Fixed the issue where saved content failed to refresh after wake-up despite Wi-Fi being connected.

Thank you for sharing your feedback! If you experience any issues, please let us know in our [Discord channel](https://discord.com/invite/Jj2CBXCjtf).