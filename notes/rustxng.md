---
title: RustXNG
description: SearXNG を Rust で書き直した AI エージェント向けセルフホスト検索。元 repo 消えた経緯つき
# permalink:  # don't use
aliases:
  - rustxng
tags:
  - rust
  - search
  - searxng
  - ai-agent
  - mcp
draft: false
date: 2026-11-26
---

# RustXNG

SearXNG の Rust 版。AI エージェント向け Web 検索 + 本文取得エンジン。API キー不要、0 円、自分のサーバーで動く。AGPL-3.0-or-later。

## SearXNG とは

- メタ検索エンジン。自前インデックスなし
- 検索語を Google / Bing / Wikipedia など 200 超サイトに同時に投げる → 重複除去 → 順位付け → 1 画面
- 検索語は SearXNG サーバーから送る。利用者の IP / Cookie 相手に渡らない。追跡なし、広告なし
- `format=json` で API 化できる。Python 製、自前ホスト
- 弱点: 上流をスクレイピングするので CAPTCHA / レート制限で落ちるエンジンが出る。質は上流次第

## RustXNG 特徴

- 単一バイナリ。Python も DB も不要
- SearXNG エンジン定義を Rust に移植。228 ファイル、約 9.7 万行 (v0.40.1)
- AI 向け追加機能
  - `include_raw_content=1` で上位 5 件の本文も 1 リクエストで返す
  - `max_results` / `include_domains` / `exclude_domains` で絞る
  - `/scrape` `/crawl` `/map` `/extract` コンテンツ API
  - MCP サーバー `rustxng mcp` (stdio / `/mcp` HTTP)。ツールは search / read_page / scrape_page
  - SSRF 対策。公開アドレスにしか取りに行かない
  - エンジンごと circuit breaker、`--check-engines`
  - 自前 BM25 + 意味検索のローカルインデックス (実験)
- プロファイル
  - `standard` (既定): 公式 API / RSS / JSON 35 種だけ
  - `clean`: ローカルインデックスのみ、外部リクエストなし
  - `full`: 規約が自動アクセス禁止のサイトも含む。起動時に警告

```bash
rustxng --bind 127.0.0.1 --port 29483
curl --get 'http://127.0.0.1:29483/search' \
  --data-urlencode 'q=tokio runtime documentation' \
  --data 'format=json' --data 'max_results=5'
```

既定ポート: v0.26 は 8888、v0.40 は 29483。

## 元 repo が消えた経緯

- 作者は GitHub `sahenjp` (Sahen、学生開発者)。`RustXNG/RustXNG` org で公開 (2026-10 下旬)
- AlphaSignal が記事化 (2026-11-02)。firecrawl への PR、rustdsh、gear-agent などが採用
- 2026-11-22 頃までに GitHub の repo が 404 に
- rustdsh issue #1150 に作者本人のコメント
  - 11-24 「GitHub 以外にアップロード中」
  - 11-24 GitLab ミラー `gitlab.com/sahenjp/rustxng-mirror` を案内
  - 11-25 「RustXNG is currently blocked, and I'm not sure, but if I put it in my own personal repo too, there's a chance I'll get banned.」
- 解釈: 作者が自分で消したのではなく、外部から止められた可能性が高い。理由は不明
- 理由の推測 (根拠なし): SearXNG と酷似した名前、スクレイピングの規約問題、急な注目での自動検知
- 状況証拠: v0.31.1 (11-09) に「address X feedback — terms notice for full」。X で規約問題の指摘があった模様。これ以降 `standard` を既定にして規約を厳格化
- 他に GitHub 上の継続 fork あり: `kuboes/RustXNG` (v0.32.0 まで)、`TKY-27/RustXNG`

## 読んだ場所

- `~/ghq/github.com/ShintaroaSuzuki/rustxng` — fork。v0.26.0 で止まっている
- `~/ghq/gitlab.com/sahenjp/rustxng-mirror` — 作者の GitLab ミラー。v0.40.1 (2026-11-25)。浅いクローン。Cargo.toml / README の URL は GitHub のまま

## 組み込み web search との比較

メリット
- 課金なし (API 従量課金なし)
- どのモデルでも使える (ローカル LLM、Ollama)
- 検索語がベンダーに渡らない
- ドメイン / エンジン / 件数 / 本文長を自分で制御
- 自前インデックスを混ぜられる

デメリット
- 品質は上流次第
- 上流が CAPTCHA やレート制限 → 一部エンジンが落ちる
- サーバー立てて MCP 設定が要る
- `full` は規約リスク。商用なら `standard` に限る
- 引用付き回答などはベンダー検索のほうが整っている

## ユースケース

向く
- ローカル LLM に Web 検索を足す
- 検索回数が多いバッチで API 課金を避ける
- 検索語を外に出したくない社内用途
- 自分用の広告なし検索

向かない
- 顧客向け製品への組み込み (規約、安定性、AGPL)
- 自社ドキュメントだけの高精度検索 (Meilisearch / Elasticsearch / pgvector のほうが素直)

## 結論

Claude Code MAX プランなら WebSearch は定額内。今は不要。ローカル LLM に検索を付けたくなったとき、または従量課金 API でエージェントを自作して検索コストが問題になったときに再検討。
