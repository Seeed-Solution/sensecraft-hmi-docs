---
title: Getting Started
description: A practical guide to pairing your first device, updating firmware, checking device status, and deploying your first content in SenseCraft Seeedash.
last_update:
  date: 11/13/2026
  author: meilily
---

<a id="overview"></a>

This guide walks you through the core first-use workflow in [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi), including connecting a compatible device, pairing it with your account, updating firmware, checking device status, and deploying your first content.

If you are new to the platform, we recommend reading the [Overview](/en/overview/) first for platform introduction, account registration, and feature details.

:::tip
The SenseCraft Seeedash app currently supports **reTerminal E1001**, **reTerminal E1002**, **reTerminal E1003**, **reTerminal E1004**, and **reTerminal Sticky**. To use the app with these devices, the firmware must be **v2.0.0 or later**. Web features remain available for other compatible models.
:::

The following walkthrough uses **reTerminal E1002** as an example to demonstrate the basic [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) workflow.

If you are using a different device, you can still follow the same general process. Visit [Supported Hardware](/en/supported_hardware/) to find the matching device page, or use the links below to jump directly to the corresponding wiki guide.

* **[reTerminal E1001](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1001)**
* **[reTerminal E1002](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1002)**
* **[reTerminal E1003](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1003/)**
* **[reTerminal E1004](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1004/)**
* **[TRMNL 7.5\" (OG) DIY Kit](https://wiki.seeedstudio.com/trmnl_7inch5_diy_kit_main_page/)**
* **[XIAO ePaper DIY Kit EE02](https://wiki.seeedstudio.com/getting_started_with_ee02/)**
* **[XIAO ePaper DIY Kit EE03](https://wiki.seeedstudio.com/getting_started_with_ee03/)**
* **[XIAO ePaper DIY Kit EE04](https://wiki.seeedstudio.com/epaper_ee04/)**
* **[XIAO ePaper DIY Kit EE05](https://wiki.seeedstudio.com/epaper_ee05/)**

---

<a id="firmware-update"></a>
## Update Your Device Firmware

:::tip
Before pairing a device, we recommend updating it to the latest firmware version for the best compatibility, bug fixes, and feature support. If you are using an ePaper driver board rather than a reTerminal E100x or a kit, make sure to flash the firmware that matches your screen before setup. If you plan to use the SenseCraft Seeedash app, update to **v2.0.0 or later**.

If you are using a device that already has compatible firmware and want to explore the [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) platform first, you can skip this section for now.
:::

Before you begin, make sure you have:
* **A USB-C data cable** to connect the device to your computer (not a charge-only cable)
* **A stable internet connection** to download firmware files
* **A supported browser** such as Chrome or Edge (Web Serial is not available in Firefox or Safari)
* **Enough device power** to complete the flashing process safely
* **A registered [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) account** with access to the platform

If you are using an ePaper driver board, connect the screen's FPC cable to the board and make sure the connector latch is locked before you power on the board.

### Step 1: Connect the Device via USB
Connect your device to your computer with a USB-C data cable. The same cable powers the board and carries the firmware.

### Step 2: Select the Device and Firmware
1. Open [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) and sign in to your account.
2. In the left sidebar, go to **Tools > Firmware Flasher**.
3. In the **Device** section, select your device. If you are using a driver board, select the board entry that matches your hardware.
4. In the **Firmware** section, select the firmware for your device. If you are using a driver board, choose the entry that matches your connected screen.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/1.png" style="width:600px;height:auto" alt="Firmware Flasher with the device and firmware selection sections" />

### Step 3: Flash the Firmware
1. Click **Flash**.
2. In the dialog, select the board's serial port.
3. Wait for the flashing process to finish. Do not disconnect the device or close the browser tab.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/2.png" style="width:600px;height:auto" alt="Serial port selection dialog in the Firmware Flasher" />

:::tip
If no serial port appears, press the **RESET** button on the board and try again. Make sure your USB-C cable supports data transfer, not just charging.
:::

:::tip
Choose the flashing mode based on your needs:

**Standard Flash (Full Flash off)**: Keeps your existing Wi-Fi credentials, applied designs, and pictures. Recommended for routine updates.

**Full Flash (Full Flash on)**: Wipes all data, settings, and designs and restores the device to factory state. Recommended for troubleshooting, recovery, or a clean reset.

You usually do not need the **Connect** button in the **Device Log** panel. If the device has a problem that is hard to troubleshoot, use **Connect** to stream the device output and view debug logs. Sharing those logs with Seeed support can help resolve the problem more efficiently.
:::

### After Flashing
Wait for the device to restart automatically. This may take a short moment.

A new device enters configuration mode after restarting, even if you used **Standard Flash**, because no Wi-Fi credentials are stored yet. Reconnect it to Wi-Fi, then pair it with [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) again by following the steps in the next section.

If you used **Full Flash** on a configured device, it returns to factory state and also needs to be set up again. If you used **Standard Flash** on a configured device, its Wi-Fi credentials, applied designs, and pictures are preserved, and the device resumes normal operation.

For example, if you are using a reTerminal E1002, the screen will look like this after a **Full Flash**:

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/3.png" style="width:600px;height:auto" alt="reTerminal E1002 boot screen with app and web setup options" />

---

<a id="connect-device"></a>
## Connect Your Device
### Step 1: Enter Config Mode and Connect to Device Wi-Fi
By default, new devices, or devices after a **Full Flash**, enter configuration mode automatically after startup. In this mode, use your phone or computer to connect to the Wi-Fi hotspot shown on the ePaper screen.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/5.png" style="width:400px;height:auto" alt="Device screen showing the configuration Wi-Fi hotspot" />

### Step 2: Open the Config Page and Set Up Wi-Fi
In your browser, go to `http://192.168.4.1/`. Then select your local Wi-Fi network, enter the password, and click **Connect**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/6.png" style="width:700px;height:auto" alt="Configure Wi-Fi page with saved and available networks" />

### Step 3: Get the Pairing Code
After the device connects successfully, a **6-digit pairing code** will appear automatically on the screen.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/4.png" style="width:600px;height:auto" alt="Six-digit pairing code displayed on the device" />

### Step 4: Add the Device in SenseCraft Seeedash
On the **Device** page, click **+ Add NEW Device**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/5.png" style="width:600px;height:auto" alt="Device page with the Add New Device option" />

### Step 5: Complete Pairing
Enter a custom device name and the 6-digit pairing code, then click **Create**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/8.png" style="width:600px;height:auto" alt="Add New Device dialog with device name and pairing code fields" />

---

<a id="device-information"></a>
## Manage Your Device
After pairing, you can view your device on the **Device** page. The top section shows the device name you assigned, followed by details such as the device model, supported screen size, color mode, MAC address or SN number, online status, battery level, and firmware version.

For example, an E1002 device may display a custom name such as `test`, along with the model `reTerminal E1002`, a supported screen size of `7.3"`, a color mode of `Full color`, an SN number such as `1049****0040`, `Offline` status, `0%` battery, and firmware version `1.1.2`.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_5.png" style="width:600px;height:auto" alt="Device card showing model, screen size, color mode, SN, status, battery, and firmware version" />

Click the device card to open the detailed view. From there, you can check and manage:
* **Low Power Mode**: Enable or disable power-saving behavior.
* **Refresh Interval**: Control how often the display refreshes.
* **Online Status**: Check whether the device is currently connected.
* **Battery Status**: Monitor the current battery percentage.
* **Active Page**: View the content currently shown and switch between pages in the playlist.
* **Content Management**: Add, remove, reorder, and deploy content from the device detail page. Changes are saved to your Workspace first and take effect on the device only after deployment.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_6.png" style="width:600px;height:auto" alt="Device detail page with power, refresh, battery, and content controls" />

---

<a id="quick-deployment"></a>
## Deploy Your First Content
Now that your device is paired, deploy one piece of content to complete the first-use loop. The example below uses a community template; you can follow the same flow for your own photos or designs.

**Step 1.** Click **Home** to return to the main page.

**Step 2.** Open any template shared by another user to view its details.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/114.png" style="width:600px;height:auto" alt="Community template gallery with a template selected" />

**Step 3.** On the right side of the details page, click **Add to My Page** to add the template to your page library.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/115.png" style="width:600px;height:auto" alt="Template details page with the Add to My Page button" />

**Step 4.** On the page that opens next, click **Apply** in the top-right corner to send the template to your device.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/116.png" style="width:600px;height:auto" alt="Page editor with the Apply button in the top-right corner" />

**Step 5.** Wait a moment while the content is delivered to the device.

:::note
Saving content to your Workspace does not change what the device displays. Only deploying content makes it appear on the device.
:::






---
<a id="share-device"></a>
## Share Your Device

Device sharing lets you give another SenseCraft Seeedash account access to your device without transferring ownership. Sharing a device is separate from publishing a design to the community.

To share a device, right-click it on the **Device** page and select **Share**. Copy the 6-digit invite code and send it to the person you want to invite. For the full flow and permissions, see [Share Devices](/en/guides/share_devices/).

---
## What’s Next
Once your device is online, you can continue with the rest of the platform workflow:

* Explore the [Workspace](/en/guides/workspace/) to design and deploy your own pages.
* Use the [SenseCraft Seeedash app](/en/guides/app/getting_started/) to add a device over BLE, manage playlists, and update firmware from your phone.
* Visit [AI Gen](/en/guides/ai_gen/) to create content with AI assistance.
* Check [Supported Hardware](/en/supported_hardware/) for more compatible devices.
