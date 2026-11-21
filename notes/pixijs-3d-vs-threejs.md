---
title: PixiJS 3D vs three.js
description: PixiJS 3D (@pixi/3d) オープンβ。three.js と設計・機能・バンドルサイズ比較
# permalink:  # don't use
aliases:
  - pixijs-3d
  - "@pixi/3d"
tags:
  - webgpu
  - pixijs
  - threejs
  - 3d
draft: false
date: 2026-11-20
---

# PixiJS 3D vs three.js

2026-11-13 PixiJS 3D (`@pixi/3d`) オープンβ。three.js と比べて何が違うか、原始人まとめ。

- ツイート: https://x.com/PixiJS/status/2120974161627795477
- ブログ: https://pixijs.com/blog/pixi-3d-open-beta
- ドキュメント(llms.txt): https://pixijs.com/3d/llms.txt (v0.1.0、35ガイド)
- 比較対象: pixi.js 8.23.0 / @pixi/3d 0.1.0 / three 0.187.0

## 一言

- PixiJS 3D = 2D エンジン PixiJS の上に載る 3D 拡張。`View3D` が 2D 表示オブジェクト 1 個。2D シーンに 3D 埋め込む
- three.js = 3D 専用レンダラ。2D UI は DOM か別 canvas
- 2D 資産/UI 多い → PixiJS 3D 有利。純 3D、エコシステム重視 → three.js

## 概念の対応 (公式「Porting from Three.js」より)

- renderer 不要。`Application` + `app.stage.addChild(View3D)`。シーンは `view3d.root` 以下
- renderer と scene に割れてた設定 (toneMapping, exposure, shadowQuality, fog, background, environment, post passes) は全部 `View3D` 持ち
- コンストラクタ引数 = options オブジェクト 1 個
- ループは `app.ticker`。`ticker.deltaTime` は「60fps フレーム数」。秒なら `deltaMS / 1000`
- glTF は template。`Assets.load` → `Scene3DSource` → `Model3D` が geometry/material/texture 共有
- OrbitCamera 等は `Ticker.shared` で自動更新 (`autoUpdate: false` で手動)

### 見た目変わる罠 (リネームでは通るが絵が変わる)

- HemisphereLight → view の `environment`(Hemisphere)。強度は `i / Math.PI`
- ライトに target なし。`lookAt` 必須。素の DirectionalLight は横向き
- mesh は**デフォルトで影 cast/receive**。床は `castShadow: false`
- `shadow.bias` 符号逆
- camera デフォルト fov 60 / far 1000 (three は 50 / 2000 で使うことが多い)
- `alphaMode` デフォルト opaque。`transparent: true` → `'blend'`、alphaTest → `'mask'`
- mipmap デフォルト OFF。flipY 無し (`flipV: true`)
- `rotation` と `quaternion` が同期しない。glTF や `lookAt` 後は quaternion 側が正
- 単位は 1 = 1m。ピクセルサイズで作ると far で切れる

## 範囲 (ご質問: レンダリング専用か?)

どっちもレンダリング中心。物理/ネット/状態管理/ECS は内蔵しない。

- PixiJS 3D ドキュメントに明記: **"There's no physics engine; bring your own."**
- PixiJS 3D 内蔵: scene graph, Mesh3D, Sprite3D(billboard), BatchedMesh3D, glTF(+meshopt/draco), skeleton animation(crossfade は weight 手動), PBR/Phong/Flat/Toon material, glass/clearcoat/iridescence, light 4 種, cascaded shadow, environment(IBL), post-processing(bloom等), particles, camera controls(Orbit/FPS), debug overlay, 数学クラス
- PixiJS 本体側にあるもの (3D と同一 Application で使える): Assets/バンドル/AssetPack、events(pointer 共通)、filters、accessibility、Ticker、`@pixi/react`、Sound、Layout、UI、Spine、DevTools
- three.js: 本体 + examples/jsm (controls, loader 群) + 巨大エコシステム (R3F, drei, postprocessing, rapier 連携, XR)
- 外部ライブラリ統合: どちらも「物理は自前で bring-your-own」。事例・連携記事の量は three.js が圧倒 (PixiJS 3D は β。数値は未測定、印象)

## アーキテクチャ・表現力・拡張性

### PixiJS 3D

- **2D+3D 同一 display list**:
  - 2D が後 → 3D の上に描画、2D が前 → 3D の背後に出る
  - View 複数可。ネスト可 (3D → `ContainerTexture` 経由で 2D を 3D 面に描く → その 2D が別 View3D を持つ)
  - 2D filter / mask が View に効く。`worldToScreen` で 2D ラベルを 3D 物体に貼る
  - 制約: 2D オブジェクトを 3D ツリーに入れられない / 3D ノードを stage に置けない
- **イベント**: 3D ノードも PixiJS pointer event。`eventMode` + `on('pointertap')`。View が ray cast → 最近傍ノードに bubble。`hitVolume` (box / geometry / Sphere / 代用メッシュ)。デフォルトは View 矩形全域でイベントを奪う → 背後 2D がクリック不可に注意
- **render graph**: 1 フレーム = pass リスト。順序: shadows → beforeOpaque → background+opaque → afterOpaque → (glass 用コピー) → glass → transparent(奥→手前) → afterTransparent → post effects(beforeToneMapping) → tone mapping → afterToneMapping
  - 使わない pass はスキップ (影・glass なしならコスト 0)
  - `createDefaultGraph3D` で標準グラフ。自前グラフ構築可
