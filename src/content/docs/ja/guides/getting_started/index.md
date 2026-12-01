---
title: はじめに
description: SenseCraft Seeedash で最初のデバイスをペアリングし、ファームウェアを更新し、デバイス状態を確認し、最初のコンテンツをデプロイするための実践ガイド。
last_update:
  date: 11/13/2026
  author: meilily
---

<a id="overview"></a>

このガイドでは、[SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) の初回利用における主要な流れとして、対応デバイスの接続、アカウントとのペアリング、ファームウェアの更新、デバイス状態の確認、最初のコンテンツのデプロイを順に説明します。

プラットフォームを初めて利用する場合は、まず [概要](/ja/overview/) を読んで、プラットフォームの紹介、アカウント登録、機能の詳細を確認することをおすすめします。

:::tip
SenseCraft Seeedash アプリは現在 **reTerminal E1001**、**reTerminal E1002**、**reTerminal E1003**、**reTerminal E1004**、**reTerminal Sticky** に対応しています。これらのデバイスでアプリを使用するには、ファームウェアが **v2.0.0 以降** である必要があります。その他の対応モデルでは、引き続き Web 機能をご利用いただけます。
:::

以下では、**reTerminal E1002** を例に、[SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) の基本的なワークフローを説明します。

別のデバイスを使用している場合も、同じ一般的な流れで進められます。[対応ハードウェア](/ja/supported_hardware/) で該当するデバイスのページを確認するか、以下のリンクから対応する wiki ガイドへ直接移動してください。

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
## デバイスのファームウェアを更新する

:::tip
デバイスをペアリングする前に、最新のファームウェアへ更新することをおすすめします。これにより、互換性、不具合修正、機能サポートを最適な状態で利用できます。reTerminal E100x やキットではなく ePaper ドライバーボードを使用している場合は、セットアップ前に画面に合ったファームウェアを書き込んでください。SenseCraft Seeedash アプリを使用する予定の場合は、**v2.0.0 以降** に更新してください。

互換性のあるファームウェアが既にインストールされたデバイスを使用していて、まず [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) プラットフォームを試したい場合は、ここではこのセクションをスキップしても構いません。
:::

開始前に、以下を準備してください。
* **USB-C データケーブル**：デバイスをコンピューターに接続するため（充電専用ケーブルは不可）
* **安定したインターネット接続**：ファームウェアファイルをダウンロードするため
* **対応ブラウザー**：Chrome や Edge など（Firefox と Safari では Web Serial を利用できません）
* **十分なデバイス電源**：書き込み処理を安全に完了するため
* プラットフォームにアクセスできる、登録済みの [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) アカウント

ePaper ドライバーボードを使用する場合は、画面の FPC ケーブルをボードに接続し、ボードの電源を入れる前にコネクターのラッチがロックされていることを確認してください。

### ステップ 1：USB でデバイスを接続する
USB-C データケーブルでデバイスをコンピューターに接続します。同じケーブルでボードへの給電とファームウェアの転送を行います。

### ステップ 2：デバイスとファームウェアを選択する
1. [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) を開き、アカウントにサインインします。
2. 左側のサイドバーで **Tools > Firmware Flasher** に移動します。
3. **Device** セクションでデバイスを選択します。ドライバーボードを使用している場合は、ハードウェアに合ったボードの項目を選択します。
4. **Firmware** セクションでデバイス用のファームウェアを選択します。ドライバーボードを使用している場合は、接続している画面に合った項目を選択します。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/1.png" style="width:600px;height:auto" alt="デバイスとファームウェアの選択セクションがある Firmware Flasher" />

### ステップ 3：ファームウェアを書き込む
1. **Flash** をクリックします。
2. ダイアログでボードのシリアルポートを選択します。
3. 書き込みが完了するまで待ちます。デバイスを取り外したり、ブラウザーのタブを閉じたりしないでください。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/2.png" style="width:600px;height:auto" alt="Firmware Flasher のシリアルポート選択ダイアログ" />

