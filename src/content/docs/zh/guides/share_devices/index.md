---
title: 共享设备
description: 使用邀请码将 SenseCraft Seeedash 设备共享给另一个账户，并了解共享用户可以执行哪些操作。
last_update:
  date: 11/12/2026
---

<a id="overview"></a>

设备共享让 SenseCraft Seeedash 设备的所有者邀请另一个账户查看设备并应用其自己的页面。设备仍保留在所有者的账户下；共享不会转移所有权。

<a id="before-you-start"></a>

## 开始之前

- 您必须是设备所有者。
- 您想邀请的人需要拥有 SenseCraft Seeedash 账户。
- 每台设备最多支持 **8 位共享成员**，不包括所有者。
- 邀请码为 **6 位数字**，约 **24 小时**后过期。

<a id="share-a-device"></a>

## 共享设备

1. 打开 **Device** 页面。
2. 右键点击要共享的设备，然后选择 **Share**。

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/6.png" style="width:600px;height:auto" alt="设备上带有 Share 选项的右键菜单" />

3. 在 **Device Sharing** 对话框中，复制 **Invite Code**。

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/7.png" style="width:600px;height:auto" alt="带有邀请码和 People with Access 列表的 Device Sharing 对话框" />

4. 将邀请码发送给您想邀请的人。

对话框会显示邀请码的有效期，例如 `Expires in 23h 27m`。点击邀请码旁的刷新图标可生成新的邀请码。

**People with Access** 区域列出所有者和当前成员，最多 8 位共享成员。

<a id="join-a-shared-device"></a>

## 加入共享设备

1. 在 **Device** 页面，点击 **+ Add New Device**。
2. 选择 **Join Shared Device**。
3. 输入 6 位邀请码。
4. 点击 **Join**。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/8.png" style="width:600px;height:auto" alt="带有 Join Shared Device 选项的 Add New Device 对话框" />

共享设备随后会出现在您的设备列表中。

<a id="what-shared-users-can-do"></a>

## 共享用户可以执行的操作

共享用户可以：

- 查看设备及其当前内容。
- 使用 **+** 卡片添加新页面。
- 使用 **Apply** 将自己的页面应用到设备。

共享用户无法更改其他成员已应用的页面。当他们打开此类页面时，横幅会提示：

> 此页面由其他成员应用。只有该成员或设备所有者可以更改它。

设备所有者可以更改所有页面。

<a id="manage-and-revoke-sharing"></a>

## 管理与撤销共享

要查看谁拥有访问权限，请右键点击设备并选择 **Share**。**People with Access** 区域会列出所有者和当前成员。

要撤销访问权限，请从 **People with Access** 中移除该成员。

<a id="notes-and-limitations"></a>

## 说明与限制

- 共享不会转移所有权。设备仍保留在所有者的账户下。
- 邀请码约 24 小时后过期。如果过期，请生成新的邀请码。
- 每台设备最多可有 8 位共享成员，不包括所有者。
- 共享用户可以添加并应用自己的页面，但不能更改其他成员已应用的页面。
- 只有应用页面的成员或设备所有者可以更改该页面。