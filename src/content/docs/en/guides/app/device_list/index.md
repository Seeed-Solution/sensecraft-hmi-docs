---
title: Device List & Compatibility
description: Understand the device list in the SenseCraft Seeedash app, supported models, and compatibility requirements.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

The **Devices** page is the home screen of the app. It shows every device under your SenseCraft account and is the starting point for adding, opening, and managing devices.

<a id="device-list"></a>

## Device List

When no device has been added yet, the page shows **No Devices Connected** with a **Connect Device** button. A **Documentation** card links to the User Manual and FAQ.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_list_1.png" alt="Empty device list with the Connect Device button" />

For each connected device, the list shows:

- Device name
- Connection status, such as **Online**
- Battery level

Tap a device to open its dashboard. From there you can manage its playlist, photos, designs, and settings.

<a id="compatibility-requirements"></a>

## Compatibility Requirements

The app (v1.3.0) supports:

- **reTerminal E1001**
- **reTerminal E1002**
- **reTerminal E1003**
- **reTerminal E1004**
- **reTerminal Sticky**

Other compatible models can still be managed from the [SenseCraft Seeedash Web platform](https://sensecraft.seeed.cc/hmi). They are not supported by the app in this release.

<a id="minimum-firmware-version"></a>

## Minimum Firmware Version

Devices must run firmware **v2.0.0 or later**.

If a device runs an older firmware version, update it from the SenseCraft Seeedash Web platform over a wired connection. After the update, the device can use the full app experience.

<a id="troubleshooting"></a>

## Troubleshooting

- **Bluetooth is off** — enable Bluetooth and grant the app permission.
- **Device not found** — make sure the device is powered on and nearby. If you are reconnecting, wake the device and press and hold both the up and down page keys at the same time to open the BLE window.
- **Firmware is too old** — update the device to v2.0.0 or later through the Web platform.
- **Device belongs to another account** — sign in with the correct account, or unbind the device before adding it again.

<a id="whats-next"></a>

## What's Next

- [App Quick Start](/en/guides/app/getting_started/)
- [Device Home & Playlist](/en/guides/app/device_home/)
- [Device Settings & Wi-Fi](/en/guides/app/device_settings/)