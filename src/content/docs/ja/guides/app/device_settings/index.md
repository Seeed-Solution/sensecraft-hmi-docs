---
title: デバイス設定と Wi-Fi
description: Wi-Fi、省電力、ファームウェア更新、デバイスの削除など、アプリから SenseCraft Seeedash デバイスを設定します。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

デバイス設定では、デバイス情報の確認、デバイス名の変更、デバイスの共有、電源と更新動作の設定、Wi-Fi の切り替え、ファームウェアの更新、アカウントからのデバイスの削除を行えます。

デバイスのダッシュボードからデバイス設定を開きます。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_1.png" alt="アプリのデバイス設定画面" />

<a id="device-information"></a>

## デバイス情報

設定ページには次の項目が表示されます：

- **Device Name**
- **SN**
- **MAC Address**
- **Device Status**
- **Model**
- **Firmware Version**

<a id="rename-your-device"></a>

## デバイスの名前を変更

**Device Name** をタップし、新しい名前を入力して保存します。新しい名前はデバイスリストとデバイスのダッシュボードに表示されます。

<a id="device-sharing"></a>

## デバイスの共有

**Device Sharing** をタップして、6 桁の共有コードでこのデバイスへのアクセスを別のユーザーに招待します。完全な流れについては [デバイスの共有](/ja/guides/app/device_share/) を参照してください。

<a id="buzzer-and-battery-saver"></a>

## ブザーミュートとバッテリーセーバー

- **Buzzer Mute** — デバイスのブザーをオフにします。このオプションはブザーを搭載したモデルにのみ表示されます。
- **Battery Saver** — 消費電力を削減します。有効にすると、デバイスの更新頻度が低くなる場合があります。

<a id="refresh-interval"></a>

## 更新間隔

**Refresh Interval** オプションは reTerminal E1001～E1004 で表示され、**Battery Saver** が有効な場合にも表示されます。タップして、デバイスがコンテンツを更新する頻度を選択します：

- **5m**
- **30min**
- **1h**
- **1day**

短い間隔ほどコンテンツはより最新に保たれますが、より多くの電力を消費します。

<a id="wi-fi-settings"></a>

## Wi-Fi 設定

**Wi-Fi** 行には、デバイスが現在接続しているネットワークが表示されます。タップすると Wi-Fi 設定が開き、**Current Networks** と **Other Networks** が一覧表示されます。

デバイスを別のネットワークに切り替えるには：

1. アプリで **Device Settings > Wi-Fi** を開きます。
2. デバイスをスリープ解除し、**上下のページキーを同時に長押し**して BLE ウィンドウを開きます。
3. **Other Networks** から新しいネットワークを選択し、パスワードを入力して確認します。
4. **Successfully connected!** と表示されるまで待ちます。

:::note
プロビジョニング中は、デバイスが Bluetooth の範囲内にある必要があります。パスワードが正しくない場合、またはネットワークが利用できない場合、デバイスは現在のネットワークにとどまります。
:::

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_2.png" alt="現在のネットワークとその他のネットワークを一覧表示する Wi-Fi 設定画面" />

<a id="firmware-update-ota"></a>

## ファームウェア更新（OTA）

**Firmware Version** 行には、デバイスに現在インストールされているファームウェアが表示されます。

新しいファームウェアバージョンが利用可能になると、アプリは新しいバージョン番号とともに更新プロンプトを表示します。**Update Now** をタップして **Firmware Update** ページを開くか、**Later** をタップして後回しにします。

Firmware Update ページには次の項目が表示されます：

- 新しいファームウェアバージョン
- 更新に含まれる **New Features**
- バッテリー残量（30% 以上である必要があります）とデバイスの接続状態を含む **System Check** の結果

**Download Update Now** をタップして更新を開始します。更新のダウンロード中は、デバイスを近くに置き、Bluetooth で接続したままにしてください。ページにはダウンロードの進行状況と残り時間の目安が表示されます。

更新が完了すると、アプリは **Update Successful** と表示します。**Back to Device** をタップしてデバイスのダッシュボードに戻ります。更新に失敗した場合は、**Retry** または **Dismiss** をタップします。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_3.png" alt="新機能とシステムチェックを表示するファームウェア更新画面" />

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_settings_4.png" alt="アプリでのファームウェアダウンロードの進行状況" />

<a id="delete-device"></a>

## デバイスの削除

設定ページの下部にある **Delete Device** をタップします。デバイスを削除する前に、アプリが確認を求めます。

確認後、デバイスはアカウントから削除され、**Devices** ページから消えます。後で再度追加できます。

<a id="whats-next"></a>

## 次のステップ

- [デバイスの共有](/ja/guides/app/device_share/)
- [写真とデザイン](/ja/guides/app/photos_designs/)
- [アプリガイドの概要](/ja/guides/app/)