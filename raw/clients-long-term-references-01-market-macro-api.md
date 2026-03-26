# 01_market_macro_api

---
Type: post
Date: 2026-03-26
Reading time: 9 min read
---

# Market/Macro データソース API調査レポート

**調査日**: 2026-03-14
**調査者**: AI Data Collection System
**目的**: Bernstein日本コンシューマーセクター向けMarket/Macroデータの自動収集API選定

---

## 1. 為替レート（7通貨ペア）

### 必要通貨ペア
USD/JPY, EUR/JPY, CNY/JPY, KRW/JPY, THB/JPY, AUD/JPY, IDR/JPY

---

### 1-1. Yahoo Finance Unofficial API ◎

**エンドポイント**: `https://query2.finance.yahoo.com/v8/finance/chart/{SYMBOL}?interval=1d&range=5d`

**認証**: 不要（User-Agent ヘッダー推奨）

**注意**: `query1.finance.yahoo.co.jp` はアクセス不可。`query2.finance.yahoo.com` を使用。

**対応ティッカー（全7ペア確認済み）**:
| 通貨ペア | ティッカー | テスト結果 |
|---------|-----------|-----------|
| USD/JPY | `USDJPY=X` → `JPY=X` | 159.72 ✅ |
| EUR/JPY | `EURJPY=X` | 182.361 ✅ |
| CNY/JPY | `CNYJPY=X` | 23.137 ✅ |
| KRW/JPY | `KRWJPY=X` | 0.1066 ✅ |
| THB/JPY | `THBJPY=X` | 4.9158 ✅ |
| AUD/JPY | `AUDJPY=X` | 111.503 ✅ |
| IDR/JPY | `IDRJPY=X` | 0.0094 ✅ |

**レスポンス例** (USD/JPY):
```json
{
  "chart": {
    "result": [{
      "meta": {
        "currency": "JPY",
        "symbol": "JPY=X",
        "regularMarketPrice": 159.72,
        "regularMarketTime": 1773465669
      },
      "timestamp": [1773014400, 1773100800, ...],
      "indicators": {
        "quote": [{
          "open": [158.384, 157.856, ...],
          "high": [158.894, 157.959, ...],
          "low": [158.003, 157.277, ...],
          "close": [158.427, 157.848, ...],
          "volume": [0, 0, ...]
        }],
        "adjclose": [{"adjclose": [158.427, 157.848, ...]}]
      }
    }]
  }
}
```

**レート制限**: 明示なし。ヘッダーに制限情報なし。経験的に2,000回/時間程度が安全。

**有効range**: `1d`, `5d`, `1mo`, `3mo`, `6mo`, `1y`, `2y`, `5y`, `10y`, `ytd`, `max`

**有効interval**: `1m`, `2m`, `5m`, `15m`, `30m`, `60m`, `90m`, `1h`, `1d`, `5d`, `1wk`, `1mo`, `3mo`

**評価**: ◎ 全通貨ペア対応、OHLC+出来高、ヒストリカルデータ豊富、無料

---

### 1-2. frankfurter.app ◎

**エンドポイント**:
- 最新: `https://api.frankfurter.app/latest?from=USD&to=JPY`
- ヒストリカル: `https://api.frankfurter.app/2026-03-01..2026-03-14?from=USD&to=JPY`
- 複数通貨: `https://api.frankfurter.app/latest?from=JPY&to=USD,EUR,CNY,KRW,THB,AUD,IDR`

**認証**: 不要

**データソース**: ECB（欧州中央銀行）公式レート

**対応通貨**: 30通貨（必要7通貨全て対応確認済み: USD, EUR, CNY, KRW, THB, AUD, IDR, JPY）

**レスポンス例** (最新レート):
```json
{
  "amount": 1.0,
  "base": "USD",
  "date": "2026-03-13",
  "rates": {"JPY": 159.33}
}
```

**レスポンス例** (ヒストリカル):
```json
{
  "amount": 1.0,
  "base": "USD",
  "start_date": "2026-02-27",
  "end_date": "2026-03-13",
  "rates": {
    "2026-02-27": {"JPY": 155.98},
    "2026-03-02": {"JPY": 157.45},
    ...
  }
}
```

**レスポンス例** (JPYベース複数通貨):
```json
{
  "amount": 1.0,
  "base": "JPY",
  "date": "2026-03-13",
  "rates": {
    "AUD": 0.00891, "CNY": 0.04328, "EUR": 0.00547,
    "IDR": 106.07, "KRW": 9.3622, "THB": 0.20209, "USD": 0.00628
  }
}
```

