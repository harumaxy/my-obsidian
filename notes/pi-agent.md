---
title: Pi (pi.dev) 最小コーディングエージェント harness
description: Pi の特徴、対応モデル、Claude サブスク利用可否、拡張 (pi-web-access / pi-claude-native)
aliases:
  - pi.dev
  - Pi coding agent
tags:
  - ai-agent
  - coding-agent
  - claude-code
draft: false
date: 2026-11-20
---

https://pi.dev/

## Pi なに

- Earendil Inc. 作。MIT。最小コーディングエージェント harness。Pi 1.0 + Pi Durable 出た
- 思想: ワークフロー Pi に合わせない。Pi 自分に合わせる。system prompt 最小。トークン節約
- 拡張: TypeScript extension、skills、prompt templates、themes。Pi package 化、npm / git 配る
  - `pi install npm:@foo/pi-tools`
- Pi に頼む → Pi 自分で拡張作る → `/reload`
- セッション = ツリー。`/tree` で好きな所から分岐。`/export` HTML。`/share` gist
- AGENTS.md、SYSTEM.md、skills 遅延ロード、compaction カスタム可
- Enter = steer (即割込)。Alt+Enter = follow-up (終わってから)
- 4モード: interactive / print・JSON (`pi -p`) / RPC / SDK (OpenClaw が実例)

## あえて無い機能

- sub-agent → tmux か拡張
- 権限ポップアップ → コンテナ運用か自作
- plan mode → ファイルに書く
- to-do → TODO.md
- background bash → tmux
- MCP → 昔無し。今は内蔵 + Codemode (JS sandbox でツール呼出合成)

最小コア = コンテキスト節約。LLM タスク集中。でも sub-agent 無いのは微妙。`pi-subagents` で補える。

## 導入

```sh
curl -fsSL https://pi.dev/install.sh | sh
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

## 対応モデル

- [pi.dev/models](https://pi.dev/models): 1698 モデル、約45 provider
- 主要: anthropic, openai, openai-codex, google, google-vertex, azure, amazon-bedrock, xai, mistral, deepseek, meta
- 推論基盤: groq, cerebras, fireworks, together, huggingface, nvidia, openrouter, vercel-ai-gateway, cloudflare
- 中国系: moonshotai, kimi-coding, minimax, qwen, xiaomi, zai
- サブスク系: github-copilot, opencode
- ローカル: Ollama。カスタム provider は `models.json` か extension
- 認証: `/login` で OAuth か API key。`/model` `Ctrl+L` で途中切替

## Claude サブスクで使える？

- 結論: 技術的には可。でも Anthropic 規約グレー、実質課金対象
- Pi 内蔵 OAuth に "Anthropic (Claude Pro/Max)" あり。ログイン後「第三者 harness は extra usage 消費」警告
- Anthropic 経緯:
  - 2026/2: 規約改定。第三者 harness のサブスク利用禁止明確化。Pi も例示 ([The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access))
  - 2026/4/4: 強制開始。第三者ツール従量課金 (extra usage) 必須 ([The New Stack](https://thenewstack.io/anthropic-claude-harness-restrictions/))
  - 6/15 付で「変更一時停止、サブスク枠消費」との記述もあり。ソース間で矛盾。現状不確定
- 偽装系拡張 (pi-claude-subscription, pi-claude-oauth) = Claude Code 風リクエストに偽装。BAN リスク自己責任
- 安全策: API key か extra usage 有効化。サブスク枠で確実なら Claude Code 本体

## 公式コミュニティ

- [pi.dev/packages](https://pi.dev/packages): 公式 Package Catalog。npm 公開。5354 件
- Discord、GitHub Issues、公式 examples 50+
- sub-agent 系:
  - `pi-subagents` (nicopreme): 単一委譲 + スクリプト化マルチエージェント。月110万 DL
  - `@giladbarnea/pi-simple-team`: フラット live チーム
  - `pi-legion`: 再帰チーム、worktree、SQLite
  - `pi-farm`: tmux セッション YAML 宣言
- 他: `pi-mcp-adapter` (MCP、月230万 DL)

## pi-web-access

- nicopreme 作。月150万 DL。MIT。v0.48.0
- web 検索、URL 取得 (bot ブロック回避、PDF 抽出)、GitHub URL は clone、YouTube / ローカル動画理解
- 設定不要。Exa MCP で API key 無し動く。Codex サブスクなら OpenAI 検索流用。30超 provider fallback
- MCP サーバーとして Claude Code / Cursor からも使える
- 注意: 10.3MB、依存9個。最小主義と逆。ツール定義でコンテキスト食う (0.45 で約60%減、0.46 MCP 経由さらに半減)
- 検索 + URL 取得だけなら重い

## pi-claude-native

- yamatakeru 作。非公式。月563 DL。小さい新しい。v0.9.3
- Claude Code 実行ファイルを model transport に使う。Pi が履歴・system prompt・ツール・承認を管理
- 毎回 `claude -p` 新プロセス起動、Pi 履歴リプレイ。認証 = `claude auth login` のサブスク
- キャッシュ読出 98.6〜99.9%
- 代償: 1呼出 約0.5秒遅い。Claude Code 内部 stream-json 依存。対応 CLI `>=2.1.263 <2.2.0` のみ。README 自身「Anthropic 非文書化、ポリシー変更で止まりうる」
- usage credits 課金発生ならセッション停止 (オプトインで継続)
- 導入:
  ```sh
  npm i -g @anthropic-ai/claude-code@2.1.322
  claude auth login
  pi install npm:pi-claude-native
  ```
  その後 `/model` で `claude-native/haiku` など
- 類似: pi-claude-directsdk, pi-claude-bridge (Agent SDK)、pi-claude-code (`claude -p` + relay)
- 判断: サブスクで Pi 使うなら偽装方式より筋良い。でも小規模・非公認・バージョン固定で脆い

## Exa MCP

- Exa = AI エージェント向け検索 API。Exa MCP = その MCP サーバー
- ホスト版 `https://mcp.exa.ai/mcp`。API key 不要。keyless は rate limit (429)
- ツール: `web_search_exa`、`web_fetch_exa`。`web_search_advanced_exa` はデフォルト無効
- Claude Code: `claude mcp add --transport http exa https://mcp.exa.ai/mcp`
- Claude Code / Ollama cloud 主力なら web ツール内蔵なので不要。Pi 素の状態に足す時だけ。pi-web-access が既定で使う

