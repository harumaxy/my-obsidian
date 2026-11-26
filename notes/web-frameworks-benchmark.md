---
title: web-frameworks-benchmark
description: the-benchmarker/web-frameworks 上位FW調査。ベンチ意味、各FW性格、epoll、KMP事例まとめ
# permalink:  # don't use
aliases:
  - web-frameworks-benchmark 調査
tags:
  - web-framework
  - benchmark
  - epoll
  - rust
  - kotlin-multiplatform
draft: false
date: 2026-11-26
---

# web-frameworks-benchmark 上位FW調査

元: https://web-frameworks-benchmark.netlify.app/result (2026-11-24 版)
元リポジトリ: the-benchmarker/web-frameworks

## ベンチの意味 (最重要)

- 測るもの: `GET /` 空200、`GET /user/:id` id返す、`POST /user` 空200 の3ルートだけ。hello world 型
- DB、外部API、認証、JSON、ログ なし
- 実アプリ遅延の大半 = DB待ち + 外部API待ち。FW オーバーヘッドは数十μs、全体の1%未満
- 28万 req/s と 5万 req/s の差、DB 1ms で消える
- 意味ある場面 = 軽い処理 x 桁違いの数。プロキシ、ゲートウェイ、広告配信、ビーコン受信、WebSocket大量接続
- 目安: オーバーヘッド割合 = FW時間 / 全体時間。1%未満なら気にするな、10%超で効く
- 順位 = 「何も待たない時の上限」。選ぶ基準は言語成熟度、DBドライバ品質、自分が保守できるか

## 上位の顔ぶれ (64接続時 req/s)

- 1位 apex (C) 28.3万
- 2位 viltrum (V) 27.6万
- 3位 invoker (Nim) 26.7万
- jet_server / relic (Dart) 25万台 / 17万台
- ruvel (Rust) 24.8万
- morojs (JS) 23.8万 (uWebSockets 系)
- uwebsockets (JS) 22.9万
- fasthttp (Go) 20.4万
- activej (Java) 20.3万 = 23位
- ohkami (Rust) 約19万
- actix (Rust) 18.9万
- ultimate-express (JS) 18.7万
- jooby (Java) 18.3万 = 37位
- vertx (Java) 16.5万 = 56位
- undertow (Java) 13.7万 = 113位
- quarkus 12.3万、micronaut 10.0万
- ktor 9.4万 = 160位、javalin 7.2万、spring (Kotlin) 4.6万 = 275位

注意: 最初に Java 勢の順位を誤って伝えた (vertx 17位前後、undertow 上位圏は嘘)。上の数字が正。

## 各FWの評価

### 読み物枠 (実用向かない)
- **apex (C)**: Linux専用。thread-per-core、epoll EPOLLET、SO_REUSEPORT、ホットパス zero-alloc。nginx 風サーバー再実装に近い。Makefile は `?=`、`$(shell pkg-config)`、`%.o: %.c` パターンルール、`.PHONY` 理解すれば読める
- **viltrum (V言語)**: 自前 HTTP/1.1, HTTP/2, TLS1.3, DEFLATE。約2.7万行。151位中99位 → 12日で1位 と README が自称。CLAUDE.md/AGENTS.md あり、AI支援で急造の匂い。V master で c.json() 壊れる警告あり
- **invoker (Nim)**: Nim = C吐く言語。C実験FWと同類、見送り
- **jet_server (Dart)**: ★4、HTTPレスポンスのバイト列を手組み。ベンチ専用チューニング
- **garuda (Swift)**: 2026-09 公開、★15。ベンチ向け実験FW、無視
- **breeze (Go)**: gnet 上。2025-10 作成、★約200、9万行、機能盛りすぎ (ワークフロー、分散トレース、MCP、動画配信)。依存が自前フォーク (gnetplus 等)。AI大量生成の匂い。実績薄い
- **may_minihttp (Rust)**: may = Go風 stackful coroutine。async/await 不要で面白い。だが tokio エコシステム使えない、TLS が UB の危険、ブロッキングAPI厳禁。読む価値のみ

### 実用候補
- **fasthttp (Go)**: ★約2.35万、2015〜。実績本物。ただし README 自身が「多くの場合 net/http のほうが良い」。ctx 値はリクエスト後に使えない (コピー必要)、HTTP/2 非対応、ServeMux なし
- **uWebSockets / uWebSockets.js (C++/Node)**: ★1.9万 / 9,200、2016〜。WebSocket 特化で成熟。`res.onAborted()` 必須の癖あり、JS版は npm でなく GitHub 配布、HTTP/2 非対応
- **ultimate-express**: Express4 互換再実装を uWS 上に。★約1,100。実アプリで 1.5〜4倍 (素のルーティングは 5〜12倍)。完全互換ではない (case sensitive 既定、HTTPS は uwsOptions、http.on('upgrade') 不可)。単独メンテ
- **ohkami (Rust, 日本製)**: 本命寄り。後述
- **jooby (Java/Kotlin)**: 2014〜、Netty/Jetty/Undertow 切替、OpenAPI 生成あり。JVM軽量枠の実用本命
- **vertx**: ★約1.5万、2011〜。リアクティブ、DBクライアント揃う
- **relic (Dart, Serverpod)**: serveNative = Zig 製 HTTP サーバー (relic_native、zio + std.http.Server) を isolate ごとのスレッドで駆動。速度の大半は Zig 側。HTTP/2 未対応、TLS1.3 のみ

