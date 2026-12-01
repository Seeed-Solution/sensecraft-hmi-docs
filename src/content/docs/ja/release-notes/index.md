---
title: リリースノート
description: SenseCraft Seeedash プラットフォームの更新履歴とバージョン履歴
last_update:
  date: 18/11/2026
  author: meilily
---

<a id="latest-update"></a>

---
## SenseCraft Seeedash Web v1.7.0 リリースノート
リリース日：2026.11.18

今回のリリースでは、テンプレートの再利用体験を全面的にアップグレードし、テンプレートコミュニティのソーシャル機能を強化し、Workspace のショートカットを追加し、AI 連携をより自然にしました。これにより、ダッシュボードの作成がこれまで以上に速く、快適になります。

### 🚀新機能
#### 01 ワンクリックテンプレート設定 — 手軽に再利用
テンプレートのデータを独自の API やデータソースに置き換えやすくするため、すべてのデータウィジェットテンプレートの体験をアップグレードしました。
- **対象ウィジェット**：Date/Time、Calendar、Day Counter、Clock、Weather、Device Sensors、Google Calendar、Todoist、Stock、CoinMarketCap、HTML、および Data セクションのすべてのウィジェット。
- **使用方法**："Add to my page" をクリックすると、クイック設定プロンプトが表示され、すべてのデータウィジェットを 1 か所で設定できます。Designer の Inspector パネルを行き来する必要はもうありません。
- たとえば、シンガポールの天気、日付、暗号資産の統計を表示する公開済みテンプレートは、設定ページで都市やタイムゾーンを切り替え、独自の暗号資産データ API を接続できます。すべて 1 回で完了します。

#### 02 テンプレートコミュニティの刷新
- **テンプレート詳細ページのコメント**：テンプレートの説明の下に新しいコメントセクションが追加され、過去のコメントを閲覧したり、気に入ったテンプレートへの感想を共有したりできます。
- **ソーシャル共有の強化**：テンプレート詳細ページで、いいねや共有などのソーシャル機能が目立つようになりました。お気に入りのテンプレートを Facebook、Reddit、Twitter、Pinterest、Threads、BlueSky へ共有したり、ワンクリックでリンクをコピーしたりできます。
- **ホームのテンプレートカードの改善**：デフォルトのテンプレートカバーがモックアップ表示になり、プレビューがより直感的になりました。ユーザーがアップロードしたカバーはそのまま表示されます。
カードの情報は簡素化され、テンプレート名、作成者、いいね数、ダウンロード数のみを表示するようになり、閲覧がよりすっきりしました。

#### 03 ユーザーセンターのアップグレード
プロフィールページにいくつかの新しいソーシャル機能が追加されました。
- **@User ID**：個人プロフィールにユーザー ID を表示し、他のユーザーをメンションしやすくしました。
- **フォロー中 / フォロワーリスト**：フォローしているユーザーとフォローされているユーザーを表示し、データカードやテンプレートのショーケースも確認できます。
- **ダイレクトメッセージボタン**：プロフィールページから作成者へ直接メッセージを送信できます。
- **メッセージセンター**：アバターの上に新しい通知ハブを追加し、受信したコメントとダイレクトメッセージを 1 か所にまとめました。

#### 04 Workspace のショートカット
My Designs / My Photos / My Playlists ページに、より高速な一括操作を導入しました。
- クリック＆ドラッグで 1 つまたは複数の項目を選択
- 右クリックでクイックアクションメニューを表示：Duplicate / Apply to Device / Share / Publish / Download JSON / Delete
- 作品の管理が大幅に効率化されました。

#### 05 よりスマートで自然な AI 連携
- **画像生成のアップグレード**：電子ペーパーディスプレイ向けに、10 種類のプリセット画像スタイル（E-ink、Flat、Pixel、Ink Wash、Line Art、Woodcut、Sketch など）を提供し、ニーズに合った画像を生成できるようになりました。
- **レイアウト生成の改善**：3 つの新しいクイックスタートプロンプトにより、レイアウト生成を試しやすくなり、精度も向上しました。
- **Designer への AI の直接統合**：上部ツールバーの AI Canvas Layout による自由な AI 微調整 — 複数のウィジェットの整列、フォントサイズの一括統一などが可能です。
Image Widget の AI Image Generation：ローカルアップロード、URL インポート、プリセットアイコンに加えて、LLM で画像を直接生成し、デザインに埋め込めるようになりました。

