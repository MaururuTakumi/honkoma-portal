# daily-2026-03-08

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# Daily Research - 2026-03-08

収集時刻: 09:34 JST

---

## Claude Code 最新リリース（2026-03-07）

**URL:** https://github.com/anthropics/claude-code/releases

### 主要な新機能
- **`/loop` コマンド追加** — 定期的にプロンプト/スラッシュコマンドを繰り返し実行可能（例: `/loop 5m check the deploy`）。**設計示唆：honkomaのcronタスク自動化に活用できる**
- **セッション内cronスケジューリングツール追加** — セッション内で定期実行が可能に。外部cronなしでエージェントに反復作業させられる
- **音声モードのキーバインド設定** — `keybindings.json` で音声起動キーを変更可能（デフォルト: space）
- bash自動承認許可リストに `fmt, comm, cmp, numfmt, expr, test, printf, getconf, seq, tsort, pr` を追加

### 主要バグ修正
- 長時間セッションでのキー入力フリーズ修正
- 音声モード有効時の起動5-8秒フリーズ修正（CoreAudio初期化が原因）
- `/fork` で同一planファイルを共有していた問題修正（フォーク間で上書きされていた）
- バックグラウンドエージェントの完了通知に出力ファイルパスが含まれなかった問題修正
- 複数Claude Codeインスタンス実行時にプラグインが消える問題修正
- `--print` がteam agents設定時に永遠にハングする問題修正

### 設計への示唆
- `/loop` コマンドはhonkoma案件のデータ収集エージェントに応用可能（Bernstein案件など）
- バックグラウンドエージェントの通知改善で、山田→Claude Code Subの非同期連携がより確実に
- 複数インスタンスのプラグイン問題修正で並列Sub運用が安定化

---

## Claude Code リリース（2026-03-06）

### 主要バグ修正
- `ANTHROPIC_BASE_URL` でサードパーティGateway使用時のAPI 400エラー修正
- カスタムBedrockプロファイルでのeffortパラメータエラー修正
- MCP server接続後の空レスポンス問題修正

---

## Anthropic 公式ニュース（最新）

**URL:** https://www.anthropic.com/news

| 日付 | トピック |
|------|---------|
| 2026-03-05 | Department of War（国防省）関連のAnthropic声明 |
| 2026-02-17 | **Claude Sonnet 4.6 リリース** — コーディング・エージェント・プロフェッショナルワークに特化した性能向上 |
| 2026-02-04 | Claude は広告なしを宣言 — ユーザー信頼優先 |
| 2026-01-30 | Claude が火星でNASAの探査車の走行を支援 |

### 設計への示唆
- Claude Sonnet 4.6が現行モデル — Sub（Sonnet）として最新版を使っていることを確認
- Anthropicの軍事利用拡大は一部顧客への影響あるかも（honkoma案件には直接関係なし）

---

## CLAUDE.md 状態チェック

| ファイル | 状態 |
|---------|------|
| ~/projects/main-business/CLAUDE.md | ❌ 存在しない（要作成） |
| ~/projects/expense/CLAUDE.md | ❌ 存在しない |
| ~/projects/secretary/CLAUDE.md | ✅ 存在 |

**アクション必要:** `main-business/CLAUDE.md` が未作成。たくみに確認後作成推奨。

---

## Brave API Key
- web_search は Brave API Key 未設定のため利用不可
- `openclaw configure --section web` で設定すると検索精度が上がる

---

✅ セキュリティ: 異常なし