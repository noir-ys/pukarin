<p align="center">
  <img src="assets/logo.png" alt="ぷかりん (PukaRin) ロゴ" width="220" />
</p>

# ぷかりん (PukaRin) v0.3.1-beta

> **ぷかりん (PukaRin)** は、FINAL FANTASY XIV (FFXIV) の潜水艦の探索ログを取り込み、フリーカンパニー・プレイヤー・潜水艦・資源ごとの取得実績や収入金額を管理・分析できる、Windows 向けローカルデスクトップアプリケーションです。**日本語 / English 両対応（UI ワンクリック切替・英語版ログ取り込み対応）**。

- **アプリ名**: ぷかりん (PukaRin)
- **現在バージョン**: `v0.3.1-beta`
- **開発者**: Noir Ys（X: [@noir_ys_](https://x.com/noir_ys_)）

---

## 📘 詳しい使い方・ヘルプ / 更新履歴

各画面の詳しい操作方法や起動オプション、活用ポイントはヘルプページに、バージョンごとの変更点は更新履歴にまとめています。

- 👉 **[📘 詳しい使い方・ヘルプページを見る (docs/HELP.md)](docs/HELP.md)**
- 📝 **[更新履歴・リリースノートを見る (CHANGELOG.md)](CHANGELOG.md)**

---

## ✨ 主な機能

- **単一実行ファイル＆完全ローカル動作**
  - `pukarin.exe` 1つだけで動作し、インストール作業や外部サーバー・外部アカウント連携は一切不要です。
  - データは実行ファイルと同じフォルダの `pukarin.db`（SQLite）に単一ファイル完結で保存されるため、フォルダごとや `.db` ファイル単体でのバックアップ・別 PC への移行も簡単です。
- **コピペ＆ファイル読み込みで簡単ログ登録（日英クライアント対応）**
  - ゲーム画面からコピーしたチャットログをそのまま貼り付ける「コピペで登録」と、ログファイルをドラッグ＆ドロップまたは選択する「ファイル選択で登録」（UTF-8 / UTF-16 / Shift-JIS 自動判別）に対応しています。
  - 日本語ログ・英語クライアントログ（`You obtain ...` / `subaquatic voyage finalized.` 等）の双方を自動判別して取り込めます（英語ログでは潜水艦名等からプレイヤーを自動逆引きし、未登録艦向けの手動補完にも対応。潜水艦名・プレイヤー名は大文字・小文字を区別せず既存マスタへ照合して正規名へ統一します）。
  - 登録前に抽出内容をプレビューで確認でき、同じ日時（時分）・内容の一致が見つかった場合は「重複ログ確認ダイアログ」で重複全量を確認したうえで「重複を除いて新規分だけ登録」「重複も含めてすべて登録」「キャンセル」を選べます。
- **日英バイリンガル UI ＆ 資源マスタ英語別名・統合機能**
  - ヘッダー右上の `EN` / `日本語` ボタンで表示言語を即時切り替えられ、テーマ設定から「自動 / 日本語 / English」も保存できます。グラフ・インサイト・CSV 出力も表示言語に連動します。
  - 資源マスタで日本語「別名」と「英語別名」を管理でき、日本語・英語双方のログで別々に登録された同一資源を 1 つへまとめる「資源統合（マージ）」機能を搭載しています。
- **自由レイアウト＆8種の詳細分析ダッシュボード**
  - 2〜12列の自由グリッドレイアウト編集（ドラッグ＆ドロップ並び替え・縦横リサイズ・高さ自動フィット・パネル表示 ON/OFF・プリセット保存）に対応しています。
  - 期間推移（トップ10 / ワースト10）、安定度分布＆ベスト記録＆休眠検知、潜水艦別パフォーマンス、ランク別変化、年別・月別比較、資源別収益貢献、曜日・時間帯傾向、クロス集計（ピボット）の 8 種類の詳細分析を利用できます。
- **サマリ・ダンプ表示＆Excel対応 CSV 出力**
  - Player 単位 / FC 単位、日別 / 月別、潜水艦合算の有無を自由に切り替えられる「サマリ」画面と、詳細なログ一覧を確認できる「ダンプ」画面を搭載しています。
  - 各集計結果は Excel で文字化けしない UTF-8 BOM 付き CSV（`pukarin_summary.csv` / `pukarin_dump.csv` / `pukarin_pivot.csv`）として `Downloads` フォルダへ保存できます。
- **育成中潜水艦の自動配慮（しきい値設定対応）**
  - 指定したランク未満の潜水艦（初期設定: ランク 85 未満、0〜200 で自由変更・`0` で無効化可）は自動的に「育成中」バッジ付きで表示され、ダッシュボードやサマリなどの統計・収支集計や休眠警告から除外されるため、稼働艦の収益データを正確に把握できます。
- **外観カスタマイズ（ダークモード・カラー・フォント）**
  - 「ライト」「ダーク」「システム設定に従う（OS 連動）」のカラーモード切替に加え、アクセントカラー・ヘッダーカラー、フォントプリセット 7 種・任意のローカルフォント指定、文字サイズ（小 / 標準 / 大）をカスタマイズできます。
- **安心の保護機能**
  - アプリ起動時に既存 DB がある場合は自動で `backup_db/` フォルダへタイムスタンプ付きバックアップを作成します。
  - 同じデータベースファイルに対する二重起動を防止し、複数ウィンドウによるデータ破損を回避します。

---

## 💻 動作環境

- **OS**: Windows 11（Microsoft Edge WebView2 環境）
  - ※ WebView2 が利用できない環境では、自動的に既定の Web ブラウザで開くフォールバック動作に対応しています。
- **ネットワーク**: 外部インターネット通信やログインアカウント不要（ローカル PC 内完結）

---

## 🚀 ダウンロードとクイックスタート

1. GitHub の **[Releases](https://github.com/noir-ys/pukarin/releases)** ページから最新版の **`PukaRin-v0.3.1-beta-win64.zip`** をダウンロードします。
2. ダウンロードした ZIP ファイルを任意のフォルダへ展開（解凍）します。
   > ※ ダウンロードフォルダ直下ではなく、専用のフォルダ（例: `C:\Apps\PukaRin\` やデスクトップの作業フォルダなど）へ展開してご利用ください。
3. 展開したフォルダ内の **`pukarin.exe`** をダブルクリックして起動します。
   - 初回起動時は同じフォルダに空の **`pukarin.db`** が自動作成されます。

### 🎁 同梱のサンプルデータで試す場合

配布 ZIP には 2 年分・匿名化済みのサンプルデータベース（`sample/pukarin.db`）を同梱しています。すぐにグラフや分析画面を試したい場合は、次のいずれかの方法で起動してみてください。

- **方法 A（コピーして起動）**: `sample/pukarin.db` を `pukarin.exe` と同じフォルダへコピーして（`pukarin.db` として配置し）`pukarin.exe` をダブルクリックします。
  - ※ 自分の運用を始める際は、一度「管理 ▾ → DB初期化」を実行するか、`pukarin.db` を削除・移動して再起動してください。
- **方法 B（コマンド引数で指定して起動）**: PowerShell またはコマンドプロンプトで `-db` オプションを指定します。
  ```powershell
  .\pukarin.exe -db .\sample\pukarin.db
  ```

詳しい画面の使い方や起動オプションについては **[ヘルプページ (docs/HELP.md)](docs/HELP.md)** をご覧ください。

---

## ⚠️ ご利用上の注意

- 本アプリは **ベータ版 (`v0.3.1-beta`)** です。アップデートや大量データ登録の前には、必要に応じて `pukarin.db` または `backup_db/` フォルダを別の場所へ控えとして保管しておくことをおすすめします。
- 本ツールは個人制作の非公式ツールです。ゲームクライアントへの干渉やメモリ読み取り・自動操作等は一切行いません。
- 記載されている会社名・製品名・システム名などは、各社の商標、または登録商標です。
- お問い合わせ・フィードバック: Noir Ys（X: [@noir_ys_](https://x.com/noir_ys_)）

---

## 🌐 English Overview

**PukaRin (`v0.3.1-beta`)** is a portable, offline Windows desktop tool for tracking and analyzing Final Fantasy XIV (FFXIV) Free Company submarine voyages, item drops, and Gil revenue.

- **Single Portable Executable**: Run `pukarin.exe` directly with local SQLite storage (`pukarin.db`), automatic startup backups (`backup_db/`), and no external cloud dependency.
- **Bilingual UI (Japanese / English)**: Click the `EN` / `日本語` button in the top-right header at any time, or choose **Auto / 日本語 / English** in Theme & Display Settings. Charts, Insights, Reports, and UTF-8 BOM CSV exports follow the active language.
- **EN & JP Chat Log Import**: Paste chat logs directly or load `.txt` files from either the English or Japanese FFXIV client (`You obtain ...` / `subaquatic voyage finalized.` / `attains rank`), with automatic player reverse-lookup and duplicate preview before saving.
- **Resource English Aliases & Merge**: Manage both Japanese and English aliases (`Alias (EN)`) per resource and merge duplicate resources recorded across EN/JP logs.
- **Quick Start**: Download `PukaRin-v0.3.1-beta-win64.zip` from Releases, extract it to a dedicated folder, and launch `pukarin.exe`. For sample data, run `.\pukarin.exe -db .\sample\pukarin.db`. See **[English Quick Guide (docs/HELP.md)](docs/HELP.md#10-english-quick-guide)** for details.

---

## 📜 ライセンス・利用条件

Copyright (c) 2026 Noir Ys. All Rights Reserved.

- **利用可能**: 個人・非営利目的での無償利用、SNS・ブログ・配信等での紹介やスクリーンショット掲載（紹介時は本ページの URL をご共有ください）
- **禁止事項**: 本ソフトウェア・同梱ファイルの無断再配布／転載、有償販売・商用利用、改変・リバースエンジニアリング等の解析行為
- **免責事項**: 本ソフトウェアは現状有姿（無保証）で提供されます。利用によって生じた損害について作者は責任を負いません。

詳しい利用規約および組み込み OSS ライブラリのライセンス一覧は以下をご確認ください。

- **[利用規約・ライセンス (LICENSE)](LICENSE)**
- **[サードパーティライセンス一覧 (THIRD_PARTY_LICENSES.txt)](THIRD_PARTY_LICENSES.txt)**
