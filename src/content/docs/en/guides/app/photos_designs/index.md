---
title: Photos & Designs
description: Add photos and designs to a device playlist in the SenseCraft Seeedash app.
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

The app manages two content types for each device: **photos** and **designs**. Both are organized per device and added to its playlist. Content takes effect on the device only after you tap **Apply**.

<a id="photos"></a>

## Photos

The **Photo** page lists the photos available for the device.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_1.png" alt="Photo album in the app with the currently showing photo marked" />

### The Photo Album

The album shows the photos added for this device. The photo currently displayed on the device is marked **Showing**.

If the album is empty, the app shows **Album is Empty** with an **Add photo** button.

### Add Photos

Tap **Add photo** or the **+** button to add a photo from your phone. After you select a photo, it is added to the album for this device.

### Edit a Photo

Tap a photo in the album to open **Edit Photo**. You can choose:

- **Landscape (800×480)**
- **Portrait (480×800)**

Tap **Apply & Set as Showing** to save the orientation and set the photo as the content now showing on the device.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_2.png" alt="Edit Photo screen with landscape and portrait options" />

### Remove Photos

Select one or more photos in the album, then tap **Delete Selected**. The number of selected photos is shown on the button.

<a id="designs"></a>

## Designs

The **Canvas** page lists the designs available for the device. Designs created in the Web workspace also appear here.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_1.png" alt="Canvas designs list with Web Only badges" />

### Create a Design

Tap **New Canvas** to create a design for this device. If no design exists yet, the page shows **No canvases created**.

### Designs That Require the Web

Some designs use components that can only be edited on the Web. These designs show a **Web Only** badge. Tapping one opens a notice explaining that the design cannot be previewed or deployed in the app. Open it in the SenseCraft Seeedash Web workspace instead.

### Edit a Design

Tap a design to open the **Canvas Editor**. From the editor you can:

- Tap **Preview** to check the layout.
- Tap **Deploy** to send the design to the device.
- Use **Add Layers** to add text and photos.
- Use **Properties** to adjust the selected layer.

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_2.png" alt="Canvas Editor in the app with Preview and Deploy actions" />

<a id="deploy-to-the-device"></a>

## Apply to the Device

Adding or editing content does not change the device immediately. Tap **Apply** in the top-right corner of the Photo or Canvas page to send the changes to the device.

To manage the resulting playlist and see what is currently showing, see [Device Home & Playlist](/en/guides/app/device_home/).

<a id="whats-next"></a>

## What's Next

- [Device Home & Playlist](/en/guides/app/device_home/)
- [Device Settings & Wi-Fi](/en/guides/app/device_settings/)
- [App Guide Overview](/en/guides/app/)