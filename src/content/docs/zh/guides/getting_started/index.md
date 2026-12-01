---
title: 快速开始
description: 一份实用指南，帮助您在 SenseCraft Seeedash 中更新固件、配网、管理设备并下发第一份内容。
last_update:
  date: 11/13/2026
  author: meilily
---

<a id="overview"></a>

本指南介绍 SenseCraft Seeedash 的核心首次使用流程，包括连接兼容设备、配对账户、更新固件、查看设备状态以及下发第一份内容。

如果您是第一次使用该平台，建议先阅读 [概览](/zh/overview/)，了解平台介绍、账户注册和功能详情。

:::tip
SenseCraft Seeedash 应用目前支持 **reTerminal E1001**、**reTerminal E1002**、**reTerminal E1003**、**reTerminal E1004** 和 **reTerminal Sticky**。要在应用中使用这些设备，固件需为 **v2.0.0 或更高版本**。其他兼容型号仍可使用 Web 功能。
:::

以下流程以 **reTerminal E1002** 为例，演示 SenseCraft Seeedash 的基本工作流。

如果您使用其他设备，也可以按照相同的通用流程操作。请访问 [支持的硬件](/zh/supported_hardware/) 查找对应设备页面，或通过下面的链接直接跳转到相应的 wiki 指南。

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
## 更新设备固件

:::tip
在配对设备之前，建议先将其更新到最新固件，以获得最佳兼容性、问题修复和功能支持。如果您使用的是 ePaper 驱动板而不是 reTerminal E100x 或套件，请务必在设置前刷入与屏幕匹配的固件。如果您计划使用 SenseCraft Seeedash 应用，请更新到 **v2.0.0 或更高版本**。

如果您的设备已经带有兼容固件，并且想先了解 [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) 平台，可以暂时跳过本节。
:::

开始前，请确保您已具备：

* 一根 **USB-C 数据线**，用于将设备连接到电脑（不是仅充电线）
* **稳定的网络连接**，用于下载固件文件
* **受支持的浏览器**，例如 Chrome 或 Edge（Firefox 和 Safari 不支持 Web Serial）
* **足够的设备电量**，以安全完成刷写过程
* 一个已注册且可访问平台的 [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) 账户

如果您使用的是 ePaper 驱动板，请先将屏幕的 FPC 排线连接到驱动板，并确认连接器卡扣已锁紧，然后再给驱动板上电。

### 步骤 1：通过 USB 连接设备
使用 USB-C 数据线将设备连接到电脑。同一根线既为驱动板供电，也用于传输固件。

### 步骤 2：选择设备和固件
1. 打开 [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) 并登录您的账户。
2. 在左侧边栏中进入 **Tools > Firmware Flasher**。
3. 在 **Device** 区域选择您的设备。如果您使用的是驱动板，请选择与硬件匹配的板卡条目。
4. 在 **Firmware** 区域选择设备对应的固件。如果您使用的是驱动板，请选择与已连接屏幕匹配的条目。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/1.png" style="width:600px;height:auto" alt="Firmware Flasher 中的设备和固件选择区域" />

### 步骤 3：刷写固件
1. 点击 **Flash**。
2. 在弹出的对话框中选择驱动板的串口。
3. 等待刷写完成。期间请勿断开设备或关闭浏览器标签页。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/2.png" style="width:600px;height:auto" alt="Firmware Flasher 中的串口选择对话框" />

:::tip
如果没有出现串口，请按下驱动板上的 **RESET** 按钮后重试。请确认 USB-C 线支持数据传输，而不仅仅是充电。
:::

:::tip
根据您的需求选择刷写模式：

**Standard Flash（关闭 Full Flash）**：保留现有 Wi-Fi 凭据、已下发的设计和图片。适合日常更新。

**Full Flash（开启 Full Flash）**：清除所有数据、设置和设计，将设备恢复到出厂状态。适合故障排查、恢复或彻底重置。

通常不需要使用 **Device Log** 面板中的 **Connect** 按钮。如果设备出现问题且难以排查，可以使用 **Connect** 查看设备输出和调试日志。将日志提供给 Seeed 支持团队，有助于更快定位问题。
:::

### 刷写完成后
等待设备自动重启，这可能需要一小段时间。

新设备重启后会进入配置模式，即使您使用了 **Standard Flash**，因为此时尚未保存 Wi-Fi 凭据。请重新连接 Wi-Fi，然后按照下一节的步骤再次将设备配对到 [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi)。

如果您对已配置的设备使用了 **Full Flash**，设备会恢复到出厂状态，也需要重新设置。如果您对已配置的设备使用了 **Standard Flash**，其 Wi-Fi 凭据、已下发的设计和图片会保留，设备将恢复正常运行。

例如，如果您使用的是 reTerminal E1002，**Full Flash** 后屏幕会显示如下内容：

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/3.png" style="width:600px;height:auto" alt="Full Flash 后的 reTerminal E1002 开机界面" />