## package 多すぎ問題

- 5354 件 = 自由度高い証拠。でも品質指標ではない。重複多い (sub-agent 系 4 つ以上、Claude 連携系 5〜6 つ)
- 人気は一部集中。品質・保守ばらつく。ソース確認必須
- 公式「推奨構成」無し。DL 数上位 + 更新新しいものだけ使う

## awesome 系キュレーション

- [zirkelc/awesome-pi](https://github.com/zirkelc/awesome-pi): カテゴリ別 + install 付き。一番使いやすそう
- [thevibeworks/awesome-pi-agent](https://github.com/thevibeworks/awesome-pi-agent): agent-stuff (Armin Ronacher)、pi-hooks、pi-annotate、pi-acp
- [qualisero/awesome-pi-agent](https://github.com/qualisero/awesome-pi-agent): 短め。公式リンク中心
- [awesome-pi.site](https://awesome-pi.site/extensions/): 索引サイト
- [pnd280/pi-mono](https://github.com/pnd280/pi-mono): opinionated セット (pi-subagents, pi-todo, pi-tool-display, pi-abort-guard)

## Claude Code にある機能を Pi で補う

公式 examples: `earendil-works/pi` の `packages/coding-agent/examples/extensions/`。コピーか `--extension` で読む。出発点、採用したら自分で保守。

- plan mode: `plan-mode/` (読取専用探索 + `/plan` + ステップ追跡)
- sub-agent: `subagent/` (隔離コンテキスト、単発/並列 最大8・同時4/チェーン)
- 権限確認: `permission-gate.ts` (`rm -rf`、`sudo` 前に確認)
- 保護: `protected-paths.ts` (.env, .git/, node_modules/)、`dirty-repo-guard.ts`
- sandbox: `@anthropic-ai/sandbox-runtime` ベース

パッケージ版: `pi-subagents` (月110万 DL)、`@gotgenes/pi-permission-system`、`pi-mcp-adapter`、`pi-web-access`

試す順:
1. 公式 examples の plan-mode + permission-gate + protected-paths
2. 足りなければ `pi-subagents`
3. 必要時のみ `pi-mcp-adapter` / `pi-web-access`

注意: Pi 拡張はユーザー権限で動く。未知リポジトリはコンテナか権限拡張併用。公式推奨構成は無く、上は検索結果からの合成。

## 解説記事

- [Flavio Copes: A deep dive into Pi](https://flaviocopes.com/pi/)
- [Pi Agent's 35 Extensions](https://keity717.substack.com/p/pi-agents-35-extensions-the-most)
- [Morph: Pi Coding Agent Guide](https://www.morphllm.com/pi-coding-agent)
- [Verdent: Workflow, Extensions, and Limits](https://www.verdent.ai/guides/coding/pi-coding-agent)

## AGENTS.md / skills 対応

- AGENTS.md / CLAUDE.md 起動時自動読込: `~/.pi/agent/`、親ディレクトリ遡り、カレント
- 同一ディレクトリ優先 (第三者資料): `AGENTS.override.md` > `AGENTS.md` > `CLAUDE.md`
- 変更後 `/reload`。`-nc` で無効化。遡る終点 (git root か) は公式未確認
- サブディレクトリ遅延読込は拡張 (`pi-auto-context-files`, `pi-subdir-context`)
- skills: Agent Skills 仕様準拠。`~/.agents/skills/` と `.agents/skills/` 対応。再帰探索
- system prompt には name / description / path のみ。必要時 `SKILL.md` を読む。強制は `/skill:name`
- 新しめの版は project の `.agents/skills` 等で信頼プロンプトあり

## 向いてる人

- harness 自体をいじりたい。足りない機能は Pi に作らせる
- コンテキストを自分で管理したい
- モデル自由度欲しい (provider 45超、途中切替)
- エージェント組込 (print/JSON、RPC、SDK)
- tmux・コンテナ運用に慣れてる
- 向かない: 入れてすぐ全部使いたい人、Claude サブスク枠前提の人、拡張審査が面倒な人
- Claude Code + Ollama cloud で不満無いなら乗り換え動機弱い。併用が現実的

## Radius

https://radius.earendil.com/

- Pi 作者 (Earendil Works) 提供の Pi 専用ホスト型サービス。早期アルファ。クローズドソース (Cloudflare デプロイ)
- 導入: `pi auth login radius` → `/model` で Radius モデル選択。Radius MCP も自動設定
- Model gateway: 1アカウント・1クレジットで複数社モデル。推論は OpenRouter 経由
- Virtual model: `cheap` / `balanced` / `precise`。実モデルは組織が切替。ルーティングルールで難易度別
- Rewrite rules: モデルに渡す前に書換。git・grep 出力圧縮、共通指示追加
- 組織管理: ロール、グループ、予算、自動チャージ、モデル制限、思考レベル上限
- Analytics (メンバー別・モデル別)、API keys (`RADIUS_API_KEY`)、Radius MCP、Web search (Parallel、デフォルトオフ)、Artifacts 共有
- 価格: 定価どおり。決済手数料が上乗せ (率未確認)。例 Fable 5.2 $8/$40、Opus 5.5 $4/$20、Sonnet 5.5 $2/$10、Haiku 5.5 $0.10/$0.50 (per M)
  - Bedrock Global 価格と同額。Anthropic 直価格は未確認
  - OSS: DeepSeek V4.1 Flash $0.30/$1.20、Kimi K3.1 Pro $2/$10、GLM-5.3 Flash $0.15/$0.50
- データ: Radius 自体は保持・学習なし。モデル別に 30〜90日 or ZDR。Flint (無料) は学習利用あり
- 制約: Pi のメッセージ形式のみ (Claude Code 等から使えない)。クレジット切れで停止。BYOK は問い合わせ (business)
- サブスク型プランは docs 上見当たらず (従量クレジットのみ)
- 判断: 個人利用なら各社 API 直契約と費用ほぼ同じ。価値はチームの予算・統制・分析

## 大量利用の定額枠

Pi で使える定額系 (provider 名からの推論、プラン詳細未確認):
- Claude Max: 公式 Claude Code 以外は規約グレー。`pi-claude-native` は非公認で脆い
- ChatGPT サブスク (openai-codex)、GitHub Copilot: OAuth 対応
- 定額プラン系: kimi-coding、zai-coding-cn、opencode-go、qwen-token-plan、xiaomi-token-plan
- Ollama cloud: 契約済、Pi から provider で使える。一番手軽
- 方針: Claude は Claude Code 本体主力、Pi は他モデル用に分担が現実的
