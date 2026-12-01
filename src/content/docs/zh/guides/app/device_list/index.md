---
title: 设备列表与兼容性
description: 了解 SenseCraft Seeedash 应用中的设备列表、支持的型号以及兼容性要求。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

**Devices** 页面是应用的主屏幕。它显示您 SenseCraft 账户下的所有设备，是添加、打开和管理设备的起点。

<a id="device-list"></a>

## 设备列表

当尚未添加任何设备时，页面会显示 **No Devices Connected** 和 **Connect Device** 按钮。一张 **Documentation** 卡片会链接到用户手册和常见问题。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_list_1.png" alt="显示 Connect Device 按钮的空设备列表" />

对于每台已连接的设备，列表会显示：

- 设备名称
- 连接状态，例如 **Online**
- 电池电量

点击设备即可打开其仪表板。在那里您可以管理其播放列表、照片、设计和设置。

<a id="compatibility-requirements"></a>

## 兼容性要求

该应用（v1.4.0）支持：

- **reTerminal E1001**
- **reTerminal E1002**
- **reTerminal E1003**
- **reTerminal E1004**
- **reTerminal Sticky**

其他兼容型号仍可通过 [SenseCraft Seeedash Web 平台](https://sensecraft.seeed.cc/hmi) 管理。此版本的应用程序不支持这些型号。

<a id="minimum-firmware-version"></a>

## 最低固件版本

设备必须运行 **v2.0.0 或更高版本**的固件。

如果设备运行的固件版本较旧，请通过有线连接从 SenseCraft Seeedash Web 平台进行更新。更新后，设备即可使用完整的应用体验。

<a id="troubleshooting"></a>

## 故障排除

- **Bluetooth is off** — 开启蓝牙并授予应用权限。
- **Device not found** — 确保设备已开机并处于附近。如果您正在重新连接，请唤醒设备并同时按住上下两个翻页键以打开 BLE 窗口。
- **Firmware is too old** — 通过 Web 平台将设备更新到 v2.0.0 或更高版本。
- **Device belongs to another account** — 使用正确的账户登录，或在再次添加设备前解绑该设备。

<a id="whats-next"></a>

## 接下来

- [应用快速入门](/zh/guides/app/getting_started/)
- [设备主页与播放列表](/zh/guides/app/device_home/)
- [设备设置与 Wi-Fi](/zh/guides/app/device_settings/)