---

<a id="connect-device"></a>
## 连接您的设备
### 步骤 1：进入配置模式并连接设备 Wi-Fi
默认情况下，新设备或执行 **Full Flash** 后的设备会在启动后自动进入配置模式。此时，请使用手机或电脑连接 ePaper 屏幕上显示的 Wi-Fi 热点。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/5.png" style="width:400px;height:auto" alt="设备屏幕上显示的配置 Wi-Fi 热点" />

### 步骤 2：打开配置页面并设置 Wi-Fi
在浏览器中访问 `http://192.168.4.1/`，然后选择本地 Wi-Fi 网络、输入密码并点击 **Connect**。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/6.png" style="width:700px;height:auto" alt="显示已保存网络和可用网络的 Wi-Fi 配置页面" />

### 步骤 3：获取配对码
设备连接成功后，屏幕上会自动显示 **6 位配对码**。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/4.png" style="width:600px;height:auto" alt="设备屏幕上显示的 6 位配对码" />

### 步骤 4：在 SenseCraft Seeedash 中添加设备
在 **Device** 页面点击 **+ Add NEW Device**。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/5.png" style="width:600px;height:auto" alt="带有 Add New Device 入口的 Device 页面" />

### 步骤 5：完成配对
输入自定义设备名称和 6 位配对码，然后点击 **Create**。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/8.png" style="width:600px;height:auto" alt="包含设备名称和配对码输入框的 Add New Device 对话框" />

---

<a id="device-information"></a>
## 管理您的设备
配对完成后，您可以在 **Device** 页面查看设备。顶部区域会显示您设置的设备名称，以及设备型号、支持的屏幕尺寸、颜色模式、MAC 地址或 SN、在线状态、电量、固件版本等信息。

例如，一台 E1002 设备可能显示自定义名称 `test`，型号 `reTerminal E1002`，屏幕尺寸 `7.3"`，颜色模式 `Full color`，SN 如 `1049****0040`，状态 `Offline`，电量 `0%`，固件版本 `1.1.2`。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_5.png" style="width:600px;height:auto" alt="显示型号、屏幕尺寸、颜色模式、SN、状态、电量和固件版本的设备卡片" />

点击设备卡片可打开详情页。在这里您可以查看和管理：

* **Low Power Mode**：启用或关闭省电行为。
* **Refresh Interval**：控制屏幕刷新频率。
* **Online Status**：查看设备当前是否在线。
* **Battery Status**：查看当前电量百分比。
* **Active Page**：查看当前显示的内容，并在播放列表的页面之间切换。
* **Content Management**：在设备详情页添加、移除、排序和下发内容。更改会先保存到您的工作区，只有下发后才会在设备上生效。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_6.png" style="width:600px;height:auto" alt="包含电源、刷新、电量和内容管理选项的设备详情页" />

---

<a id="quick-deployment"></a>
## 下发第一份内容
设备配对完成后，下发一份内容即可完成首次使用闭环。下面的示例使用社区模板；您也可以按照相同流程下发自己的照片或设计。

**Step 1.** 点击 **Home** 返回主页。

**Step 2.** 打开任意其他用户分享的模板，查看其详情。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/114.png" style="width:600px;height:auto" alt="已选中模板的社区模板库" />

**Step 3.** 在详情页右侧点击 **Add to My Page**，将模板添加到您的页面库。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/115.png" style="width:600px;height:auto" alt="带有 Add to My Page 按钮的模板详情页" />

**Step 4.** 在随后打开的页面中，点击右上角的 **Apply**，将模板下发到设备。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/116.png" style="width:600px;height:auto" alt="右上角带有 Apply 按钮的页面编辑器" />

**Step 5.** 等待内容下发到设备。

:::note
将内容保存到工作区不会改变设备显示的内容。只有执行下发后，内容才会出现在设备上。
:::

---

<a id="share-device"></a>
## 共享您的设备

设备共享可让另一个 SenseCraft Seeedash 账户访问您的设备，而无需转移所有权。设备共享与将设计发布到社区是两件不同的事。

要共享设备，请在 **Device** 页面右键点击设备并选择 **Share**。复制 6 位邀请码并发送给要邀请的人。完整流程和权限说明请参阅 [共享设备](/zh/guides/share_devices/)。

---

## 接下来呢
设备上线后，您可以继续体验平台的其余工作流：

* 探索 [工作区](/zh/guides/workspace/)，设计并下发您自己的页面。
* 使用 [SenseCraft Seeedash 应用](/zh/guides/app/getting_started/)，通过 BLE 添加设备、管理播放列表，并在手机上更新固件。
* 访问 [AI Gen](/zh/guides/ai_gen/)，借助 AI 创建内容。
* 查看 [支持的硬件](/zh/supported_hardware/)，了解更多兼容设备。