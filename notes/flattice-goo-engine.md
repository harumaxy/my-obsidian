---
title: Flattice と Goo Engine
description: Blender 用 NPR 顔平坦化アドオン Flattice と、アニメ特化 Blender フォーク Goo Engine のメモ
# permalink:  # don't use
aliases:
  - Flattice
  - Goo Engine
tags:
  - blender
  - npr
  - 3d
draft: false
date: 2026-11-23
---

# Flattice と Goo Engine

## Flattice

- URL: https://superhivemarket.com/products/flattice
- 作者: Dillon Goo Studios (Goo Engine と同じ作者)
- Blender / Goo Engine 用アドオン。NPR キャラ向け「パース平坦化 Lattice」自動生成ツール
- 顔、胸、全身を擬似正投影にする。3D キャラ、2D 絵っぽくなる
- 狙い: 顔の焦点距離、カメラから切り離す。幾何学的に正しくなくても、2D 絵として可愛い形を保つ

### 使い方

- 入力 3 つ: 親ボーン、メッシュ(複数可)、3D カーソル
- 「Add Flattice」ボタン 1 回で自動実行
  - 3D カーソル位置基準で頂点グループ(ウェイト)作る
  - カメラ追従 driver 作る
  - リグへ親子付けする
- 選択ボーンの Properties (N パネル) の Flattice 値、0 → 1 で有効化
- アニメ可、ライブラリオーバーライド可、UI スクリプトから呼べる

### 対応

- Win / Mac / Linux
- Blender 3.6〜5.1、Goo Engine 3.6〜4.4

### 用途

- アニメ調 3D キャラ、広角・アップで顔が歪むの防ぐ
- カットごとに平坦化量をキーフレームで変える演出
- VTuber / MV / ショート動画、ゲームのカットシーン
- リアル系キャラ、リグ無しメッシュは不向き

## Goo Engine

- Blender のフォーク。アニメ / NPR 特化。Eevee にトゥーン向けシェーダノード追加
- 2024-12 時点で Blender 4.1 ベース (旧 Eevee 最後の版)。現行版は未確認
- ソース: GitHub `dillongoostudios/goo-engine`。ビルド済みバイナリは Patreon 支援で配布
- 通常 Blender アドオンもほぼ動く。ただし最新 Blender 機能が必要な制作には不利
- 注意: `gooengine.com` はドメイン売り物件。公式ではない

### 公式 NPR プロトタイプ

- 2024-12、Blender Foundation と DillonGoo が共同で実験ブランチ公開 (Win / Linux / mac)
- NPR 機能の本家取り込みが目的。Goo Engine も並行開発継続
- NPR 目的なら、まず公式 NPR プロトタイプが入手しやすい。Goo 独自機能が欲しい時のみ Goo Engine
- 非公式: Blender 5.1 への移植あり (内容未検証)

### 3D → 2D スプライト用途

- 相性良い。固定正投影カメラ + トゥーン / アウトラインでレンダ → 連番 PNG → スプライトシート
- 背景透過: Film → Transparent
- 8 方向・アニメ連番: カメラ回転 + Python で自動化
- ピクセルアートは Blender 外で縮小・減色が必要
- スプライト用途だけなら、標準 Blender + EEVEE + 正投影カメラ + トゥーンノードで足りる。Goo 必須ではない
- ComfyUI と組合せ: 3D レンダを ControlNet 入力 (ポーズ・深度) に使う手もある

## Sources

- [Goo Engine: Blender for 3D anime (CG Channel)](https://www.cgchannel.com/2023/07/check-out-goo-engine-blender-for-anime)
- [Blender 実験 NPR ビルド (CG Channel)](https://www.cgchannel.com/2024/12/check-out-blenders-experimental-non-photorealistic-rendering-build/)
- [Goo Engine devs team up with Blender Foundation (80.lv)](https://80.lv/articles/goo-engine-devs-team-up-with-blender-foundation-on-blender-npr-prototype)
- [Porting Goo Engine and NPR prototype to Blender 5.1 (Blender Artists)](https://blenderartists.org/t/porting-goo-engine-and-npr-prototype-to-blender-5-1/1635806)
