---
title: Midjourney と NovelAI 調査
description: ローカル生成勢向け。Midjourney / NovelAI の料金・参照機能・ローカル再現可否まとめ
# permalink:  # don't use
aliases:
  - Midjourney
  - NovelAI
tags:
  - ai-image
  - midjourney
  - novelai
  - comfyui
draft: false
date: 2026-11-26
---

## きっかけ

X トレンド。Midjourney Niji V8 (11/24〜25) と NovelAI V5 精密参照 (11/25) 話題。
おれ ローカル生成 (ComfyUI) 専門。商用サービス 使ったこと無い。調べた。
用途: ゲーム用キャラ コンセプトアート。Tripo3D 渡す 4 面図 (前後左右) のベース。

## 結論

- コンセプト出し = Midjourney / NovelAI。仕上げ・4 面図 = ローカル (Qwen Image Edit など)。この分担 妥当
- 商用サービスの強み = 独自大規模学習モデル本体。ワークフローで再現不可。近似のみ
- 「1 枚で正確な 4 面図」保証 どっちも公式 docs に無い。4 面図 ローカルで作る方が制御しやすい (未検証)

## Midjourney

プラン (公式 docs。サブスクのみ)

| | Basic | Standard | Pro | Mega |
|---|---|---|---|---|
| 月額 | $10 | $30 | $60 | $120 |
| 年払い 月換算 | $8 | $24 | $48 | $96 |
| Fast GPU | 3.3h | 15h | 30h | 60h |
| Relax | なし | 画像無制限 | 画像+SD動画無制限 | 同左 |
| Stealth(非公開) | × | × | ○ | ○ |

- 追加 GPU $4/h。Fast 未使用分 翌月に持ち越さない
- 全プラン Edit Model (文章で画像編集) 使える
- 商用: 生成物 自分のもの (解約後も)。年商 $1M 超企業 Pro/Mega 必須
- Relax 待ち 0〜30 分。repeat/permutation と HD 動画 Relax 不可
- Standard が現実的な最低ライン (Fast 切れても Relax で回せる)。非公開必要なら Pro

GPU 消費目安 (公式概算)

- SD 画像 0.8 分 / HD (2048px) 1.3 分 → Basic 200 分で SD 約 250 回
- Edit Model SD 1 分 / HD 2.3 分
- Draft (V8.1/8.2) 0.4 分で 24 枚 (512px)。web 限定。気に入った 1 枚だけ Vary/Remix で高解像度化 → 安い
- Upscale 2 分 / Omni Ref 2 分 / 動画 4 本 SD 8 分・HD 26 分

制御手段 (LoRA 無し。代わりに 3 系統)

- **sref** `--sref 画像URL or 数値コード`
  - 色・画材・質感・光だけ移る。物体 人物 移らない
  - 複数画像可。`--sw 0-1000` (既定 100) 強度。`--sv` バージョン
  - プロンプト = 中身だけ。「この絵柄で犬」NG → 「detailed portrait of a dog」OK
  - Style Explorer でコード探す。画像からコード作成は不可
- **Style Creator** 画像グリッド選んでコード自作 (web 限定)。5〜10 ラウンドで安定。GPU 消費
- **Moodboard** 画像群から自分用スタイル。`--p mID`。sref より広い傾向。LoRA に一番近い。`--sw` `--sv` 併用不可。`--stylize` で強度。画像足すと新コード、旧コード有効
- **Edit Model** (V8.1/8.2) 参照最大 4 枚。Omni/Character Reference の後継。キャラ同一性。視点変更 用途あり
- 弱点: 特定キャラ覚えさせ不可。ControlNet 相当 (ポーズ 深度) docs に記述無し

## NovelAI

- アニメ・漫画専門 + 小説生成。Web UI。タグ指定 効く
- 料金: Paper 無料 (画像 30 回) / Tablet $10 (1000 Anlas) / Scroll $15 / Opus $25 (10000 Anlas)
  - Opus: 1024² 以下・28 steps 以下・単発なら Anlas 無料 (V5 は使用量上限あり)
  - 解約 → Subscription Anlas ゼロ