### 📝 その他の改善
- 全体的なパフォーマンスと安定性の向上
- [SenseCraft Seeedash Open Roadmap](https://docs.google.com/document/d/18xcOUtQjN6NweaFFQ7ZZEqQ3Hoaqs0XX7PX74HbDv4s/edit?usp=sharing) で言及されたさまざまな不具合を修正しました。

💚 V1.7.0 の内容は以上です — ぜひお試しください！ いつもどおり、[Discord チャンネル](https://discord.com/invite/Jj2CBXCjtf) でのフィードバックをお待ちしています。また、[SenseCraft Seeedash Open Roadmap](https://docs.google.com/document/d/18xcOUtQjN6NweaFFQ7ZZEqQ3Hoaqs0XX7PX74HbDv4s/edit?usp=sharing) から不具合を報告することもできます。

---
## SenseCraft Seeedash v1.6.0 リリースノート
リリース日：2026.09.23

SenseCraft Seeedash Web プラットフォームの新バージョンを公開できることをうれしく思います。今回のアップデートでは、強力な新しいウィジェット機能、強化されたカスタマイズ、多言語サポート、重要な不具合修正により、ダッシュボード設計の体験を向上させます。

### 🚀新機能
#### Google Calendar Widget
- **複数カレンダー対応**：同一の Google アカウント配下の複数カレンダー（共有カレンダーを含む）に対応しました。
- **月表示**：1 か月のすべてのイベントを表示する新しい月表示モードを追加しました。大型スクリーン向けに最適化されています。
- **スケジュール / リスト表示**：従来のグリッド / テーブル形式に代わり、イベントを時系列で一覧表示するスケジュール表示モードを追加しました。

#### Stock / Crypto Price Widget
- **プリセットプレビュー**：プリセットプレビューを追加し、Group View でウィジェットをすばやく適用して呼び出せるようになりました。

#### Third-Party External Data Sources Widget
- **グループデータのインポート**：返されたデータグループを Group として Designer に直接インポートできるようになりました。

#### Weather Widget
- **純白アイコン**：右側の Inspector Panel に天気アイコンの反転機能を追加しました。暗い背景のデザインに対応するために設計されています。

#### Gauge Widget
- **オンボードセンサー連携**：Gauge コンポーネントがオンボードの温度、湿度、バッテリー残量を表示できるようになりました。

#### 多言語インターフェース対応
- **対応言語の拡張**：中国語と英語に加え、User Center の Account & Security で日本語、ドイツ語、フランス語、オランダ語、スペイン語、ポーランド語に対応しました。
- **ウィジェットのローカライズ**：ウィジェット（30-day Calendar、Weather、Weekday など）がユーザーインターフェースの言語設定に従い、ユーザーが選択した言語でコンテンツを表示できるようになりました。

#### Designer の強化
- **Position & Size**：サイズと座標の調整オプションが復活しました。これらの詳細なコントロールは、必要に応じて右側の Inspector Panel の Position & Size で確認できます。
- **キャンバスパンのタッチパッドジェスチャー**：タッチパッドジェスチャーでキャンバス全体をパンできるようになり、キャンバスを拡大した際のナビゲーションが容易になりました。
- **キャンバスの回転**：キャンバスの回転機能を追加し、開発ボードの表示内容をワンクリックで調整できるようになりました。

#### デバイスページ / 写真管理の改善
- **デプロイ済みのページと写真が、デバイス詳細ビュー内で分かりやすいカードとして表示されるようになりました**。カードをクリックすると、その場で編集・調整できます。

#### その他の改善
- **メインメニューバー**がアイコンのみの表示に更新され、ホバー時にテキストラベルが表示されるようになり、多言語対応が向上しました。
- Workspace 内で、My Designs と My Photos の複数選択が可能になりました。**選択した項目を複数のデバイスへ一括デプロイ**できるため、複数デバイスを利用するユーザーのコンテンツ管理が効率化されます。My Playlist も、同じ解像度の複数デバイスへ同じプレイリストをプッシュできます。

### 🐛 不具合修正
- **HTML Widget の最適化**：
  - プレビュー用のスクリーンショットを取得するため、読み込みタイムアウトを 3 秒に延長しました。
  - "HTML live iframe" コンポーネントの説明に、タイムアウト時間に関する注記を追加しました。
  - タイムアウト時には、空のフレームではなくエラープロンプトが表示されるようになりました。
- **上部ツールバーの Duplicate 修正**：上部ツールバーの "Duplicate" 機能を使用した後、画像がレイヤーを調整できず、図形が位置座標を調整できない問題を修正しました。
- **外部 API の通貨記号**：currencyUnit の設定に関係なく、外部 API からインポートしたデータの通貨記号が常に "$" と表示される問題を修正しました。
- **外部 API の画像サイズ変更**：External API コンポーネントが返す画像が、デザインまたはキャンバスビューを再度開いた際に誤ったサイズへ自動的にリセットされる問題を修正しました。
- **テキストボックスの自動サイズ調整**：データ型のテキストボックス（時刻など）で、データ値の変更後に数値が切り捨てられる問題を修正し、テキストボックスが長さに正しく適応するようになりました。

---
## SenseCraft Seeedash v1.5.0 リリースノート
リリース日：2026.07.15

> 7 月末に発売予定の [reTerminal Sticky（3.97 インチのモノクロ ePaper AI Sticky Note）](https://www.seeedstudio.com/sticky/) のローンチに合わせて、プラットフォーム全体でいくつかの重要なアップデートを行いました。

### 主な変更点
- **プラットフォーム名が SenseCraft Seeedash になりました** — 新しいアイコンも追加されました。モバイルアプリと Web プラットフォームが完全に連携され、Sticky ユーザーは Web で保存したデザインやアップロードした写真に、Seeedash モバイルアプリから直接アクセスできます。外出先でも Seeedash モバイルアプリで画像をアップロードし、簡単なダッシュボードを作成できます。
- **ホームページ** – テンプレート検索、並べ替えオプション（Newest、Most Added、Most Viewed、Most Liked）、デバイス別のフィルタリングを追加し、互換性のあるテンプレートをすばやく見つけられるようになりました。

### Workspace と Designer の更新
- Workspace がコンテンツを My Designs、My Photos、My Playlists の 3 つのカテゴリに整理し、アルバム形式のスライドショーをより簡単に作成できるようになりました。
- Web Designer のワンクリックデプロイが、デザインの解像度に基づいて互換性のあるデバイスをフィルタリングするようになりました。
- テンプレートを公開すると、デザインのプレビューが自動的にカバー画像として使用されますが、独自の写真に置き換えることもできます。

### サイドバーとナビゲーション
- 言語設定がユーザープロフィールのアバター下の Account & Security に移動し、既定ではブラウザーの言語が使用されます。
- すべてのドキュメントリンクが、サイドバーの単一の Docs エントリにまとめられました。
- 互換性のあるすべての製品の完全なリスト（<https://sensecraft.seeed.cc/hmi/products>）にリンクする Products エントリを追加しました。

### 新しい製品のサポート
- Sticky がデバイスタブに表示されるようになり、デバイス詳細ビューではデザインと写真を別々のプレイリストで管理できます。
- Sticky はリンク付きで Products ページにも追加され、デバイスが追加されていない場合はデバイスページに直接リンク付きで表示されます。

### まだ進行中の項目
今回のリリースには予想以上の時間がかかりました。チームが Sticky のサポートと Seeedash モバイルアプリを優先したため、以前ご要望いただいた Google Calendar の一部の改善はまだ保留中です。皆さまのフィードバックを追跡しており、引き続き対応していきます。

今後も、機能リクエストや不具合報告は [SenseCraft Seeedash Open Roadmap](https://docs.google.com/document/d/18xcOUtQjN6NweaFFQ7ZZEqQ3Hoaqs0XX7PX74HbDv4s/edit?usp=sharing) または [Discord チャンネル](https://discord.com/invite/Jj2CBXCjtf) からお寄せください。

長らくお待ちいただき、ご支援ありがとうございました。次回のリリースもお楽しみに！
SenseCraft Seeedash チーム

---
## SenseCraft Seeedash v1.4.0 リリースノート
リリース日：2026.04.10

> 今回のリリースは 2 週間に分けて実施されました（先週 + 今日）。前回は事前告知ができず申し訳ありません。今後は開発ロードマップを公開し、公開ドキュメントでフィードバックを集めていきます。

### デザイナー更新

#### Weather Widget
- 新しいパラメータを追加：日付、日平均気温、テキスト形式の天気コードなど多数
- 単位設定：温度 / 風速 / 降水量の表示単位を選択可能に
- 設定 UI を再設計：選択済みパラメータがグループ要素として表示され、数値パラメータにはチャートプレビューも表示。ただし従来どおり **Available Field** から選択することも可能
- 4 種類のプリセットウィジェットを追加：Current Weather、Compact Weather Card、7-Day Forecast、5-Day Forecast with Date

#### Calendar Widget
- **Week starts on** 設定を追加。日曜始まりまたは月曜始まりを選択可能

#### Timezone Optimization
- Date/Time/Clock/Calendar/Day Counter ウィジェットのタイムゾーン処理を UTC ベースから IANA ベースへ変更（サマータイムをネイティブ対応）

#### Other Improvements
- Draw Widget を上部ツールバーから Basic Widgets へ移動し、ストローク設定とパターン設定を追加
- Group 内の複数コンポーネントロジックを改善
- Inspector Panel を大幅に簡素化し、最も重要な設定のみを残して見通しを向上

### SenseCraft Seeedash Core
- サイドバーの 2 次メニューがホバーで展開するようになり、キャンバスデザイナーの作業領域を拡大
- サイドバー上部に SenseCraft Seeedash のアイコンロゴを追加
- ホームページに重要なお知らせと更新用のバナーセクションを追加

### [Workspace](https://sensecraft.seeed.cc/hmi/workspace/page)
- Workspace で Add New、My Page、My Playlist を 1 ページに集約し、入口を整理
- My Page にはすべての Designs とアップロード済み Images を表示。右上の編集アイコンから一括操作（Apply to Device、Delete）が可能
- **+New** をクリックすると、ゼロから Design を作成するか、写真をアップロードして Album を作るかの 2 つを選択可能
- **+Design from scratch** を選ぶと、デザイン名の設定と対象デバイスの画面サイズ選択へ誘導

### [Tools](https://sensecraft.seeed.cc/hmi/tools/firmware)
- Firmware Flasher と Image Dithering ツールの UI を刷新
- 各ツールに説明、利用シーン、役立つヒントを追加

### 新しいハードウェア対応
- [10.3" 16 階調グレースケール ePaper Display reTerminal E1003](https://www.seeedstudio.com/reTerminal-E1003-p-6731.html) の対応を追加

### ロードマップとフィードバック窓口
リリース管理とコミュニティフィードバック収集をより良く進めるため、公開 Google ドキュメント [SenseCraft Seeedash Open Roadmap](https://docs.google.com/document/d/18xcOUtQjN6NweaFFQ7ZZEqQ3Hoaqs0XX7PX74HbDv4s/edit?usp=sharing) で開発ロードマップを共有しています。

機能要望や問題報告がある場合は：
- Google ドキュメントに直接コメントする（定期的に確認します）
- または [SenseCraft Seeedash Discord channel](https://discord.com/invite/Jj2CBXCjtf) に参加する（こちらのフィードバックも取り込み、ドキュメントに反映します）

いつもご支援ありがとうございます！
SenseCraft Seeedash チーム

---

## SenseCraft Seeedash v1.3.2 リリースノート
更新日：2026.02.28

**🚀 新機能**
- **Component Widgets：** Calendar、Clock、List、Table、Data Chart を内包するコンポーネントウィジェットを追加
- **Data Chart Widgets：** 折れ線、棒、ローソク足、散布図、円グラフ、ゲージに対応した新しいチャートコンポーネントを追加。SenseCAP 履歴データ、株式市場、その他の任意データの可視化に最適化
- **HTML & RSS の再設計：** Canvas Editor の Data Widgets セクション内のウィジェットとして統合
  - HTML Widget は Web URL 埋め込みとローカル HTML ファイルのアップロード/描画に対応
  - RSS Widget は RSS フィードをキャンバス要素としてシームレスに埋め込み可能

**🐛 バグ修正と改善**
- **Calendar Widget：** テーブルスタイルと操作ロジックを最適化
- **Flip Clock Widget：**
  - Preview と Apply to Device がユーザーのタイムゾーン設定を正しく反映
  - リサイズ後にコンポーネントが消える問題を修正
- **Google Calendar Widget：** タイムゾーン表示の問題を修正（v1.3.1 で一部対応済み）
- **Auto-save Enhancement：** Apply、Preview、Publish、Private Share（Dev Tool 内）をクリックすると自動保存され、手動保存不要に
- **My Page Updates：** すべての Canvas Designs を標準表示（過去の Design、RSS、Web HTML ページも含む）。アップロード画像ページは右上のドロップダウンからアクセス可能
- **SenseCraft Seeedash Homepage Featured：**
  - Featured Banner に閲覧数、いいね数、Add to My Page 数のソーシャル指標を追加
  - 過去の注目デザインを一覧できる **Featured** カテゴリを追加
- **Device Support Updates：** ホームページとデバイス設定ページに 13.3'' EINK Spectra フルカラーの [reTerminal E1004](https://www.seeedstudio.com/reTerminal-E1004-p-6692.html) と [XIAO EE02 DIY ePaper Kit](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE02-for-13-3-Spectratm-6-E-Ink.html) を追加

**🌟 参加しよう**
新リリースを試してフィードバックを共有してください。バグ報告や機能提案、ロードマップへの参加は Discord で受け付けています：[https://discord.com/invite/Jj2CBXCjtf](https://discord.com/invite/Jj2CBXCjtf)

---

## SenseCraft Seeedash v1.3.0 リリースノート
更新日：2026.01.30

**🚀 UI テンプレートコミュニティへ**
このリリースにより、SenseCraft Seeedash はより協調的なプラットフォームへ進化しました。コミュニティが作成した UI テンプレートを、より効率的に公開、発見、再利用できるようになりました。

- **ホームページ再設計**
  - Featured Templates で優れたデザインを特集
  - 新しい上部ナビゲーションバーでカテゴリ別にテンプレートを絞り込み可能
  - フッターに Change Logs、About、Support などのクイックリンクを追加

- **ページを公開テンプレートとして公開**
  - ページに **Publish** ボタンを追加
  - 画像、タイトル、カテゴリ、説明を添えて送信し、承認されると公開テンプレート化
  - 提出状況（Under Review、Published、Rejected）は User Profile Center で確認可能。サイドバーのユーザーアイコンからアクセス

- **強化されたユーザープロフィール**
  - 公開プロフィールのアバター、自己紹介、ソーシャルリンクをカスタマイズ可能

- **コミュニティフィードバックとワークフロー**
  - 公開テンプレートを閲覧、いいね、そして直接 **Add to My Pages** 可能
  - ユーザーのフィードバックがクリエイター支援とテンプレートエコシステム改善に貢献

**🐛 バグ修正と改善**
- 4 階調グレースケール対応更新：新ファームウェア V1.1.1 により、reTerminal E1001–E1004 の表示対応を修正
→ SenseCraft Seeedash の Tools Bar から直接ファームウェア更新可能
- Google Calendar タイムゾーン：異なるタイムゾーン間の同期問題を解決
- プラットフォームバージョン表示：サイドバーの Release Notes アイコン（Doc Center 上）またはフッターの Change Logs から現在バージョンを確認可能

**🌟 参加しよう**
- デザインを共有：ベストなページを公開テンプレートとして公開し、コミュニティにインスピレーションを与えましょう。優秀なテンプレートはホームページバナーに掲載される可能性があります。
- 会話に参加：バグ報告、フィードバック、製品づくりへの参加は [Discord ロードマップチャンネル](https://discord.com/invite/Jj2CBXCjtf) へ。

---

## SenseCraft Seeedash v1.2.6 リリースノート
更新日：2026.01.19

**Canvas Designer の改善**
- ショートカットと右クリックメニューで編集を高速化：
  - `Ctrl+C`：コピー
  - `Ctrl+V`：貼り付け
  - `Ctrl+X`：切り取り
  - `Ctrl+D`：複製
  - `Ctrl+Z`：元に戻す
  - `Ctrl+B`：太字切り替え
  - `Ctrl+I`：斜体切り替え
- 任意の要素を右クリックするとコンテキストメニュー（Copy、Duplicate、Layer、Group、Add to My Widgets）を表示
- 新しい基本要素を追加：Clock（Analog & Flip）、Calendar、List、Table
- データ連携を強化：
  - Google Calendar（認証済み、複数イベントタイプ対応）
  - Todoist、Reddit、HackerNews のレイアウトを最適化
  - UI デザインのキャンバス適用プロセスを更新
- Group 機能を強化：
  - グループ内すべてのコンポーネントを同期リサイズ可能に
  - 類似コンポーネントのプロパティを一括編集可能（文字色、サイズ、太さなど）
- Text Element を強化：
  - 背景色、パディング、シャドウを設定可能
  - ドラッグ＆ドロップ時に選択ボックスが自動調整され、自動改行にも対応
- キャンバスズームを最適化：
  - より細かなズーム制御が可能になり、詳細調整しやすく改善

**新しいハードウェア対応**
- reTerminal E1003（10.3″ モノクロ）近日発売
- reTerminal E1004（13.3″ Spectra フルカラー）近日発売
- [13.3″ Spectra フルカラーディスプレイ搭載 EE02 Dev Kit](https://www.seeedstudio.com/XIAO-ePaper-DIY-Kit-EE02-for-13-3-Spectratm-6-E-Ink.html)

**その他の更新**
- 高度な開発者ツールを復活し、UI 設定 JSON のインポート / エクスポートに対応
- My Pages にページ複製機能を追加
  
**参加しよう**
[Discord コミュニティ #sensecraft-hmi](https://discord.com/invite/Jj2CBXCjtf) に参加して、不具合報告やロードマップ改善にご協力ください！

---

## SenseCraft Seeedash v1.2.0 リリースノート 
更新日：2025.12.25

**ハイライト**
- 新しいホームページと豊富なテンプレート：天気、カレンダー、暗号資産、株価、名言など、すぐに使えるデザインを提供
- 新アーキテクチャ：ハードウェア到着前でも UI を先に設計可能。Workspace（設計）、Device（展開）、Tools、AI Gen（Beta）へ明確に分離
- データソース拡充：ZenQuotes、Google Calendar、CoinMarketCap、Todoist などのライブ統合を追加
- モダンな再設計：プラットフォーム全体の UI を刷新
- 新ハードウェア：TRMNL 7.5" (OG) DIY Kit 対応
- Always-On モード：応答速度を高めた常時表示モードを追加
- サードパーティ認証：従来の SenseCraft メールログインに加え、Google と GitHub ログインに対応

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/reterminal_e10xx/sensecraft_hmi/data2.jpg" style={{width:800, height:'auto'}}/></div>

**新しいプラットフォーム構成**
- Home：テンプレートを閲覧し、お気に入りをキャンバスへ適用
- Workspace：UI ページとプレイリストを設計
- Device：接続済みデバイスを管理
- Tools：Firmware Flasher、画像ディザリング
- AI Gen（Beta）：AI による画像・レイアウト生成

**改善点**
- 4 階調グレースケールのディザリングを改善（2.9" ディスプレイ）
- XIAO EE04 のペアリングコード問題を修正
- キャンバス回転をより滑らかに改善
- プレビュー描画品質を改善

**参加しよう**

Discord に参加して、テンプレート投票、バグ報告、ロードマップづくりにご協力ください。

Discord Channel: https://discord.com/invite/Jj2CBXCjtf

メリークリスマス！

SenseCraft Seeedash チーム

---

## SenseCraft Seeedash v1.1.0 リリースノート 
更新日：2025.11.20

**新対応：XIAO EE04 ePaper DIY Kit（ESP32-S3）**

新しくリリースされた EE04 DIY Kit をサポート対象に追加し、1.54" から 7.5" まで、より幅広い ePaper ディスプレイに対応しました。

対応ディスプレイタイプ：
• モノクロ（白黒）
• 4 色表示
• 6 色表示（E Ink Spectra 6 フルカラー）

<div style={{textAlign:'center'}}><img src="https://files.seeedstudio.com/wiki/reterminal_e10xx/sensecraft_hmi/update1.png" style={{width:800, height:'auto'}}/></div>

---
## SenseCraft Seeedash v1.0 リリースノート 
更新日：2025.10.24

**より簡単に作成できるよう再設計されたレイアウトとページリスト**

- 新しい UI レイアウトでナビゲーションを簡素化
- pagelist 機能を追加し、Keynote スライドのように複数 UI を作成可能
- page library を追加し、すべての UI を保存可能

**強化された UI エディターとデータ連携**

- 横向き・縦向き両方のキャンバスレイアウトに対応
- UI テンプレートのインポート / エクスポートに対応
- アカウントから SenseCAP のライブデータを直接取得
- デバイスの最終オンライン時刻と次回更新時刻を追加

**拡張されたハードウェア対応**

- ePaper DIY Kit-EE04 をサポート、7.3'' および 7.5'' ディスプレイに対応
- TRMNL 7.5'' (OG) DIY Kit をサポート、7.5'' ディスプレイ対応

**ファームウェア書き込みと画像処理ツールページ**

- SenseCraft Seeedash ファームウェアと TRMNL ファームウェア両方の書き込みに対応
- 画像を処理して `.c` ファイルとして直接エクスポートできるディザリングツールを追加

---

## SenseCraft Seeedash v0.6 リリースノート 
更新日：2025.9.23

**初回リリース**

- **対応デバイス**：reTerminal E1001 および E1002
- **ページタイプ**：ギャラリー、キャンバス、RSS、Web ページに対応
- **ファームウェア管理**：オンライン書き込みと更新に対応

---

*各機能の詳細については、対応するガイドセクションを参照してください。*
