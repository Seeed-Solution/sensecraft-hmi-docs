---
title: 写真とデザイン
description: SenseCraft Seeedash アプリでデバイスのプレイリストに写真とデザインを追加します。
last_update:
  date: 11/13/2026
---

<a id="overview"></a>

アプリは各デバイスについて、**写真**と**デザイン**という 2 種類のコンテンツを管理します。どちらもデバイスごとに整理され、そのプレイリストに追加されます。コンテンツは **Apply** をタップした後にのみデバイスに反映されます。

<a id="photos"></a>

## 写真

**Photo** ページには、デバイスで利用可能な写真が一覧表示されます。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_1.png" alt="現在表示中の写真がマークされたアプリのフォトアルバム" />

### フォトアルバム

アルバムには、このデバイス用に追加された写真が表示されます。デバイスに現在表示されている写真には **Showing** とマークされます。

アルバムが空の場合、アプリは **Album is Empty** と **Add photo** ボタンを表示します。

### 写真を追加

**Add photo** または **+** ボタンをタップして、スマートフォンから写真を追加します。写真を選択すると、このデバイスのアルバムに追加されます。

### 写真を編集

アルバム内の写真をタップすると **Edit Photo** が開きます。次のいずれかを選択できます：

- **Landscape (800×480)**
- **Portrait (480×800)**

**Apply & Set as Showing** をタップして向きを保存し、その写真をデバイスに現在表示されているコンテンツとして設定します。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_photos_2.png" alt="横向きと縦向きのオプションがある Edit Photo 画面" />

### 写真を削除

アルバム内で 1 つ以上の写真を選択し、**Delete Selected** をタップします。選択した写真の数がボタンに表示されます。

<a id="designs"></a>

## デザイン

**Canvas** ページには、デバイスで利用可能なデザインが一覧表示されます。Web ワークスペースで作成したデザインもここに表示されます。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_1.png" alt="Web Only バッジ付きのキャンバスデザインリスト" />

### デザインを作成

**New Canvas** をタップして、このデバイス用のデザインを作成します。デザインがまだ存在しない場合、ページには **No canvases created** と表示されます。

### Web が必要なデザイン

一部のデザインは、Web でのみ編集できるコンポーネントを使用しています。これらのデザインには **Web Only** バッジが表示されます。タップすると、そのデザインをアプリでプレビューまたはデプロイできないことを説明する通知が開きます。代わりに SenseCraft Seeedash Web ワークスペースで開いてください。

### デザインを編集

デザインをタップすると **Canvas Editor** が開きます。エディターから次のことができます：

- **Preview** をタップしてレイアウトを確認する。
- **Deploy** をタップしてデザインをデバイスに送信する。
- **Add Layers** を使ってテキストと写真を追加する。
- **Properties** を使って選択したレイヤーを調整する。

<img class="app-screenshot" loading="lazy" decoding="async" src="https://files.seeedstudio.com/wiki/hmi/img/app/hmi_app_designs_2.png" alt="Preview と Deploy アクションがあるアプリの Canvas Editor" />

<a id="deploy-to-the-device"></a>

## デバイスに適用

コンテンツの追加や編集は、すぐにはデバイスに反映されません。Photo ページまたは Canvas ページの右上にある **Apply** をタップして、変更をデバイスに送信します。

生成されたプレイリストを管理し、現在表示されている内容を確認するには、[デバイスホームとプレイリスト](/ja/guides/app/device_home/) を参照してください。

<a id="whats-next"></a>

## 次のステップ

- [デバイスホームとプレイリスト](/ja/guides/app/device_home/)
- [デバイス設定と Wi-Fi](/ja/guides/app/device_settings/)
- [アプリガイドの概要](/ja/guides/app/)