---
title: Share Devices
description: Share a SenseCraft Seeedash device with another account using an invite code, and understand what shared users can do.
last_update:
  date: 11/12/2026
---

<a id="overview"></a>

Device sharing lets the owner of a SenseCraft Seeedash device invite another account to view the device and apply its own pages. The device stays under the owner's account; sharing does not transfer ownership.

<a id="before-you-start"></a>

## Before You Start

- You must be the device owner.
- The person you want to invite needs a SenseCraft Seeedash account.
- Each device supports up to **8 shared members**, in addition to the owner.
- The invite code is **6 digits** and expires after about **24 hours**.

<a id="share-a-device"></a>

## Share a Device

1. Open the **Device** page.
2. Right-click the device you want to share and select **Share**.

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/6.png" style="width:600px;height:auto" alt="Right-click menu on a device with the Share option" />

3. In the **Device Sharing** dialog, copy the **Invite Code**.

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/7.png" style="width:600px;height:auto" alt="Device Sharing dialog with an invite code and the People with Access list" />

4. Send the code to the person you want to invite.

The dialog shows how long the code remains valid, for example `Expires in 23h 27m`. Click the refresh icon next to the code to generate a new one.

The **People with Access** section lists the owner and current members, up to 8 shared members.

<a id="join-a-shared-device"></a>

## Join a Shared Device

1. On the **Device** page, click **+ Add New Device**.
2. Select **Join Shared Device**.
3. Enter the 6-digit invite code.
4. Click **Join**.

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/8.png" style="width:600px;height:auto" alt="Add New Device dialog with the Join Shared Device option" />

The shared device then appears in your device list.

<a id="what-shared-users-can-do"></a>

## What Shared Users Can Do

Shared users can:

- View the device and its current content.
- Add new pages with the **+** card.
- Apply their own pages to the device with **Apply**.

Shared users cannot change pages applied by another member. When they open such a page, a banner explains:

> This page was applied by another member. Only they or the device owner can change it.

The device owner can change all pages.

<a id="manage-and-revoke-sharing"></a>

## Manage and Revoke Sharing

To review who has access, right-click the device and select **Share**. The **People with Access** section lists the owner and current members.

To revoke access, remove the member from **People with Access**.

<a id="notes-and-limitations"></a>

## Notes and Limitations

- Sharing does not transfer ownership. The device remains under the owner's account.
- The invite code expires after about 24 hours. Generate a new code if it expires.
- Each device can have up to 8 shared members in addition to the owner.
- Shared users can add and apply their own pages, but cannot change pages applied by another member.
- Only the member who applied a page or the device owner can change that page.