**レート制限**: 明示なし。Cache-Control: 900秒。オープンソース・無制限公開API。

**注意点**: 終値のみ（OHLC無し）、営業日のみ、ECBレート更新は毎日16:00 CET

**評価**: ◎ 安定・高信頼（ECB公式）、複数通貨一括取得可能、ヒストリカル日付範囲指定可

---

### 1-3. ExchangeRate-API (Open/Free tier) △

**エンドポイント**: `https://open.er-api.com/v6/latest/{BASE}`

**認証**: 不要（open版）

**レスポンス例**:
```json
{
  "result": "success",
  "base_code": "USD",
  "time_last_update_utc": "Sat, 14 Mar 2026 00:02:32 +0000",
  "rates": {
    "JPY": 159.537171,
    "EUR": 0.873601,
    "CNY": 6.908617,
    "KRW": 1496.539707,
    "THB": 32.275478,
    "AUD": 1.426588,
    "IDR": 16937.711287,
    ...（160通貨以上）
  }
}
```

**レート制限**: Free版は1日1,500リクエスト。有料版（$9/月〜）で無制限。

**注意点**: 最新レートのみ（ヒストリカル不可）、1日1回更新

**評価**: △ 最新レートのみ、ヒストリカル取得不可（有料版のみ）、バックアップ用

---

### 為替レート推奨構成

| 優先度 | API | 用途 |
|-------|-----|------|
| Primary | Yahoo Finance | リアルタイム + ヒストリカルOHLC |
| Secondary | frankfurter.app | ECB公式レート、日次クローズ |
| Fallback | ExchangeRate-API | 障害時のバックアップ |

---

## 2. 株価データ（カバレッジ7社）

### 2-1. Yahoo Finance Chart API ◎

**エンドポイント**: `https://query2.finance.yahoo.com/v8/finance/chart/{TICKER}?interval=1d&range=5d`

**全7社テスト結果（全て成功）**:
| 証券コード | ティッカー | 株価 (JPY) | 企業名 |
|-----------|-----------|-----------|--------|
| 9983 | `9983.T` | 65,000 | FAST RETAILING CO LTD |
| 7936 | `7936.T` | 4,460 | ASICS CORP |
| 7453 | `7453.T` | 3,757 | RYOHIN KEIKAKU CO |
| 7532 | `7532.T` | 1,010 | PAN PACIFIC INTL HLDGS CORP |
| 8267 | `8267.T` | 2,019 | AEON CO LTD |
| 3382 | `3382.T` | 2,041 | SEVEN & I HOLDINGS CO LTD |
| 3563 | `3563.T` | 9,640 | FOOD & LIFE COMPANIES LTD |

**取得可能データ**:
- OHLCV（始値・高値・安値・終値・出来高）
- 調整後終値（adjclose）
- 52週高値/安値
- 前日終値

**レスポンス例** (9983.T):
```json
{
  "chart": {
    "result": [{
      "meta": {
        "currency": "JPY",
        "symbol": "9983.T",
        "regularMarketPrice": 65000.0,
        "fiftyTwoWeekHigh": 69950.0,
        "fiftyTwoWeekLow": 41650.0,
        "regularMarketVolume": 1106600,
        "longName": "Fast Retailing Co., Ltd.",
        "shortName": "FAST RETAILING CO LTD"
      },
      "timestamp": [1773014400, ...],
      "indicators": {
        "quote": [{
          "open": [62900.0, 64020.0, ...],
          "high": [63900.0, 65190.0, ...],
          "low": [61750.0, 63440.0, ...],
          "close": [63260.0, 64250.0, ...],
          "volume": [1596000, 1196300, ...]
        }]
      }
    }]
  }
}
```

### バリュエーション指標（PER, PBR, 時価総額）

**v7/v10 quoteSummary エンドポイント**: 認証エラー（401 Unauthorized）
```
"User is unable to access this feature"
```

**v6 quote エンドポイント**: 404 Not Found

**結論**: Yahoo Finance unofficial APIではバリュエーション指標（PER/PBR/時価総額）の取得が**現在不可**。v7/v10は認証強化されている。

**代替案**:
1. 株価 × 発行済株式数（IR資料から）で時価総額を計算
2. EPS（決算データ）÷ 株価でPERを計算
3. BPS（決算データ）÷ 株価でPBRを計算

**評価**: ◎ 株価OHLCV取得は完璧。バリュエーション指標は自前計算が必要。

