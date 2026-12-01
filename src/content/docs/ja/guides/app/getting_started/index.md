---
title: アプリ クイックスタート
description: SenseCraft Seeedash アプリをインストールし、サインインし、BLE 経由で最初のデバイスを追加し、最初のコンテンツをデプロイします。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

SenseCraft Seeedash アプリ（v1.4.0）を使うと、スマートフォンから対応 ePaper デバイスを管理できます。このガイドでは、初回利用の流れを説明します。アプリのインストール、サインイン、Bluetooth Low Energy（BLE）経由でのデバイス追加、Wi-Fi への接続、最初のコンテンツのデプロイです。

:::note
アプリは **reTerminal E1001**、**reTerminal E1002**、**reTerminal E1003**、**reTerminal E1004**、**reTerminal Sticky** をサポートしています。デバイスはファームウェア **v2.0.0 以降**を実行している必要があります。
:::

<a id="download-and-install"></a>

## アプリをダウンロードしてインストール

SenseCraft Seeedash アプリを [SenseCraft App ページ](https://sensecraft.seeed.cc/hmi/tools/app) からダウンロードするか、App Store（iOS）または Google Play（Android）で **Seeedash** を検索します。

インストール後、アプリを開いてサインインへ進みます。

<a id="sign-in"></a>

## アカウントにサインイン

アプリは統一された SenseCraft アカウントシステムを使用します。ようこそ画面では、次のことができます：

- **Google**、**Apple**、**GitHub** で続行する。
- **Sign In** をタップして、既存のメールアカウントでサインインする。
- **Sign Up** をタップして、新しいアカウントを作成する。

続行する前に、**User Agreement** と **Privacy Policy** を読み、同意してください。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_1.png" alt="SenseCraft Seeedash アプリのサインイン画面" />

サインインすると、アプリは **Devices** ページを開きます。

<a id="add-your-first-device"></a>

## 最初のデバイスを追加

開始する前に、次の点を確認してください：

- スマートフォンの Bluetooth が有効になっており、アプリに Bluetooth の権限が付与されている。
- デバイスの電源が入っており、近くにある。
- デバイスがファームウェア v2.0.0 以降を実行している。

以下のスクリーンショットでは、**reTerminal Sticky** を例として使用しています。

1. **Devices** ページで **Connect Device** をタップし、**Scan device** を選択します。デバイスがまだ追加されていない場合、ページには **No Devices Connected** と表示されます。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_2.png" alt="Connect Device ボタンがある No Devices Connected 画面" />

2. アプリが **Searching for devices...** を開始します。リストからデバイスを選択します。各項目にはデバイス名と SN が表示されます。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_3.png" alt="アプリで近くのデバイスを検索している様子" />

3. アプリが **Connecting to device...** と表示し、デバイス画面を確認するよう求めます。

4. **Connected Successfully** と表示されたら、今すぐ Wi-Fi を設定する場合は **Connect Wi-Fi Network** を、後で設定する場合は **Skip Wi-Fi setup** を選択します。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_5.png" alt="Wi-Fi 設定オプションがある Connected Successfully 画面" />

5. リストから **2.4 GHz Wi-Fi** ネットワークを選択し、パスワードを入力して **Connect** をタップします。

    <img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_getting_started_4.png" alt="アプリの Wi-Fi ネットワークに参加ダイアログ" />

6. デバイスが接続されると、**Devices** ページに表示され、そのダッシュボードが開きます。

:::tip
**Skip Wi-Fi setup** を選択した場合、デバイスは Bluetooth で接続されたままになります。リモートコンテンツやファームウェア更新など一部のクラウド機能は、デバイスが Wi-Fi に接続された後にのみ動作します。
:::

### BLE プロビジョニングウィンドウを再度開く

デバイスで BLE プロビジョニングウィンドウを再度開くには、デバイスをスリープ解除し、**上下のページキーを同時に長押し**します。その後、アプリで **Device Settings > Wi-Fi Settings** を開きます。

<a id="deploy-your-first-content"></a>

## 最初のコンテンツをデプロイ

デバイスを接続した状態で、写真またはデザインをそのプレイリストに追加してデプロイします。プレイリストにコンテンツを追加しても、適用するまでデバイスは変わりません。

コンテンツの追加方法については [写真とデザイン](/ja/guides/app/photos_designs/) を、デバイスへの適用方法については [デバイスホームとプレイリスト](/ja/guides/app/device_home/) を参照してください。

<a id="app-update-notifications"></a>

## アプリの更新通知

アプリの新しいバージョンが利用可能になると、アプリが更新を促します。プロンプトに従って App Store または Google Play を開き、更新をインストールします。

<a id="whats-next"></a>

## 次のステップ

- [デバイスリストと互換性](/ja/guides/app/device_list/)
- [デバイスホームとプレイリスト](/ja/guides/app/device_home/)
- [写真とデザイン](/ja/guides/app/photos_designs/)
- [デバイス設定と Wi-Fi](/ja/guides/app/device_settings/)
- [デバイスの共有](/ja/guides/app/device_share/)