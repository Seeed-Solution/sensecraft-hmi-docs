---
title: 设备设置与 Wi-Fi
description: 在应用中配置 SenseCraft Seeedash 设备，包括 Wi-Fi、省电模式、固件更新和设备移除。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

设备设置让您可以查看设备信息、更改设备名称、共享设备、配置电源和刷新行为、切换 Wi-Fi、更新固件，以及从账户中移除设备。

从设备仪表板打开设备设置。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_1.png" alt="应用中的设备设置界面" />

<a id="device-information"></a>

## 设备信息

设置页面会显示：

- **Device Name**
- **SN**
- **MAC Address**
- **Device Status**
- **Model**
- **Firmware Version**

<a id="rename-your-device"></a>

## 重命名您的设备

点击 **Device Name**，输入新名称并保存。新名称会显示在设备列表和设备仪表板上。

<a id="device-sharing"></a>

## 设备共享

点击 **Device Sharing**，使用 6 位共享码邀请另一位用户访问此设备。完整流程请参阅 [设备共享](/zh/guides/app/device_share/)。

<a id="buzzer-and-battery-saver"></a>

## 蜂鸣器静音与省电模式

- **Buzzer Mute** — 关闭设备蜂鸣器。此选项仅在有蜂鸣器的型号上显示。
- **Battery Saver** — 降低功耗。启用后，设备可能降低刷新频率。

<a id="refresh-interval"></a>

## 刷新间隔

**Refresh Interval** 选项会在 reTerminal E1001–E1004 上显示，在启用 **Battery Saver** 时也会显示。点击它可选择设备刷新内容的频率：

- **5m**
- **30min**
- **1h**
- **1day**

更短的间隔能让内容保持更新，但会消耗更多电量。

<a id="wi-fi-settings"></a>

## Wi-Fi 设置

**Wi-Fi** 行会显示设备当前连接的网络。点击即可打开 Wi-Fi 设置，其中列出 **Current Networks** 和 **Other Networks**。

要将设备切换到其他网络：

1. 在应用中打开 **Device Settings > Wi-Fi**。
2. 唤醒设备，并**同时按住上下两个翻页键**以打开 BLE 窗口。
3. 从 **Other Networks** 中选择新网络，输入密码并确认。
4. 等待出现 **Successfully connected!**。

:::note
配网过程中设备必须处于蓝牙范围内。如果密码错误或网络不可用，设备会保持连接在当前网络。
:::

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_2.png" alt="列出当前网络和其他网络的 Wi-Fi 设置界面" />

<a id="firmware-update-ota"></a>

## 固件更新（OTA）

**Firmware Version** 行显示设备当前安装的固件。

当有新固件版本可用时，应用会显示包含新版本号的更新提示。点击 **Update Now** 打开 **Firmware Update** 页面，或点击 **Later** 稍后处理。

Firmware Update 页面会显示：

- 新固件版本
- 更新中包含的 **New Features**
- **System Check** 结果，包括电池电量（必须高于 30%）和设备连接状态

点击 **Download Update Now** 开始更新。下载更新期间，请让设备保持在附近并通过蓝牙连接。页面会显示下载进度和预计剩余时间。

更新完成后，应用会显示 **Update Successful**。点击 **Back to Device** 返回设备仪表板。如果更新失败，请点击 **Retry** 或 **Dismiss**。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_3.png" alt="显示新功能和系统检查的固件更新界面" />

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_4.png" alt="应用中的固件下载进度" />

<a id="delete-device"></a>

## 删除设备

点击设置页面底部的 **Delete Device**。应用会在移除设备前要求您确认。

确认后，设备会从您的账户中移除，并从 **Devices** 页面消失。您可以稍后再次添加它。

<a id="whats-next"></a>

## 接下来

- [设备共享](/zh/guides/app/device_share/)
- [照片与设计](/zh/guides/app/photos_designs/)
- [应用指南概览](/zh/guides/app/)