---
title: BUI
description: Blender の UI を単体ライブラリ化。C カーネル + 各言語バインディング
# permalink:  # don't use
aliases:
  - BUI
  - blenderui
tags:
  - ui
  - blender
  - c
  - rust
  - python
  - github
draft: false
date: 2026-11-20
---

https://github.com/ppmpreetham/BUI

## なにもの

- Blender の UI (ウィジェット描画・操作ルール・見た目) を単体ライブラリにしたもの
- ブラウザ無し、webview 無し、Blender 本体も不要
- ライセンス GPL-3.0-or-later (Blender 派生)
- 公式サイト bui.preetham.top

## 構造

- 中核 = `kit/` (小さい C ランタイム)
  - ノードツリー、レイアウト、入力、描画、ネイティブウィンドウ (Win32/X11/Cocoa)
- 下に `gpu/` (ソフトラスタ既定 / D3D11 / OpenGL3.3) と `core/` (blenlib 抜粋)
- 全言語バインディングが同じ C カーネル共有。言語ごとの再実装無し
  - Rust: `blenderui-sys` が `build.rs` + cmake で C を静的リンク
  - Python: C 拡張、wheel 配布
  - C / D / Lua / Dear ImGui: C API 直叩き or 薄いラッパー
  - JS: napi-rs アドオン (Node/Bun)

## Blender コードの扱い (ハイブリッド)

- コピー: `kit/intern/blender/` に 3 ファイル 447 行
  - `interface_undo.cc` = テキスト入力中 Ctrl+Z 用 Undo スタック
  - `interface_string_search.cc` = 最近選んだ検索項目を上位表示するキャッシュ
  - `interface_utils.cc`
  - 改変箇所は `BUI:` コメントで明記
- コピー: `core/intern/` に blenlib 抜粋 (listbase, math, mempool, 式評価 expr_pylike_eval)
- 参照のみ: `ui/` = Blender `editors/interface` 原本 37 ファイル
  - `-DBUI_BUILD_UI=ON` のときだけビルド。既定 OFF。使わない
- 移植: `kit/` のウィジェット描画 (`interface_widgets.cc`) と操作 (`interface_handlers.cc`) は C で書き直し
- 自作: ジオメトリマネージャ、ウィンドウホスト、レンダラ、全バインディング、アニメエンジン

## 対応言語

- Python: tkinter 互換 (7846 名全対応、既存コード無改変で動く) / Qt 風 (部分) / Blender コンポーネント 45 種
- Rust: HTML + CSS + Tailwind v4、`rsx!`、hooks、gpui 互換構文
- JS: React 19 / Svelte 5 / Vue 3 / DOM 風 API。Node/Bun
- Dear ImGui (C++/C/Py/Rust)、C、Lua、D

## Blender らしい挙動

- 数値欄ドラッグ (カーソル消える、Shift 精密、Ctrl スナップ)
- 数値欄で数式 `2*pi`
- ファジーメニュー検索 ("ad cu" → "Add Cube")
- パイメニュー
- UI 全体 Undo/Redo
- Dark / Light テーマ + JSON カスタムテーマ

## JS の使いどころ

- Electron 代替。Node/Bun でネイティブウィンドウ。Chromium 無し
- `bui build app.jsx` で単体 exe 約 7MB、起動約 70ms、RAM 約 19MB (QuickJS 埋め込み)
- Web (WASM) は未実装。ロードマップ。ホームのデモはブラウザ用スケッチ

## 性能 (Ryzen 7 5800U / Windows 1 台のみ)

- Rust CPU 描画: 起動 38ms、RAM 13MB、アイドル CPU 0
- 同じ gpui コードで比較: gpui より初回フレーム約 5 倍速、CPU 約 8 倍少
- ダメージレンダリング → アイドル時 CPU 0%

## プラットフォーム

- Windows: 全部動く。D3D11 GPU 描画あり
- Linux: X11 動く。Wayland 実験的。OpenGL3.3
- macOS: Cocoa ネイティブ窓あり、Python / Rust / C は動く (実機 3 台確認)。Metal 無し → CPU 描画のみ
- macOS の JS は headless のみ
  - Node の UI スレッドが別スレッド。macOS はウィンドウをメインスレッド限定
- npm ビルド済みは Windows x64 のみ (パッケージ表)。他 OS はアドオンをソースビルド
  - 本文には Linux x64 ビルド済みの記述もあり、README 内で食い違い

## 制限

- アクセシビリティ未対応 (スクリーンリーダー不可)
- フォントは Inter のみ、フォールバック無し → 日本語は豆腐の可能性
- IME は Windows のみ
- OS ネイティブ風にならない。常に Blender 風
- retained mode。ビジュアルエディタ無し
- CSS は 745 プロパティ中 261 のみ描画
- GPL → 組み込むアプリも GPL

## 所感

- Blender アドオン周辺ツール、アーティスト向けツール、古い tkinter アプリの見た目刷新に向く
- gpui 互換 Rust UI の軽量代替としても面白い
- 商用の壁 = GPL + アクセシビリティ + 日本語フォント
- Mac で試すなら Python か Rust。JS は Windows PC 側で
