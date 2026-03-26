# DEPLOYMENT

---
Type: post
Date: 2026-03-26
Reading time: 3 min read
---

# DEPLOYMENT.md - 嶋さん環境への移植ガイド

## 移植方法（3つのオプション）

### Option A: OpenClawスキルとして移植（推奨）

**最もクリーンな方法。嶋さんのOpenClawに「スキル」として登録する。**

```
嶋さんのMac mini / MacBook
├── OpenClaw (installed)
│   └── skills/
│       └── bernstein-data/     ← このプロジェクトをスキル化
│           ├── SKILL.md
│           ├── package.json
│           ├── src/
│           └── data/
└── .openclaw/
    └── workspace/
        └── HEARTBEAT.md        ← cron設定を追加
```

**手順:**
1. 嶋さんのマシンにOpenClawをインストール
2. `analyst-automation/` をスキルディレクトリにコピー
3. `.env` に嶋さん用のAPIキーを設定
4. HEARTBEAT.mdにcronタスクを追加
5. OpenClawが毎朝自動でデータ収集+ブリーフィング送信

**メリット:**
- OpenClawのエコシステムに統合（Telegramで自然に通知）
- HEARTBEAT.mdで実行タイミングを管理
- 嶋さんがTelegramで「FR月次取って」と言えばその場で実行
- エラー時もOpenClawが自動報告

### Option B: PM2 standalone

**OpenClawなしでも動く。PM2でcron実行。**

```bash
# 嶋さんのマシンで
git clone <repo_url> ~/bernstein-data
cd ~/bernstein-data
cp .env.example .env
# .envを編集（APIキー等）
npm install
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

### Option C: GitHub Private Repo + 自動同期

**honkomaのGitHubに置いて、嶋さんのマシンでgit pullして使う。**

```bash
# 初回セットアップ
git clone git@github.com:MaururuTakumi/bernstein-data.git ~/bernstein-data
cd ~/bernstein-data
cp .env.example .env && vim .env
npm install

# 自動更新（crontab）
0 7 * * * cd ~/bernstein-data && git pull && npm install --production
```

---

## 推奨: Option A（OpenClawスキル化）

### なぜOpenClawスキルがベストか

1. **自然言語インターフェース**: 嶋さんがTelegramで「今日のブリーフィング」と言えば生成
2. **エラーハンドリング**: APIダウン時にOpenClawが代替手段を試す
3. **拡張性**: 新しいエージェント（良品計画、イオン等）の追加がスキル更新だけ
4. **監視**: OpenClawのheartbeatで健全性チェック
5. **AI分析**: 収集データをClaude Code/Opusで分析させることも可能

### OpenClawスキル化の実装

```
bernstein-data/
├── SKILL.md                     # スキル定義
├── scripts/
│   ├── collect-market.sh        # market data収集
│   ├── collect-news.sh          # news収集
│   ├── collect-monthly.sh       # 月次データ収集
│   ├── monitor-tdnet.sh         # TDnet監視
│   └── generate-briefing.sh     # ブリーフィング生成
├── src/                         # Node.jsソース（現在のまま）
├── package.json
├── .env.example
└── data/
```

SKILL.md例:
```yaml
---
name: bernstein-data
description: >
  Bernstein日本コンシューマーセクター7社のデータ収集・分析。
  為替・株価、TDnet適時開示、ニュース、月次データを自動収集し、
  デイリーブリーフィングを生成する。
---

# Bernstein Data Collection

## 使い方
- 「市場データ取得」→ 為替・株価の最新データを取得
- 「TDnet確認」→ 適時開示をチェック
- 「ニュース収集」→ カバレッジ7社のニュースを収集
- 「FR月次」→ ファーストリテイリングの月次データを取得
- 「ブリーフィング」→ デイリーブリーフィングを生成
- 「全部実行」→ 上記全てを実行

## スクリプト
...
```

### 嶋さんのHEARTBEAT.mdに追加する内容

```markdown
### Bernstein データ収集（毎日）

#### 平日 8:30 JST: ニュース収集
scripts/collect-news.sh を実行

#### 平日 9:00 JST: マーケットデータ
scripts/collect-market.sh を実行

#### 平日 17:00 JST: TDnet確認
scripts/monitor-tdnet.sh を実行

#### 平日 18:00 JST: デイリーブリーフィング
scripts/generate-briefing.sh を実行

#### 月次（各社開示タイミング）
- FR/ユニクロ: 毎月2-6日
- PPIH: 毎月11-16日
- セブン&アイ: 毎月5-10日
```

---

## 環境要件

### 嶋さんのマシンに必要なもの
- macOS or Linux
- Node.js v18+
- npm
- PM2 (`npm install -g pm2`)
- OpenClaw（Option Aの場合）

### APIキー（嶋さん側で用意）
- **Telegram Bot Token**: BotFatherで作成
- **xAI API Key**: https://console.x.ai/ で取得
- **FRED API Key**（Phase 2）: https://fred.stlouisfed.org/docs/api/api_key.html
- **e-Stat appId**（Phase 2）: https://www.e-stat.go.jp/api/

### honkoma側で管理するもの
- ソースコード（GitHub Private Repo）
- バージョン管理
- 新機能追加・バグ修正
- 嶋さんからのフィードバック反映

---

## セキュリティ

- `.env`はgitignoreに入れる（APIキーをリポジトリに含めない）
- 嶋さんのTelegramチャットIDは嶋さんの.envに設定
- 収集データは嶋さんのローカルに保存（クラウドに上げない）
- Bernsteinのコンプライアンス要件を確認（情報の取り扱い）

---

## 料金設計（honkoma → 嶋さん）

### 初期セットアップ
- Mac miniに環境構築: 含む（月額に込み）
- OpenClawインストール・設定: 含む
- 初回データ収集テスト: 含む

### 月額
- 保守・運用サポート: 月30万円（契約済み）
- API利用料: 実費 or 月額に含む

### API推定コスト（月額）
| API | 推定コスト |
|-----|----------|
| Yahoo Finance | 無料 |
| xAI x_search | ~$15-30/月（50-100クエリ/日） |
| Google News RSS | 無料 |
| FRED | 無料 |
| e-Stat | 無料 |
| **合計** | **~$15-30/月** |