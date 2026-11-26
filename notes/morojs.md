---
title: MoroJS (TS バックエンド FW) 調査
description: MoroJS は自作ネイティブエンジン付き全部入り TS FW。宣伝は強い。1人開発・周辺機能テスト薄い。結論は Hono でいい
# permalink:  # don't use
aliases:
  - MoroJS
  - morojs
tags:
  - typescript
  - nodejs
  - backend
  - framework
  - hono
draft: false
date: 2026-11-26
---

# MoroJS (https://morojs.com/)

TS バックエンド FW。自作ネイティブエンジン `@morojs/engine` (C++) 搭載。v1.9.2、MIT。
GitHub: https://github.com/Moro-JS/moro

## 宣伝文句

- `npx @morojs/cli init my-api` 60 秒で雛形。auth、OpenAPI docs (`/docs`) 込み。
- スキーマ駆動ルーティング: `app.post('/users').body(z.object({...})).handler(...)`。型と検証が一緒。
- ミドルウェア宣言順バラバラでも、固定 10 フェーズ順で実行。
- WebSocket、SSE、GraphQL、gRPC 同一 app。
- Node / Vercel Edge / Lambda / Workers 同一コード。
- 依存ゼロ、ベンチ 274k req/s (Fastify 73k、Express 53k)。

## 実態 (リポジトリ調査)

- Star 92、Fork 2。作成 2025-09。約 2.5 ヶ月。
- コミッター実質 1 人 (M-Chris 307 commits)。バス係数 1。
- 5 日で v1.9.0 → 1.9.2。毎日大改修。
- `src/` 約 84k 行。テストファイル 161。
- 「依存ゼロ」のからくり:
  - `dependencies` は自作 `@morojs/engine` 1 個のみ。engine は C++ で star 5。
  - 機能ごとの依存は全部 peerDependencies 約 40 個 (bullmq、nodemailer、pg、drizzle-orm、zod ...)。自分で入れる。
  - 依存減ってない。言い換え。

## ネイティブエンジンの仕組み

- optionalDependencies 方式 (esbuild、swc と同じ)。
  - win32-x64、darwin-x64/arm64、linux-x64/arm64 の gnu/musl 計 7 個。
  - `npm install` が環境に合う 1 個だけ取得。ユーザー作業なし。コンパイラ不要。
- 対象外環境 → Node に自動フォールバック。壊れないが速さの売りが消える。
- 注意:
  - Mac で入れた `node_modules` を Linux コンテナにコピーすると動かない。コンテナ内で install し直す。
  - `--omit=optional` だと気づかずフォールバック。`app.engine` で確認。
- Workers / Edge / Lambda はネイティブバイナリ載らない。
  - ベンチ数字は Node + native 限定。エッジでは速さの根拠なし。
  - 公開 cold start 数値 (Workers 約 8ms、Edge 約 15ms、Lambda 約 95ms) のみ。req/s なし。
  - 「同一コード全ランタイム」は事実。「全部速い」は嘘。
  - WebSocket は実質 Node 側のみのはず (未検証)。

## 「機能豊富」の中身

`src/core/` に内蔵: middleware、http、config、queue (bullmq/SQS/RabbitMQ/Kafka)、jobs (cron)、docs (OpenAPI)、mail、grpc、graphql、database、auth (better-auth)、cluster、workers、modules (バージョニング)、DI。

- 実体は外部ライブラリの薄いラッパー。bullmq 直接使う方が本家機能フルで使える。
- Hono / Elysia + 本家ライブラリでも同じ構成になる。
- 立ち位置は NestJS / AdonisJS 寄り (全部入り)。ただしデコレータなし、ORM なし。書き味は Express / Hono 風。
- Rails / .NET ほどの規約・実績なし。

### Drizzle ラッパー

- `createDatabaseAdapter('drizzle', { database, schema })` で Moro 共通 `DatabaseAdapter` に包む。
- 共通 IF は文字列 SQL + テーブル名ベース (`query` / `insert` / `update` / `delete` / `transaction`)。
- Drizzle の売りの型安全クエリビルダーが使えなくなる。
- 533 行の大半は生 SQL の `$1` / `?` を Drizzle `sql` オブジェクトに変換する自前パーサー。
- メリット: DB 差し替え楽、`app.database()` 登録で `database:connected` イベント、where 空の update/delete 拒否ガード。
- Drizzle 使うなら包まず直接使う方が得。

## 検証深度 (tests/ 実測)

- モジュール別テストファイル数: auth 4、queue 6、jobs 7、workers 4、grpc 3、graphql 3、cluster 3。
- **mail 1、database 1、docs 0**。
- 実 DB・実ブローカーを立てるテストは約 4 ファイル。残りモック中心。
- カバレッジ閾値 statements/lines 49%、functions 40%、branches 66%。半分通れば合格設定。
- fuzz テストと CI あり。コア (ルーティング、検証、ミドルウェア) は比較的厚い。
- 周辺機能 (mail、database、docs) は結合ほぼ未検証と見てよい。

## ベンチの見方

- README は「自分たち以外が測定」と主張。
- HttpArena は FW 作者がエントリー提出する方式。自作チューニングの可能性。独立とは言い切れない。
- Benchmarker 274k は単純ルート。実アプリは DB・I/O がボトルネックで差が縮む。

## 結論

- **Hono でいい。**
- Moro の本命はコア + 自作エンジンの速度。周辺機能の豊富さは売り文句ほどの優位にならない。
- 本番見送り推奨。理由: 1 人開発、自作 C++ エンジン、毎日大改修、周辺テスト薄い。作者離脱したら詰む。
- 個人・学習用途で触るのはあり。
- 比較表:
  - 部品選んで組む / エッジ中心 → Hono
  - Bun で型安全最優先 → Elysia
  - 全部入り → NestJS / AdonisJS
  - 全部入り + 速度に賭ける個人開発 → Moro
