---
title: 照片与设计
description: 在 SenseCraft Seeedash 应用中向设备播放列表添加照片和设计。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

应用会为每台设备管理两种内容类型：**照片**和**设计**。两者都按设备组织，并添加到设备的播放列表。只有在您点击 **Apply** 后，内容才会在设备上生效。

<a id="photos"></a>

## 照片

**Photo** 页面列出该设备可用的照片。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_1.png" alt="应用中标记了当前展示照片的照片相册" />

### 照片相册

相册会显示为该设备添加的照片。当前在设备上显示的照片会标记为 **Showing**。

如果相册为空，应用会显示 **Album is Empty** 和 **Add photo** 按钮。

### 添加照片

点击 **Add photo** 或 **+** 按钮，从手机中添加照片。选择照片后，照片会添加到该设备的相册中。

### 编辑照片

在相册中点击一张照片即可打开 **Edit Photo**。您可以选择：

- **Landscape (800×480)**
- **Portrait (480×800)**

点击 **Apply & Set as Showing** 保存方向，并将该照片设置为设备当前展示的内容。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_2.png" alt="带有横向和纵向选项的 Edit Photo 界面" />

### 移除照片

在相册中选择一张或多张照片，然后点击 **Delete Selected**。按钮上会显示已选照片的数量。

<a id="designs"></a>

## 设计

**Canvas** 页面列出该设备可用的设计。在 Web 工作区中创建的设计也会显示在这里。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_1.png" alt="带有 Web Only 徽标的 Canvas 设计列表" />

### 创建设计

点击 **New Canvas** 为该设备创建设计。如果尚无设计，页面会显示 **No canvases created**。

### 需要 Web 端的设计

某些设计使用了只能在 Web 端编辑的组件。这些设计会显示 **Web Only** 徽标。点击后会打开提示，说明该设计无法在应用中预览或下发。请改为在 SenseCraft Seeedash Web 工作区中打开。

### 编辑设计

点击设计即可打开 **Canvas Editor**。在编辑器中，您可以：

- 点击 **Preview** 检查布局。
- 点击 **Deploy** 将设计发送到设备。
- 使用 **Add Layers** 添加文本和照片。
- 使用 **Properties** 调整所选图层。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_2.png" alt="应用中带有 Preview 和 Deploy 操作的 Canvas Editor" />

<a id="deploy-to-the-device"></a>

## 应用到设备

添加或编辑内容不会立即改变设备。点击 Photo 或 Canvas 页面右上角的 **Apply**，将更改发送到设备。

要管理生成的播放列表并查看当前正在展示的内容，请参阅 [设备主页与播放列表](/zh/guides/app/device_home/)。

<a id="whats-next"></a>

## 接下来

- [设备主页与播放列表](/zh/guides/app/device_home/)
- [设备设置与 Wi-Fi](/zh/guides/app/device_settings/)
- [应用指南概览](/zh/guides/app/)