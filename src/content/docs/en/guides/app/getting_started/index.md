---
title: App Quick Start
description: Install the SenseCraft Seeedash app, sign in, add your first device over BLE, and deploy your first content.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

The SenseCraft Seeedash app (v1.4.0) lets you manage compatible ePaper devices from your phone. This guide covers the first-use workflow: installing the app, signing in, adding a device over Bluetooth Low Energy (BLE), connecting it to Wi-Fi, and deploying your first content.

:::note
The app supports **reTerminal E1001**, **reTerminal E1002**, **reTerminal E1003**, **reTerminal E1004**, and **reTerminal Sticky**. The device must run firmware **v2.0.0 or later**.
:::

<a id="download-and-install"></a>

## Download and Install the App

Download the SenseCraft Seeedash app from the [SenseCraft App page](https://sensecraft.seeed.cc/hmi/tools/app), or search for **Seeedash** in the App Store (iOS) or Google Play (Android).

After installation, open the app and continue with signing in.

<a id="sign-in"></a>

## Sign In to Your Account

The app uses the unified SenseCraft account system. On the welcome screen, you can:

- Continue with **Google**, **Apple**, or **GitHub**.
- Tap **Sign In** to sign in with an existing email account.
- Tap **Sign Up** to create a new account.

Read and accept the **User Agreement** and **Privacy Policy** before continuing.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_1.png" alt="Sign-in screen in the SenseCraft Seeedash app" />

After signing in, the app opens the **Devices** page.

<a id="add-your-first-device"></a>

## Add Your First Device

Before you start, make sure:

- Bluetooth is enabled on your phone, and the app has Bluetooth permission.
- The device is powered on and nearby.
- The device runs firmware v2.0.0 or later.

The screenshots below use the **reTerminal Sticky** as an example.

1. On the **Devices** page, tap **Connect Device**, then choose **Scan device**. If no device has been added yet, the page shows **No Devices Connected**.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_2.png" alt="No Devices Connected screen with the Connect Device button" />

2. The app starts **Searching for devices...**. Select your device from the list. Each entry shows the device name and its SN.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_3.png" alt="Searching for nearby devices in the app" />

3. The app shows **Connecting to device...** and asks you to check the device screen.

4. When **Connected Successfully** appears, choose **Connect Wi-Fi Network** to configure Wi-Fi now, or **Skip Wi-Fi setup** to do it later.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_5.png" alt="Connected Successfully screen with Wi-Fi setup options" />

5. Select your **2.4 GHz Wi-Fi** network from the list, enter the password, and tap **Connect**.

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_4.png" alt="Join Wi-Fi network dialog in the app" />

6. After the device connects, it appears on the **Devices** page and opens its dashboard.

:::tip
If you choose **Skip Wi-Fi setup**, the device stays connected over Bluetooth. Some cloud features, such as remote content and firmware updates, work only after the device is connected to Wi-Fi.
:::

### Reopen the BLE Provisioning Window

To reopen the BLE provisioning window on the device, wake it and press and hold **both the up and down page keys at the same time**. Then open **Device Settings > Wi-Fi Settings** in the app.

<a id="deploy-your-first-content"></a>

## Deploy Your First Content

With the device connected, add a photo or design to its playlist and deploy it. Adding content to the playlist does not change the device until you apply it.

See [Photos & Designs](/en/guides/app/photos_designs/) for how to add content, and [Device Home & Playlist](/en/guides/app/device_home/) for how to apply it to the device.

<a id="app-update-notifications"></a>

## App Update Notifications

When a new version of the app is available, the app prompts you to update it. Follow the prompt to open the App Store or Google Play and install the update.

<a id="whats-next"></a>

## What's Next

- [Device List & Compatibility](/en/guides/app/device_list/)
- [Device Home & Playlist](/en/guides/app/device_home/)
- [Photos & Designs](/en/guides/app/photos_designs/)
- [Device Settings & Wi-Fi](/en/guides/app/device_settings/)
- [Device Sharing](/en/guides/app/device_share/)