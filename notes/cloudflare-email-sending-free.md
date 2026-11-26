---
title: Cloudflare Workers 無料プランで Email Sending
description: Workers Free で認証済み宛先へメール送信可能に。無料は自分・チーム通知向け
# permalink:  # don't use
aliases:
  - Cloudflare Email Sending
tags:
  - cloudflare
  - workers
  - email
draft: false
date: 2026-11-26
---

# Cloudflare Workers 無料プランで Email Sending

X トレンド (Grok 要約 + 公式 @CloudflareDev ポスト) 由来。changelog 原文は未確認。

## 何が起きた

- 2026-11-24 発表。Workers Free プランで Email Sending 使える
- 送り方: Workers バインディング / REST API / SMTP
- 送れる先: **認証済み宛先のみ**
- 月間上限・日次上限にカウントされない
- 任意宛先に送る → 有料プラン必要

## 認証済み宛先 = 何

- Cloudflare **アカウント側** で登録する宛先アドレス
- ダッシュボードで入力 → Cloudflare が検証メール送る → リンク踏む → 認証済み
- 検証メール送信は Cloudflare 側の仕事。ユーザー課金なし (たぶん。新機能で上限カウントされるかは未確認)
- アプリのエンドユーザーは登録できない

## ユーザー登録メール検証に使える？

- 使えない。任意アドレスに送る → 有料プラン
- 無料でやれる: 自分宛の監視アラート、日次レポート、少人数チーム通知、個人開発のエラー通知
- 本番のユーザー認証メール → 有料 Workers + Email Sending か、Resend / SES など外部

## Webhook で足りるのでは

足りる。Slack / Teams あるなら Webhook で十分。メールが勝つ場面:

- Slack / Teams 無い (個人開発、小規模)
- 外部の人 (クライアント等) 宛 → ただし認証済み宛先登録が要る
- 記録として残る、転送・検索しやすい
- スマホ通知で確実に気付きたい
- Slack 障害時のバックアップ通知
- 既存システムがメール前提 (cron、レガシー監視)
- Gmail ラベル等で受信側ルーティング

個人開発なら「Webhook 設定せず自分の Gmail に飛ばす」が手軽。

## 結論

- 無料枠 = 個人・組織の内部通知用。試用の入口
- 本命 = 有料プランでの本番メール送信
- 太っ腹だが、用途は限定的

## TODO

- changelog 原文確認: https://developers.cloudflare.com/changelog
- 有料側の料金・上限確認
