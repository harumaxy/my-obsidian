---
title: Godot RL Agents (GDRL)
description: Godot ゲームと Python 強化学習をつなぐ OSS。敵AIを RL で作る話、BT との比較、ランタイムコスト
# permalink:  # don't use
aliases:
  - godot_rl_agents
  - GDRL
tags:
  - godot
  - reinforcement-learning
  - game-ai
  - onnx
draft: false
date: 2026-11-20
---

## 何これ

- `edbeeching/godot_rl_agents`。Godot ゲーム ↔ Python RL ライブラリの橋渡し。MIT。完全無料
- NPC・エージェントの行動 RL で学習させる。AAAI-2022 ワークショップ論文あり
- Godot 側 = `godot_rl_agents_plugin` アドオン (`Sync` ノード + `AIController` ノード。観測・行動・報酬やり取り)
- Python 側 = `pip install godot-rl`

## 対応 RL フレームワーク

- StableBaselines3 (Win/Mac/Linux)。最初はここ
- CleanRL (Win/Mac/Linux)
- Ray RLLib (Win/Mac/Linux)
- SampleFactory (Mac/Linux のみ)
- 他: 2D/3D、LSTM・attention メモリ、センサー群、模倣学習、複数ポリシー同時学習

## 使い方 (クイックスタート)

1. `pip install godot-rl`
2. `gdrl.env_from_hub -r edbeeching/godot_rl_JumperHard` でサンプル DL
3. `python examples/stable_baselines3_example.py --env_path=... --viz` で学習 + 可視化
4. エディタ内学習も可。Godot 4 (.NET 版) でサンプル開く → `--env_path` なしで Python 実行
- 同梱サンプルバイナリは Linux/Windows のみ。Mac はエディタ内学習が現実的
- 古い `gdrl` エントリポイントは 1.0 で削除予定

## ONNX 書き出し

- 学習済みモデル → Sync ノードにパス指定 → Python なしでゲーム内推論
- 実験的。mono (.NET) 版 Godot 必須

## RL とは

- 環境内で行動 → 報酬 → 累積報酬最大化するポリシーを試行錯誤で学ぶ。正解ラベルなし
- ループ: 観測 → 行動 → 次状態 + 報酬 → ポリシー更新
- GDRL 対応: 環境 = Godot ゲーム。観測・報酬 = AIController / センサー。学習 = Python 側 (PPO 等)

## BT (Behaviour Tree) と比べて

RL の利点:
- ルール列挙不要。報酬設計だけ。連続値で複雑な状態に強い
- 人間が思いつかない戦略。ただしバグ技・抜け穴も見つける
- 自己対戦で強さ伸びる。難易度調整 = 学習ステップ数で連続的
- 模倣学習で人間らしい AI
- 自動テスト・バランス調整ボット。実用では一番現実的
- 物理ベース連続制御 (歩行・飛行) は BT で事実上書けない

RL の欠点 (商用で BT が主流の理由):
- 学習コスト、報酬設計難しい
- 挙動予測不能。デバッグ・チューニングしづらい
- デザイナーが意図通り制御できない
- 「強い AI」≠「楽しい AI」。NPC は強すぎない演出が要る

結論: 商用敵 AI は BT/FSM が今も主流。RL は研究・テスト自動化・物理制御・自己対戦向き

## ランタイムコスト

- ゲーム RL のモデルは極小。MLP 2〜3層、64〜256ユニット。ONNX で数十KB〜数MB
- 推論 = 小行列積。1回マイクロ秒〜ミリ秒。CPU のみ可。GPU 不要
- 数十〜数百体を毎フレーム動かしても BT と大差なし。action repeat (数フレームごと推論) でさらに軽い
- 重いのは学習 (数百万〜数億ステップ)。開発時の一度きり。出荷物に含まれない
- 注意: 観測取得 (レイキャスト等) の方が重くなりがち。ONNX ランタイム同梱でバイナリ数十MB増。Web 出力は要確認

## 関連

- [[web-tabs-2026-11-04-review]]