### PHP
- workerman / webman / mark = 常駐型 PHP (PHP-FPM と違い起動1回、メモリ常駐)。速い理由これ
- 落とし穴: メモリリーク、リクエスト間の状態混入、ライブラリ非互換、デプロイ時再起動
- 職場持ち込むなら Laravel Octane (Swoole / RoadRunner / FrankenPHP)。★約4,000、公式
- webman は中国語中心の情報

## ohkami 詳細

- Rust、日本人 (kanarus) 作。2022-11〜、★約340、v0.24.x (0.x、破壊的変更あり)
- マクロレス、型安全。`"/path".GET(handler)`、引数に `Path<T>` `Json<T>` で抽出 (axum 系の発想)
- HTTP パース・ルーターは自前。hyper 非依存。http クレートは型だけ
- ランタイム差替: tokio, smol, nio, monoio, compio (ソケット待受型) + worker (Cloudflare Workers), lambda (AWS Lambda) (イベント受取型)。入口の違いを吸収
- Fang = ミドルウェア。BasicAuth, Cors, Csrf, Jwt, Timeout 等
- WebSocket: mews (同作者)。Workers は Durable Object 上 WS も可。Lambda は WS 非対応
- OpenAPI: `derive(openapi::Schema)` + `.generate()` でマクロなし生成。JSON のみ
- 弱点: コミュニティ製ミドルウェア少ない、HTTP/2・3 未対応、TLS は HTTP/1.1 のみ、単独メンテ寄り
- actix / rocket / axum との違い: マクロ避ける点は axum と同じ、HTTP自前 + ランタイム選択 + Workers/Lambda 同一API が独自。無難さなら axum / actix
- ベンチ: ohkami-nio 19.1万 / ohkami-tokio 18.0万 = actix 同水準

## 「別言語のサーバーを呼ぶ」構成が多い理由

- ホットパス (パース、I/O) は変わらず重い → ネイティブ
- ロジックは頻繁に変わる → 書きやすい言語
- 例: uWS を JS から、Zig を Dart から、bun (Zig)、deno (hyper)
- 代償: FFI境界コスト、ビルド複雑化、デバッグ難、配布バイナリ、ネイティブ側メモリ安全性

## epoll とイベントループ

- epoll = Linux カーネルの「動きのあった接続だけ教えてくれる」システムコール。macOS は kqueue、Windows は IOCP、新しめ Linux は io_uring
- select/poll は毎回全接続を調べる O(n)、epoll は登録1回で動いたものだけ返す
- 言語に依らず土台は同じ。Node=libuv、Go=ランタイムのポーラー、Java=NIO/Netty、Rust=tokio/mio
- 差は「イベント1回あたりの処理の軽さ」: パース、GC、アロケーション、並行モデル (GIL等)、syscall回数、コピー
- JS勢が上位なのは uWS (C++) にホットパスを任せているから
- EPOLLET (エッジトリガ) = 状態変化時のみ通知、1回で読み切らないと取りこぼす
- SO_REUSEPORT = 複数スレッドが同ポート待受、カーネルが振り分け

### gnet と net/http と Node
- Go 標準 net/http: 接続ごと goroutine。すでにマルチコアは自動、内部も epoll。ブロックしても goroutine だけ眠る
- gnet: 少数のイベントループ。狙いはマルチコアではなく「接続あたり固定費削減」(goroutine スタック、スケジューラ切替、バッファ確保)
- gnet の注意: ループ内ブロック厳禁、TLS 非対応 (Roadmap)、net/http 資産使えない、HTTP は自前実装
- gnet 実績: Tencent, iQIYI, Xiaomi, JD, ByteDance など中国大手
- Node = 1本のループ (gnetの1本分に近い)。マルチコアは別プロセス (cluster)。apex や gnet の「コアごとループ + SO_REUSEPORT」は Node のプロセス並べを1プロセス内でやる発想

## 職場に持ち込めるか