---

### 日経225指数

**ティッカー**: `^N225`
**テスト結果**: 53,819.61 ✅

---

## 3. 金利データ

### 3-1. 米国10年国債利回り

#### Yahoo Finance ◎

**ティッカー**: `^TNX`（10年）、`^IRX`（13週T-Bill）、`^TYX`（30年）
**テスト結果**:
- `^TNX`: 4.285% ✅（CBOE Interest Rate 10 Year T No）
- `^IRX`: 3.603% ✅（13 WEEK TREASURY BILL）
- `^TYX`: 4.908% ✅（Treasury Yield 30 Years）

**エンドポイント**: `https://query2.finance.yahoo.com/v8/finance/chart/^TNX?interval=1d&range=5d`

**評価**: ◎ 即座に取得可能、ヒストリカルも充実

#### FRED API △（要登録）

**エンドポイント**: `https://api.stlouisfed.org/fred/series/observations?series_id=DGS10&api_key={KEY}&file_type=json`

**認証**: API Key必須（無料登録制）
- 登録: https://fred.stlouisfed.org/docs/api/api_key.html
- `DEMO_KEY`は使用不可（32文字英数小文字のキーが必要）

**主要Series ID**:
| ID | データ |
|----|--------|
| DGS10 | 米国10年国債利回り |
| DGS2 | 米国2年国債利回り |
| FEDFUNDS | FFレート |
| T10Y2Y | 10年-2年スプレッド |

**レート制限**: 120リクエスト/分

**評価**: △ 高品質だがAPIキー登録必要。Yahoo Financeで十分カバー可能。補助データソースとして有用。

---

### 3-2. 日本10年国債利回り

#### 財務省CSV ◎

**URL**: `https://www.mof.go.jp/jgbs/reference/interest_rate/data/jgbcm_all.csv`

**フォーマット**: CSV（Shift-JIS エンコーディング）

**カラム構成**:
```
基準日, 1年, 2年, 3年, 4年, 5年, 6年, 7年, 8年, 9年, 10年, 15年, 20年, 25年, 30年, 40年
```

**最新データ例** (R8 = 令和8年 = 2026年):
```
R8.2.27, 1.023, 1.25, 1.335, 1.473, 1.594, 1.68, 1.776, 1.902, 2.019, 2.132, 2.636, 2.979, 3.286, 3.342, 3.44
```
→ 日本10年国債: **2.132%** (2026年2月27日時点)

**認証**: 不要

**更新頻度**: 毎営業日

**注意点**:
- Shift-JIS → UTF-8変換が必要
- 和暦表記（R8 = 令和8年 = 2026年）のパース必要
- 1974年（S49年）からの全ヒストリカルデータ含む
- ファイルサイズ: 約500KB〜（全期間分）

**評価**: ◎ 政府公式データ、無料、認証不要、全年限カバー

---

### 金利推奨構成

| データ | Primary | Secondary |
|--------|---------|-----------|
| 米国10年 | Yahoo Finance (`^TNX`) | FRED (DGS10) |
| 日本10年 | 財務省CSV | - |

---

## 4. コモディティ

### 4-1. コットン（綿花） ◎

**Yahoo Finance ティッカー**: `CT=F`（Cotton Futures）

**テスト結果**: 65.72 USX (USセント/ポンド) ✅

**レスポンス例**:
```json
{
  "meta": {
    "symbol": "CT=F",
    "currency": "USX",
    "exchangeName": "NYM",
    "regularMarketPrice": 65.72,
    "shortName": "Cotton Mar 26"
  }
}
```

**評価**: ◎ Yahoo Finance chart APIで即座に取得可能

---

### 4-2. サーモン（鮭） △

**直接的な先物ティッカーなし**。代替手段:

| ソース | ティッカー/URL | データ | 評価 |
|--------|---------------|--------|------|
| Yahoo Finance (MOWI) | `MOWI.OL` | Mowi ASA 株価 (221.0 NOK) | △ 代理指標 |
| Yahoo Finance (SalMar) | `SALM.OL` | SalMar 株価 (581.5 NOK) | △ 代理指標 |
| Yahoo Finance (Bakkafrost) | `BAKKA.OL` | Bakkafrost 株価 (448.2 NOK) | △ 代理指標 |
| Fish Pool ASA | fishpool.eu | サーモン先物公式取引所 | △ API不明 |
| Nasdaq Salmon Index | salmonprice.nasdaqomx.com | NASDAQサーモン価格指数 | △ 接続不可 |

