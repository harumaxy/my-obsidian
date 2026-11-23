---
title: LLM 動画編集 と Remotion
description: LLM に動画編集させる方法。文字起こし + コード編集 (ffmpeg / Remotion) が最強
# permalink:  # don't use
aliases:
  - Remotion
tags:
  - llm
  - video
  - remotion
  - ffmpeg
draft: false
date: 2026-11-21
---

## 結論

LLM に GUI 操作させるの、遅い、不安定。やめる。
**動画 = コード or JSON にして、LLM は文字だけ書く。レンダリングは機械。**

## 方法 2 つ

- カット編集 (無音除去、ハイライト抽出、字幕焼き込み)
  - Whisper で単語タイムスタンプ付き文字起こし
  - LLM が文字見て「残す区間」を JSON (EDL) で出す
  - ffmpeg でカット・結合
- モーショングラフィックス、テロップ、構成から作る動画
  - Remotion 使う
  - LLM は TSX 書くだけ。コード生成得意だから相性良い

## コツ

- LLM に動画そのまま見せない。文字起こし + シーン検出 + サンプルフレーム画像だけ渡す
- 出力は小さい JSON 指示。レンダリングは決定的コードに任せる
- 確認は低解像度プレビュー → フレーム画像で LLM が自己チェック

## Remotion とは

React で動画作る OSS フレームワーク。

- 動画 = React コンポーネント
- `useCurrentFrame()` で今のフレーム番号取得 → フレームごとに UI 描く
- アニメ = フレーム番号の関数 (`interpolate`, `spring`)
- 中でヘッドレス Chrome が各フレーム撮影 → ffmpeg で mp4 化
- HTML / CSS / SVG / Canvas / Three.js そのまま使える
- `npx remotion studio` でプレビュー、`npx remotion render` で出力
- ライセンス: 4 人以上の会社の商用利用は有償。個人・小規模は無料

LLM 向きの理由: 動画がテキストのコードになる。生成・修正・差分管理が楽。

## Remotion でできること

- モーショングラフィックス (タイトル、テロップ、図解、ロゴ)
- 字幕 (Whisper 結果から単語ハイライト付き、TikTok 風)
- データ駆動動画 (JSON / API から量産)
- 既存動画加工 (`<Video>` でトリミング、結合、オーバーレイ、音声)
- チャート動画 (D3 / Recharts / Three.js)
- 解説動画 (台本 → 画像 + TTS + 字幕)
- SNS 縦動画の量産
- 出力: mp4 / webm / GIF / 連番画像
- Lambda / Cloud Run で並列レンダリング
- Remotion Player で Web アプリ内にプレビュー埋め込み

苦手: 実写の細かいカラグレ、複雑エフェクト、手動タイムライン編集。これは DaVinci / Premiere の仕事。

## ズーム・パン・トランジション・コマ割り

全部できる。

- ズーム・パン: CSS `transform: scale() translate()` を `interpolate` で補間。Ken Burns も簡単
- ディゾルブ、ワイプ、スライド: 公式 `@remotion/transitions` (`fade`, `slide`, `wipe`, `flip`, `clockWipe`)。`<TransitionSeries>` でシーン間に挟む
- コマ割り (マンガ風、マルチ画面): CSS Grid / absolute で `<Video>` `<Img>` 並べる。斜めコマは `clip-path`
- 分割画面、PiP: 同じ

弱点:
- ブレンドモード、LUT、ブラー等の重いエフェクトは CSS / WebGL 頼み。手間
- 長尺実写を多数並べると描画重い

LLM 向き: コマ数・配置・出現タイミング・ズーム量を props の JSON にしておく。LLM は JSON 書くだけで構成変更できる。

## 例: Steam ゲームのトレーラー

Remotion で足りる。ただし「組み立て役」。

- Remotion 担当: プレイ映像のカット・並べ替え、ズーム / パン、トランジション、タイトルカード、機能紹介テロップ、ロゴ、BGM 同期
- 別で用意: ゲームプレイ録画 (OBS 等)。品質の大半はここ
- Steam 仕様: 1080p / mp4 (H.264)。実プレイ映像を主体に

流れ:

1. 録画素材を用意
2. LLM がシーン検出・要約 → 見せ場選ぶ
3. 構成 JSON (尺・順序・テロップ・ズーム) 作る
4. Remotion でレンダリング → プレビュー確認 → JSON 直す、繰り返し

注意:
- 派手なポストエフェクト (被写界深度、パーティクル) はゲーム側で撮る方が楽
- BGM のビート検出は別ツール (librosa 等) で拍位置を JSON 化
- 最後の細かい調整は人の目。LLM のセンス判断は弱い

インディーゲームの 60〜90 秒トレーラーなら足りる。

## 最短ルート

文字起こし → LLM カット判断 → ffmpeg。ここから始める。
