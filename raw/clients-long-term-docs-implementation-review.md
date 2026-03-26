# implementation_review

---
Type: post
Date: 2026-03-26
Reading time: 5 min read
---

# 実装レビューレポート - Bernstein JP Consumer Data Collection System

**レポート作成日**: 2026-03-21  
**調査担当**: Claude Code (honkoma)  
**対象**: ~/projects/shima/analyst-automation/

---

## 1. 各エージェントの実装状況

### 実装済みエージェント（7ファイル）

| エージェント | ファイル | 機能 | 状態 |
|---|---|---|---|
| market-macro | `src/agents/market-macro.js` | 為替・株価・指数・商品取得 | ✅ 実装済み |
| tdnet-monitor | `src/agents/tdnet-monitor.js` | TDnet適時開示監視 | ✅ 実装済み |
| news-collector | `src/agents/news-collector.js` | Google News RSS + xAI x_search | ✅ 実装済み |
| briefing-generator | `src/agents/briefing-generator.js` | デイリーブリーフィング生成 | ✅ 実装済み |
| fr-agent | `src/agents/fr-agent.js` | FR月次データ（Webスクレイピング） | ✅ 実装済み |
| ppih-agent | `src/agents/ppih-agent.js` | PPIH月次データ（Webスクレイピング） | ✅ 実装済み |
| seven-agent | `src/agents/seven-agent.js` | セブン&アイ月次データ（Excel解析） | ✅ 実装済み |

### ⚠️ 未実装エージェント（月次agent 4社分）

CLAUDE.mdの仕様では7社の`hasMonthly: true`があるが、月次agentが存在しない：

| 企業 | コード | hasMonthly | agent |
|---|---|---|---|
| 良品計画(MUJI) | 7453 | true | ❌ **未作成** |
| イオン(AEON) | 8267 | true | ❌ **未作成** |
| F&LC | 3563 | true | ❌ **未作成** |
| アシックス | 7936 | false | 月次不要（設計通り） |

---

## 2. エラーハンドリング評価

### ✅ 良い点
- 全エージェントが `try/catch` でエラー捕捉済み
- エラー発生時もTelegram通知でアラート送信 (`sendTelegramAlert`)
- 処理を止めず、エラー情報をresultsに記録してから継続
- `market-macro.js` はFX/株価アラートの2段階閾値（warn/critical）を実装済み

### ⚠️ 懸念点
- **fr-agent / ppih-agent / seven-agent** にretryロジックが存在しない  
  （一時的なネットワーク障害でエラーになってもそのまま終了）
- **seven-agent** のExcel解析は最初の1ファイルしか処理しない  
  (`excelLinks[0]` のみ。複数月分のリンクがある場合に見逃す可能性)
- briefing-generatorでエラー時の部分的データ生成（データが0件でもブリーフィングが生成・送信される）

---

## 3. Rate Limit設定

### `src/config.js` の設定

```javascript
export const RATE_LIMITS = {
  yahooFinance: 2000,  // ms between requests
  xai: 1000,
  tdnet: 5000,
  companyIR: 3000,
};
```

### 各エージェントの適用状況

| エージェント | Rate Limit適用 | 詳細 |
|---|---|---|
| market-macro | ⚠️ **未適用** | `RATE_LIMITS.yahooFinance`が`config.js`にあるが、実コードで`sleep()`呼び出しなし |
| tdnet-monitor | ✅ 適用済み | `await sleep(RATE_LIMITS.tdnet)` (5000ms) |
| news-collector | ✅ 適用済み | `await sleep(1000)` (Google RSS), `await sleep(RATE_LIMITS.xai)` |
| fr-agent | ❌ **未設定** | 単一リクエストなので実害は少ないが、設定なし |
| ppih-agent | ❌ **未設定** | 同上 |
| seven-agent | ❌ **未設定** | Excelダウンロードに設定なし |

**重要**: market-macroは7社株価 + 7通貨ペア + 指数 + 商品 = 約20回Yahoo Financeにリクエストするが、Rate Limitなし。Yahoo Financeへのbanリスクあり。

---

## 4. データ保存の冪等性

### ✅ market-macroは冪等設計

`saveMonthlyData()` 関数が実装されており、月次JSONファイルの `records[date]` キーで管理。同日2回実行すると上書きされる（重複しない）。

```javascript
// storage.js - saveMonthlyData
existing.records[date] = record; // 上書き = 冪等
```

### ✅ その他エージェントも冪等

- `tdnet-monitor`: `news_archive/tdnet/${dateFormatted}.json` に保存（上書き）
- `news-collector`: `news_archive/daily/${dateStr}.json` に保存（上書き）
- `fr-agent`: `coverage/9983_FR/monthly/${dateStr}.json` に保存（上書き）
- `ppih-agent`: `coverage/7532_PPIH/monthly/${dateStr}.json` に保存（上書き）
- `seven-agent`: `coverage/3382_SevenI/monthly/${today()}.json` に保存（上書き）

**冪等性OK**: 同日2回実行しても重複データは作られない。

---

## 5. PM2設定の確認

### `ecosystem.config.js` のcron設定

