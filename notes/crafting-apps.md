---
title: Crafting Apps (ArtCraft) - エージェント前提の Adobe 系 OSS クローン群
description: Rust 製 Adobe 系クリエイティブアプリ群。PhotoCraft を実機で MCP 接続した検証、MaterialCraft/TextureCraft の中身、競合まとめ
# permalink:  # don't use
aliases:
  - Crafting Apps
  - PhotoCraft
  - MaterialCraft
  - TextureCraft
  - ArtCraft
tags:
  - rust
  - oss
  - mcp
  - ai-agent
  - photoshop
  - substance
draft: false
date: 2026-11-20
---

## 何これ

- Adobe コード不使用 (clean-room) で、Adobe 系アプリを Rust でゼロから作り直した OSS 群。元記事: コリス 2026-10-05
- Win/Mac/Linux ネイティブ (Electron なし)。大半は WebAssembly でブラウザ動作。Apache-2.0 / MIT。完全ローカル
- 配布: ArtCraft Launcher (Craft App Suite)。各アプリ約 30〜440MB。GitHub は `storytold/*`
- 最大の特徴 = **全操作がコマンド化**。UI・CLI・JSON 制御チャネル・MCP サーバーが同じコマンドを叩く (PhotoCraft は 500 超)

## ラインナップ (ランチャー画面)

- PhotoCraft (Photoshop)、VectorCraft (Illustrator)、FilmCraft (Premiere)、LightCraft (Lightroom)、PdfCraft (Acrobat)、EffectCraft (After Effects)、DesignCraft (InDesign)
- AniCraft (2D ベクターアニメ)、CADCraft、DeckCraft (スライド)、FigCraft (Figma)、GridCraft (表計算。[[gridcraft-excel-clone]])、SoundCraft、WordCraft
- MaterialCraft (Substance Designer 系)、TextureCraft (Substance Painter 系)
- Craft Anything (「あらゆるソフトの仕組みを知り自分で作る」。詳細未確認)
- 他社提供: MailCraft (macOS 利用不可)、SolidCraft (Tangency Labs、パラメトリック 3D CAD。[[solidcraft]])

## PhotoCraft 実機検証 (2026-11-20、v0.23.1、macOS)

- アプリに CLI 同梱: `/Applications/PhotoCraft.app/Contents/MacOS/photocraft-cli`。PATH 不要 (フルパスでよい)
- ヘッドレス編集:
  ```sh
  photocraft-cli run in.jpg \
    --cmd layer.newAdjustmentLayer.hueSaturation --params '{"saturation":-30}' \
    --cmd layer.newAdjustmentLayer.colorBalance --params '{"shadows":[-25,5,30]}' \
    --out out.png
  ```
- `commands --json --filter X` でパラメータ仕様 (範囲・デフォルト) 取れる。エージェント自己説明に使える
- PNG 出力はレイヤー平坦化 (警告出る)。レイヤー残すなら psd / pcraft
- 動いた: 赤黒バナー画像 → 寒色グレーディング。暗部潰れ気味 → 見て直すループ必要

### 起動中 GUI に MCP 接続 (ハマりどころ)

- 設定画面「エージェントによる操作を許可」にチェック = 許可しているだけ。待ち受けではない
- 制御ポートを 0 → 7878 にして再起動 → 127.0.0.1:7878 で LISTEN。だが Dock 起動だとトークンが毎回ランダムで stderr 出力のみ。`agent-connection.json` も token ファイルも出ない → 認証できず接続不可
- ランチャー経由の簡単経路 (Settings › AI agents) は `AI-MCP` フィーチャーフラグ (`ArtCraft/flags.toml` に `AI-MCP = true`) 前提
- 確実な方法: ターミナルから `--control` 付き起動
  ```sh
  PhotoCraft --control 7878 --control-token-file ~/.photocraft-control.token \
    --automation-read-root ~/Downloads --automation-write-root ~/Downloads
  photocraft-cli mcp --bridge 127.0.0.1:7878 --control-token-file ~/.photocraft-control.token
  ```
- 接続成功。MCP ツール 24 個 (command_run / command_batch / doc_open / doc_render_preview / ui_screenshot / ui_pointer / ui_menu_invoke など)。`command_batch` の引数は `steps: [{id, params}]`
- 起動中 GUI のドキュメントに調整レイヤー 2 枚追加 → GUI のレイヤーパネルに即反映。人間もその場で触れる = 「AI も人間も同じ文書を編集」実証
- Claude Code 恒久登録: `claude mcp add photocraft -- <photocraft-cli> mcp --headless --automation-read-root X --automation-write-root X` (ヘッドレス)。GUI 連携は `--bridge`

