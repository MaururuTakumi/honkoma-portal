# daily-2026-03-16

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# 毎朝の情報収集レポート — 2026-03-16

収集時刻: 2026-03-16 07:00 UTC (16:00 JST)
収集元: Anthropic公式ブログ、GitHub (anthropics/claude-code)、Zenn

---

## 🔥 重要ニュース

### 1. Claude Sonnet 4.6 リリース（2026-02-17）
- **URL:** https://www.anthropic.com/news/claude-sonnet-4-6
- **要約:** コーディング・コンピュータ操作・長文推論・エージェント計画が大幅強化。コンテキストウィンドウ1Mトークン（ベータ）を搭載。価格はSonnet 4.5と同じ（$3/$15 per M tokens）。Free/Proプランでのデフォルトモデルに昇格。
- **設計への示唆:** honkomaの開発フローで使用中の`claude-sonnet-4-6`が現在の最強Sonnet。コンピュータ操作スキルの大幅向上により、ブラウザ自動化タスクでの信頼性が上がる。CLAUDE.mdでのモデル指定を見直す価値あり。

---

## 🛠 Claude Code リリース情報

### 2. Claude Code — 2026-03-14 リリース
- **URL:** https://github.com/anthropics/claude-code/releases
- **主要追加機能:**
  - **MCP Elicitation サポート:** MCPサーバーがタスク途中でフォームやブラウザURLで構造化インプットを要求できるように
  - **`-n / --name` フラグ追加:** セッション開始時に表示名を設定可能
  - **`worktree.sparsePaths`設定:** 巨大モノレポでworktree使用時にsparse-checkoutで必要ディレクトリのみ展開
  - **`PostCompact` フック追加:** コンパクション完了後に発火するフック
  - **`/effort` スラッシュコマンド追加:** モデルの努力レベルをその場で調整可能
  - **エンタープライズ向け品質調査機能:** `feedbackSurveyRate`で管理者がサンプルレートを制御
- **主要バグ修正:**
  - ツール検索でロードされたツールがコンパクション後にスキーマを失う問題修正
  - プランモード再承認問題の修正
  - 自動コンパクションが失敗し続ける問題→サーキットブレーカー追加（3回で停止）
  - リモートコントロールセッション消滅バグ修正
- **設計への示唆:** `/effort`コマンドでタスク複雑度に応じたモデル推論量の動的調整が可能に。大規模プロジェクトでのコスト最適化に活用できる。MCPサーバーとの連携がより柔軟になった。

### 3. Claude Code — 2026-03-12 リリース
- **URL:** https://github.com/anthropics/claude-code/releases
- **主要追加機能:**
  - **`/context`コマンド改善:** コンテキスト使用量が多いツール・メモリ肥大を特定し、最適化ヒントを表示
  - **`autoMemoryDirectory`設定:** auto-memory保存先のカスタムディレクトリ設定が可能
- **主要バグ修正:**
  - ストリーミングAPIレスポンスバッファのメモリリーク修正（長時間実行でのRSS肥大化を解消）
  - マネージドポリシーのaskルールがユーザーallowルールに上書きされる脆弱性を修正
  - エージェントfrontmatterの`model: opus/sonnet/haiku`指定がBedrock/Vertex/Foundryで古いバージョンにダウングレードされる問題修正
  - SessionEndフックが1.5秒でkillされる問題修正（`CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS`で設定可能に）
- **設計への示唆:** メモリリーク修正は長時間の並列エージェント実行で重要。`autoMemoryDirectory`設定でプロジェクトごとのメモリ管理が改善できる。

### 4. Claude Code — 2026-03-11 リリース
- **URL:** https://github.com/anthropics/claude-code/releases
- **主要追加機能:**
  - **`modelOverrides`設定:** モデルピッカーのエントリをカスタムプロバイダーモデルIDにマッピング（Bedrock推論プロファイルARN等）
  - **SSL証明書エラー時のガイダンス強化:** コーポレートプロキシ環境での接続失敗時の対処法を表示
- **主要バグ修正:**
  - 複雑なbashコマンドのパーミッションプロンプトでCPU 100%ループ/フリーズ問題修正
  - 大量のスキルファイル変更時（git pull等）にClaude Codeがデッドロックする問題修正
  - 同一プロジェクトディレクトリで複数セッション実行時にBashツール出力が失われる問題修正
  - モデル短縮名（opus/sonnet/haiku）を使うサブエージェントがBedrock/Vertex/Foundryで旧バージョンにダウングレードされる問題修正
- **設計への示唆:** 複数Claude Codeセッション並列実行での安定性が大幅向上。honkomaプロジェクトでの並列エージェント活用がより信頼できるようになった。

---

## 📢 Anthropic 公式ブログ（最新）

### 5. 「Claude is a space to think」（2026-02-04）
- **URL:** https://www.anthropic.com/news/claude-is-a-space-to-think
- **要約:** Claude.aiを広告なしで維持する方針を公式発表。広告インセンティブとAIアシスタントの誠実さは相容れないとして、アクセス拡大と収益化はサブスクリプションモデルで継続。
- **設計への示唆:** Anthropicのプロダクト哲学の表明。エンタープライズ契約での長期信頼性を担保する方向性。

### 6. 「Claude on Mars」（2026-01-30）
- **URL:** https://www.anthropic.com/mars
- **要約:** NASAのパーサビアランス探査機がClaude支援で火星上を400m自律走行。AIによる宇宙探査の実用化事例。
- **設計への示唆:** AIエージェントの信頼性・自律性が宇宙レベルで実証された。クライアントへのAIエージェント提案での説得力が増す事例として使える。

---

## 📝 Zenn（claudeコード記事）
- Zennのtopic一覧ページは動的レンダリングのため記事取得不可（JavaScript依存）
- 手動確認推奨: https://zenn.dev/topics/claudecode?order=latest

---

## 🔔 今週の重要サマリー

1. **Claude Sonnet 4.6** が既に動作中のデフォルトモデル。1Mコンテキストウィンドウのベータ活用を検討
2. **Claude Code 3連続アップデート**（3/11〜3/14）— 並列実行の安定性・MCPとの連携・メモリ管理が大幅改善
3. `/effort`コマンドでコスト最適化が可能に
4. `autoMemoryDirectory`で各プロジェクトのメモリをCLAUDE.mdと連携して整理できる可能性

---

*次回収集: 2026-03-17 09:00 JST*

## 🔐 セキュリティチェック結果
⚠️ 警告1件
- **memoryに電話番号が23件含まれています（過剰の可能性）**
  → memory/ 内のファイルを確認し、不要な個人情報を削除することを推奨
- 詳細レポート: memory/security-reports/2026-03-16.md