- V5 (Full / Curated): 日本語プロンプト OK。アルファ透過。最大 22 キャラ。268,000 B200 GPU 時間で自社学習
- **Precise Reference は V4.5 のみ** (公式 docs 注記)。V5 非対応。Vibe Transfer と併用不可。+5 Anlas/回
  - Character / Style / Character & Style
  - Strength / Fidelity スライダー
  - 参照 = 全身 直立 中立ポーズ 単純背景。1024x1536 / 1472x1472 / 1536x1024
  - 4 面図タグ: `multiple views` `turnaround` `reference sheet` `no text` `cropped shoulders` `expressions`
  - キャラ参照 複数 → 混ざる (別キャラ扱いにならない)
- Vibe Transfer: 雰囲気引き継ぎ。V4 以降
- Director Tools: 背景除去 / 線画 / スケッチ / 着色 / 表情変更 / ゴミ消し

## 参照画像で絵柄そろえる = どれ

- Midjourney: sref (その場) か Moodboard (保存・再利用)
- NovelAI: Precise Reference の Style Reference か Vibe Transfer
- 「似た絵柄」と「同じキャラ」別物。キャラ固定 → Edit Model / Character Reference

## ローカル (ComfyUI) 再現できる？

- モデル本体: 不可。技術非公開
  - NovelAI: V3 論文あり ([arXiv 2409.15997](https://arxiv.org/html/2409.15997v1))。SDXL 改良。V4 以降 独自設計で情報無し
  - Midjourney: 内部情報ゼロ。sref コードの仕組みも不明
- ワークフロー近似 可:
  - 精密参照 ≒ IP-Adapter FaceID / Plus Face (キャラ)、標準 IP-Adapter (絵柄)。[lilting.ch の記事](https://lilting.ch/articles/novelai-precise-reference-local-ipadapter)
  - Midjourney Edit Model ≒ Qwen Image Edit
- ComfyUI から NovelAI API 呼ぶ node あり ([ComfyUI_NAIDGenerator](https://github.com/bedovyy/ComfyUI_NAIDGenerator) など)。Anlas 消費。V5 では参照 無視される
- アニメ品質 ローカル = Illustrious / NoobAI 系 SDXL + LoRA が近い (未検証)

## TODO

- NovelAI Paper 無料枠 (30 回) で `turnaround` 試す
- Midjourney 無料トライアル有無 未確認 (Free Trials ページ未読)
- Qwen Image Edit 視点変更 → 4 面図 品質検証
- Niji V8 詳細 未確認 (公式一次情報なし)

## 参考

- [X トレンド](https://x.com/i/trending/2125365221971902528)
- [NovelAI docs: Models](https://docs.novelai.net/en/image/models)
- [NovelAI docs: Subscription](https://docs.novelai.net/en/subscription)
- [NovelAI docs: Precise Reference](https://docs.novelai.net/en/image/precisereference)
- [NovelAI docs: Director Tools](https://docs.novelai.net/en/image/directortools)
- [Midjourney docs: Comparing Plans](https://docs.midjourney.com/hc/en-us/articles/27870484040333-Comparing-Midjourney-Plans)
- [Midjourney docs: GPU Speed](https://docs.midjourney.com/hc/en-us/articles/32016412137741-GPU-Speed-Fast-Relax-Turbo)
- [Midjourney docs: Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference)
- [Midjourney docs: Moodboards](https://docs.midjourney.com/hc/en-us/articles/39193335040013-Moodboards)
- [Midjourney docs: Style Creator](https://docs.midjourney.com/hc/en-us/articles/41308374558221-Style-Creator)
- [Midjourney docs: Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)
- [Midjourney docs: Draft Mode](https://docs.midjourney.com/hc/en-us/articles/35577175650957-Draft-Conversational-Modes)
