---
title: 分野別ベストAIモデル (2026-11)
description: StudioYebisu の分野別ベストモデル羅列。LLM + 画像・音楽・動画・TTS
# permalink:  # don't use
aliases:
  - ベストAIモデル
tags:
  - ai
  - llm
  - 画像生成
  - ComfyUI
draft: false
date: 2026-11-20
---

# 分野別ベストAIモデル (2026-11-20)

元ポスト: https://x.com/studio_yebisu/status/2123715571573538899
まとめ: https://x.com/studio_yebisu/status/2123719068670955949

投稿者 = StudioYebisu。全部投稿者の主観。独立ベンチ確認なし。
「地元」 = ローカル (自分のPCで動かす)。Grok 翻訳のクセ由来。

## 使い分け必要か？

ほぼ不要。エース1つ固定。困った時だけ足す。
- 乗り換えコスト、プロンプト調整、ハーネス差の方が実害大
- 使い分け効く場面: コスト最適化、量産、ローカル必須 (機密・オフライン)
- 投稿者「ドパガキ向け」自称。リプ「結論もう出た」

## LLM 要点

- 大エース: Gemini 4 Neon ($3/$15)。コスパ強い。2026-11-18 リリース
  - プロモ価格の可能性 (9to5Google: 後 $4/$20)。公式未確認
  - 1M 文脈。入力 テキスト/画像/音声/動画、出力 テキストのみ
- 安定エース: Opus 5.5 ($4/$20)。過剰書き換え少、放置向き
- 爆速実装: GPT-Sol-6.2 Fast
- 詰まり突破: Fable 5.2 (地力トップ、高い)
- 長時間実装・調査: GPT-6.2 Astra (雑指示だと暴走)
- PC操作: GPT-Sol-6.1 Terra Fast
- 雑務 Worker: Gemini 4 Hydrogen / DeepSeek V4.1
- 監視・分類: Liquid d1.2 / Gemini Decision 1
- Bot: Meta Muse
- 激安API: OpenCodeGo / CommandCode ($10)
- 地元LLM: Qwen3.8-Flash-Next、DeepSeek V4.1 Flash、Qwen3.8-27B (12〜24GB)
- 統合クライアント: T3 code

## 画像生成

API
- GPT-Image-2.6: まだ最強
- Nano Banana Pro: キャラ維持・連続編集
- MAI Image: 強いが誰も使ってない
- Seedream 5.5 / Ideogram 4.6 / Krea 3: 一線級

地元 (ComfyUI)
- **P-H3** (Pruna P-H3-Image): 8step・最大8参照・8MP。絵柄・キャラ維持強い。マンガ・表情差分・Edit 得意。ComfyUI で拡散
- **MiniMax-H3-Image**: 6step・最大16参照・ネイティブ16MP。桁違い品質、11月以降トレンド候補 (投稿の「8〜16GB 動作」は公式と不一致。詳細は下の調査節)
- Krea 2: LoRA で化ける
- Qwen-Image-2.1: 日本語・透過
- MOSS-Image: JSON 構図・マンガ向き
- H3 系は動画由来で柔らかい → 工程分業前提

## 音楽

- Suno v6: 音整うが無難、DL 制限
- ACE-Step 1.5: 地元・高速・商用可 (MIT)・数GB VRAM
- YuE2 Studio: 構成重視、楽譜・SynthV 連携。重い、規約確認要

## 動画 (30秒 + 音付き時代)

- Seedance 2.5: 物理・場面維持 最強、高い
- Seedance 2.5 Flash: 安め
- Kling 4.0: 安定、手・文字・カメラ
- Wan 3.0: 安め、資料直読み。API 専売化、地元は Wan 2.2 止まり
- MiniMax H3: 地元、演技・リップシンク・音声直結
- LTX-2.5: 地元爆速、22B 音声同時
- Genie 4: 世界モデル、API 公開開始

## TTS

