---
title: 应用快速入门
description: 安装 SenseCraft Seeedash 应用、登录、通过 BLE 添加第一台设备，并下发您的第一份内容。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

SenseCraft Seeedash 应用（v1.4.0）让您可以在手机上管理兼容的 ePaper 设备。本指南介绍首次使用的完整流程：安装应用、登录、通过低功耗蓝牙（BLE）添加设备、将其连接到 Wi-Fi，并下发您的第一份内容。

:::note
该应用支持 **reTerminal E1001**、**reTerminal E1002**、**reTerminal E1003**、**reTerminal E1004** 和 **reTerminal Sticky**。设备必须运行 **v2.0.0 或更高版本**的固件。
:::

<a id="download-and-install"></a>

## 下载并安装应用

您可以从 [SenseCraft 应用页面](https://sensecraft.seeed.cc/hmi/tools/app) 下载 SenseCraft Seeedash 应用，或在 App Store（iOS）或 Google Play（Android）中搜索 **Seeedash**。

安装完成后，打开应用并继续登录。

<a id="sign-in"></a>

## 登录您的账户

该应用使用统一的 SenseCraft 账户体系。在欢迎界面，您可以：

- 使用 **Google**、**Apple** 或 **GitHub** 继续。
- 点击 **Sign In** 使用已有邮箱账户登录。
- 点击 **Sign Up** 创建新账户。

继续之前，请阅读并接受 **User Agreement** 和 **Privacy Policy**。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_1.png" alt="SenseCraft Seeedash 应用中的登录界面" />

登录后，应用会打开 **Devices** 页面。

<a id="add-your-first-device"></a>

## 添加您的第一台设备

开始之前，请确保：

- 手机已开启蓝牙，且应用已获得蓝牙权限。
- 设备已开机并处于附近。
- 设备运行 v2.0.0 或更高版本的固件。

以下截图以 **reTerminal Sticky** 为例。

1. 在 **Devices** 页面点击 **Connect Device**，然后选择 **Scan device**。如果尚未添加任何设备，页面会显示 **No Devices Connected**。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_2.png" alt="显示 No Devices Connected 和 Connect Device 按钮的界面" />

2. 应用开始 **Searching for devices...**。从列表中选择您的设备。每个条目会显示设备名称及其 SN。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_3.png" alt="在应用中搜索附近的设备" />

3. 应用显示 **Connecting to device...** 并提示您查看设备屏幕。

4. 当出现 **Connected Successfully** 时，选择 **Connect Wi-Fi Network** 立即配置 Wi-Fi，或选择 **Skip Wi-Fi setup** 稍后再配置。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_5.png" alt="显示 Connected Successfully 和 Wi-Fi 设置选项的界面" />

5. 从列表中选择您的 **2.4 GHz Wi-Fi** 网络，输入密码，然后点击 **Connect**。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_4.png" alt="应用中的加入 Wi-Fi 网络对话框" />

6. 设备连接成功后，会出现在 **Devices** 页面并打开其仪表板。

:::tip
如果您选择 **Skip Wi-Fi setup**，设备会保持蓝牙连接。某些云功能，例如远程内容和固件更新，只有在设备连接到 Wi-Fi 后才可使用。
:::

### 重新打开 BLE 配网窗口

要在设备上重新打开 BLE 配网窗口，请唤醒设备并**同时按住上下两个翻页键**。然后在应用中打开 **Device Settings > Wi-Fi Settings**。

<a id="deploy-your-first-content"></a>

## 下发您的第一份内容

设备连接后，将照片或设计添加到其播放列表并下发。在您应用之前，向播放列表添加内容不会改变设备。

关于如何添加内容，请参阅 [照片与设计](/zh/guides/app/photos_designs/)；关于如何将其应用到设备，请参阅 [设备主页与播放列表](/zh/guides/app/device_home/)。

<a id="app-update-notifications"></a>

## 应用更新通知

当有新版本的应用可用时，应用会提示您更新。按照提示打开 App Store 或 Google Play 并安装更新。

<a id="whats-next"></a>

## 接下来

- [设备列表与兼容性](/zh/guides/app/device_list/)
- [设备主页与播放列表](/zh/guides/app/device_home/)
- [照片与设计](/zh/guides/app/photos_designs/)
- [设备设置与 Wi-Fi](/zh/guides/app/device_settings/)
- [设备共享](/zh/guides/app/device_share/)