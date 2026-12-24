# よくある質問（FAQ）

プレイ前・プレイ中によく出る質問を短答形式でまとめています。詳細は各リンク先を参照してください。

---

## 購入・動作前

### Early Access はいつ始まる？
2026年4月14日。Early Access 期間は約1.5〜2.5年とアナウンスされている。詳細は[ゲーム概要](game-overview.md)。

### 日本語に対応している？
対応している。日本では Pocketpair Publishing が配信。

### 対応プラットフォームは？
PC のみで、Steam・Epic Games Store・Stove で配信されている。コンソール版は未発表。

### コントローラで遊べる？
遊べる。ただし**2026年4月時点ではキーリマップ不可**。詳細は[キーバインド](keybindings.md)。

### マルチプレイは何人まで？
**1ワールド最大8人**（ホスト型セッション）。ただし5人以上では同期遅延・パフォーマンス低下が顕著なため4人以下推奨。詳細は[マルチプレイ](multiplayer.md)を参照。

---

## マルチプレイ

### マルチに接続できない
**シングルプレイのチュートリアルを完了していない**と、マルチ参加がサイレントに失敗する既知の問題がある。まずソロでチュートリアルを終わらせること。

### フレンドのワールドで進めたクエストが自分のワールドに反映されない
**複数ワールド間でクエストフラグが競合するケースが報告されている**。特に Doctor Galen との出会いフラグがスキップされ、後続クエストが進行不能になる事例あり。メインクエストを進めるワールドは1つに固定することを推奨。詳細は[取り逃し注意集](missable.md)。

### Cloud Save でデータが壊れた
報告多数。**Cloud Save の無効化**を推奨。

### ボイスチャット・Ping 機能はある？
**未実装**（2026年4月時点）。Discord や Steam Voice など外部ツールが必須。

---

## 進行で詰まる

### Doctor Galen が拠点から消えた
Galen は勝手に別の島・別の Bonfire へ移動することがある。**焚き火を右クリック→NPCゲスト一覧**から「定住させる」で現在地に固定できる。Evict ボタンは絶対に押さないこと（完全消失バグ）。詳細は[取り逃し注意集](missable.md)。

### John Doe が出てこない
「Needle in a Haystack」クエスト完了後、John Doe を自分の Bonfire で Settle するまでキャンプに現れない。**Bonfire を撤去した状態で Settle しないでいるとロック状態**になる。新しい Bonfire を建てて Settle を試みること。

### Ascend Station（装備昇格）の設計図が手に入らない
**Icelander ミッション（チュートリアル系クエスト）の報酬**として受け取る。スキップすると装備強化上限が低いまま終盤に突入するので必ず受けること。詳細は[取り逃し注意集](missable.md)。

### メインクエストが消えた / 進行できなくなった

複数ユーザーが報告している既知の不具合（2026-04時点で修正未定）。以下を試す：
1. ゲームを再起動する
2. セーブをロードし直す（最新バックアップから）
3. マルチ中の場合は自分のワールドでソロ進行を試みる

> セーブデータのバックアップは Patch 0.10.0.3.104 から自動化（最大30世代）。Steam Cloud Save は無効化推奨。

### Ship Boarding（乗り込み）が機能しない / 改善してほしい

乗り込みには **Boarding Gear を Wharf で船に装備している**必要がある。装備していない場合はコマンドが発動しない。装備済みでも発動しない場合は現在調査中のバグ（コミュニティで多数報告）。詳細は[海戦ガイド](ships/naval-combat.md)を参照。

### Thomas Richards にソロで勝てない
Coastal Jungle の第1メインボス。コミュニティでは「ソロほぼ不可能」との声が多い。最低限 **Rare装備・30分バフ・Bandage 10本**で挑むこと。詳細は[ボス攻略](enemies/bosses.md)。

### Healing Potion の供給が足りない
Doctor Galen に **Healing Herbs を渡す**と薬を調合してくれる。定期的に渡せば切れにくい。

### Tortuga で買取 NPC が見つからない
**Tortuga には買取 NPC がいない**のが仕様。売却は Tortuga の外にある派閥拠点の Trader へ。密輸業者（Contraband / Ancient Items 高値買取）解放は[サイドクエスト](story/side-quests.md)を参照。

---

## よくある勘違い

### 風向きは船速に影響する？
**影響しない**（2026-04 時点）。見た目の演出のみ。詳細は[天候・時間帯](exploration/weather.md)。

