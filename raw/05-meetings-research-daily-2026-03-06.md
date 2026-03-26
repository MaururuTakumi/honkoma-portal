# daily-2026-03-06

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# 毎朝情報収集レポート — 2026-03-06

収集時刻: 18:56 JST（再実行）

---

## 1. Claude Code — 最新リリース x2（3/5・3/6）

**ソース:** https://github.com/anthropics/claude-code/releases

### 3/6 リリース（01:20 UTC）— バグ修正・パフォーマンス改善中心

| # | 内容 | 設計への示唆 |
|---|------|------------|
| 1 | `ANTHROPIC_BASE_URL`使用時のAPI 400エラー修正（サードパーティゲートウェイ対応） | カスタムエンドポイント使用案件で安定度UP |
| 2 | Bedrock カスタム推論プロファイルで `effort` パラメータエラーが出る問題修正 | Bedrockベース案件に影響あり |
| 3 | プロンプトキャッシュ: コンパクション時に画像を保持するよう改善（高速・安価に） | 長いセッションのコスト削減 |
| 4 | `/rename` がClaude処理中でも使えるように改善 | 作業効率UP |
| 5 | プロンプト入力の再レンダリングを **74%削減** | UIレスポンス大幅改善 |
| 6 | Remote Control のポーリング間隔を10分に延長（従来1〜2秒）→ サーバー負荷 **300分の1** | リモートコントロール使用案件のAPI負荷激減 |
| 7 | MCP接続後のプロンプトキャッシュバスト問題を修正 | MCPを使う案件でキャッシュ効率が改善 |
| 8 | スキル一覧が `--resume` のたびに再注入される問題を修正（**600トークン/resume節約**） | 長期セッションのコスト削減 |
| 9 | CJK・絵文字のクリップボード破損を修正（Windows/WSL） | 日本語テキスト処理の安定化 |
| 10 | [VSCode] MCPサーバー管理ダイアログを追加（`/mcp`でGUI管理） | VSCode環境での運用が楽になる |

### 3/5 リリース（00:26 UTC）— 新機能追加

| # | 内容 |
|---|------|
| 1 | `/claude-api` スキル追加 |
| 2 | `includeGitInstructions` 設定追加 |
| 3 | `InstructionsLoaded` フックイベント追加 |
| 4 | `${CLAUDE_SKILL_DIR}` 変数追加 |
| 5 | `/reload-plugins` コマンド追加 |
| 6 | セキュリティ修正: .mcp.json 黙認問題・gitignore対象からのスキル読み込み脆弱性 |

---

## 2. CLAUDE.md 状態確認

| ファイル | 存在 | 更新フラグ |
|---------|------|-----------|
| ~/projects/main-business/CLAUDE.md | ✅ | 問題なし |
| ~/projects/expense/CLAUDE.md | ✅ | 問題なし |
| ~/projects/secretary/CLAUDE.md | ✅ | 問題なし |
| ~/projects/main-business/clients/shima/CLAUDE.md | ❌ 未作成 | **要作成**（月30万契約確定済み） |

---

## 3. 今日のアクションアイテム

- [ ] 嶋（Shima）案件 CLAUDE.md を作成する
- [ ] Remote Control使用プロジェクトでポーリング設定の恩恵を確認
- [ ] MCP使用プロジェクトでプロンプトキャッシュ改善の効果を確認

---

_収集: 山田理沙 / OpenClaw Heartbeat_