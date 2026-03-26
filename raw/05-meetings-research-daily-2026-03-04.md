# daily-2026-03-04

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# 毎朝の情報収集 - 2026-03-24（JST）

収集時刻: 2026-03-24 07:00 UTC / 16:00 JST
収集先: GitHub（anthropics/claude-code releases）、Anthropic公式ブログ、Zenn

---

## 📦 Claude Code リリース情報（GitHub）

### 🔴 2026-03-20 リリース（最新）
**URL:** https://github.com/anthropics/claude-code/releases

**主な変更点:**
- **`--bare` フラグ追加** — スクリプト向け `-p` 実行時に hooks・LSP・plugin sync・skill walks をスキップ。ANTHROPIC_API_KEY 必須、OAuth無効、auto-memory無効
- **`--channels` パーミッションリレー** — パーミッション承認プロンプトをスマホに転送できるチャンネルサーバー対応
- **concurrent OAuth fix** — 複数の Claude Code セッションが同時起動時に再認証を繰り返す問題修正
- **worktree セッション復元** — worktree内で開始したセッションを resume すると自動的に worktree に戻る
- **MCP OAuth 更新** — CIMD/SEP-991（Dynamic Client Registration 不要）サポート

**設計への示唆:**
- `--bare` フラグはOpenClaw/自動化パイプラインでの Claude Code 呼び出しに直接使える。hooks・plugin走査を省いてから速い
- `--channels` のパーミッションリレーは将来的にモバイル承認フローとして活用可能
- worktree 復元の安定化でマルチブランチ並列開発が現実的に

---

### 2026-03-19 リリース
**主な変更点:**
- **rate_limits フィールド** — statusline スクリプトで Claude.ai のレート制限使用状況（5時間・7日間ウィンドウ）を表示可能に
- **`--channels`（research preview）** — MCP サーバーがセッションにメッセージをプッシュできるように
- **effort frontmatter** — skills・スラッシュコマンドのフロントマターでモデルの effort レベルを上書き可能
- **起動時メモリ削減** — 250kファイルのリポジトリで約80MB削減
- **`source: 'settings'` プラグイン** — settings.json 内でプラグインをインラインで宣言可能

**設計への示唆:**
- rate_limits の可視化で Claude.ai 使いすぎ防止の自動モニタリングが構築できる
- effort frontmatter は重いタスクと軽いタスクを使い分ける際に活用できる（コスト最適化）

---

### 2026-03-18 リリース
**主な変更点:**
- **`--console` フラグ** — `claude auth login --console` で API ビリングアカウントで認証可能
- **`claude -p` サブプロセスハング修正** — Python の `subprocess.run` 等から呼び出した際のハング修正
- **VSCode: `/remote-control`** — セッションを claude.ai/code に橋渡し、ブラウザ・スマホから継続可能
- **VSCode: AIセッションタイトル** — 最初のメッセージ内容からセッションタブタイトルを自動生成

**設計への示唆:**
- `claude -p` のサブプロセスハング修正は pipeline.sh から Python で呼ぶ際の信頼性向上に直結

---

### 2026-03-17 リリース
**主な変更点:**
- **StopFailure hook** — API エラー（レート制限・認証失敗）でターンが終わった際に発火する hook
- **`${CLAUDE_PLUGIN_DATA}`** — プラグイン更新を跨いで永続するプラグインステート変数
- **レスポンス行単位ストリーミング** — テキストが生成されながら1行ずつストリーミング
- **セキュリティ修正** — sandbox.enabled: true 設定時に依存関係不足で silent disable されていた問題（警告表示に変更）
- **sandbox allowWrite 絶対パス修正**
- **ANTHROPIC_CUSTOM_MODEL_OPTION** — /model ピッカーにカスタムエントリを追加できる環境変数

**設計への示唆:**
- StopFailure hook でエラー時の自動リトライ・通知フローが構築できる
- サンドボックスのセキュリティ修正は重要。`--dangerously-skip-permissions` 使用時の動作を再確認すべき

---

## 🤖 Anthropic 公式ブログ

### Claude Opus 4.6 リリース（2026-02-05）
**URL:** https://www.anthropic.com/news

**要約:**
- Anthropic の最上位モデルを更新。agentic coding・computer use・tool use・search・finance 分野で業界リーダーレベルの性能
- 多くのベンチマークで大幅リード

**設計への示唆:**
- Opus 4.6 は設計・判断系タスク（山田理沙のメインモデル）として活用継続
- finance 分野強化 → honkoma の freee API 連携・財務系タスクでの精度向上期待

---

## 📝 Zenn（claudecode タグ）

今回のクロール時点では記事一覧の取得ができなかった（JavaScript レンダリング依存）。次回は Zenn API エンドポイント経由で取得を検討。

---

## 🚨 重要サマリ（Telegram通知対象）

1. **`--bare` フラグ（2026-03-20）** — pipeline.sh から Claude Code を呼ぶ際に使えば起動が速くなる。hooks・plugin走査なしで純粋な実行に特化
2. **`claude -p` サブプロセスハング修正（2026-03-18）** — Python からの呼び出し安定化。即座に pipeline.sh の動作確認を推奨
3. **StopFailure hook（2026-03-17）** — API エラー時のフック。エラー通知の自動化に使える

---

## 📌 次のアクション候補

- [ ] `--bare` フラグを pipeline.sh の Claude Code 呼び出しに組み込む（起動速度改善）
- [ ] `claude -p` のハング修正確認 → pipeline.sh でのテスト実行
- [ ] StopFailure hook を使ったエラー自動通知の設計検討
- [ ] rate_limits statusline スクリプトを構築してレート制限モニタリングを自動化
- [ ] Zenn 記事収集を Zenn API（`https://zenn.dev/api/articles?topicname=claudecode`）経由に変更