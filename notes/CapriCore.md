---
title: CapriCore
description: Windows 用 AI デスクトップ常駐キャラ (Electron)。実装と画像生成の調査メモ
# permalink:  # don't use
aliases:
  - Capri
tags:
  - electron
  - desktop-companion
  - ai
draft: false
date: 2026-11-19
---

https://github.com/CapriChooms/CapriCore/

## これ何

- Windows 専用 AI デスクトップコンパニオン v1.1.2。Electron。OpenClaw ベース
- キャラ Capri、デスクトップに常駐。Cyberpunk: Edgerunners 2 の Capri のファン翻案 (非公式)
- Windows 10 22H2 / 11 x64。RAM 8GiB 最小。インストーラ未署名
- ソース起動: `npm ci` → `npm run setup` → `npm run models:pull` → `npm run desktop` (Node 24.22.1+)

## 機能

- 推論: 同梱ローカル LLM (Qwen3.5)、HF GGUF、OpenAI 互換 API (OpenRouter, DeepSeek, Gemini, Lemonade 等)
- CPU/GPU 負荷上限 (既定 85%)
- UI 51 言語
- 音声: ローカル ASR、TTS は Chatterbox (GPU) / Qwen3-TTS (CPU, BETA)。マイク・音声は起動時 OFF
- 記憶: 検索可能な記憶ファクト、文書 KB、パスワード付き別メモリ箱
- ツール (許可制): ファイル/アプリ操作、Spotify、Discord、Web 検索、ワークフロー録画、ユーザーツール
- Computer control は BETA (可視インジケータ + Esc 中断)
- 音楽 BPM 検知アニメ、通話連携
- アバター: 表情、口パク、頭なで、瞬間移動、窓縁ポーズ、徘徊

## 構成

- `apps/desktop/` Electron 本体 (`main.mjs` 8300 行 + `main/*.mjs` + `renderer/*`)
- `packages/runtime` Electron 非依存。llama-server / OpenClaw gateway を子プロセス管理
- `integrations/` Python/JS 連携 (ASR, TTS, NPU, Spotify 等)
- `apps/desktop/native/*.cs` C# ネイティブ (AppContainer サンドボックス、タスク録画)
- 主要データ: API キーは main 保管 + Windows 暗号化 + 認証付き loopback プロキシ

## Electron 実装の要点

### 透明窓 (`main/secure-window.mjs`)

- `frame:false, transparent:true, backgroundColor:'#00000000', skipTaskbar:true, hasShadow:false`
- `sandbox:true, contextIsolation:true, nodeIntegration:false`。遷移・新規窓・F5 拒否
- `backgroundThrottling:false` で裏でもアニメ継続
- 生成時 `setIgnoreMouseEvents(true, {forward:true})` でクリック透過
- `main/window-topmost.mjs`: Windows は `setAlwaysOnTop(true,'normal')`。Electron 45 既定の floating だと HWND が topmost にならない回避

### クリック透過の切替 (`main/pointer-controller.mjs`)

- 16ms `setInterval` で `screen.getCursorScreenPoint()` をポーリング
- カーソルが UI 領域 or スプライト不透明ピクセル(mask)上 → `setIgnoreMouseEvents(false)`、外 → `true`
- キャラ輪郭だけクリック可、周囲は背後アプリへ貫通
- ドラッグはカーソル差分で `window.setBounds(bounds, false)`。分数 DPI で `setPosition` は丸め誤差が溜まるため、サイズ込み `setBounds` を使う。静止時はネイティブ呼出なし

### 徘徊 (`avatar-roaming.mjs`)

- 専用タイマーなし。既存 tick から `due()` 判定。間隔 × (1〜1.2 倍ランダム)。操作中は 5 秒延期

### アバター (`renderer/avatar-*.mjs`)

- スプライト PNG + ポーズ別ランドマーク表 (口位置・角度・目・頭頂)
- 口形 4 種 (`closed/small/round/wide`) を口位置に重ねる。逆さ天井ポーズも座標定義
- 周辺: `animation-director`, `avatar-headpat`, `avatar-teleport-motion`, `avatar-drag-tether`

## 画像の作り方

- **AI 画像生成**。アニメ切り抜きではない。LoRA 学習の記載もなし
- 文書上「組み込み ImageGen で順次生成」(`docs/capri-sprite-generation-plan.md`)。具体的モデル名は不明
  - 開発に使った AI エージェント環境付属の画像生成ツールと推測 (未確認)
- ニュートラル立ち絵 (`capri-neutral.png`) を master に、表情 14 × ポーズ 9 から必要な組合せをバッチ生成 (A1 表情 / A2 ポーズ / A3 組合せ / F0 フラート反応)
- 計 80 PNG 生成、実配布 68 フレーム (1254×1254 キャンバス、アンカー 627,1166)
- 生成後: 輪郭・スケール・接地点の位置合わせ、ゴミ除去、歩行確認
- 口は白い三角形、声量 3 段階
- 実プロンプト・採用選択のログ保存。バッチごとにプレビュー HTML + バリデーション JSON
- 実行時にフレームのハッシュ検証。破損なら修復警告

## ライセンス・権利

- コードは GPL-3.0
- キャラデザイン・商標・原作素材の権利は付与されず。「非公式ファン作品、公式提携主張なし」
- 再配布・商用化は別途許諾が必要。グレー

## 学べる点

- ポーリング + ピクセルマスクで透過窓のクリック判定
- DPI 丸め対策 `setBounds`
- Windows topmost 回避
- Electron main をセキュリティ境界にする設計 (狭い IPC、サンドボックス、権限の明示付与)

## 深掘り候補

- `apps/desktop/geometry.mjs` (マスク当たり判定)
- `main.mjs:7632 createWindow`
- `renderer/animation-director.mjs`
- `assets/capri/sprites/v1/*-generation.json` (生成モデルの手掛かり)