| PM2 app name | cron_restart | JSTでの実行時刻 | 正確性 |
|---|---|---|---|
| bjc-market-daily | `0 9 * * 1-5` | 平日 9:00 JST | ✅ 正確 |
| bjc-tdnet-daily | `0 17 * * 1-5` | 平日 17:00 JST | ✅ 正確 |
| bjc-news-daily | `30 8 * * 1-5` | 平日 8:30 JST | ✅ 正確 |
| bjc-briefing-daily | `0 18 * * 1-5` | 平日 18:00 JST | ✅ 正確 |
| bjc-monthly-fr | `0 10 2-6 * *` | 毎月2-6日 10:00 | ✅ 正確 |
| bjc-monthly-ppih | `0 10 11-16 * *` | 毎月11-16日 10:00 | ✅ 正確 |
| bjc-monthly-seven | `0 10 5-10 * *` | 毎月5-10日 10:00 | ✅ 正確 |

**注意**: PM2のcron_restartはホストのタイムゾーン依存。Mac miniのタイムゾーンがJSTに設定されていること前提。

### ⚠️ 月次agentのカバレッジギャップ

PM2に登録されているのは3社分のみ（fr, ppih, seven）。  
MUJI/AEON/F&LCの月次agentが未実装なため、PM2の登録も当然なし。

---

## 6. 環境変数の確認

### `.env.example` の内容

```
TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id
XAI_API_KEY=your_xai_api_key
DATA_DIR=./data/Bernstein_JP_Consumer
FX_ASSUMED_USDJPY=150
FX_ASSUMED_EURJPY=165
FX_ALERT_THRESHOLD_WARN=0.03
FX_ALERT_THRESHOLD_CRITICAL=0.05
STOCK_ALERT_THRESHOLD=0.05
```

### 評価

| 変数 | 必須 | .env.exampleに記載 | 評価 |
|---|---|---|---|
| TELEGRAM_BOT_TOKEN | ✅ | ✅ | OK |
| TELEGRAM_CHAT_ID | ✅ | ✅ | OK |
| XAI_API_KEY | ✅ | ✅ | OK |
| DATA_DIR | ✅ | ✅ | OK |
| FX_ASSUMED_USDJPY | ✅ | ✅ | OK |
| FX_ASSUMED_EURJPY | ✅ | ✅ | OK |
| FX_ALERT_THRESHOLD_WARN | オプション | ✅ | OK |
| FX_ALERT_THRESHOLD_CRITICAL | オプション | ✅ | OK |
| STOCK_ALERT_THRESHOLD | オプション | ✅ | OK |
| NODE_ENV | PM2内で設定 | ❌ 記載なし | 低リスク |

**結論**: 必須変数は全て揃っている。問題なし。

---

## 7. 改善すべき点リスト

### 🔴 高優先度（移植前に対応すべき）

1. **market-macroのRate Limit未設定**  
   Yahoo FinanceへのRLなしリクエストはban/ブロックリスク。  
   `sleep(RATE_LIMITS.yahooFinance)` を各リクエスト後に追加が必要。

2. **未実装4社の月次agent**  
   MUJI(7453), AEON(8267), F&LC(3563)の月次agentが未作成。  
   CLAUDE.mdの仕様通りに動かすには3つ追加実装が必要。

3. **PM2のタイムゾーン設定**  
   `ecosystem.config.js` にタイムゾーン設定がない。  
   クライアントMac miniでは `TZ=Asia/Tokyo` を環境変数に明示すべき。

### 🟡 中優先度（運用安定性向上）

4. **retryロジックの不在**  
   全エージェントに1回限りのリクエスト。一時的なネットワーク障害で失敗しても再試行なし。  
   指数バックオフでのretry (max 3回) 推奨。

5. **briefing-generatorのデータ不足チェック**  
   当日のmarket/news/tdnetデータが揃っていない場合でもブリーフィングを生成・送信。  
   「データなし」のブリーフィングが嶋さんに届く場合がある。

6. **seven-agentの複数Excelファイル未処理**  
   `excelLinks[0]` のみ処理。最新月のみが対象でOKかの確認が必要。

### 🟢 低優先度（将来対応）

7. **アシックス(ASICS)の月次データなし**  
   `hasMonthly: false` として設計されているが、アシックスはIRページで月次データを公開している可能性あり。確認推奨。

8. **xAI x_searchのカバレッジ**  
   現状は上位3社（FR, ASICS, MUJI）のみ。コスト制御のためだが、嶋さんの関心度に応じて拡張を検討。

9. **briefing送信先の一本化**  
   現状はTelegramのみ。将来的にメール/Slack対応が必要な場合は要設計。

---

## 8. クライアントMac miniへの移植時チェックリスト

```
[ ] 1. Node.js 18以上のインストール確認
[ ] 2. npm install 実行
[ ] 3. .envファイルの作成（3つの必須変数を設定）
[ ] 4. PM2のグローバルインストール: npm install -g pm2
[ ] 5. タイムゾーン確認: systemsetup -gettimezone (Asia/Tokyoであること)
[ ] 6. pm2 start ecosystem.config.js
[ ] 7. pm2 save && pm2 startup (再起動時自動起動設定)
[ ] 8. 動作確認: node src/index.js market
```

---

## 9. 実装サマリー

| 項目 | 評価 |
|---|---|
| デイリーデータ収集 | ✅ 完全実装 |
| 月次データ収集 | ⚠️ 3社/7社（4社未実装） |
| エラーハンドリング | ✅ 基本は網羅、retry未実装 |
| Rate Limit | ⚠️ tdnet/newsはOK、market-macroが未設定 |
| データの冪等性 | ✅ 全エージェントで確保済み |
| PM2 cron設定 | ✅ JST正確、タイムゾーン明示設定が必要 |
| 環境変数 | ✅ 必須変数は揃っている |
| 移植準備 | ⚠️ 上記チェックリスト要確認 |