- ElevenLabs v4: 日本語演技トップ
- Gemini 3.8 Flash TTS: 日本語次点
- DRAMA3: 地元、劇的演技。35B 重い、規約注意
- Irodori-TTS: 地元、日本語。絵文字で感情制御

## 自分用メモ

RTX4080 16GB + ComfyUI 環境。試す価値高い:
- 画像: P-H3、MiniMax-H3-Image (16GB は厳しい。下の調査節参照)
- 動画地元: LTX-2.5、MiniMax H3 (VRAM 未確認)

## P-H3 / MiniMax-H3-Image 調査 (2026-11-20)

結論: RTX4080 16GB だと厳しい。投稿の「8〜16GB 動く」は公式情報と不一致。

共通
- 元 = MiniMax H3 (動画モデル)。P-H3 = H3 の DiT + Pruna の text encoder / LoRA 追加
- ファイル: DiT int8 21GB + Qwen3-VL-32B text encoder int8 25GB

P-H3-Image (Pruna)
- 8step、CFG なし、ネガティブなし、最大 8MP
- 全ファイル約 35GB、int8 で VRAM 約 21GB (公式 doc)
- 2GB LoRA あり。MiniMax H3 手元にあれば Load LoRA (Model Only, 1.0) で適用
- Edit: image_1 + 参照最大7枚。出力は元画像サイズ、最低 4MP に拡大
- 弱点 (Pruna 自己申告): 手、背景の小さい人、細かい文字 → マンガのコマ内小文字・線画は不利かも

MiniMax-H3-Image (公式)
- 6step、CFG なし、参照最大16枚、ネイティブ 16MP。1チェックポイントで T2I + Edit
- ComfyUI 公式テンプレあり。初期 4MP (低 VRAM 機が落ちない設定)
- 実測報告: 約 48GB VRAM で 10〜15秒/枚 (サードパーティ blog)

マンガ・Edit
- マンガ専用機能は確認できず。「マンガ向き」は主に MOSS-Image の話
- P-H3 得意: 人物、アニメ調、グラフィック + 短い文字
- Edit は多参照が強み。表情差分・キャラ維持をプロンプトだけでやる
- 日本語検証記事: https://note.com/sepiablue/n/n8240de6a78bf

LoRA / ControlNet
- LoRA: 読めるが MiniMax H3 向け学習のみ有効。SD/SDXL/Flux の LoRA 流用不可。コミュニティ LoRA 薄い
- ControlNet: 対応記述なし。ポーズ・線画固定は期待しない
- 代替: 多参照 Edit でキャラ・構図を寄せる

ライセンス
- MiniMax H3 Community License。一部地域は別ライセンス必須 (blog 曰く US/EU/UK/韓国除外。日本は含まれない)。商用は別途申請
- 出力にも制約が及ぶ情報あり。原文未確認 → Hugging Face で要確認

週末の進め方 (16GB)
1. 手元 GPU は厳しい。DiT 21GB + TE 25GB は載らない。RAM オフロードは速度未確認
2. 試すなら ComfyUI Cloud か 24GB 以上 GPU を借りる
3. 16GB で確実に遊ぶなら MOSS-Image / Qwen-Image-2.1 を先に (VRAM 未確認)

未確認
- 低 VRAM 向け量子化 (GGUF 等) の有無
- ControlNet 相当の対応

調査ソース
- https://docs.comfy.org/tutorials/image/pruna/p-h3-image
- https://docs.comfy.org/tutorials/image/minimax/minimax-h3-image
- https://huggingface.co/PrunaAI/P-H3-Image-Comfy
- https://explainx.ai/blog/p-h3-image-pruna-minimax-h3-open-image-model
- https://goremy.ai/blog/articles/minimax-h3-image-comfyui-run-locally
- https://blog.comfy.org/p/minimax-h3-image-is-now-available

## 参照

- [Gemini 4 Neon (Artificial Analysis)](https://artificialanalysis.ai/models/gemini-4-neon)
- [Gemini 4 Neon 発表 (9to5Google)](https://9to5google.com/2026/11/18/gemini-4-neon-announcement/)
