---
title: 设备共享
description: 在应用中与其他用户共享 SenseCraft Seeedash 设备。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

设备共享让设备所有者可以在不转移所有权的情况下，授予另一位 SenseCraft 用户访问设备的权限。所有者生成 6 位共享码，另一位用户在应用中输入该码，即可将设备添加到其设备列表。

共享码会在 **24 小时**后过期。过期后，请再次打开设备共享页面获取新的共享码。

<a id="share-a-device"></a>

## 共享设备

1. 打开设备仪表板并前往 **Device Settings > Device Sharing**。
2. **Device Sharing** 页面会显示一个 6 位共享码，例如 **628 419**。
3. 点击 **Copy** 复制该共享码。
4. 将共享码发送给您想共享设备的人。

该共享码将在 24 小时后过期。**People with access** 区域列出所有可以访问该设备的人，包括所有者和共享成员。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_share_1.png" alt="显示 6 位共享码的设备共享界面" />

<a id="join-a-shared-device"></a>

## 加入共享设备

1. 在 **Devices** 页面点击 **Connect Device**，然后选择 **Add shared device**。
2. 输入您收到的 6 位共享码。
3. 点击 **Add device**。

共享设备随后会出现在您的设备列表中。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_share_2.png" alt="应用中的输入共享码界面" />

<a id="view-shared-devices"></a>

## 查看共享设备

共享设备会与您自己的设备显示在同一个设备列表中。打开其中一台即可查看其当前内容和播放列表，并添加照片或设计。

共享成员可以添加并应用自己的内容，但不能修改其他成员已应用的内容。设备设置和共享由所有者管理。

<a id="remove-sharing"></a>

## 移除共享

所有者可以随时撤销访问权限：

1. 打开 **Device Settings > Device Sharing**。
2. 在 **People with access** 中找到您想移除的成员。
3. 点击该成员旁边的垃圾桶图标。

访问权限会立即撤销，设备会从该成员的设备列表中消失。设备仍保留在所有者的账户中。

:::tip
如需改为从 Web 平台共享设备，请参阅 [共享设备](/zh/guides/share_devices/)。
:::

<a id="whats-next"></a>

## 接下来

- [设备设置与 Wi-Fi](/zh/guides/app/device_settings/)
- [照片与设计](/zh/guides/app/photos_designs/)
- [应用指南概览](/zh/guides/app/)