:::tip
シリアルポートが表示されない場合は、ボードの **RESET** ボタンを押して再試行してください。USB-C ケーブルが充電だけでなくデータ転送に対応していることを確認してください。
:::

:::tip
用途に応じて書き込みモードを選択してください。

**Standard Flash（Full Flash オフ）**：既存の Wi-Fi 認証情報、適用済みのデザイン、画像を保持します。通常の更新に推奨されます。

**Full Flash（Full Flash オン）**：すべてのデータ、設定、デザインを消去し、デバイスを工場出荷状態に戻します。トラブルシューティング、リカバリー、完全なリセットに推奨されます。

通常、**Device Log** パネルの **Connect** ボタンを使用する必要はありません。原因の特定が難しい問題が発生した場合は、**Connect** を使用してデバイスの出力をストリーミングし、デバッグログを確認してください。そのログを Seeed サポートと共有すると、問題をより効率的に解決できます。
:::

### 書き込み後
デバイスが自動的に再起動するまで待ちます。これには少し時間がかかる場合があります。

新しいデバイスは、**Standard Flash** を使用した場合でも、Wi-Fi 認証情報がまだ保存されていないため、再起動後に設定モードに入ります。Wi-Fi に再接続し、次のセクションの手順に従って [SenseCraft Seeedash](https://sensecraft.seeed.cc/hmi) と再度ペアリングしてください。

設定済みのデバイスで **Full Flash** を使用した場合は、工場出荷状態に戻るため、再度セットアップが必要です。設定済みのデバイスで **Standard Flash** を使用した場合は、Wi-Fi 認証情報、適用済みのデザイン、画像が保持され、デバイスは通常動作を再開します。

たとえば、reTerminal E1002 を使用している場合、**Full Flash** 後の画面は次のようになります。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/3.png" style="width:600px;height:auto" alt="アプリと Web セットアップの選択肢がある reTerminal E1002 の起動画面" />

---

<a id="connect-device"></a>
## デバイスを接続する
### ステップ 1：設定モードに入り、デバイス Wi-Fi に接続する
新しいデバイス、または **Full Flash** 後のデバイスは、通常、起動後に自動で設定モードに入ります。このモードでは、スマートフォンまたはコンピューターを使って、ePaper 画面に表示される Wi-Fi ホットスポットに接続してください。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/5.png" style="width:400px;height:auto" alt="設定用 Wi-Fi ホットスポットが表示されたデバイス画面" />

### ステップ 2：設定ページを開き、Wi-Fi を設定する
ブラウザーで `http://192.168.4.1/` にアクセスします。次に、ローカルの Wi-Fi ネットワークを選択し、パスワードを入力して **Connect** をクリックします。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/6.png" style="width:700px;height:auto" alt="保存済みネットワークと利用可能なネットワークを表示する Wi-Fi 設定ページ" />

### ステップ 3：ペアリングコードを取得する
デバイスが正常に接続されると、画面に **6 桁のペアリングコード** が自動的に表示されます。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/4.png" style="width:600px;height:auto" alt="デバイスに表示された 6 桁のペアリングコード" />

### ステップ 4：SenseCraft Seeedash でデバイスを追加する
**Device** ページで **+ Add NEW Device** をクリックします。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/web/5.png" style="width:600px;height:auto" alt="Add New Device のオプションがある Device ページ" />

### ステップ 5：ペアリングを完了する
任意のデバイス名と 6 桁のペアリングコードを入力し、**Create** をクリックします。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/reterminal_e10xx/img/8.png" style="width:600px;height:auto" alt="デバイス名とペアリングコードの入力欄がある Add New Device ダイアログ" />

---

<a id="device-information"></a>
## デバイスを管理する
ペアリング後、**Device** ページでデバイスを確認できます。上部セクションには設定したデバイス名が表示され、続いてデバイスモデル、対応画面サイズ、カラーモード、MAC アドレスまたは SN 番号、オンライン状態、バッテリー残量、ファームウェアバージョンなどの詳細が表示されます。

たとえば、E1002 デバイスでは、`test` などのカスタム名、モデル `reTerminal E1002`、対応画面サイズ `7.3"`、カラーモード `Full color`、`1049****0040` などの SN 番号、`Offline` 状態、`0%` のバッテリー、ファームウェアバージョン `1.1.2` が表示される場合があります。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_5.png" style="width:600px;height:auto" alt="モデル、画面サイズ、カラーモード、SN、状態、バッテリー、ファームウェアバージョンを表示するデバイスカード" />

デバイスカードをクリックすると詳細ビューが開きます。そこでは以下を確認・管理できます。
* **Low Power Mode**：省電力動作を有効または無効にします。
* **Refresh Interval**：画面の更新頻度を制御します。
* **Online Status**：デバイスが現在接続されているかどうかを確認します。
* **Battery Status**：現在のバッテリー残量を監視します。
* **Active Page**：現在表示されているコンテンツを確認し、プレイリスト内のページを切り替えます。
* **Content Management**：デバイス詳細ページでコンテンツの追加、削除、並べ替え、デプロイを行います。変更はまず Workspace に保存され、デプロイ後にのみデバイスへ反映されます。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/hmi_getting_started_6.png" style="width:600px;height:auto" alt="電源、更新、バッテリー、コンテンツ管理のコントロールがあるデバイス詳細ページ" />

---

<a id="quick-deployment"></a>
## 最初のコンテンツをデプロイする
デバイスのペアリングが完了したら、1 つのコンテンツをデプロイして初回利用の一連の流れを完了しましょう。以下の例ではコミュニティテンプレートを使用します。自分の写真やデザインでも同じ流れで進められます。

**ステップ 1.** **Home** をクリックしてメインページに戻ります。

**ステップ 2.** 他のユーザーが共有した任意のテンプレートを開き、詳細を確認します。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/114.png" style="width:600px;height:auto" alt="テンプレートが選択されたコミュニティテンプレートギャラリー" />

**ステップ 3.** 詳細ページの右側で **Add to My Page** をクリックし、テンプレートをページライブラリに追加します。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/115.png" style="width:600px;height:auto" alt="Add to My Page ボタンがあるテンプレート詳細ページ" />

**ステップ 4.** 次に開いたページで、右上の **Apply** をクリックしてテンプレートをデバイスに送信します。

<img class="doc-screenshot" src="https://files.seeedstudio.com/wiki/hmi/img/116.png" style="width:600px;height:auto" alt="右上に Apply ボタンがあるページエディター" />

**ステップ 5.** コンテンツがデバイスに届くまで、しばらく待ちます。

:::note
コンテンツを Workspace に保存しても、デバイスの表示は変わりません。コンテンツをデプロイしたときだけ、デバイスに表示されます。
:::

---
<a id="share-device"></a>
## デバイスを共有する

デバイス共有では、所有権を移転せずに、別の SenseCraft Seeedash アカウントへデバイスへのアクセス権を付与できます。デバイスの共有は、デザインをコミュニティへ公開することとは別の機能です。

デバイスを共有するには、**Device** ページでデバイスを右クリックし、**Share** を選択します。6 桁の招待コードをコピーして、招待したい相手に送信します。詳しい流れと権限については、[デバイスの共有](/ja/guides/share_devices/) を参照してください。

---
## 次にすること
デバイスがオンラインになったら、プラットフォームの残りのワークフローを続けられます。

* [Workspace](/ja/guides/workspace/) で独自のページを設計・デプロイする。
* [SenseCraft Seeedash アプリ](/ja/guides/app/getting_started/) を使って、BLE 経由でデバイスを追加し、プレイリストを管理し、スマートフォンからファームウェアを更新する。
* [AI Gen](/ja/guides/ai_gen/) にアクセスして、AI の支援でコンテンツを作成する。
* [対応ハードウェア](/ja/supported_hardware/) で、より多くの対応デバイスを確認する。