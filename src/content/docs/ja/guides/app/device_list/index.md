---
title: デバイスリストと互換性
description: SenseCraft Seeedash アプリのデバイスリスト、対応モデル、互換性要件を理解します。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

**Devices** ページはアプリのホーム画面です。SenseCraft アカウント配下のすべてのデバイスが表示され、デバイスの追加、表示、管理を始める出発点となります。

<a id="device-list"></a>

## デバイスリスト

デバイスがまだ追加されていない場合、ページには **Connect Device** ボタンとともに **No Devices Connected** と表示されます。**Documentation** カードからは、ユーザーマニュアルと FAQ へリンクします。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_device_list_1.png" alt="Connect Device ボタンがある空のデバイスリスト" />

接続された各デバイスについて、リストには次の項目が表示されます：

- デバイス名
- **Online** などの接続状態
- バッテリー残量

デバイスをタップすると、そのダッシュボードが開きます。そこから、プレイリスト、写真、デザイン、設定を管理できます。

<a id="compatibility-requirements"></a>

## 互換性要件

アプリ（v1.4.0）は以下をサポートしています：

- **reTerminal E1001**
- **reTerminal E1002**
- **reTerminal E1003**
- **reTerminal E1004**
- **reTerminal Sticky**

その他の対応モデルは、引き続き [SenseCraft Seeedash Web プラットフォーム](https://sensecraft.seeed.cc/hmi) から管理できます。これらのモデルは、このリリースのアプリではサポートされていません。

<a id="minimum-firmware-version"></a>

## 最小ファームウェアバージョン

デバイスはファームウェア **v2.0.0 以降**を実行している必要があります。

デバイスが古いファームウェアバージョンを実行している場合は、SenseCraft Seeedash Web プラットフォームから有線接続で更新してください。更新後、デバイスはアプリの全機能を利用できます。

<a id="troubleshooting"></a>

## トラブルシューティング

- **Bluetooth がオフ** — Bluetooth を有効にし、アプリに権限を付与してください。
- **デバイスが見つからない** — デバイスの電源が入っており、近くにあることを確認してください。再接続の場合、デバイスをスリープ解除し、上下のページキーを同時に長押しして BLE ウィンドウを開きます。
- **ファームウェアが古すぎる** — Web プラットフォーム経由でデバイスを v2.0.0 以降に更新してください。
- **デバイスが別のアカウントに属している** — 正しいアカウントでサインインするか、再度追加する前にデバイスのバインドを解除してください。

<a id="whats-next"></a>

## 次のステップ

- [アプリ クイックスタート](/ja/guides/app/getting_started/)
- [デバイスホームとプレイリスト](/ja/guides/app/device_home/)
- [デバイス設定と Wi-Fi](/ja/guides/app/device_settings/)