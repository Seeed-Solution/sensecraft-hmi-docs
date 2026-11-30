---
title: Device Settings & Wi-Fi
description: Configure a SenseCraft Seeedash device from the app, including Wi-Fi, power saving, firmware updates, and device removal.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

Device Settings lets you check device information, change the device name, share the device, configure power and refresh behavior, switch Wi-Fi, update firmware, and remove the device from your account.

Open Device Settings from the device dashboard.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_1.png" alt="Device Settings screen in the app" />

<a id="device-information"></a>

## Device Information

The settings page shows:

- **Device Name**
- **SN**
- **MAC Address**
- **Device Status**
- **Model**
- **Firmware Version**

<a id="rename-your-device"></a>

## Rename Your Device

Tap **Device Name**, enter a new name, and save it. The new name appears on the device list and on the device dashboard.

<a id="device-sharing"></a>

## Device Sharing

Tap **Device Sharing** to invite another user to access this device with a 6-digit sharing code. See [Device Sharing](/en/guides/app/device_share/) for the full flow.

<a id="buzzer-and-battery-saver"></a>

## Buzzer Mute and Battery Saver

- **Buzzer Mute** — turn off the device buzzer. This option appears only on models that have a buzzer.
- **Battery Saver** — reduce power consumption. When enabled, the device may refresh less often.

<a id="refresh-interval"></a>

## Refresh Interval

The **Refresh Interval** option is shown on reTerminal E1001–E1004, and also when **Battery Saver** is enabled. Tap it to choose how often the device refreshes its content:

- **5m**
- **30min**
- **1h**
- **1day**

A shorter interval keeps the content more current but uses more power.

<a id="wi-fi-settings"></a>

## Wi-Fi Settings

The **Wi-Fi** row shows the network the device is currently connected to. Tap it to open Wi-Fi settings, which lists **Current Networks** and **Other Networks**.

To switch the device to a different network:

1. In the app, open **Device Settings > Wi-Fi**.
2. Wake the device and press and hold **both the up and down page keys at the same time** to open the BLE window.
3. Select the new network from **Other Networks**, enter the password, and confirm.
4. Wait for **Successfully connected!** to appear.

:::note
The device must be within Bluetooth range during provisioning. If the password is incorrect or the network is unavailable, the device stays on its current network.
:::

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_2.png" alt="Wi-Fi Settings screen listing current and other networks" />

<a id="firmware-update-ota"></a>

## Firmware Update (OTA)

The **Firmware Version** row shows the firmware currently installed on the device.

When a new firmware version is available, the app shows an update prompt with the new version number. Tap **Update Now** to open the **Firmware Update** page, or **Later** to postpone it.

The Firmware Update page shows:

- The new firmware version
- **New Features** included in the update
- **System Check** results, including battery level (must be above 30%) and device connection status

Tap **Download Update Now** to start the update. Keep the device close and connected over Bluetooth while the update downloads. The page shows the download progress and an estimated time remaining.

When the update finishes, the app shows **Update Successful**. Tap **Back to Device** to return to the device dashboard. If the update fails, tap **Retry** or **Dismiss**.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_3.png" alt="Firmware Update screen with new features and system check" />

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_4.png" alt="Firmware download progress in the app" />

<a id="delete-device"></a>

## Delete Device

Tap **Delete Device** at the bottom of the settings page. The app asks you to confirm before removing the device.

After confirmation, the device is removed from your account and disappears from the **Devices** page. You can add it again later.

<a id="whats-next"></a>

## What's Next

- [Device Sharing](/en/guides/app/device_share/)
- [Photos & Designs](/en/guides/app/photos_designs/)
- [App Guide Overview](/en/guides/app/)