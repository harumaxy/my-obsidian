---
title: Chrome タブ退避リスト 2026-11-04 の消化まとめ
description: ブックマーク代わりに開いてたタブを退避した web-tabs.local.md の AI 生成・ツール系を順に把握した結果の索引
# permalink:  # don't use
aliases:
  -
tags:
  - index
  - ai
  - tools
draft: false
date: 2026-11-20
---

## 経緯

- Chrome で開きすぎたタブを `web-tabs.local.md` にリンク一覧で退避 → タブ全閉じ。知識系ページをブックマーク代わりに開いてたもの
- 1件ずつ順番に把握。「AI 生成・ツール系」7件のうち 5件消化、1件スキップ、1件未消化。「自分の GitHub」2件は未消化

## 消化したもの

1. Charakuru (`nanocle/Charakuru`) → [[charakuru-tripo-vrm-kit]]
   - 立ち絵1枚 → VRM。Codex + Tripo + Blender MCP。Codex 未契約のため試すのは見送り
   - 要件: Node 22+ (導入済)、Blender 5.2 (導入済 5.2.1)、Chrome、Codex (ChatGPT 契約)、Tripo アカウント、VRM Add-on、Blender MCP
2. ComfyUI_VNCCS (`AHEKOT/ComfyUI_VNCCS`) → [[comfy-ui/vnccs]]
   - VN 立ち絵スプライト量産。Creator → Cloner → Clothes → Emotions の4ワークフロー。ローカル完結・サブスク不要。Windows PC (RTX4080) の ComfyUI に入る
3. godot_rl_agents → [[gamedev/godot-rl-agents]]
   - Godot ↔ Python RL。BT との比較、ランタイムコスト (モデル極小、推論は CPU で軽い) も整理
4. Souls-like 3日制作 YouTube → [[youtube/souls-like-3days-ai-assets]]
   - ハイポリ生成 → Blender でリトポ・ベイクが肝。UE5.8 + Claude Code + UE MCP
5. コリス記事「Adobe 7アプリ OSS 再構築」 → [[crafting-apps]]
   - 一番深掘り。PhotoCraft を実機で MCP 接続して調整レイヤー追加まで検証。MaterialCraft / TextureCraft、競合調査まで

## 飛ばした・残り

- RTMG (Blender Eevee モーショングラフィックスコース) — スキップ
- YouTube Shorts (pixelart / aseprite) — 未消化。数十秒動画
- `harumaxy/inago-trade` Labels、`harumaxy/discord-clone` — 未消化 (自分のリポジトリ)

## 横断メモ

- エージェント前提のツールが増えてる。Crafting Apps (全操作コマンド化) / Blender MCP / UE MCP / Codex 駆動の Charakuru
- Tripo + Blender の 3D 生成ワークフローが複数ノートで共通 ([[charakuru-tripo-vrm-kit]]、Souls-like 動画)。後工程のテクスチャは TextureCraft/MaterialCraft が候補
- 次にやるなら: TextureCraft CLI を試す (約10分)。Codex 契約したら Charakuru
