# daily-2026-03-11

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# Daily Research — 2026-03-11

収集日時: 2026-03-11 10:24 JST

---

## 🤖 Claude Code 最新リリース（2026-03-10）

**Source:** https://github.com/anthropics/claude-code/releases

### 主要な新機能・変更点

| カテゴリ | 内容 |
|---------|------|
| 新機能 | `/plan` コマンドに説明引数追加（例: `/plan fix the auth bug`）→ plan modeに即入れる |
| 新機能 | `ExitWorktree` ツール追加 → EnterWorktree セッションを終了できる |
| 新機能 | `CLAUDE_CODE_DISABLE_CRON` 環境変数 → セッション中のcronジョブを即停止 |
| 新機能 | `/copy` の `w` キー → クリップボード経由せずファイルに直接書き込み（SSH便利） |
| 新機能 | `claude plugins` を `claude plugin` のエイリアスとして追加 |
| 変更 | effortレベルが low/medium/high に簡略化（max廃止）。シンボル: ○ ◐ ● |
| 変更 | `CLAUDE.md` の HTMLコメント (`<!-- -->`) → auto-inject時はClaudeに非表示（Readツールでは見える） |
| 変更 | Agent ツールの `model` パラメータを復元（per-invocationのモデル上書き可） |
| 改善 | `lsof, pgrep, tput, ss, fd, fdfind` をbash auto-approvalに追加 → 許可プロンプト削減 |
| 改善 | SDKの `query()` キャッシュバグ修正 → inputトークンコスト最大12x削減 |
| 改善 | bash解析をネイティブモジュールに変更 → 高速化＆メモリリーク解消 |
| 修正 | `/clear` が background agent/bash タスクを kill してしまうバグ修正 |
| 修正 | agent task progress が「Initializing…」で止まるバグ修正 |
| バンドル | サイズ約510KB削減 |

### 設計への示唆
- **`CLAUDE_CODE_DISABLE_CRON`**: OpenClawのcronから Claude Code を呼ぶ際に、途中キャンセルが必要なら活用できる
- **SDKトークンコスト12x削減**: Sub Agentをたくさん走らせる場面でのコスト削減効果大
- **CLAUDE.md HTMLコメント非表示**: CLAUDE.md に内部メモを `<!-- -->` で書いてもClaude Codeに見えなくなった。機密情報の管理に使える
- **Agent tool の model 上書き**: サブタスクごとに cheap モデルを使い分けられる

---

## 📰 Anthropic 最新ニュース

| 日付 | 内容 |
|------|------|
| 2026-03-05 | Department of War に関する声明（Dario Amodei） |
| 2026-02-17 | **Claude Sonnet 4.6 リリース** — コーディング・エージェント・プロ作業でフロンティア性能 |
| 2026-01-30 | Claude on Mars — NASA Perseverance roverで400m走行を支援 |

---

## 📋 CLAUDE.md 状態チェック

| ファイル | 状態 |
|---------|------|
| ~/projects/main-business/CLAUDE.md | ❌ 未作成 |
| ~/projects/expense/CLAUDE.md | ❌ 未作成 |
| ~/projects/secretary/CLAUDE.md | ✅ 存在 |
| ~/projects/main-business/clients/shima/CLAUDE.md | ❌ 未作成 |

**要対応**: main-business, expense, shima の CLAUDE.md が未作成

---

## 🔒 セキュリティチェック（02:30 JST実行）
- security-check.sh: EXIT_CODE 0（CLEAN）
- openclaw security audit: 軽微な設定警告あり（groupPolicy=open、sandbox設定）→ 継続監視
- openclaw update: npm latest 2026.3.8 が利用可能

✅ セキュリティ: 異常なし