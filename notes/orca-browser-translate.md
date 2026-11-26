---
title: orca-browser-translate
description: Orca 内蔵ブラウザでページ翻訳する方法の調査。Chrome 拡張 + Claude 経由プロキシ試行の記録
# permalink:  # don't use
aliases:
  - Orca 翻訳
tags:
  - orca
  - browser
  - translate
  - claude-code
draft: false
date: 2026-11-26
---

# Orca 内蔵ブラウザで翻訳

## 結論

- 右クリック翻訳 ない。Chrome 専用機能。
- Chrome 拡張 入れれば翻訳できる。**Immersive Translate** で OK。
- 無料の Google / Microsoft 翻訳 で十分。機械翻訳で足りる。
- Claude (Max) 使う案 → 試したが動かず、一旦なし。

## なぜ右クリック翻訳ない

- Orca = Electron = Chromium の描画部分だけ使う。
- Chrome の翻訳 UI は Google 翻訳サーバー + API キー前提。公式 Chrome ビルドだけ持つ。
- Chromium 本体にも入ってない。Electron は ブラウザ UI も別物。
- `orca` CLI にも翻訳設定 ない。

## Orca GitHub 調査

- `stablyai/orca` の Issue/PR で「ブラウザのページ翻訳」要望 → **なし**。
- 翻訳系 Issue は別件のみ:
  - #11501 ターミナル右クリック翻訳
  - #19433 Markdown immersive translation
  - #47977 native-chat reasoning 翻訳
  - 他は UI の i18n (言語パック)
- でも **Chrome 拡張サポートは実装済み**:
  - `orca extension list` / `reload` あり
  - Chrome Web Store から直接入れられる (Vimium, uBlock Origin Lite 入ってた)
  - MV3 は部分対応

## 入れた拡張

- Immersive Translate (Web Store で検索して追加)
- 確認: `orca extension list`
- ログインで Pro 翻訳 (PLaMo, DeepL Pro, GPT, DeepSeek) 使える。無料は Google / Microsoft。

## Claude で翻訳できるか?

- Immersive Translate の Claude 対応 → **API キー (従量課金)** 必要。
- Max プラン ≠ API キー。別契約・別課金。Console で発行 + クレジット前払い。
- `claude setup-token` は Claude Code / 公式 SDK 用。サードパーティ拡張に入れるのは規約的に怪しい (規約は再確認してない)。

## サブスク枠を OpenAI 互換 API に変える OSS

`claude -p` / Agent SDK を localhost の `/v1/chat/completions` に包むプロキシ。

| repo | ★ | 備考 |
|---|---|---|
| rynfar/meridian | 2219 | Agent SDK 経由、MIT、リリース頻繁、Mac アプリあり |
| askalf/dario | 597 | 複数クライアント、利用ログ、依存ゼロ。作成 2026-04 と新しい |
| dtzp555-max/ocp | 145 | `claude -p` ベース、MIT、LAN 認証・クォータ |
| sethschnrt/claude-max-api-proxy | 52 | 9 か月更新なし |
| onevcat/chimeragate | 31 | Agent SDK 経由 |
| i-am-logger/claude-code-proxy | 9 | 非商用ライセンス |

- 逆方向 (Claude Code から他社モデル) のツールは星多いが別物 (1rgs, fuergaosi233 など)。
- 全部 非公式。Anthropic 非サポート。使用量は Max 枠から減る。
- 2026-06-15 に Anthropic が `claude -p` とサードパーティ利用の扱いを変えたという記述あり。未確認。

## meridian 試した結果

- 導入: `npm install -g @rynfar/meridian` → `meridian` で `http://127.0.0.1:3456` 起動。`claude login` 済み前提。
- OpenAI 互換あり: `POST /v1/chat/completions`, `GET /v1/models`。API キーは何でも可 (`MERIDIAN_API_KEY` 設定時のみ認証)。
- curl テスト OK: `claude-haiku-5-5` で "Hello world" → 「こんにちは世界」。
- 外部送信: Anthropic 本来の通信 + npm registry 更新チェック + GitHub 程度。telemetry は ローカル SQLite のみ。簡易確認で全監査ではない。
- 気になった点:
  - 1 リクエスト約 1100 トークン (Claude Code のシステムプロンプト)。翻訳の連続呼び出しだと枠を食う。
  - npm が postinstall ブロック警告 (動作に影響なし)。
- **Immersive Translate から つなぐと うまく動かず。エラー表示なし。** 原因未特定。
  - 疑い: 拡張が localhost URL を弾く / カスタム AI の設定方法違い / ストリーミング形式。
- 後片付け: プロセス停止済み。パッケージは残ってる → `npm uninstall -g @rynfar/meridian` で消せる。
- ソース: `~/ghq/github.com/rynfar/meridian` (shallow clone)

## 次やるなら

- 拡張側のネットワークログ見る (拡張の service worker devtools)
- OCP / dario でも試す
- そもそも Google / Microsoft 翻訳で足りるなら不要