**推奨**: MOWI.OL（世界最大のサーモン養殖企業）の株価をサーモン価格の代理指標として使用。F&LC（3563）の原価分析に活用。

**評価**: △ 直接的なサーモン価格APIなし。養殖企業株価で代替。

---

### 4-3. コメ先物 △

**Yahoo Finance ティッカー**: `ZR=F`（Rough Rice / CBOT）
- テスト結果: データ不安定（shortNameが "USD/ZAR" と表示されるなど問題あり）

**日本のコメ先物**:
- **大阪堂島取引所**: https://www.ode.or.jp/
  - 2021年に試験上場再開
  - 公開APIなし、Webスクレイピングが必要

**その他データソース**:
- 農林水産省「米の相対取引価格」: 月次PDF公開
- JAグループの出荷価格情報

**評価**: △ 米国ラフライスは取得可能だが日本コメ市場との直接的な連動性は低い。堂島取引所のデータ取得にはスクレイピングが必要。

---

### コモディティ推奨構成

| 品目 | Primary | 取得方法 | 信頼度 |
|------|---------|---------|--------|
| コットン | Yahoo Finance `CT=F` | API | ◎ |
| サーモン | Yahoo Finance `MOWI.OL` | API (代理) | △ |
| コメ | 大阪堂島取引所 | Web Scraping | △ |

---

## 5. 政府統計（e-Stat API）

### e-Stat API △（要登録）

**エンドポイント**: `https://api.e-stat.go.jp/rest/3.0/app/json/{METHOD}`

**認証**: appId必須（無料登録制）
- 登録: https://www.e-stat.go.jp/mypage/login
- テスト結果: `DEMO` IDでは認証失敗

**テスト結果**:
```json
{
  "GET_STATS_LIST": {
    "RESULT": {
      "STATUS": 100,
      "ERROR_MSG": "認証に失敗しました。アプリケーションIDを確認して下さい。"
    }
  }
}
```

**主要API メソッド**:
| メソッド | 機能 |
|---------|------|
| `getStatsList` | 統計表一覧取得 |
| `getStatsData` | 統計データ取得 |
| `getMetaInfo` | メタ情報取得 |

**利用可能な主要統計**:
| 統計名 | 更新頻度 | 用途 |
|--------|---------|------|
| 商業動態統計 | 月次 | 小売業売上動向 |
| 家計調査 | 月次 | 消費支出動向 |
| 消費者物価指数（CPI） | 月次 | インフレ率 |
| 鉱工業生産指数 | 月次 | 生産活動 |
| 景気動向指数 | 月次 | 先行・一致・遅行指標 |
| 労働力調査 | 月次 | 雇用・失業率 |

**レート制限**: 公式ドキュメントでは明示なし（一般的に常識的な範囲で使用）

**レスポンス形式**: JSON / XML / CSV

**評価**: △ 登録必須だが無料。日本政府統計の網羅的データにアクセス可能。セットアップ後は◎。

**必要アクション**: e-Stat appId登録が必要

---

## 6. JNTO 訪日外客数

### JNTO公式サイト △

**データ公開ページ**: https://www.jnto.go.jp/statistics/data/visitors-statistics/

**公開形式**:
- Excel (.xlsx): 437KB（確認済み、正常にダウンロード可能）
- PDF

**ダウンロードURL例**:
```
https://www.jnto.go.jp/statistics/data/_files/20260218_1615-5.xlsx
```
※ ファイル名は更新日付ベースで変動（`YYYYMMDD_HHMM-N.xlsx`形式）

**提供データ**:
- 国籍別・月別訪日外客数（2003年〜2026年）
- 国籍別・目的別訪日外客数（2004年〜2024年）
- 年次推移（1964年〜）

**統計ポータル**: https://statistics.jnto.go.jp/
- Tableau、Excel、CSV、PDFでの閲覧・ダウンロード可能
- 利用申請フォーム経由（個人利用は申請のみで可能）

**APIの有無**: **なし**（REST API非提供）

**更新頻度**: 月次（毎月中旬に前月分を発表）

**自動取得方法**:
1. JNTOページをスクレイピングしてExcelファイルURLを取得
2. Excelファイルをダウンロード・パース
3. または statistics.jnto.go.jp からCSVダウンロード

**評価**: △ API無し、Excelスクレイピングが必要。データ自体は高品質・公式。

---

## 総合評価サマリー

### データソース × 取得難易度マトリクス

