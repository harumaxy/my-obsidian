---
title: bloom と Bubble Tea (Go TUI)
description: bloom は Bubble Tea 用レイアウト・エフェクト層。Bubble Tea の設計、Go での Elm 流儀、TUI/CLI ライブラリの使い分けまとめ
# permalink:  # don't use
aliases:
  - bloom
  - Bubble Tea
tags:
  - go
  - tui
  - bubbletea
draft: false
date: 2026-11-26
---

# bloom (https://bloomfx.dev/)

bloom = Bubble Tea の View 層に差す拡張。Bubble Tea 置換ちがう。

- 作者 Liam Stanley。Pre-1.0。破壊的変更まだ来る。
- 必要: Go 1.27+, Bubble Tea v2, Lip Gloss v2
- 導入: `go get bloomfx.dev/bloom@latest`
- 公式 llms.txt / llms-full.txt あり

## bloom がやること

View を rows / columns / layers のツリーで宣言。毎フレーム model から作る。端末サイズに合わせて bloom が配置。

- ペイン分割: `bloom.Row(bloom.Fixed(24, nav), bloom.Fill(main))`
- 重ね描画: `bloom.Overlay(screen, bloom.Layer(dialog).Modal())`
- 背景暗転: `.Backdrop(fx.Dim{Amount: 0.6})`
- トースト: `m.toast.ShowFor(2 * time.Second)`
- スケルトン: `bloom.Skeleton(8, 0, 5, 11).Shimmer(t)`
- クリック判定: `bloom.Text(...).On(on.Click(m.open))`
- ツールチップ: `.Tooltip("Refresh")`
- 巨大ログ: `bloom.Viewport(m.log).At(m.pos).Follow()`
- 選択コピー: `.Selectable()`
- フォーカス: `m.focus.Push(confirmDialog)`
- アニメ: `anim.NewPresence(anim.Spring(9, 0.35))`
- 狭幅で折りたたみ: `.Collapsible(1)`

3つの柱:

- Slots: Fixed / Fill / 比率 / %。Min 指定。折りたたみ可。
- Layers: 角や他ノードにアンカー。Backdrop、影、モーダル入力。
- Presences: model 内のアニメ値。show → 入場エフェクト、hide → 退場エフェクト。

Bubbles 部品も自前 View も、そのままツリーに置ける。既存アプリに少しずつ入れられる。

## エフェクト = 値 (進捗 0→1)

- 入場: Fade Slide Wipe Iris Unfold Dissolve Typewriter Scramble Decode Shade Blinds Wave Glitch
- 強調: Dim Desaturate Tint Recolor Spotlight
- イベント反応: Shake Shimmer Roll Burst
- 合成: Stagger Delay Reverse Ease

## サンプル

desktop (窓ドラッグ・リサイズ), golens (コールグラフ), editor (100万行), forms, sandbox (落下砂 120fps), logs (25万行), showcase (bubbletint テーマ切替)。

# Bubble Tea とは

Go 製 TUI フレームワーク。Charm 社作。描画だけでない。キー・マウス入力、イベントループ、非同期 (Cmd) まで面倒見る。起動しっぱなしで対話するアプリ向け (lazygit, htop 系)。

Elm アーキテクチャ:

- Model = 状態
- Update(msg) = (新 model, Cmd) 返す
- View() = 状態 → 画面文字列

Charm エコシステム:

- Bubbles = 部品集 (input, list, table, spinner, viewport)
- Lip Gloss = スタイル (色・枠・余白)
- Glamour = Markdown 描画
- Huh = フォーム
- Wish = SSH 越しアプリ

他言語の似たやつ: Python Textual, Rust ratatui, JS Ink。

## React / Redux 対応

React より Redux に近い。

- model = store
- msg = action
- Update = reducer (+ 副作用 Cmd)
- View = state → 表示 (純粋)

React と違う点:

- hooks / useState なし。状態は root model 1個に集約。
- 子部品も自分の model 持つ。親 Update が子 Update に msg を手で転送。
- View は仮想 DOM でなく文字列を返す。
- 副作用は useEffect でなく Cmd (非同期関数 → 結果が msg で戻る)。

bloom を足すと View が JSX 的ツリーになる。

## bloom の立ち位置 (比喩)

