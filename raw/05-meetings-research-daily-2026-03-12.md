# daily-2026-03-12

---
Type: post
Date: 2026-03-26
Reading time: 1 min read
---

# 日次情報収集 2026-03-12

収集時刻: 09:00 JST
収集者: 山田理沙（heartbeat）

---

## 1. Claude Code 最新リリース（2026-03-11）

**GitHub Releases: anthropics/claude-code**

### 主要アップデート
- **modelOverrides 設定追加** → Bedrockの推論プロファイルARNなどにモデルピッカーのエントリをマッピング可能に
- **SSL証明書エラー対応** → 企業プロキシ環境（NODE_EXTRA_CA_CERTS）でのOAuthログイン失敗に対してガイダンスを表示
- **バグ修正（重要）:**
  - 複雑なbashコマンドのパーミッションプロンプトで100% CPUループ・フリーズ → 修正
  - git pull時に `.claude/skills/` 内のファイルが大量に変わるとデッドロック → 修正
  - 同一プロジェクトディレクトリで複数Claude Codeセッション起動時にBash出力が消える → 修正
  - Bedrock/Vertex/FoundryでサブエージェントがOpus/Sonnet/Haikuから古いバージョンにサイレントダウングレード → 修正
  - /resumeが現在のセッションをピッカーに表示する問題 → 修正
  - /loopがBedrock/Vertex/Foundryとtelemetry無効時に利用不可 → 修正

### 設計への示唆
- **複数Claude Codeセッションの同一ディレクトリ競合バグが修正** → 並列サブエージェント運用の安定性↑
- **Bedrock/Vertexでのモデルダウングレード問題修正** → AWS/GCP環境での信頼性向上（今後クライアント環境に展開する際に重要）
- **modelOverrides** → Bedrockを使うクライアント案件でモデル指定が柔軟に

---

## 2. Anthropic 公式ブログ（最新）

| 日付 | カテゴリ | 内容 |
|------|----------|------|
| 2026-03-05 | Announcement | Department of War（国防省）に関する声明 |
| 2026-02-17 | Product | **Claude Sonnet 4.6 リリース** — コーディング・エージェント・プロ業務でフロンティア性能 |
| 2026-01-30 | Announcement | Claude on Mars — NASAのPerseverance roverがAI補助走行（火星で初） |

### 設計への示唆
- **Claude Sonnet 4.6が現行モデル** → サブエージェント（Sonnet）は最新。CLAUDE.mdに記載のモデル指定を確認
- AI国防・国家安全保障分野への展開が活発（直接の業務影響なし）

---

## 3. CLAUDE.md状態確認

| ファイル | 状態 |
|---------|------|
| ~/projects/main-business/CLAUDE.md | ❌ 存在しない |
| ~/projects/expense/CLAUDE.md | ❌ 存在しない |
| ~/projects/secretary/CLAUDE.md | ✅ 存在（最終更新 2/24） |

**要対応**: main-business と expense の CLAUDE.md が未作成

---

## 4. OpenClaw

- **バージョン**: 2026.3.8（stable・最新）
- 新情報なし

---

## 今日のアクション候補

1. main-business/CLAUDE.md 作成（Bernstein案件・クライアント情報記載）
2. expense/CLAUDE.md 作成（freee API・契約書フロー記載）
3. Claude Codeを最新版にアップデート確認（`npm update -g @anthropic-ai/claude-code`）

✅ セキュリティ: 異常なし