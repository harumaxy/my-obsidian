---
title: 画像生成API価格比較 (fal / WaveSpeed / MiniMax公式) 2026-11
description: MiniMax-H3-Image と P-H3-Image を API で使う場合の価格・サービス比較
# permalink:  # don't use
aliases:
  - H3画像API比較
tags:
  - ai
  - 画像生成
  - fal
  - wavespeed
draft: false
date: 2026-11-20
---

# 画像生成API価格比較 (2026-11-20)

[[ai-best-models-2026-11]] の続き。
H3 系画像モデルをローカルでなく API で使う場合の比較。
価格は各サービスの公式ページを直接取得して確認。

## 結論

- 安さ: 1K/2K 画像は WaveSpeed の H3-Image ($0.03) < fal/公式 ($0.022〜)。差は小さい
- P-H3 試す: WaveSpeed 一択 (fal に無い)
- LoRA: WaveSpeed の P-H3 LoRA が追加 +$0.015 のみ
- Edit 参照多め: fal/公式 は入力画像もトークン課金で、WaveSpeed は 1 枚追加 +$0.005 固定
- 迷ったら両方に少額チャージして比較

## サービス概要

- fal.ai: 老舗の統合推論 API。SDK・Playground 整備
- WaveSpeedAI: 統合推論 API。2025 年設立の新しめ会社。1,000+ モデル (docs 上は 700+)。プリペイド
- Kie.ai: 再販アグリゲーター。安いが SLA なし、評価割れ。試作向き
- MiniMax 公式: H3 系のみ

## MiniMax-H3-Image 価格 (1画像あたり)

fal と公式は同じトークン単価 ($2.30/M 入力テキスト、$1.50/M 入力画像、$3.80/M 出力画像)。
→ 1画像あたりも同等と推定 (fal 側の実額は未確認)。

公式の例 (Standard):
- T2I 1K: $0.0218 / 2K: $0.0233 / 4K: $0.0688
- Edit 参照1枚 → 1K: $0.0265 / 2K: $0.0266 / 4K: $0.0731
- Edit 参照3枚 → 1K: $0.0356 / 2K: $0.0418 / 4K: $0.0791
- 4K 50% 引きキャンペーン表示あり。ただし別情報で 11/17 終了とも。要注意

Highspeed (公式): T2I 1K $0.0353 / 2K $0.0362 / 4K $0.130

WaveSpeed の H3-Image T2I: 1K $0.03 / 2K $0.03 / 4K $0.09

## P-H3-Image 価格 (WaveSpeed のみ)

T2I (1画像)
- 1K $0.02 / 1.5K $0.03 / 2K $0.04 / 3K $0.08 / 4K $0.12

T2I + LoRA (固定サーチャージ込み、LoRA 数で増えない)
- 1K $0.035 / 1.5K $0.045 / 2K $0.055 / 3K $0.095 / 4K $0.135

Edit (1枚目は込み、追加画像 +$0.005/枚 基本)
- 1K: 1枚 $0.03 / 2枚 $0.035 / 4枚 $0.045 / 6枚 $0.055
- 2K: 1枚 $0.06 / 2枚 $0.065
- 4K: 1枚 $0.18

fal.ai: P-H3-Image エンドポイントは見つからず。

## fal の H3 エンドポイント

- minimax/h3-image/text-to-image (loras 引数あり)
- minimax/h3-image/edit (参照最大16枚、最大 20MP)
- minimax/h3-image/highspeed/text-to-image
- playground / sandbox は 11/23 まで無料

fal の T2I 入力に `loras` 引数あり。LoRA 対応と思われる (詳細未確認)。

## 注意

- fal の 1画像あたり実額は表示なし。トークン単価からの推定
- WaveSpeed は会社情報 (所在地) の記載割れ。実績データなし
- 同条件 (解像度・参照枚数) での厳密比較は未実施
- ライセンス (地域制限) は SaaS 経由でも各規約で要確認

## 参照

- https://fal.ai/models/minimax/h3-image/text-to-image/llms.txt
- https://fal.ai/models/minimax/h3-image/edit/llms.txt
- https://platform.minimax.io/docs/pricing/overview
- https://wavespeed.ai/models/wavespeed-ai/p-h3-image/text-to-image
- https://wavespeed.ai/models/wavespeed-ai/p-h3-image/image-edit
- https://wavespeed.ai/models/wavespeed-ai/p-h3-image/text-to-image-lora
- https://wavespeed.ai/models/minimax/h3-image/text-to-image
