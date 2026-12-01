---
title: デバイスの共有
description: 招待コードを使って SenseCraft Seeedash デバイスを別のアカウントと共有し、共有ユーザーができることを理解します。
last_update:
  date: 11/12/2026
---

<a id="overview"></a>

デバイスの共有では、SenseCraft Seeedash デバイスの所有者が別のアカウントを招待して、デバイスを表示し、独自のページを適用できるようにします。デバイスは所有者のアカウントに残り、共有によって所有権は移転しません。

<a id="before-you-start"></a>

## 開始する前に

- デバイスの所有者である必要があります。
- 招待する相手には SenseCraft Seeedash アカウントが必要です。
- 各デバイスは、所有者に加えて最大 **8 人の共有メンバー**をサポートします。
- 招待コードは **6 桁**で、約 **24 時間**後に期限切れになります。

<a id="share-a-device"></a>

## デバイスを共有

1. **Device** ページを開きます。
2. 共有したいデバイスを右クリックし、**Share** を選択します。

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/6.png" style="width:600px;height:auto" alt="共有オプションがあるデバイスの右クリックメニュー" />

3. **Device Sharing** ダイアログで、**Invite Code** をコピーします。

    <img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/7.png" style="width:600px;height:auto" alt="招待コードと People with Access リストがある Device Sharing ダイアログ" />

4. 招待したい相手にコードを送信します。

ダイアログには、コードが有効な残り時間が表示されます。たとえば `Expires in 23h 27m` です。コードの横にある更新アイコンをクリックすると、新しいコードを生成できます。

**People with Access** セクションには、所有者と現在のメンバー（最大 8 人の共有メンバー）が一覧表示されます。

<a id="join-a-shared-device"></a>

## 共有デバイスに参加

1. **Device** ページで **+ Add New Device** をクリックします。
2. **Join Shared Device** を選択します。
3. 6 桁の招待コードを入力します。
4. **Join** をクリックします。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/8.png" style="width:600px;height:auto" alt="Join Shared Device オプションがある Add New Device ダイアログ" />

共有デバイスがデバイスリストに表示されます。

<a id="what-shared-users-can-do"></a>

## 共有ユーザーができること

共有ユーザーは次のことができます：

- デバイスとその現在のコンテンツを表示する。
- **+** カードで新しいページを追加する。
- **Apply** で自分のページをデバイスに適用する。

共有ユーザーは、別のメンバーが適用したページを変更できません。そのようなページを開くと、バナーに次のように表示されます：

> このページは別のメンバーによって適用されました。変更できるのは、そのメンバーまたはデバイスの所有者のみです。

デバイスの所有者はすべてのページを変更できます。

<a id="manage-and-revoke-sharing"></a>

## 共有の管理と解除

アクセス権を持つユーザーを確認するには、デバイスを右クリックして **Share** を選択します。**People with Access** セクションには、所有者と現在のメンバーが一覧表示されます。

アクセスを取り消すには、**People with Access** からメンバーを削除します。

<a id="notes-and-limitations"></a>

## 注意事項と制限

- 共有によって所有権は移転しません。デバイスは所有者のアカウントに残ります。
- 招待コードは約 24 時間後に期限切れになります。期限切れになった場合は新しいコードを生成してください。
- 各デバイスは、所有者に加えて最大 8 人の共有メンバーを持つことができます。
- 共有ユーザーは自分のページを追加して適用できますが、別のメンバーが適用したページは変更できません。
- ページを適用したメンバー本人またはデバイスの所有者のみが、そのページを変更できます。