- Spring Boot 文化の Java で jooby / activej 提案は通りにくい。理由: 採用、エコシステム、ナレッジ、CVE対応、保守リスク (activej は約10か月更新停止)
- 通りやすい順: (1) Spring Boot のまま Undertow/Netty + 仮想スレッド(Java21+)/GraalVM (2) Quarkus / Micronaut / Helidon (3) 小さな新規サービスに限定
- 提案の型: 課題 → 計測 → 比較 → リスクと撤退条件。自分で負荷テスト取る
- PHP も同構図: 「何で Laravel 使わないの」問題 → Octane
- 速さより「引き継ぎやすさ」「障害時の安心」が職場では価値

## Swift

- SwiftNIO = Apple 製ネットワーク基盤 (Netty の Swift 版、★約8,600)。Vapor / Hummingbird の土台
- Rust の `nio` クレートとは別物。nio = thread-per-core の tokio 代替ランタイム (★約390)。名前は両方 Non-blocking I/O 由来 (Java NIO も同じ)
- Vapor = ★約2.6万、2016〜、Fluent(ORM)/Leaf/Queues 公式、5.0 beta。Hummingbird = ★約1,900、依存最小、SSWG incubated、Swift 6.2+。どちらも「コア + 別パッケージ」方式、Vapor は公式周辺が厚い
- Swift サーバーの動機 = iOS と言語・型・Codable を共有、小さなバックエンドを iOS 屋が書く。Android/Web もやるなら TypeScript や Kotlin が有利
- 弱点: 採用市場、クラウドSDK、ビルド遅い、Sendable 学習コスト

## 型共有の比較

- TypeScript (RN + Hono/tRPC): 同一言語、ルートから型を自動推論、最もシームレス。注意 = サーバー専用コード混入、Metro とモノレポ、実行時検証は zod、古いアプリ問題
- Swift: 共有 Package か Swift OpenAPI Generator。ルート推論は標準なし
- OpenAPI を契約にすればサーバー言語は何でもよい
- KMP: 後述

## Kotlin 系

- ktor (JetBrains、★約1.46万): コルーチン前提、KMP と相性良い、9.4万 req/s
- javalin (★約8,400, 軽量, Jetty)、http4k (関数型, 6万)、Spring Boot + Kotlin (公式対応言語, 4.6万 req/s だが実アプリでは差出にくい)
- hexagon = netty-epoll 版 14.6万、中身未確認

## Kotlin Multiplatform (KMP)

### 仕組み
- ソースを共有、ビルドでターゲット別成果物に変換 (1バイナリが全部で動くわけではない)
- commonMain + androidMain / iosMain / appleMain 等のソースセット。`expect` / `actual` でプラットフォーム差を吸収
- Android/JVM → jar/aar。iOS → Kotlin/Native (LLVM) で Objective-C framework / XCFramework、SwiftPM か CocoaPods で配布。Web → Kotlin/JS (npm公開可) / Wasm
- 共通コードから OS API 直叩き不可。マルチプラットフォーム対応ライブラリ (Ktor Client, kotlinx.serialization, SQLDelight, Koin) を使う

### 型の見え方
- Kotlin 同士 (Android, JVM サーバー): 完全
- Swift: Objective-C ブリッジ経由で摩擦あり (公式も認める)。ジェネリクス劣化、sealed class は enum にならない、suspend/Flow は SKIE / KMP-NativeCoroutines で改善。Swift Export で Objective-C 層除去を目指す (ドキュメント上 Alpha)
- JS/TS: `@JsExport` 対象のみ。コレクション・suspend・Long に制約 (この点は私の知識で、今回ドキュメント確認はできてない)
- 対策: 境界 API を data class + 基本型に絞る

### 判断
- 型の共有だけなら OpenAPI で足りる。KMP は手間 (Gradle/Xcode/npm 跨ぎ、Kotlin知識要求、結合強、型劣化)
- 本領 = iOS と Android のネイティブアプリ内ロジック共有
- 暗号・ウォレット系は KMP より Rust/C++ 核 + FFI (UniFFI 等)、WASM、libsodium 統一が定石
- 公式FAQ: Stable 2023-11、Compose Multiplatform iOS Stable 2025-05、利用率 7%→18% (2024→2025)

### 採用4社
- **Netflix** (2020記事): スタジオ向け Android/iOS アプリ。Hendrix SDK = A/Bテスト割当等から設定値を計算するインタプリタ。通信悪い現場で端末内完結が動機。Ktor Client 使用。本番コード約50%がプラットフォーム非依存 (2020年時点)。サーバーに寄せられない条件の好例
- **McDonald's** (Umain): 決済機能で試験 → アプリ全体へ拡大。非UI ロジック共有、UI はネイティブ。クラッシュ減・性能向上、別々の Android/iOS チームが統合モバイルチームに
- **Bilibili** (中国版): IM (私信) 機能。Android/iOS/HarmonyOS でロジック共有、Compose UI は Android/iOS のみ。会話一覧ページから開始。**ビルドは Bazel** (Gradle でなく)。FlowRedux、NativeCoroutines。数字なし
- **Duolingo**: KotlinConf 2025 講演で Video Call / Math / Adventures を Android/iOS/Web に出荷。最初は A/B 実験インフラで試験 (本番には出ず、学びは大) ※第三者記事。「使うほど出荷が速くなる」。一次情報薄く、内容は未確認

