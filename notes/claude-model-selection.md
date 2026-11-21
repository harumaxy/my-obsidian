---
title: claude-model-selection
description: Claude モデル使い分け(速度と知能)と、supercronic でプロジェクト単位 cron
# permalink:  # don't use
aliases:
  - モデル使い分け
tags:
  - claude
  - llm
  - supercronic
draft: false
date: 2026-11-19
---

# モデル使い分け

数値、集計サイト由来。サイト間でズレる。目安のみ。正確、artificialanalysis.ai 見る。

## 速度と知能 (AA Intelligence Index)

- Fable 5.2: 指数 約65 最高。速度 情報なし
- Opus 5.5: 指数 約58。速度 約75〜97 tok/s
- Sonnet 5.5: 指数 約56。速度 約127〜141 tok/s
- Haiku 5.5: 指数 約43。速度 約218〜243 tok/s。初回トークン待ち長い報告あり
- effort 設定で速度も指数も変わる

結論: Sonnet バランス最良。Opus と指数差 約2、速度 約1.5倍。Opus 割高。

## 使い分け

- Haiku: 小修正、定型、grep 調査。単純作業
- Sonnet: 日常実装。基本これ
- Opus/Fable: 設計判断、難バグ、複雑処理、レビュー

## 判断基準

損害の大きさ x 検知しにくさ。

- 損害大 + 検知難 (セキュリティ、課金、データ消去): 最上位モデル。弱いモデル「問題なし」と自信満々に誤答する
- 損害大 + 検知容易 (UI 見た目): Sonnet + 実機目視確認
- 損害小 (趣味、メモ): Haiku/Sonnet

## 趣味ゲーム開発

- Haiku 起点 OK。ただし単独だと苦しい場面あり
- 複数システム絡むバグ、設計一貫性: Haiku 同じ失敗繰り返す → 結局遅い
- 「速い」= 完成までの時間。1回の速度ではない
- ルール: 2回直らなければ上位モデルへ

## 非同期レビュー運用案

Sonnet/Haiku でガンガン実装 → Opus/Fable が後でレビュー・Issue 作成。

- 利点: 生成は大量トークン、レビューは少量。上位モデルの置き場所として効率的
- 落とし穴:
  - 設計ミスは積むほど高い → レビュー間隔空けすぎない
  - Issue 溜まって放置 → 上限件数決める
  - 指摘が的外れもある → Issue は候補扱い
- 未レビュー判定: 最後にレビューした SHA をファイル記録 → `git log <sha>..HEAD`
- セキュリティ、課金: 非同期でなく事前レビュー

# supercronic

プロジェクト単位 cron。direnv 的に「入ると有効、閉じると止まる」に近づけたい → フォアグラウンド型で実現。

- crontab 形式ファイルをプロジェクト内に置く
- `supercronic ./crontab` で起動。Ctrl-C か端末閉じたら停止。crontab 再編集不要
- direnv + バックグラウンド起動: ディレクトリ離れても止まらない → 非推奨
- 他候補: `process-compose`, `overmind`, `foreman`, `while sleep 3600; do ...; done`
- Claude Code `/loop`, CronCreate: セッション開いてる間だけ動く

## 導入 (macOS)

- brew: formula なし
- mise: 失敗。公式リリース Linux バイナリのみ、macOS 版なし
- 成功: `go install github.com/aptible/supercronic@latest`
- 置き場所: mise の Go bin 配下 (`~/.local/share/mise/installs/go/<ver>/bin/`)。Go バージョン切替で PATH から外れる
- `-version` は `<unset>` 表示。go install ビルドのため。動作は問題なし

```sh
echo '0 * * * * ./review.sh' > crontab
supercronic ./crontab
```

## 参考

- <https://modelgrep.com/leaderboard>
- <https://www.deeplearning.ai/the-batch/issue-375>
- <https://catdoes.com/blog/sonnet-vs-opus-vs-fable>
- <https://github.com/aptible/supercronic>
