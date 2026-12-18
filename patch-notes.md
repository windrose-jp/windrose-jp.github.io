# パッチノート

> 情報源: [Steam ニュース](https://store.steampowered.com/news/app/3041230) / [Steam ニュースRSSフィード](https://store.steampowered.com/feeds/news/app/3041230/) / [SteamDB パッチノート](https://steamdb.info/app/3041230/patchnotes/)

## Early Access 初期バージョン

> **2026年12月18日時点の最新バージョンは 0.10.0.9**（8月25日配信）。以降は大型アップデート「Ashlands」の開発に集中しており、新しいパッチは配信されていません。Ashlands の最新情報は [大型アップデート「Ashlands」まとめ](ashlands.md) を参照。

### Patch 0.10.0.9（2026年8月25日）

海戦の砲弾ダメージ判定の修正のみの小パッチ。

バグ修正：
- 砲弾が船尾（stern）に当たった際にダメージが正しく入るよう修正
- 砲弾が帆・船体に当たった際にダメージが正しく入るよう修正

> 情報源: [Steam ニュース Patch Notes, version: 0.10.0.9](https://store.steampowered.com/news/app/3041230/view/678507423258904151) / [patchbot.io](https://patchbot.io/games/windrose/articles/1218-patch-notes-version-01009)

---

### Patch 0.10.0.8（2026年7月8日）

7月1日の開発ブログ（Ashlands の開発状況）への反応に感謝しつつ配信された小パッチ。

バグ修正・改善：
- 長距離で砲弾が敵船をすり抜けて命中判定されない不具合を修正
- 日本語ローカライズを改善

既知の問題（公式表記）：
- 船首側の砲の斉射が、砲弾が船体に当たって見えてもダメージが入らないことがある（後日修正予定 → 0.10.0.9 で砲弾ダメージ判定を修正）

> 情報源: [Steam ニュース Patch Notes, version: 0.10.0.8](https://store.steampowered.com/news/app/3041230/view/680754149992699719) / [patchbot.io](https://patchbot.io/games/windrose/articles/764-patch-notes-version-01008)

---

### Patch 0.10.0.7（2026年6月25日）

細かな改善と修正のパッチ。適用時にバックエンドのメンテナンスがあり、一時的にプレイできない時間があった。

専用サーバー：
- Linux サーバー向けの Docker イメージを追加。手順は専用サーバーのルートフォルダにある `DedicatedServer.md` に記載

言語：
- 繁体字中国語に対応

バグ修正：
- 砲弾で帆にダメージが入らなくなっていた不具合を修正（再び帆を損傷できる）

> 情報源: [Steam コミュニティ「Patch Notes 0.10.0.7」（公式告知の転載）](https://steamcommunity.com/app/3041230/discussions/0/563660559683291806/) / [patchbot.io](https://patchbot.io/games/windrose/articles/634-patch-notes-version-01007)

---

### Patch 0.10.0.6（2026年5月17日〜18日頃）

200万本達成投稿で予告されていた「頻出問題対応の小パッチ」。SSD 書き込み問題の追加対処、戦闘シーンのパフォーマンス改善、操作仕様の調整とバグ修正が中心。

パフォーマンス改善：
- ディスク使用量を再削減、ゲームプレイ中のディスク書き込みを最適化（0.10.0.4 の SSD 問題対処の継続施策）
- ボーディング（敵船乗り込み）時のパフォーマンスを微改善
- 艦砲使用時のパフォーマンスを微改善

操作仕様の変更：
- プレイヤー／船のアクションパネルが、ボタンの「離し」ではなく「押下」で実行されるよう変更（操作レスポンス改善）

バグ修正：
- プレイヤー設置の植物が苗床（soil patch）に正しくスナップするよう修正。苗床上に落としたアイテムが地面をすり抜けて消える不具合も修正
- マルチプレイで2人が別々のボスを同時討伐した際、片方の撃破がもう一方にも実績付与されてしまう不具合を修正
- 艦砲（ship battery）操作中に「Unstuck」コマンドが使えなくなる不具合を修正
- 船からアイテムを取り外す際に稀に発生するクラッシュを修正
- 武器装備後の攻撃／ブロックのアニメーション遷移を微調整
- Stargazer 廃墟のモンスター撃破カウントの誤差を修正

専用サーバー・その他：
- 同一 PC での複数サーバーインスタンスの同時起動を無効化
- 専用サーバーで WorldDescription.json の設定変更が可能に

> 情報源: [Steam News - Patch 0.10.0.6 直接リンク](https://store.steampowered.com/news/app/3041230/view/658231711192056505) / [Steam Community Windrose news hub](https://steamcommunity.com/app/3041230/allnews/) / [patchbot.io/games/windrose](https://patchbot.io/games/windrose)

---

### Patch 0.10.0.5.120-073042fb（2026年5月4日）

**セーブファイル保管・バックアップシステムの全面刷新**を主目的とした緊急アップデート。4月から続いていたクラウドセーブ破損問題への根本対策として配信。

セーブシステム刷新：
- セーブファイル用の新しい保管・バックアップシステムを実装
- 10分間隔のゲームプレイ中バックアップ + ゲーム終了時バックアップを自動実行（従来の「起動ごとに 1 つ・最大 30 件」から仕様変更）
- 旧フォーマット（〜0.10.0.4 系）から新フォーマットへの自動マイグレーション機構を追加。多くの場合シームレスに完了
- マイグレーション不能な破損セーブを検出した場合、該当ファイルを通知ウィンドウで提示し削除を促す UI を表示

バグ修正：
- クラフトステーションUIで D-pad 左 が誤って「Take All（一括取得）」にマップされていた不具合を修正

既知の問題（公式表記）：
- Version 0.10.0.4 以前に作成したキャラクターは削除不可（Steam Cloud 同期の都合。次回パッチで対応予定）
- 本パッチ適用後、ゲーム設定が初期化される。必要に応じて手動でバックアップを推奨

> 情報源: [Steam ニュース 0.10.0.5.120 パッチノート](https://store.steampowered.com/news/app/3041230/view/658231077844812605) / [patchbot.io/games/windrose](https://patchbot.io/games/windrose) / [Escapist Magazine](https://www.escapistmagazine.com/news-windrose-patch-fixes-corrupted-save-files/)

---

### Patch 0.10.0.4.268-9d2ca277（2026年4月30日）

Early Access開始後の「ハウスキーピング」パッチ（開発元 Kraken Express の事前告知での表現）。**SSD・CPU使用量問題の対処**、接続安定性、建築システムの欠落部品補充、各種バグ修正がメイン。約30分のオンライン停止メンテナンスを伴って適用。

接続性・クラッシュ修正：
- Force Relay Connection 設定を追加（P2P接続がブロックされる環境向け。pingが少し上がる代わりに接続安定）
- 非英語Windowsユーザー名（Ä・Ö・Ü 等）でのクラッシュを修正
- インベントリスロットID無効化によるクラッシュを修正
- Drowned（溺死兵）の大砲発射時のクラッシュを修正

パフォーマンス改善：
- アイドル時のCPU使用量を削減（サーバー・クライアント両方）
- ゲームプレイ中のディスク（SSD）使用量を削減
- サーバーホスト時の船舶パフォーマンスを改善
- インベントリ・マップ閉鎖時のFrameGenスタッタリングを修正
- UIウィンドウ開閉時のGPUメモリ（VRAM）スパイクを修正

建築システム：
- 屋根角度対応の壁三角ピース約40種類を追加（従来欠落していたもの）
- 床三角ピース3種類を追加
- プランター（苗床）4種類を追加
- 各建築セットで部品の製作コストを大幅削減
- 階段・手すり・柱の衝突判定を修正
- 建物整合性計算を改善
- Decorative Canopies（装飾天蓋）が屋根として計算されるように
- 樹木下の土が宙吊りになる問題を修正
- シャベルの平坦化ツールを修正
- Crocodile sculpture（クロコダイル彫像）が宙吊りになるバグを修正
- Signal Fire の衝突判定を修正（上を歩けるように）
- 苗木の植え付け密度判定を修正
- 26度階段のクリッピング、45度手すりの配置バグを修正

ドロップ率・バランス：
- Hardwood（硬木）ドロップ率を約20%増加
- Tainted Bile（汚染胆汁）ドロップ率を改善
- Rosalinda Mercer のパークを修正（紫エリキサー30%チャンスのバグ）
- 鉱石リスポーンバグを修正
- 樹木を飛び越えた際のテレポートバグを修正

敵調整：
- イノシシ（Boar）の2段目コンボ攻撃のアニメーション改善（攻撃範囲拡大）
- アルファウルフの出血効果を修正
- 掴まれ中の出血ダメージを無効化
- Drowned（溺死兵）の遠距離攻撃に音声キュー追加（投射前に叫ぶ）

サウンド・環境：
- 植物成長フェーズの新効果音・ビジュアル
- 完全成長した植物の収穫時の効果音・ビジュアル
- 焚き火の環境音楽を3分延長
- 船旅中の環境音楽を40秒延長

UI・操作：
- キーリマップでアクセント文字（Ä・Ö・Ü 等）対応を拡張
- ワイドスクリーン対応設定を追加
- 矢印キーでカメラが回転してしまうバグを修正
- マウス反転設定を船舶操作にも適用
- 感度設定を遠距離武器の照準にも適用
- リマップ対応を拡張: secondary interactions / インベントリ管理 / HUD トグル / 両手持ち火器

クエスト・NPC修正：
- Jim Godart の重複スポーンバグを修正
- 「Unsinkable」クエストの乗船判定を緩和
- F-カメラ使用中もクルー（船員）の台詞が聞こえるように

その他：
- 船の解体時にインベントリの空き容量チェックを追加（バックパック等を取りこぼさないため）

> 情報源: [Steam ニュースRSS](https://store.steampowered.com/feeds/news/app/3041230/) / [pcgamesn パッチ報告](https://www.pcgamesn.com/windrose/update-patch-notes-missing-building-pieces) / [mein-mmo.de](https://mein-mmo.de/en/windrose-takes-care-of-lags-and-bugs-with-a-new-patch-sneaks-a-new-feature-into-the-game,1565239/) / [noisypixel.net 詳細パッチノート](https://noisypixel.net/windrose-1-5-million-sales-update-patch-notes/)

---

### Patch 0.10.0.3.104（2026年4月20日）

接続性の大幅改善とセーブバックアップシステムの追加。

接続性修正：
- 特定のISPがネットワークサービスの一部をブロックしていた問題を特定・対処
- ダイレクトIP接続（Direct IP）を追加。サーバーリストからの接続が難しい場合の代替手段として利用可能
- サーバープロセスの優先度を最適化

セーブバックアップシステム：
- ゲーム起動ごとにセーブデータのバックアップを自動作成
- 最大30バックアップを保持（古いものから順に上書き）
- クラウドセーブ問題（4月17日報告）への暫定的な保護策として導入

その他のバグ修正：
- Windowsユーザー名に特殊文字が含まれる場合の文字エンコーディング問題を修正
- HDRアクティベーションの不具合を修正
- 草の描画距離を増加
- 各種防具のクリッピング・リギング不具合を複数修正
- Plague Witch の羽毛シミュレーションバグを修正
- アイテム関連のクラッシュを防止

> 情報源: [patchbot.io/games/windrose](https://patchbot.io/games/windrose) / [Dexerto パッチノート](https://www.dexerto.com/wikis/windrose/patch-notes/)

---

### Hotfix 0.10.0.2.54（2026年4月17日）

専用サーバー接続の安定化と複数のバグ修正。オンラインモードを約1時間停止して適用。

サーバー・マルチプレイ：
- 専用サーバーの接続トークン生成クールダウンを無効化し、接続安定性を改善
- サーバーバージョン確認機能を追加（バージョン不一致時にUIエラーを表示）
- 招待コードの文字数制限を「8文字以上」から「1〜32文字」に緩和

バランス修正：
- 3人以上でのボス戦スケーリングを修正

バグ修正：
- Tortugaでのシップスポーン関連クラッシュを修正
- Plague Halberd（疫病のハルバード）の不具合を修正
- Dragonbreath Blunderbuss（竜息散弾銃）の不具合を修正
- Grenadier 敵AIの挙動を改善
- Boar Whistle（イノシシの笛）が入手できないバグを修正
- オブジェクト運搬中のアニメーション不具合を修正
- Thomas Richards 敵AIの目標切り替え不具合を修正

> 情報源: [Steam ニュースRSSフィード](https://store.steampowered.com/feeds/news/app/3041230/)

---

### Steam クラウドセーブ問題に関するお知らせ（2026年4月17日）

クラウドセーブに複数のパターンで問題が発生していることを確認。開発チームが調査中。パッチではなく状況報告として別途投稿されたもの。

> 情報源: [Steam ニュースRSSフィード](https://store.steampowered.com/feeds/news/app/3041230/)

---

### Hotfix 0.10.0.1.6（2026年4月14日）

Early Access開始当日のホットフィックス。

- ローカライズの改善
- Nitradoリンクの修正
- サーバー情報表示セクションのテキストフィールドをデフォルトで非表示に

### v0.10.0（2026年4月14日）— Early Access 開始

Windrose Early Access 初回リリース。リリース日に合わせてスタジオ名が **Windrose Crew → Kraken Express** に改称（チームは同一）。

収録コンテンツ：
- 3つのバイオーム
- 約30島の手作り生成島
- 90以上のハンドクラフトPOI
- 3隻の操舵可能な船（ケッチ・ブリッグ・フリゲート）
- 完全機能の建築システム
- メインストーリー（Early Access版）
- オンラインCo-op（最大8人 / 4人以下推奨）

---

## 今後の予定（開発者公表ロードマップ）

### 次の大型アップデート「Ashlands」（今冬配信予定）

2026年10月8日の The Triple-i Initiative で、**Ashlands が「今冬」配信予定**と発表されました（具体的な日付・価格は2026年12月18日時点で未発表）。10月からは開発ブログ「Voyage to Ashlands」が連載され、次の内容が予告されています。

- 新バイオーム「灰の地」、新しい敵（イギリス兵・再生するスケルトン・防具をはぎ取れる重装スケルトン）、ストーリーの追加
- 全海域の敵船に戦闘ロール（遠距離砲撃・体当たり・援軍要請など5種）
- 船のカスタマイズ刷新（派閥別の船を廃止しクラス単位で自由に組み合わせ、船倉に作業台・たき火を設置）。解体した船の資源は全額返還
- 防具の重ね着（トランスモグ）・染色・マネキン
- UI 刷新、新しい派閥画面、舟歌10曲の追加
- 100種類以上の屋根パーツなど、大量の建築・装飾パーツ

→ **詳細は [大型アップデート「Ashlands」まとめ](ashlands.md)**

### 開発者方針（2026-05-14 Steam News）

Early Access 開始から1ヶ月で **200万本販売**を達成した直後の開発者投稿で、当面の方針が示されました。

- 頻出問題対応の小パッチを近日中に公開予定（"another patch soon to address several common issues reported by the community"）→ 0.10.0.6 として配信
- その後、次の大型アップデート（Ashlands）の本格制作（"full production"）に入る
- スコープは社内検討中で、詳細は後日共有

> 情報源: [Steam ニュース「2,000,000 copies sold」](https://store.steampowered.com/news/app/3041230/view/666113645632029125)

---

### Early Access 開始時点のロードマップ（2026年4月）

Early Access期間中に以下の機能追加が予定されています:

**マルチプレイ・QoL**
- Co-op人数の拡張：現在の4人から最大8人までへ拡張を検討中（友人と大砲を分担して運用可能に）
- コントローラーサポートの改善
- FoV（視野角）スライダーの追加
- 解体用ワークベンチの正式追加
- 押しっぱなしで採取できるオプションの追加
- 専用サーバー（Dedicated Server） のサポート
- ターゲットロック切り替えの改善
- ランダムルート（Randomized Loot）：宝箱・敵ドロップのランダム化

**グラフィックス・パフォーマンス**
- DLSS / FSR サポートの追加

**コンテンツ**
- Ashlands（公式日本語訳: 灰の地） バイオームの追加（次の大型コンテンツアップデート）。4月時点で Kraken Express は「少なくとも6ヶ月の開発期間を要する」と公表 → 10月に「今冬配信予定」と発表（[Ashlands まとめ](ashlands.md)）
- バイオーム・島・ボス・敵の追加
- 武器・防具の拡充
- 船・海洋進行システムの深化
- キャンペーン続編

> 情報源: [InGameNews 2026年開発者発言](https://www.ingamenews.com/2026/03/windrose-2026-update-developer-outlines.html) / [allthings.how ロードマップ記事](https://allthings.how/windrose-roadmap-status-for-early-access-april-2026/) / [insider-gaming.com 6ヶ月見込み](https://insider-gaming.com/windrose-roadmap-release-announced-next-major-update-ashlands-will-take-six-months/) / [massivelyop.com](https://massivelyop.com/2026/04/29/windrose-expects-its-next-major-content-update-will-take-at-least-six-months-to-deliver/)

正式リリースまでの開発期間は約1.5〜2.5年が見込まれています（2027年末〜2028年末が目安）。

変更されない設計方針：
- PvP非搭載（PvEのみ）
- 買い切り型（マイクロトランザクションなし）
- PC主導（コンソール対応は後発の検討事項）

---

以降のパッチ情報は配信後に随時追記します。
