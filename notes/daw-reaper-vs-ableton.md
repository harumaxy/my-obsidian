---
title: DAW 選び Reaper vs Ableton Live
description: ゲーム音楽 + coding agent 連携前提で Reaper と Ableton を比較
# permalink:  # don't use
aliases:
  - Reaper vs Ableton
tags:
  - daw
  - reaper
  - ableton
  - mcp
  - game-music
draft: false
date: 2026-11-21
---

## 結論

- 自分 DAW 素人。GUI 触らん。coding agent に CLI / MCP で触らせたい
- ゲーム音楽 (SF, ファンタジー) 作りたい
- **Reaper 選ぶ**。LLM 連携強い。安い。ゲーム業界定番
- 音源は無料 (Vital, Surge XT, Spitfire LABS) 足す

## 2つの DAW

### Ableton Live

- ループ、打ち込み、ビート得意。直感的
- Session View でアイデア出し速い
- 付属シンセ強い (Wavetable, Operator, Analog)。SF 電子音すぐ作れる
- 音源揃うの Standard / Suite のみ。Intro 少ない
- 高い。Intro 約$99 / Standard $449 / Suite $749
- 体験版あり

### Reaper

- 約$60。評価版は無期限、機能制限なし
- 軽い。録音、編集、ミックス強い
- UI もショートカットも自由改造
- ReaScript (Lua / Python / EEL) で自動化
- 付属音源ほぼ無し。最初の設定めんどい
- ゲーム業界で定番。Wwise / FMOD 連携しやすい
- ループ書き出し、バリエーション大量書き出し得意

## 用語

- チップチューン = ファミコン風ピコピコ。矩形波、三角波
- エレクトロ = シンセ、電子音中心。SF、サイバーパンク向き
- ビート系 = ドラム、リズム主体ループ。戦闘曲、アクション向き

## ジャンル別

- SF = シンセ中心、エレクトロ寄り。Ableton 向き (GUI 前提なら)
- ファンタジー = オケ、ストリングス、木管、ハープ。生楽器音源必要。DAW 差小さい

## LLM 連携

Reaper 強い。理由:

- `.rpp` プロジェクトがプレーンテキスト。agent 直接読み書きできる
- ReaScript で トラック、MIDI、FX、レンダリング ほぼ全部操作
- CLI でレンダリング (`reaper -renderproject`)
- OSC 制御、Python ラッパー `reapy` あり
- MCP サーバー数も機能も多い

Ableton 弱い:

- `.als` は gzip 圧縮 XML。編集できるが壊れやすい
- 外部制御は Remote Script / Max for Live 経由。API 範囲狭い
- アプリ起動 + GUI 必須。ヘッドレス不可

### Reaper MCP

- [bonfire-systems/reaper-mcp](https://github.com/bonfire-systems/reaper-mcp)
  - 58 ツール。プロジェクト、トラック、MIDI、FX、ミックス、マスタリング、レンダリング、音声解析
  - `reapy` 経由。`claude mcp add` 1行で導入
- [xDarkzx/Reaper-MCP](https://github.com/xDarkzx/Reaper-MCP)
  - Lua ブリッジ + ファイル IPC。約180ツール。用途別プロファイルあり
- [twelvetake-reaper-mcp](https://pypi.org/project/twelvetake-reaper-mcp/)
  - AI 編集が Undo 履歴に 1 ステップずつ残る。失敗しても戻せる
- [dschuler36/reaper-mcp-server](https://awesome.ecosyste.ms/projects/github.com%2Fdschuler36%2Freaper-mcp-server)
  - プロジェクト読んで質問する用途。機能少なめ

### Ableton MCP

- [ahujasid/ableton-mcp](https://github.com/ahujasid/ableton-mcp)
  - Claude 連携で一番有名。Remote Script 必要
- [Simon-Kansara/ableton-live-mcp-server](https://github.com/Simon-Kansara/ableton-live-mcp-server)
  - OSC 経由。AbletonOSC 別途必要
- [alaarab/livemcp](https://github.com/alaarab/livemcp)
  - TCP ブリッジ + Remote Script。Live Object Model 公開

## 注意

- MCP は全部コミュニティ製。品質まちまち。README と最終更新日確認
- DAW 起動したまま使う
- LLM は音を聴けない。音の良し悪しは人間が判断
- 別案: Python で MIDI 生成 → DAW に読み込み。この場合 DAW 差小さい

## 次にやること

- Reaper 体験版入れる
- 無料音源 (Vital, Surge XT, Spitfire LABS) 入れる
- TwelveTake か bonfire の MCP 試す。Undo 履歴残るか、導入1行か
