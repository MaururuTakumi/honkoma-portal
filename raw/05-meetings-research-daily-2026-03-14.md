# daily-2026-03-14

---
Type: post
Date: 2026-03-26
Reading time: 1 min read
---

# 日次リサーチ - 2026-03-14

収集時刻: 2026-03-14 13:30 JST

---

## 🤖 Claude Code 最新リリース（3/14 公開）

**URL:** https://github.com/anthropics/claude-code/releases

### 主要アップデート

**MCP elicitation support（重要）**
- MCPサーバーがタスク実行中に構造化入力（フォームフィールド or ブラウザURL）をインタラクティブに要求できるようになった
- ElicitationとElicitationResultフックも追加
- **示唆:** Claude Codeを使ったワークフロー自動化の幅が大きく広がる。クライアントへのエージェント導入提案に使えるポイント

**新CLIフラグ `-n / --name`**
- セッション開始時に表示名を設定可能
- **示唆:** 複数エージェント並列運用時の管理が楽になる

**`--worktree` + sparse-checkout（大規模モノレポ向け）**
- `worktree.sparsePaths` 設定で必要なディレクトリのみチェックアウト可能
- 起動パフォーマンス改善

**`/effort` スラッシュコマンド**
- モデルのeffortレベルをコマンドで設定可能

**PostCompact hook**
- コンパクション完了後に発火するフック追加

### バグ修正（重要なもの）
- ToolSearch経由のdeferredツールがコンパクション後にスキーマを失う問題 → 修正
- plan modeで承認済みプランが再承認を求める問題 → 修正
- auto-compactionの無限リトライ → サーキットブレーカー（3回）で停止
- `--output-format stream-json` 関連の改善（継続監視必要）

---

## 🏢 Anthropic 公式ニュース

**URL:** https://www.anthropic.com/news

| 日付 | 内容 |
|------|------|
| 2026/2/17 | **Claude Sonnet 4.6リリース** — コーディング・エージェント・プロフェッショナル作業に特化。フロンティアパフォーマンス |
| 2026/1/30 | Claude on Mars — NASAのPerseveranceローバーで火星上の4百メートル走行を補助 |

---

## 💡 設計への示唆

1. **MCP elicitation** → Bernstein案件や他クライアントエージェントで、データ収集フローを「問い合わせ型」に進化させられる
2. **Claude Sonnet 4.6** → Sub（実行エージェント）のモデルとして評価検討。コーディング精度が向上しているなら切り替えを検討
3. **`--name` フラグ** → 複数Sub並列時のログ管理に即活用可能
4. **スラッシュコマンド `/effort`** → 重い作業時のコスト最適化に使える

---

## 📝 備考
- web_search（Brave API）は未設定のためweb_fetchで代替収集
- Zennのclaudeトピック: 直接フェッチできなかったため省略
- 次回: Brave APIキー設定を検討（`openclaw configure --section web`）