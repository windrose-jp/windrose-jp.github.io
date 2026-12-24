# トラブルシューティング

> 本ページは Windrose の Early Access 期に発生している既知の重大な不具合と、コミュニティで確立された回避策をまとめたものです。**修正パッチが配信され次第、内容を更新します**。

---

## 公式バグ報告窓口: windrose.support

Kraken Express が2026年4月28日に**公式のバグ報告・要望集約サイト [windrose.support](https://windrose.support/) を開設**しました。技術的な問題の解決策をナレッジベースで検索でき、新規バグの報告や機能要望の投票ができます。現状ベータ版・英語のみですが、開発側は将来的にDiscordから段階的にこちらへ集約していく方針を表明しています。日本語ユーザーの場合は機械翻訳併用で利用するか、引き続きSteamディスカッションへの投稿でも問題ありません。

---

## 【進行中】Tortuga ファストトラベル時のフリーズ・クラッシュ

> 直近報告：Tortuga（トルトゥーガ）へファストトラベル/テレポートした際に、ゲームが数秒〜無限にフリーズする、またはブラックスクリーンでクラッシュする症状が複数プレイヤーから報告されています。Patch 0.10.0.6（2026-05-17〜18）配信後も解消されておらず、Steam Community でスレッドが継続中。

### 報告されている症状

| 症状 | 内容 |
|------|------|
| Tortuga 到着時のフリーズ | ファストトラベル後にロードが進まず、タスクマネージャ強制終了が必要な例あり |
| ブラックスクリーン → 無応答 | ファストトラベル直後に画面が真っ暗のまま戻らない |
| Ketch（船）で行くと多発 | Ketch でのファストトラベルは特に発生率が高いとの報告 |
| 他のメンバーが Tortuga にテレポートした際の連鎖フリーズ | マルチプレイで一時的に数秒の遅延が出る報告 |

### コミュニティで共有されている回避策（一時的）

> **未公式の回避策**です。複数スレッドで「これで通った」と報告されているもののみ列挙します。

- シェーダー品質を High に設定（Medium だとクラッシュが多いとの複数報告）。タイトル画面のグラフィック設定で変更
- Tortuga へは Bell（鐘）でファストトラベルする。Ketch（船）でのファストトラベルより安定との報告
- 多数キャラ運用時は別キャラで一度ワールドへ入り直してから本キャラに戻ることで一時的に解消する例あり

### 公式対応状況

- 公式の修正告知は現時点（2026-12-18）でなし。0.10.0.6 以降に配信された 0.10.0.7（6/25）・0.10.0.8（7/8）・0.10.0.9（8/25）のパッチノートにも、Tortuga やファストトラベルに関する修正は含まれていない
- Patch 0.10.0.6 では「テレポーター」「ファストトラベル」の直接的な修正は含まれていない
- 影響を受けた場合は [windrose.support](https://windrose.support/) からのバグ報告を推奨

→ 議論スレッド例:
- [Steam Community: Fast Travel Crash Bug ?](https://steamcommunity.com/app/3041230/discussions/0/837249693974041219/)
- [Steam Community: Game crash when teleporting to Tortuga](https://steamcommunity.com/app/3041230/discussions/0/837249543665996675/)
- [Steam Community: Game sometimes freezes when fast traveling to Tortuga](https://steamcommunity.com/app/3041230/discussions/0/807975352045511352/)
- [Steam Community: Fast Travel to Tortuga Freeze](https://steamcommunity.com/app/3041230/discussions/0/833873371400834658/)

---

## 【進行中】2026-05-03 アップデート以降の起動・描画不具合

> 直近報告：2026-05-03 配信のアップデート後、複数のプレイヤーから**起動ロードの著しい遅延**と画面フリッカーが報告されています。Steam Community で 29 reply 規模のスレッドが立ち、議論が継続中。修正パッチが配信されるまでの一時的な回避策を以下に記載します。

### 報告されている症状

| 症状 | 内容 |
|------|------|
| 起動ロード遅延 | 通常 1〜3 秒で開くタイトル画面が 15 分超 かかる例あり |
| 画面フリッカー | プレイ中に画面がちらつく（特定の GPU・解像度で再現報告） |
| 以前のビルドに戻しても再現 | 一部ユーザーは Steam の Beta タブで前のバージョンに戻しても解決しなかった |

### コミュニティで共有されている回避策（一時的）

> **未公式・未検証の回避策**です。あくまで Steam Community で複数プレイヤーが「これで通った」と報告している手順です。実行は自己責任で。

1. 既存セーブが入った状態で新規ワールドを作成してメインメニューに戻る
2. ゲームを完全終了する
3. 再起動して既存セーブを開く

→ 何らかのキャッシュ再生成が走り、ロードが正常化する例が報告されている。

### 公式対応状況

- 公式 Steam Announcements / windrose.support に該当バグの修正パッチ告知はまだなし（2026-05-04 時点）
- 開発側の認識・修正予定が出次第、本セクションを更新
- 影響を受けた場合は [windrose.support](https://windrose.support/) からのバグ報告を推奨

→ 議論スレッド: [Steam Community: New update startup issue](https://steamcommunity.com/app/3041230/discussions/0/837249543665944124/)

---

## SSD への過剰書き込み問題（パッチで改善済み）

> 現在の状況（2026-12-18 時点）：公式パッチ **0.10.0.4（2026-04-30）**で「ゲームプレイ中のディスク使用量を削減」、0.10.0.6（2026-05-18 頃）で「ディスク使用量の再削減・ディスク書き込みの最適化」が公式パッチノートに明記されました。以降の 0.10.0.7〜0.10.0.9 にはディスク関連の変更はありません。
>
> - Steam コミュニティでは 0.10.0.4 配信当日から「書き込みが数 KB/s 程度になった」「以前の約10分の1になった」との報告があります（測定方法の記載はなく、個人の報告です）
> - 開発元は「完全に解消した」とは発表しておらず、修正後の書き込み量の公式な数値もありません
> - 0.10.0.6 以降、この問題が再発したという報告は Steam コミュニティでは見つかっていません
>
> **現在は回避策は必須ではありません**。心配な場合は、下記の方法で自分の環境の書き込み量を確認してから判断してください。以下の「問題の規模」は修正前（0.10.0.3 以前）の数値です。

**修正前の Windrose は通常プレイ中に異常な量のディスク書き込みを発生させていました**（0.10.0.3.104 以前で確認）。

### 自分の環境で確認する方法

1. ゲームを起動した状態で タスクマネージャー → パフォーマンス → ディスク を開き、プレイ中の「書き込み速度」を見る
2. より詳しく見るなら リソースモニター（resmon）→ ディスク タブで、Windrose のプロセスの書き込み量（B/秒）を確認する
3. 航海中・拠点にいる時などで数分ずつ見て、修正前の数値（下表）と比べる

### 問題の規模（修正前）

| 項目 | 数値 |
|------|------|
| 書き込みレート | 通常 6.5〜24 MB/s、ピーク 100 MB/s |
| 1時間あたり書き込み量 | 20 GB〜50〜60 GB |
| 実セーブデータの実体 | わずか 約 30 MB |
| autosave 頻度 | 約1秒ごと（設計外の高頻度） |
| SSD 温度報告 | システムドライブで 83℃ 到達例あり（SSD の上限 70℃ を超過） |

### TBW（Total Bytes Written）への影響

- 50GB/時 × 3時間/日 = 150GB/日 ≈ 4.5TB/月
- 一般的な 500GB クラス SSD の保証 TBW は 150〜600TB
- → 保証期間（5年）より先に保証 TBW を使い切る計算になる
- 温度 83℃ も SSD 寿命を大きく削る領域

### 原因（技術的）

- RocksDB（埋込みデータベース）の WAL（Write-Ahead Log）/ SST ファイルが過剰にフラッシュされている
- UE5 の D3DSCache（DirectX 12 シェーダーキャッシュ、約 1GB 上限で常時上書き）も寄与
- 他の UE5 タイトルで同様の挙動は出ておらず、Windrose 固有の実装問題

### 開発者の公式認知

開発スタジオ **Kraken Express**（旧名 Windrose Crew、2026-04-14 改称、ウズベキスタン・タシュケント拠点）の関係者と思われる Cubert [WR] ハンドルが Discord で問題を認知している旨の発言が、Steam コミュニティのスレッドで転載されている：

> "We're aiming to deliver the fix in one of the nearest updates (most likely in the next one)."
> （次回アップデートでの修正を目指している）

 **注**: この個別ハンドルが Kraken Express の公式従業員かどうかは一次確認が取れていない。

その後、**0.10.0.4（2026-04-30）と 0.10.0.6（2026-05-18 頃）の公式パッチノートでディスク使用量の削減が明記**された（上記「現在の状況」参照）。

---

## 回避策（修正前向け。現在は任意）

### Junction Link でセーブを HDD/別ドライブに移動

セーブフォルダを別ドライブに物理移動し、Windows の Junction Link で元の場所からリダイレクトする方法。**書き込み先を SSD から外せるため、寿命消費を完全に回避できる**。

#### 手順

1. Windrose を終了
2. 以下のフォルダを別ドライブに移動（コピーではなく移動）
   ```
   C:\Users\[ユーザー名]\AppData\Local\R5\Saved\SaveProfiles
   ```
   移動先例: `D:\Windrose Saves\SaveProfiles`
3. コマンドプロンプトを「管理者として実行」で起動
4. 以下のコマンドを実行（パスは自分の環境に合わせて修正）：
   ```cmd
   mklink /J "C:\Users\[ユーザー名]\AppData\Local\R5\Saved\SaveProfiles" "D:\Windrose Saves\SaveProfiles"
   ```
5. junction が作成されたか確認：
   ```cmd
   dir /AL "C:\Users\[ユーザー名]\AppData\Local\R5\Saved"
   ```
   出力に `<JUNCTION>` 表示があれば成功

#### 注意点

- 移動先ドライブの種類：HDD は I/O 速度が遅いため、可能なら別の SATA SSD を推奨。NVMe → HDD は読込速度が大きく落ちる可能性あり
- GitHub にコミュニティ製の自動化ツールがあるが、利用前に必ず VirusTotal で検査すること
- コマンドプロンプト操作に不慣れな場合は、無理せず公式パッチを待つのも合理的な選択

#### セーブパスの表記揺れについて【要検証】

英語コミュニティでは以下2系統のパスが報告されている：

- `C:\Users\[ユーザー名]\AppData\Local\R5\Saved\SaveProfiles\`（`R5` は開発コードネームの可能性）
- `C:\Users\[ユーザー名]\AppData\Local\Windrose\Saved\SaveGames\`

**自分の環境で実際にどちらが存在するか確認してから操作してください**。両方ある場合は両方を junction 化するのが安全。

#### 元に戻す手順（公式パッチ適用後など）

公式パッチで SSD 書き込み問題が修正されたら、Junction を解除して元の状態に戻すこと。**順番を間違えるとセーブデータを失う恐れがある**ため慎重に。

1. Windrose を終了

2. junction が存在することを確認：
   ```cmd
   dir /AL "C:\Users\[ユーザー名]\AppData\Local\R5\Saved"
   ```
   `<JUNCTION>` 表示と退避先パス（例: `D:\Windrose Saves\SaveProfiles`）が出ることを確認

3. junction を削除（管理者権限のコマンドプロンプトで）：
   ```cmd
   rmdir "C:\Users\[ユーザー名]\AppData\Local\R5\Saved\SaveProfiles"
   ```

   >  **重要**: junction の削除は必ず `rmdir` コマンドで行うこと。エクスプローラーから右クリック削除しても通常は安全だが、ごく稀にjunction の中身（=退避先の実データ）まで削除される事故が報告されている。`rmdir` なら junction だけが消えて退避先データは無傷で残る
   >
   >  **絶対にやってはいけない**: `del /s` や `rmdir /s` は使わない。これらは中身を再帰削除するためセーブデータが消える

4. 退避先（例: `D:\Windrose Saves\SaveProfiles`）の SaveProfiles フォルダを元の場所に戻す：
   ```
   D:\Windrose Saves\SaveProfiles
   ↓ 移動
   C:\Users\[ユーザー名]\AppData\Local\R5\Saved\SaveProfiles
   ```
   エクスプローラーのドラッグ移動でも、`move` コマンドでも可

5. ゲームを起動し、セーブデータが正常にロードされることを確認

6. 確認できたら退避先のドライブにあった空フォルダ（`D:\Windrose Saves\` 等）を削除して片付け

#### junction 状態のまま運用を続けても問題はない

修正パッチ後も「別ドライブにセーブを置いたまま」でも動作上の支障は無い。書き込み量が正常化されればそのままで構わない。**戻すかどうかは好み**。

### 補助：Steam Cloud Saves 無効化

書き込み量自体の削減には直結しないが、**セーブファイル破損による Fatal Error クラッシュを回避**できる別件の対処として有効。

1. Steam ライブラリで Windrose を右クリック → プロパティ
2. 一般 タブの「Steam Cloud」項目のチェックを外す

---

## その他の既知問題

### Fatal Error / ローディング画面停止

- 主因: Steam Cloud Saves との同期競合によるセーブ破損
- 回避策: 上記の Steam Cloud 無効化
- Demo 版で発生時: `RocksDB` フォルダ削除で復旧
- 2026-05-04 のパッチ 0.10.0.5.120-073042fb でセーブ保管・バックアップシステムが刷新された：10分間隔の自動バックアップ + 終了時バックアップ、旧フォーマットからの自動マイグレーション、マイグレーション不能な破損ファイルを通知ウィンドウで提示する復旧 UI を内蔵。詳細は [パッチノート](patch-notes.md#patch-01005120-073042fb2026年5月4日) を参照

### Co-op 接続不可（ISP ブロック）

- 主因: 専用サーバーがモスクワ IP に解決され、一部 ISP がブロック
- 修正済み: Hotfix 0.10.0.2.54 で Direct IP 接続オプション追加
- メニューから手動でサーバーを選択可能

### Co-op の Shared Quest 同期不全

- 症状: Gunpowder 納品クエストが片方だけ完了、ボス戦死亡者が報酬除外 等
- 現状: パッチ待ち。詳細は [マルチプレイ](multiplayer.md) を参照

---

## 関連ページ

- [マルチプレイ](multiplayer.md)：Co-op 同期問題の詳細
- [パッチノート](patch-notes.md)：修正状況の追跡
- [更新履歴](changelog.md)

---

> 免責：本ページの回避策はコミュニティ検証情報に基づきます。Junction Link 操作はファイルシステムを変更します。**実行は読者の責任で行ってください**。心配な場合は公式パッチを待つ選択も合理的です。

---

情報源：
- [Save files spam destroys SSD - Steam Community](https://steamcommunity.com/app/3041230/discussions/0/802345591601392353/)
- [Excessive SSD write load caused by RocksDB - Steam Community](https://steamcommunity.com/app/3041230/discussions/0/807975352045546490/)
- [Excessive SSD Data Writing - Steam Community](https://steamcommunity.com/app/3041230/discussions/0/807975542034793658/)
- [SDD Issue FIX (Junction Link 手順) - Steam Community](https://steamcommunity.com/app/3041230/discussions/0/807975352045439259/)
- 開発者発言: Cubert [WR] @ 公式 Discord（上記「Excessive SSD Data Writing」スレッドでの転載）
- [Is the SSD issue fixed? - Steam Community](https://steamcommunity.com/app/3041230/discussions/0/837249163025622289/)（0.10.0.4 配信当日のプレイヤー報告）
- 公式パッチノート: [パッチノート](patch-notes.md) の 0.10.0.4 / 0.10.0.6