- 4社とも用途 = モバイルアプリ内ロジック共有。サーバーとの型共有目的はなし
- 採用は「大規模アプリ + 専任クライアントチーム」の体力があって成立する面あり
- 結論: 一般的なWebサービス開発なら KMP に用事なし。ネイティブアプリが iOS/Android 両方ある少人数チームなら検討余地

## A/B テスト

- ユーザーをランダムに A/B に分け、現行版と変更版を見せ、数値 (登録率、継続率等) で比較して決める。感触でなく統計
- フィーチャーフラグ = 機能の ON/OFF 切替の仕組み。A/B テスト = 比較して判断する方法。併用が多い
- 割り当ては全プラットフォームで一貫する必要あり → Duolingo / Netflix が KMP で共通ロジックにした動機
- 注意: サンプル不足、期間短すぎ、多重比較

## Roblox / Luau / lute

- **Roblox** = ユーザーがゲームを作って公開、他ユーザーが遊ぶプラットフォーム (UGC)。作る道具 = Roblox Studio。利用者は若年層中心
- **Luau** = Lua 5.1 派生の、速く小さく安全で段階的型付けの組み込みスクリプト言語。Roblox が改造 + OSS化 (`luau-lang/luau`、★約6,100、2018〜)。Lua に型を足した言語 = TypeScript 的立ち位置。インタプリタ書き直しで高速化。Lua 5.1 後方互換
- Luau 採用例 (README): Roblox ゲーム、Alan Wake 2、Farming Simulator 2025、Second Life、Warframe。ゲーム内スクリプト用途が主
- **lute** = Luau を Roblox の外で汎用言語として使うスタンドアロンランタイム。Luau にとっての Node / Deno / Bun。`luau-lang/lute`、2024-10〜、★約370、**v1.0.0 出たばかり** (2026-11)、本人たちも「完成品でない」と明記
- 構成: `lute` (C++ コア: fs, net, process, task, vm, crypto)、`std` (Luau 製標準ライブラリ、Roblox と共通インタフェース化を目指す)、`batteries` (将来別パッケージ化予定)
- **lute は FW でなく標準ライブラリ**。`@lute/net/server` はランタイム組込み C++ (server.cpp 約1,250行)。ルーターなし、ベンチも `if` で自前分岐。Go の net/http、Node の http、Bun.serve 相当。サーバー + クライアント (curl) + WebSocket クライアント揃い
- ベンチ上 FW 扱いは分類の都合 (bun 素のサーバーも同列)
- 速さの正体: server.cpp が **uWebSockets 直叩き** (`uWS::App` / `SSLApp`)。extern に uSockets, uWebSockets, libuv, curl, boringssl, libsodium, zlib。morojs-uws と同型 = ホットパス C++、Luau は薄いハンドラ (内訳計測はしてない、推測)
- ベンチ構成: メイン Luau が `system.threadCount()` 個の VM をスレッドごとに生成、各 VM が `reuseport = true` でサーバー。thread-per-core + SO_REUSEPORT (apex と同型)
- 実用性: エコシステム皆無、Web サービスで選ぶ理由なし。読み物価値 = 組込み言語の汎用化、uWS の使い方、スレッドごとVM。Lua 系サーバーなら OpenResty (nginx + LuaJIT) が別系統で有名

## 結論まとめ

- ベンチ順位は参考程度。hello world 型、実アプリは DB 待ちが支配
- 読み物として面白い: apex, viltrum, relic_native(Zig), may, gnet
- 実用の低リスク: fasthttp, uWebSockets, actix, hyper
- 既存資産を速くする: ultimate-express
- 好みで選ぶなら: ohkami (Workers/Lambda に同コード載せたい時)
- JVM: jooby / vertx。職場提案なら Spring Boot 足回り調整か Quarkus / Micronaut
- Swift サーバー: iOS 屋が小さく持つなら Hummingbird (軽) か Vapor (全部入り寄り)
- 型共有: OpenAPI が標準、TypeScript 全部入りなら tRPC / Hono RPC が最強
- KMP: Web サービス開発者は不要
- 見送り: Perl, Scala, Clojure, Zig(anole), Crystal は未調査/マイナー
- lute は FW でなくランタイム標準ライブラリ (uWS ベース)。読み物枠
- 未確認事項: hexagon の中身、Duolingo 講演の中身、各FWの docs 本文 (README と構成から評価した部分が多い)