### 敵を倒すと経験値が入る？
**入らない**。XP 源はクエスト完了と POI（ポイント・オブ・インタレスト）の全チェスト解放のみ。雑魚狩りレベリングは非効率。

### POI で全チェスト開けないと？
**XP 報酬・キャンプリセットが発動しない**。いらないアイテムは地面にドロップしてでも空にすること。

### Chain Shot（鎖弾）は船体にダメージを与える？
**与えない**。帆・マスト専用。船体を削りたいなら通常弾・Grape Shot。詳細は[海戦ガイド](ships/naval-combat.md)。

### パリィは全武器で使える？
**武器種で適性が大きく異なる**。サーベル（Saber）・グレートソード（Greatsword）・レイピア（Rapier）は有効、ハルバード（Halberd）はほぼ機能しない（代わりに体幹を消費する）。詳細は[ゲームが教えてくれない仕様](hidden-mechanics.md)。

### Comfort は設置した家具の「量」で増える？
**種類数**で増える（Trophy のみ例外で +12 まで）。同じ椅子を10個置いても意味がない。詳細は[建築概要](building/index.md)。

### ポイズ（体幹）って何？
公式和訳は**体幹ゲージ**。一定値まで溜めると敵を怯ませて致命の一撃を入れられる。詳細は[体幹・スタミナ](combat/poise-stamina.md)。

---

## トラブル・仕様確認

### 死亡後の墓標が消えない / 重複する

他のプレイヤーが自分の墓標を拾い上げても**マーカーが残存し続ける既知バグ**。複数の幽霊マーカーが表示されたままになる。

応急対処（コミュニティ確認済み）：**マップを開き、残存する墓標アイコンを右クリック**することで個別削除できる。再ログインより確実。コントローラーでは挙動が不安定との報告あり、その場合は再ログインを併用。根本修正は未定。

> 出典: [Steam Community Discussion - Death markers fix](https://steamcommunity.com/app/3041230/discussions/0/802345327968473975/)

### 遠距離武器の照準中にブロック動作になる

走り・ジャンプ中に照準（Aim）を入力すると、意図せず**ブロック動作に切り替わる**バグ。Aim と Block が同一ボタンに割り当てられる仕様に起因している。2026-04 時点で修正待ち。

### NPC を「Evict（退去）」したら消えた
**完全消失バグ**。Evict は使わないこと。拠点移転時は新拠点の Bonfire で Settle だけ実行する。

### Bonfire を撤去したら Galen が消えた
**再建立で再召喚可能**。焦らず Bonfire を建て直すこと。

### Workbench が動かなくなった
**Bonfire が機能していない**と Workbench 以外の全ステーションが停止する（Workbench のみ Bonfire なしで稼働）。詳細は[建築概要](building/index.md)。

### 木を倒したら拠点の建造物が壊れた
**倒れる木は建築物にダメージを与える仕様**。拠点周辺で伐採するときは倒れる方向に注意。

### 次の大型アップデート（Ashlands）はいつ？ 有料DLC？
**「今冬（2026年冬）配信予定」**と2026年10月に公式発表済み。具体的な配信日と、無料か有料かは2026年12月18日時点で未発表。公式は「DLC」ではなく「大型アップデート」と呼んでいる。予告されている内容は [大型アップデート「Ashlands」まとめ](ashlands.md) を参照。

### Wipe（データリセット）はある？
**Early Access から 1.0 リリースまで wipe（進捗リセット）は予定されていない**と Kraken Express プロデューサー Yar_master が公式コメント（2026-04-28、Discord 原文を Steam Community に転載）で明言している。「NO WIPES are planned! We do our best on tech side to allow all the future updates to keep your progress intact all the way to 1.0 release.」が原文。次の大型アップデート Ashlands 適用時もキャラ・ワールド進捗は引き継がれる方針。

> ただし開発側自身が「もちろん不測の事態は起こり得る（of course shit happens）」と前置きしており、想定外の互換性破壊が発生した場合の保証はない。重要な拠点・キャラのセーブは自前バックアップ推奨。

> 情報源: [Steam Community: New Windrose Information（公式回答転載スレッド）](https://steamcommunity.com/app/3041230/discussions/0/807975542034974459/) / [PC Gamer 報道](https://www.pcgamer.com/games/survival-crafting/windrose-devs-dont-have-any-progress-wipes-planned-for-early-access-but-of-course-s-t-happens/)

---

## 関連ページ

- [初心者Tips](tips.md)
- [ゲームが教えてくれない仕様](hidden-mechanics.md)
- [取り逃し注意集](missable.md)
- [キーバインド完全版](keybindings.md)