- **拡張点**:
  - 自作 material: `ShaderBit` に **WGSL (gpu) と GLSL (gl) の両方を書く**。片方欠けるとエラーなしでその backend では何も実行されない (罠)
  - `MeshPass` (メッシュ再描画、outline 等)、`FullscreenPass`(`effect(uv)`)、`PostEffect.build` で多段エフェクト
  - 名前スロット数に上限 (pass 名は少数固定で使う)
- **バックエンド分離**: `@pixi/3d` import だけでは backend 登録されない。`app.init` が WebGPU か WebGL2 の方だけ動的ロード
  - `import '@pixi/3d'` を `app.init` より前に。遅延 chunk 内だけに 3D コードを置くと描画ゼロ
  - `skipExtensionImports: true` で自前 import (`@pixi/3d/webgl`, `/webgpu`)

### three.js (一般知識、今回未再確認)

- Scene / Camera / Renderer 3 点セット。renderer 持ちと scene 持ちで設定が割れる
- WebGLRenderer と WebGPURenderer (`three/webgpu`, TSL ノード材質) の二系統
- 2D 混在は不得手 (CSS2DRenderer, 別 canvas, DOM overlay)
- エコシステム・事例・ドキュメント量・LLM 学習量は圧倒的

### 気になる点 (PixiJS 3D)

- WebGPU は `indirect-first-instance` feature 必須。無い GPU では `app.init` が throw (WebGL2 に自動フォールバックしない)。事前チェック必要
- WebGL2: `EXT_color_buffer_float` 無い端末で bloom 等 (beforeToneMapping) が throw。cube map 環境も同様
- WebGL2 で glass は不透明 canvas 直描きだと何も屈折しない (`useBackBuffer: true` or `composite: true`)
- CPU culling は毎フレーム全メッシュ検査 (WebGL2、Safari/iOS の WebGPU 典型シーン、blend メッシュ)
- polygonOffset は WebGPU で無視
- ブログで見えた β バグ例: Blender 出力 glTF でローダーがクラッシュ、一部 Android で uniform 上限超えて空画面
- API は 1.0 前で変更あり

## バンドルサイズ (実測 2026-11-20)

条件: bun add でインストール。esbuild `--bundle --minify --format=esm --target=es2022`、**tree-shaking ありの最小「回る立方体 1 個」アプリ**、単一ファイル出力 (code splitting なし)。gzip -9 / brotli。

| ケース | raw | gzip | brotli |
|---|---|---|---|
| three (WebGLRenderer, MeshStandard, DirectionalLight) | 537 KB | 133 KB | 111 KB |
| three/webgpu (WebGPURenderer, TSL 含む) | 982 KB | 253 KB | 205 KB |
| pixi.js 2D のみ (Graphics 1 個、WebGPU 指定) | 545 KB | 157 KB | 130 KB |
| pixi.js + @pixi/3d (立方体 + OrbitCamera) | 1,112 KB | 329 KB | 262 KB |

### 注意 (数字の読み方)

- **pixi3d の 329 KB gz は過大**。esbuild 単一ファイルだと動的 import される backend (webgl + webgpu) と meshopt が全部インライン化される。公式は Vite 本番で backend を別 chunk にし、ブラウザは使う方だけ DL と説明
- npm 配布の minified ファイル単体 (参考、`dist/*.min.mjs`):
  - `pixijs-3d.min.mjs` 484 KB / gz 143 KB (エンジン本体)
  - `pixijs-3d-webgl.min.mjs` 42 KB / gz 14 KB
  - `pixijs-3d-webgpu.min.mjs` 54 KB / gz 17 KB
  - `pixijs-3d-extras.min.mjs` 143 KB / gz 40 KB (Orbit/bloom/particles 等、使う分だけ tree-shake)
  - `pixijs-3d-meshopt.min.mjs` 26 KB / gz 7 KB
  - `pixi.min.mjs` (pixi.js 全部入り) 913 KB / gz 255 KB
- 推定 (未測定): backend 1 個分だけ除くと pixi3d 立方体は gz 約 290 KB 前後。**code splitting ビルドでの実測は権限拒否で未実施**
- three (WebGL) は gz 133 KB で最小。PixiJS 3D は 2D コア (scene/rendering/events/filters/accessibility 等) 込みなので、**3D だけ欲しいなら three.js が約 2 倍以上軽い**。既に PixiJS 2D を使うなら増分は 3D 本体分 (gz 約 145 KB + backend 約 15 KB)
- three/webgpu は gz 253 KB で、PixiJS 3D とだいたい同規模レンジ
- three の数字は three 0.187.0 のモジュール形式 (`three/build/three.module.js` + `three.core.js`)。glTF loader 等は含まず。立方体以上の機能追加で両者とも増える (PixiJS は extras 追加、three は import 追加)

## 結論メモ

- 2D ゲーム/UI アプリに 3D 要素を足す → PixiJS 3D。HUD/メニューが同一 stage、DOM 同期不要。サイズ増分も gz 150 KB 台
- 純 3D、既存資産・ライブラリ連携 (R3F, XR, 物理、事例) 重視 → three.js
- ベンチは公式「他人に任せる」。直接比較なし。WebGPU 約 6x 高速化 (社内、β 開始比) の記事は[別](https://ai.thesatyajit.com/articles/pixijs-3d-benchy)。5.9x は 27 scene 幾何平均、Chrome 154 / M3 Pro、一部不明点あり。30x は根拠不明
- three.js との比較は PixiJS 側が書いた「Porting from Three.js」が詳しい。移行コストは「リネーム +  light/shadow/time/color の罠」
- 疑問: 物理 (rapier 等) 実際の統合例、`@pixi/react` と `@pixi/3d` 連携、API 安定性 (1.0 まで)

## 関連

- pmndrs = Poimandres。R3F / drei / zustand 等。`labs` (JS ベンチ基盤) を PixiJS 3D が benchy で利用