## PhotoCraft の完成度 (ROADMAP 自己評価 2026-10)

- 実務レベル ~45%、Essentials ユーザー ~61%。early alpha
- 公開バグ 953 件。性能目標 25 中 3 達成。PSD 書き出しは Photoshop が確実に受け付ける保証なし (#1281 / #2469)
- 日本語 UI 100%。縦書きツール、CMYK、ICC、日本の用紙サイズ印刷あり
- 漫画向け専用機能 (網点・集中線・コマ割り) は見当たらず
- 日本語 (2バイト文字) 入力は記事時点で非対応との指摘。CJK フォント同梱ビルドで改善

## MaterialCraft (v0.4.1) / TextureCraft (v0.6.1)

- MaterialCraft = ノードグラフでプロシージャル PBR マテリアル (BaseColor/Normal/Roughness/Metallic/Height/AO)。全面タイリング (16px〜8K)。`.sbs` 保存、`.mcraft` ZIP
- 旧 Rust 製プロシージャルライブラリは削除済。新プリミティブ式カタログ (メイン29項目・関数演算85・パターン4)。File → New → Atomic sample。Substance との数値互換は未確立
- TextureCraft = 3D メッシュへのテクスチャペイント。テクスチャセット・レイヤー・マスク・スマートマテリアル・ベイク・UDIM。GPU ベイク CPU 比約12倍、パストレ約25倍。「日常業務約93%」(自己評価)。UI 日本語対応
- 連携: MaterialCraft → File ▸ Send to TextureCraft (`.mcmat`)。グラフ入力 (例 `wear`) がスライダーのまま残る
- CLI 例: `materialcraft-cli export my.sbs out --set wear=0.7` (バリエーション量産)、`texturecraft-cli new builtin:crate crate.tcraft --sample` → `render` → `export`
- ゲームアセット向けの流れ: Tripo/Blender でメッシュ → TextureCraft でベイク + MaterialCraft 素材 → エンジン向けプリセットで書き出し
- 未検証。次回試すなら TextureCraft の `new builtin:crate --sample` → `render` まで約10分

## 競合 (2026-11 調査)

- Adobe for Creativity コネクター: Claude 向けホスト型リモート MCP (2026-04-28)。50+ ツール。Express/Firefly 級中心。デスクトップのフルパワーは非対応
- Adobe ローカル MCP: MAX 2026 で予告。非公開ベータ 2027 初め。まだ導入不可
- Firefly AI Assistant: 公開ベータ (Photoshop/Premiere/Illustrator/InDesign/Frame.io)
- Anthropic 創作コネクター 9 種 (2026-04-28): Adobe、Blender、Autodesk Fusion、Ableton、Splice、Affinity by Canva、SketchUp、Resolume。**Substance は無し**
- コミュニティ MCP: adb-mcp (Photoshop、UXP プラグイン要)、GIMP MCP (maorcc 等)、Inkscape MCP、Substance Painter MCP (Painter MCP Pro 有償 179 ツール、SubstancePainterMCP OSS 79 ツール、dcc-mcp-substance3d)
- CLIP STUDIO PAINT: MCP・公式エージェント連携 見つからず。セルシスは 2022 年に画像生成 AI 搭載撤回、方針維持。名前似の Clip Studio AI は別物
- AI テクスチャ生成サービス: Meshy、Tripo、Polycam (無料ブラウザ)、Scenario、Layer、PLAYTEX AI、StableGen (Blender アドオン)。「絵から素材を出す」生成 AI vs 「パラメータで制御できる素材を組む」MaterialCraft。再現性・微調整は後者、多様性・速さは前者
- 差別化: 既存アプリへの後付け MCP vs 最初から全操作コマンド化。後者は他に見当たらず。ただし完成度は本家に遠い

## AI に任せたとき (Substance 未経験でも使えるか)

- 肩代わりしやすい: 操作手順、定型作業 (ベイク・書き出し・パラメータ量産)、試行錯誤の回数
- 足りない: 「良い」の判断、UV・PBR の前提知識、失敗の切り分け
- 現実解: 自分 = ディレクター、AI = 操作担当。完成像・参考画像を言葉で渡し、見た目の言葉でフィードバック
- 漫画制作: 描画は CSP 等、仕上げ・変換・量産を PhotoCraft CLI という分業が現実的。元 PSD は必ず残す

## 関連

- [[gridcraft-excel-clone]]
- [[solidcraft]]
- [[web-tabs-2026-11-04-review]]
