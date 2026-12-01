---
title: デバイスの共有
description: アプリから SenseCraft Seeedash デバイスを他のユーザーと共有します。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

デバイスの共有では、デバイスの所有者が所有権を移転せずに、別の SenseCraft ユーザーにデバイスへのアクセスを許可できます。所有者が 6 桁の共有コードを生成し、他のユーザーがそれをアプリに入力して、自分のデバイスリストにデバイスを追加します。

共有コードは **24 時間**後に期限切れになります。期限切れになったら、デバイスの共有ページを再度開いて新しいコードを取得してください。

<a id="share-a-device"></a>

## デバイスを共有

1. デバイスのダッシュボードを開き、**Device Settings > Device Sharing** に移動します。
2. **Device Sharing** ページには、たとえば **628 419** のような 6 桁のコードが表示されます。
3. **Copy** をタップしてコードをコピーします。
4. デバイスを共有したい相手にコードを送信します。

コードは 24 時間で期限切れになります。**People with access** セクションには、所有者と共有メンバーを含む、デバイスにアクセスできる全員が一覧表示されます。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_share_1.png" alt="6 桁の共有コードがあるデバイス共有画面" />

<a id="join-a-shared-device"></a>

## 共有デバイスに参加

1. **Devices** ページで **Connect Device** をタップし、**Add shared device** を選択します。
2. 受け取った 6 桁のコードを入力します。
3. **Add device** をタップします。

共有デバイスがデバイスリストに表示されます。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_share_2.png" alt="アプリの共有コード入力画面" />

<a id="view-shared-devices"></a>

## 共有デバイスを表示

共有デバイスは、自分のデバイスと同じデバイスリストに表示されます。1 つを開くと、その現在のコンテンツとプレイリストを確認でき、写真やデザインを追加できます。

共有メンバーは自分のコンテンツを追加して適用できますが、別のメンバーが適用したコンテンツを変更することはできません。デバイス設定と共有は所有者が管理します。

<a id="remove-sharing"></a>

## 共有を解除

所有者はいつでもアクセスを取り消せます：

1. **Device Settings > Device Sharing** を開きます。
2. **People with access** で、削除したいメンバーを見つけます。
3. メンバーの横にあるゴミ箱アイコンをタップします。

アクセスは即座に取り消され、デバイスはそのメンバーのデバイスリストから消えます。デバイスは所有者のアカウントに残ります。

:::tip
代わりに Web プラットフォームからデバイスを共有するには、[デバイスの共有](/ja/guides/share_devices/) を参照してください。
:::

<a id="whats-next"></a>

## 次のステップ

- [デバイス設定と Wi-Fi](/ja/guides/app/device_settings/)
- [写真とデザイン](/ja/guides/app/photos_designs/)
- [アプリガイドの概要](/ja/guides/app/)