| カテゴリ | データ | ソース | 認証 | 評価 | 自動化難易度 |
|---------|--------|--------|------|------|-------------|
| 為替 | 7通貨ペア | Yahoo Finance | 不要 | ◎ | 低 |
| 為替 | 7通貨ペア | frankfurter.app | 不要 | ◎ | 低 |
| 為替 | 7通貨ペア | ExchangeRate-API | 不要 | △ | 低 |
| 株価 | 7社OHLCV | Yahoo Finance | 不要 | ◎ | 低 |
| 株価 | PER/PBR/時価総額 | Yahoo Finance | 不可 | ✗ | - |
| 金利 | 米国10年 | Yahoo Finance `^TNX` | 不要 | ◎ | 低 |
| 金利 | 米国10年 | FRED API | 要登録 | △ | 中 |
| 金利 | 日本10年 | 財務省CSV | 不要 | ◎ | 低 |
| コモディティ | コットン | Yahoo Finance `CT=F` | 不要 | ◎ | 低 |
| コモディティ | サーモン | Yahoo Finance `MOWI.OL` | 不要 | △ | 低 |
| コモディティ | コメ先物 | 堂島取引所 | - | △ | 高 |
| 政府統計 | 各種 | e-Stat API | 要登録 | △ | 中 |
| 訪日外客 | JNTO月次 | JNTO Excel | 不要 | △ | 中 |

### 即座に自動化可能（認証不要）
1. ✅ 為替レート 7通貨ペア（Yahoo Finance + frankfurter.app）
2. ✅ 株価OHLCV 7社（Yahoo Finance）
3. ✅ 米国金利（Yahoo Finance `^TNX`）
4. ✅ 日本国債利回り（財務省CSV）
5. ✅ コットン先物（Yahoo Finance `CT=F`）
6. ✅ 日経225（Yahoo Finance `^N225`）

### 登録後に自動化可能
7. 🔑 e-Stat API → appId登録必要
8. 🔑 FRED API → APIキー登録必要

### スクレイピング/手動取得が必要
9. 🔧 JNTO訪日外客数 → Excelスクレイピング
10. 🔧 コメ先物 → 堂島取引所スクレイピング
11. 🔧 バリュエーション指標 → 決算データから自前計算

---

## 推奨実装順序

### Phase 1: 即座実装（認証不要）
```javascript
// 全て curl/fetch で即座に取得可能
const APIs = {
  fx: 'https://query2.finance.yahoo.com/v8/finance/chart/{PAIR}=X?interval=1d&range=5d',
  fx_backup: 'https://api.frankfurter.app/latest?from=JPY&to=USD,EUR,CNY,KRW,THB,AUD,IDR',
  stock: 'https://query2.finance.yahoo.com/v8/finance/chart/{TICKER}.T?interval=1d&range=5d',
  us_bond: 'https://query2.finance.yahoo.com/v8/finance/chart/^TNX?interval=1d&range=5d',
  jp_bond: 'https://www.mof.go.jp/jgbs/reference/interest_rate/data/jgbcm_all.csv',
  cotton: 'https://query2.finance.yahoo.com/v8/finance/chart/CT=F?interval=1d&range=5d',
  nikkei: 'https://query2.finance.yahoo.com/v8/finance/chart/^N225?interval=1d&range=5d',
};
```

### Phase 2: 登録後実装
- e-Stat API appId取得 → 商業動態統計、CPI等
- FRED APIキー取得 → 米国マクロ指標の拡充

### Phase 3: スクレイピング実装
- JNTO Excelダウンロード・パーサー
- 堂島取引所コメ先物（優先度低）
- バリュエーション指標の自前計算ロジック

---

## 補足: curlテストコマンド集

```bash
# 為替（Yahoo Finance）
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/USDJPY=X?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"

# 為替（frankfurter.app）
curl -s "https://api.frankfurter.app/latest?from=JPY&to=USD,EUR,CNY,KRW,THB,AUD,IDR"

# 為替（ExchangeRate-API）
curl -s "https://open.er-api.com/v6/latest/JPY"

# 株価
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/9983.T?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"

# 米国10年国債
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/^TNX?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"

# 日本国債
curl -s "https://www.mof.go.jp/jgbs/reference/interest_rate/data/jgbcm_all.csv" | tail -5

# コットン先物
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/CT=F?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"

# サーモン代理（Mowi株価）
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/MOWI.OL?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"

# 日経225
curl -s "https://query2.finance.yahoo.com/v8/finance/chart/^N225?interval=1d&range=5d" -H "User-Agent: Mozilla/5.0"
```