- MUI / Chakra のような完成部品集ではない。Button, Select は無い (部品は Bubbles)。
- Chakra の Flex/Stack + Modal/Toast 機構 + framer-motion に近い。
- メソッドチェーンで修飾 = Tailwind 的。ただし見た目 (色・余白) は Lip Gloss 担当。
- hooks ではない。状態は model のフィールド (`anim.Presence`, `m.toast`, `m.focus`)。

分担:

- 部品 = Bubbles
- 見た目 = Lip Gloss
- 配置・重ね・動き = bloom

# Go で Elm 流儀

Go はイミュータブル言語でない。厳密な不変は目指さない。「状態遷移を Update 一か所に集める」規律だけ借りる。

```go
type model struct{ count int }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tea.KeyMsg:
		m.count++ // 値レシーバ = コピー
	}
	return m, nil
}

func (m model) View() string { return fmt.Sprint(m.count) }
```

- 値レシーバでコピー → 返り値で新状態。Go 的に自然な擬似イミュータブル。
- 強制なし。ポインタレシーバ、スライス / map 共有で破れる。bloom の例も `func (m *model) View()` でポインタ。
- View を純粋に保つのは慣習。コンパイラは止めない。
- Elm は言語が保証。Go は慣習とレビューで守る。

## tea.Msg

`type Msg interface{}` = any。何でも入る。

ADT の代用 = 型スイッチ:

```go
type tickMsg time.Time
type fetchedMsg struct{ data []byte; err error }

switch msg := msg.(type) {
case tea.KeyMsg:
case tickMsg:
case fetchedMsg:
	use(msg.data)
}
```

- バリアント = 別の型。値 = 型のフィールド。
- 網羅性チェックなし。未処理でもコンパイル通る。
- Msg が any なので msg 集合は閉じていない。
- 値の入れ子パターンマッチなし。型で絞って、if / switch で値判定。

```go
case tea.KeyMsg:
	switch msg.String() {
	case "q", "ctrl+c":
		return m, tea.Quit
	}
```

## 型安全の現実

panic は起きにくい。

- `msg.(T)` (ok なしアサーション) は型違いで panic。型スイッチなら安全。慣習は型スイッチ。
- 本当のリスクは「黙って無視」: ハンドラ書き忘れ、型名タイポ、子への転送忘れ。コンパイラは教えない。

対策:

- `default:` で未知 msg をログ。
- msg は自作型に統一。生の string / int を msg にしない。
- Update は (model, msg) → (model, cmd) でテストしやすい。msg 投げて assert。
- 子への転送は `m.child, cmd = m.child.Update(msg)` を定型で置く。
- `Cmd` の戻り `func() tea.Msg` も any。ここもテストで担保。

型で守るより、テストと定型で守る。

# Go の TUI / CLI ライブラリ

TUI:

- Bubble Tea: 現在最大勢力。新規なら基本これ。Elm 型。
- tview (rivo): ウィジェット指向 (Table, Form, TreeView)。命令的。k9s が採用。旧世代の定番。
- tcell: 低レベル端末ライブラリ。tview の土台。
- gocui: 軽量ペイン管理。lazygit が fork を採用。
- termui: ダッシュボード・グラフ向け。
- Ultraviolet (Charm): Bubble Tea v2 の下の低レベル描画層。

CLI (引数処理):

- cobra: サブコマンド・フラグの事実上標準 (kubectl, gh, hugo)。
- urfave/cli, kong, pflag

プロンプト簡易系: huh (Charm), promptui, survey (アーカイブ済)。

## 使い分け

排他でなく併用が多い。

- cobra = 入口。どのコマンド・フラグで起動されたか解釈。
- Bubble Tea = 起動後の対話画面。

```
mytool list --json   → cobra のみ。JSON 出して終了
mytool               → cobra が受けて Bubble Tea (TUI) 起動
mytool add           → cobra が受けて huh / Bubble Tea で対話入力
```

- 引数で完結、出力は text / JSON → cobra のみ (パイプ・スクリプト向き)
- 起動中に状態変化、キー操作、リアルタイム表示 → Bubble Tea 追加
- 簡単な y/n・選択だけ → huh で足りる。
- TUI でも `--json` など非対話モードを残すと CI・パイプで使えて親切。

選び方: ウィジェット早く並べたい → tview。凝った見た目・アニメ・合成性 → Bubble Tea (+ bloom)。
