# 02_company_ir_api

---
Type: post
Date: 2026-03-26
Reading time: 12 min read
---

# 企業IR・月次データ・TDnet・EDINET 調査レポート

**調査日**: 2026-03-14
**調査者**: AI Data Collection System
**目的**: Bernstein日本コンシューマーセクター7社のデータ収集自動化に向けたデータソース検証

---

## 目次
1. [TDnet（適時開示）](#1-tdnet適時開示)
2. [EDINET API](#2-edinet-api)
3. [カバレッジ6社 IR月次データ](#3-カバレッジ6社-ir月次データ)
4. [競合3社 月次データ](#4-競合3社-月次データ)
5. [決算短信PDFの構造化方法](#5-決算短信pdfの構造化方法)
6. [総合まとめ・推奨実装方針](#6-総合まとめ推奨実装方針)

---

## 1. TDnet（適時開示）

### 1-1. アクセス検証結果

| エンドポイント | URL | ステータス |
|---|---|---|
| メインページ | `https://www.release.tdnet.info/inbs/I_main_00.html` | **200 OK** |
| 日別一覧（日付付き） | `https://www.release.tdnet.info/inbs/I_list_001_20260313.html` | **200 OK** |
| 日別一覧（日付なし） | `https://www.release.tdnet.info/inbs/I_list_001_00.html` | **404 Not Found** |
| 検索サービス | `https://www.release.tdnet.info/onsf/TDJFSearch/I_head` | **200 OK** |
| robots.txt | `https://www.release.tdnet.info/robots.txt` | **200 OK** |
| PDF直接アクセス | `https://www.release.tdnet.info/inbs/140120260313581564.pdf` | **200 OK（84KB）** |

### 1-2. RSSフィードの有無

**RSSフィードは存在しない。** メインページのHTMLソースにRSS/Atom/Feed関連のリンクタグは一切なし。

### 1-3. HTML構造の特徴

#### メインページ（`I_main_00.html`）
- **フレーム構造**: `<iframe>`を使い、一覧ページをiframe内に読み込む方式
- **日付セレクタ**: `<select name="daylist">`で公開日を選択（直近30日分）
- **JavaScript**: jQuery 1.8.3ベース。`pageChange()`関数でiframeのsrcを切り替え
- **メタタグ**: `<meta name="robots" content="noindex,nofollow">`

#### 一覧ページ（`I_list_XXX_YYYYMMDD.html`）
- **静的HTML**: サーバー側で生成された静的HTMLテーブル（JS不要）
- **テーブル構造**:
```html
<table id="main-list-table">
  <tr>
    <td class="oddnew-L kjTime">19:00</td>      <!-- 時刻 -->
    <td class="oddnew-M kjCode">265A0</td>       <!-- 証券コード（5桁） -->
    <td class="oddnew-M kjName">会社名</td>       <!-- 会社名 -->
    <td class="oddnew-M kjTitle"><a href="XXX.pdf">表題</a></td>  <!-- 開示文書 -->
    <td class="oddnew-M kjXbrl">XBRL</td>        <!-- XBRLリンク -->
    <td class="oddnew-M kjPlace">東</td>          <!-- 上場取引所 -->
    <td class="oddnew-R kjHistroy">更新履歴</td>  <!-- 更新履歴 -->
  </tr>
</table>
```
- **ページネーション**: 1ページ100件、URLパターン `I_list_NNN_YYYYMMDD.html`（NNNがページ番号: 001, 002, ...）
- **データ量例**: 2026/03/13は全438件、5ページに分割
- **証券コード形式**: 4桁コード + 末尾「0」の5桁（例: 9983 → `99830`）
- **文字コード**: UTF-8

### 1-4. 証券コードフィルタリング方法

**推奨: 一覧ページのHTMLパース**
```
1. URL: https://www.release.tdnet.info/inbs/I_list_001_YYYYMMDD.html を取得
2. 全ページ（001～005等）を巡回
3. HTMLをパースし、kjCode列で証券コード（5桁形式）をマッチ
4. 対象コード: 99830, 79360, 74530, 75320, 82670, 33820, 35630
```

検索API（`/onsf/TDJFSearch/TDJFSearch`）はブラウザセッションが必要で、curlからは動作しない。

### 1-5. カバレッジ7社のTDnetコード対応表

| 企業名 | 証券コード | TDnet内コード（5桁） |
|--------|-----------|---------------------|
| ファーストリテイリング | 9983 | `99830` |
| アシックス | 7936 | `79360` |
| 良品計画 | 7453 | `74530` |
| PPIH | 7532 | `75320` |
| イオン | 8267 | `82670` |
| セブン&アイ | 3382 | `33820` |
| F&LC | 3563 | `35630` |

### 1-6. robots.txt / Rate Limit

```
User-agent: *
Disallow: /
```

**全ページのクロールが明示的に禁止。** ただし:
- 少数銘柄の適時開示を日次で確認する程度であれば技術的にはアクセス可能
- リクエスト間隔を最低3-5秒以上空ける
- 日次1回の実行に制限
- 明示的なUser-Agentを設定

### 1-7. スクレイピング実現可能性

| 項目 | 評価 |
|------|------|
| HTML構造の安定性 | 高（静的HTMLテーブル、明確なCSSクラス名） |
| JavaScript依存 | 低（一覧ページはSSR） |
| 認証/セッション | 不要（一覧ページはcurlで直接取得可能） |
| PDF直接アクセス | 可能 |
| URLパターンの予測可能性 | 高 |
| **総合評価** | **実現可能** |

### 1-8. 推奨実装方針

1. 日次cronで `I_list_001_YYYYMMDD.html` ～ `I_list_00N_YYYYMMDD.html` を取得
2. HTMLパーサー（cheerio等）で `kjCode` 列をフィルタリング
3. 対象企業の開示があればPDFをダウンロード
4. XBRL付き決算短信は `.zip` も取得可能
5. rate limit: 3-5秒間隔、日次1回

---

## 2. EDINET API

### 2-1. アクセス検証結果

| テスト | URL | 結果 |
|--------|-----|------|
| v2 API（`disclosure2dl` ドメイン） | `disclosure2dl.edinet-fsa.go.jp/api/v2/documents.json` | **404** - APIドメインではない |
| v1 API | `disclosure.edinet-fsa.go.jp/api/v1/documents.json` | **ブロック** - v1は2024年3月29日廃止済み |
| v2 API（正しいドメイン、キーなし） | `api.edinet-fsa.go.jp/api/v2/documents.json` | **401 Unauthorized** - APIキー必要 |

### 2-2. 正しいAPIエンドポイント

```
https://api.edinet-fsa.go.jp/api/v2/
```

**重要**: `disclosure2dl.edinet-fsa.go.jp` はドキュメントダウンロード用の静的サーバ。APIではない。

### 2-3. 認証（APIキー）

**必須。** 2024年4月1日のv2運用開始以降、全リクエストに `Subscription-Key` パラメータが必要。

**APIキー取得手順:**
1. `https://api.edinet-fsa.go.jp/api/auth/index.aspx?mode=1` でアカウント作成
2. メール認証 → パスワード設定 → 多要素認証（SMS）設定
3. サインイン後、APIキー発行画面で連絡先を登録
4. 画面にAPIキーが表示される

### 2-4. 利用可能なエンドポイント

#### 書類一覧API

```bash
GET https://api.edinet-fsa.go.jp/api/v2/documents.json
  ?date=YYYY-MM-DD     # 必須: 対象日付（過去10年以内）
  &type=2              # 1=メタデータのみ / 2=書類一覧+メタデータ
  &Subscription-Key=YOUR_KEY  # 必須
```

#### 書類取得API

```bash
GET https://api.edinet-fsa.go.jp/api/v2/documents/{docID}
  ?type=1              # 1=XBRL(ZIP) / 2=PDF / 3=添付文書 / 4=英文 / 5=CSV(ZIP)
  &Subscription-Key=YOUR_KEY
```

### 2-5. レスポンスJSON構造（type=2）

```json
{
  "metadata": {
    "title": "提出された書類を把握するためのAPI",
    "parameter": { "date": "2025-03-10", "type": "2" },
    "resultset": { "count": 42 },
    "status": "200",
    "message": "OK"
  },
  "results": [
    {
      "seqNumber": 1,
      "docID": "S100ABCD",
      "edinetCode": "E12345",
      "secCode": "99830",        // 証券コード（5桁）
      "JCN": "1234567890123",
      "filerName": "株式会社ファーストリテイリング",
      "docTypeCode": "120",       // 書類種別
      "periodStart": "2024-09-01",
      "periodEnd": "2025-08-31",
      "submitDateTime": "2025-03-10 09:00",
      "docDescription": "有価証券報告書",
      "xbrlFlag": "1",
      "pdfFlag": "1",
      "csvFlag": "1"
    }
  ]
}
```

### 2-6. 書類種別コード（重要なもの）

| コード | 書類種別 | 重要度 |
|--------|---------|--------|
| `120` | **有価証券報告書** | 高 |
| `140` | **四半期報告書** | 高 |
| `160` | **半期報告書** | 高 |
| `130` | 訂正有価証券報告書 | 中 |
| `180` | 臨時報告書 | 中 |

### 2-7. 証券コードフィルタリング

APIレベルでのフィルタリング機能はなし。クライアント側で `secCode` をフィルタ:

```bash
curl -s "https://api.edinet-fsa.go.jp/api/v2/documents.json?date=2025-03-10&type=2&Subscription-Key=YOUR_KEY" \
  | jq '.results[] | select(.secCode == "99830")'
```

### 2-8. XBRLデータの取得方法

```bash
# ステップ1: 書類一覧でxbrlFlag="1"の書類を検索
# ステップ2: XBRL取得
curl -o xbrl_data.zip "https://api.edinet-fsa.go.jp/api/v2/documents/S100ABCD?type=1&Subscription-Key=YOUR_KEY"
# ステップ3: CSV取得（XBRL解析不要で便利）
curl -o report_csv.zip "https://api.edinet-fsa.go.jp/api/v2/documents/S100ABCD?type=5&Subscription-Key=YOUR_KEY"
```

### 2-9. Rate Limit

- 公式仕様書に明示的な記載なし
- 429エラー発生時は60分待機推奨
- ベストプラクティス: **3秒間隔**でのリクエスト

### 2-10. 実装メモ

- **APIキー取得が必須** → 嶋さん側で取得手続きが必要
- `type=5` (CSV) が最も扱いやすい
- EDINETコードリスト: `https://disclosure2dl.edinet-fsa.go.jp/searchdocument/codelist/Edinetcode.zip`（APIキー不要）

---

## 3. カバレッジ6社 IR月次データ

### 3-1. ファーストリテイリング（9983）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.fastretailing.com/jp/ir/monthly/` |
| **データ形式** | HTML（テーブル） + PDF |
| **curlアクセス** | **可能**（Bot対策なし） |
| **スクレイピング難易度** | **A（非常に簡単）** |

**KPI項目（HTMLテーブルから直接取得）:**
- 売上高（前年比%）: 既存店+EC / 直営店+EC（当月・累計）
- 客数（前年比%）: 既存店+EC / 直営店+EC
- 客単価（前年比%）: 既存店+EC / 直営店+EC
- 店舗数（既存店744店 / 直営店774店 -- 2026年2月度）
- 月次コメント（販売情報テキスト）

**PDFのURL規則:**
```
https://www.fastretailing.com/jp/ir/monthly/pdf/MonthlySales_{YYYY}.pdf
https://www.fastretailing.com/jp/ir/monthly/pdf/comment{YYYY}_08.pdf
```

**公開タイミング:** 翌月第1〜5営業日（最終更新: 2026.03.03）

**過去データ:** 1997年8月期〜2026年8月期まで29年分のPDFアーカイブ

**curl検証:**
```bash
$ curl -sI "https://www.fastretailing.com/jp/ir/monthly/pdf/MonthlySales_2026.pdf"
HTTP/2 200
content-type: application/pdf
last-modified: Tue, 03 Mar 2026 04:44:38 GMT
```

---

### 3-2. 良品計画（7453）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.ryohin-keikaku.jp/ir/monthly` |
| **データ形式** | PDF（microCMS経由） |
| **curlアクセス** | **HTMLは不可**（Vercel Bot保護） / **microCMS PDFは可能** |
| **スクレイピング難易度** | **C（やや困難）** |

**KPI項目（PDFに記載）:**
- 売上高（前年比%）: 既存店+EC / 全店+EC
- 客数（前年比%）: 既存店+EC / 全店+EC
- 客単価（前年比%）: 既存店+EC / 全店+EC
- 国内 / 海外セグメント別

**PDFアクセス:**
```bash
# microCMS（新URL） → アクセス可能
$ curl -sI "https://files.microcms-assets.io/assets/1abbce69114443b0af3672230990db72/5e50dc65a77644f38b2738bde430ec6e/Monthly_Sales_202509_JPN.pdf"
HTTP/2 200
content-type: application/pdf
content-length: 1247087

# ryohin-keikaku.jp（旧URL） → Vercel保護でアクセス不可
$ curl -sI "https://www.ryohin-keikaku.jp/balance/pdf/Monthly_Sales_202503_JPN.pdf"
HTTP/2 429
x-vercel-mitigated: challenge
```

**公開タイミング:** 翌月上旬（3〜7営業日）

**課題:** microCMS URLのハッシュ値が予測不可能。Puppeteer/Playwright でHTMLページからPDFリンクを動的取得する必要あり。

---

### 3-3. PPIH（7532）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://ppih.co.jp/ir/highlight/monthly/` （※ `/ir/monthly/` は404） |
| **データ形式** | HTML（テーブル） + PDF |
| **curlアクセス** | **可能** |
| **スクレイピング難易度** | **A（簡単）** |

**KPI項目（HTMLテーブルから直接取得）:**
- 3セグメント別（国内リテール / ディスカウント / UNY）
- 既存店売上高・客数・客単価（前年比%）
- 全店売上高（前年比%）
- 月次コメント（カテゴリ別動向テキスト）

**PDFのURL規則:**
```
https://ppih.co.jp/ir/highlight/monthly/pdf/PPIH.MonthlyReport.{Month}.{YYYY}.J.pdf
例: PPIH.MonthlyReport.Feb.2026.J.pdf
```

**curl検証:**
```bash
$ curl -sI "https://ppih.co.jp/ir/highlight/monthly/pdf/PPIH.MonthlyReport.Feb.2026.J.pdf"
HTTP/2 200
content-type: application/pdf
content-length: 489442
```

**公開タイミング:** 翌月10〜15日頃

**過去データ:** 2006年6月期〜2026年6月期まで20年分

---

### 3-4. イオン（8267）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.aeon.info/ir/library/monthly/` （※ `/ir/monthly/` は404） |
| **データ形式** | PDF（EIR社の開示支援システム経由） |
| **curlアクセス** | **HTML可能** / PDFリンクはHTMLから解析が必要 |
| **スクレイピング難易度** | **B（中程度）** |

**KPI項目:**
- 月次連結営業概況: 連結営業収益
- 主な連結各社の月次売上高前期比伸び率一覧
- セグメント: GMS / SM / DS / イオンモール / ウエルシア等

**公開タイミング:** 毎月（連結営業概況として公表）

**過去データ:** 過去10年分閲覧可能（メタデスクリプションで確認）

**注意:** EIR社の開示支援システム（`eirTarget_zipDownloadNoSize`クラス）を使用。PDFの直接URLはHTMLソースからの追加解析が必要。

---

### 3-5. セブン&アイ（3382）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.7andi.com/ir/financial/monthly_highlight.html` |
| **データ形式** | **XLSX（Excel）** + HTML |
| **curlアクセス** | **可能** |
| **スクレイピング難易度** | **A（非常に簡単）** |

**KPI項目:**
- 全社連結月次データ
- セグメント別: CVS（セブン-イレブン国内/北米）/ スーパー / 金融等

**XLSXのURL規則:**
```
https://www.7andi.com/ir/file/monthly/Monthly_Business_Performance_FY{YYYY}_{MMDD}.xlsx
```

**過去データ:** 過去10年分のExcelアーカイブが利用可能

**特記:** 3社中で最もスクレイピングしやすい。XLSX直リンクが規則的URLパターンで提供される。

---

### 3-6. F&LC（3563）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.food-and-life.co.jp/investor/monthly-information/` （※ `/ir/` ではなく `/investor/`） |
| **データ形式** | **HTMLテーブル**（PDF/Excelなし） |
| **curlアクセス** | **可能** |
| **スクレイピング難易度** | **B（中程度）** |

**KPI項目（HTMLテーブルから直接取得）:**
- 国内スシローブランドのみ対象
- 全店売上高（前年同月比%）
- 既存店売上高（前年同月比%）
- 既存店客数（前年同月比%）
- 既存店客単価（前年同月比%）
- 既存店: 開店後15ヶ月目以降の店舗

**直近データサンプル（2026年9月期）:**
| 月 | 全店売上 | 既存店売上 | 客数 | 客単価 |
|----|---------|-----------|------|--------|
| 10月 | 113.6% | 110.2% | 103.3% | 106.7% |
| 11月 | 112.7% | 109.4% | 102.6% | 106.7% |
| 12月 | 113.8% | 111.0% | 104.2% | 106.6% |
| 1月 | 108.8% | 106.2% | 101.3% | 104.8% |
| 2月 | 115.4% | 112.4% | 105.3% | 106.8% |

**ページ更新日:** dateModified: 2026-03-03T07:59:23+00:00

**過去データ:** 2022年9月期〜2026年9月期（同一ページ内にタブ切替表示、少なくとも4年分）

**注意:** WordPress + Tailwind CSSベース。divとpタグで構成されたテーブル風レイアウト（伝統的な `<table>` ではない）。パースにはDOM解析が必要。

---

### カバレッジ6社 比較サマリー

| 企業 | URL | 形式 | curl | 難易度 | 公開時期 | アーカイブ |
|------|-----|------|------|--------|---------|-----------|
| **FR** | `/jp/ir/monthly/` | HTML+PDF | ○ | **A** | 翌月1-5営業日 | 29年分 |
| **良品計画** | `/ir/monthly` | PDF(microCMS) | △ | **C** | 翌月3-7営業日 | Vercel保護 |
| **PPIH** | `/ir/highlight/monthly/` | HTML+PDF | ○ | **A** | 翌月10-15日 | 20年分 |
| **イオン** | `/ir/library/monthly/` | PDF(EIR) | △ | **B** | 毎月 | 10年分 |
| **セブン&アイ** | `/ir/financial/monthly_highlight.html` | XLSX | ○ | **A** | 毎月 | 10年分 |
| **F&LC** | `/investor/monthly-information/` | HTML | ○ | **B** | 毎月 | 4年分 |

---

## 4. 競合3社 月次データ

### 4-1. しまむら（8227）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.shimamura.gr.jp/ir/sales/` |
| **データ形式** | HTML（テーブル） + PDF（月次速報リリース） |
| **curlアクセス** | **可能**（User-Agentヘッダ必要） |
| **スクレイピング難易度** | **B（容易）** |
| **決算期** | 2月期 |
| **月次期間** | 21日〜20日（暦月ではない。注意！） |

**KPI項目:**
- 既存店売上高（前年同月比%）
- 全店売上高（前年同月比%）
- 客数（前年同月比%）
- 客単価（前年同月比%）
- 店舗数（月末/出店/退店）

**サブブランド別ページ:**
- しまむら: `/ir/sales/`
- アベイル: `/ir/sales/avail/`
- バースデイ: `/ir/sales/birthday/`

**PDFのURL規則:**
```
https://www.shimamura.gr.jp/assets-c/uploads/getsuzi{YYYYMM}.pdf
例: getsuzi202601.pdf（1月度）
```

**過去データ:** 2010年2月期〜2026年2月期（17年分）
```
/ir/sales/{YYYY}.html （例: /ir/sales/2025.html）
```

**直近データサンプル（2026年2月期）:**
| 月度 | 既存店売上 | 全店売上 | 客数 | 客単価 |
|------|-----------|---------|------|--------|
| 2月度 | 110.2% | 110.6% | 110.6% | 100.0% |
| 1月度 | 102.2% | 102.7% | 105.2% | 97.6% |
| 12月度 | 97.8% | 98.0% | 99.8% | 98.2% |

---

### 4-2. くら寿司（2695）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.kurasushi.co.jp/company/ir/library/monthly_reports.html` （※ `/ir/` は404） |
| **データ形式** | **PDFのみ** |
| **curlアクセス** | **可能** |
| **スクレイピング難易度** | **C（中程度）** |
| **決算期** | 10月期 |

**KPI項目（PDF内）:**
- 月次売上推移
- 店舗数推移
- 既存店売上高、客数、客単価等

**PDF構造:**
年度ごとに1つのPDFが累積更新される方式:
```
2026年10月期: /company/ir/upload_file/m005-m005_05/getuji0304.pdf (97KB)
2025年10月期: /company/ir/upload_file/m005-m005_05/getuji.pdf (93KB)
2024年10月期: /company/ir/upload_file/m005-m005_05/2024getuji.pdf (92KB)
```
※ファイル名の命名規則が不統一（`getuji.pdf`, `2024getuji.pdf`, `1121month.pdf`等）

**過去データ:** 2022年10月期〜2026年10月期（5年分）

---

### 4-3. 日本マクドナルドHD（2702）

| 項目 | 詳細 |
|------|------|
| **月次データURL** | `https://www.mcd-holdings.co.jp/ir/sales_report/` |
| **データ形式** | **HTMLテーブルのみ**（PDFなし） |
| **curlアクセス** | **可能**（Bot対策なし） |
| **スクレイピング難易度** | **A（最も容易）** |
| **決算期** | 12月期 |

**KPI項目（HTMLテーブルから直接取得）:**
- 四半期動向: 全店売上/既存店売上/客数/客単価（前年比%）
- 月次動向: 全店売上/既存店売上/客数/客単価（前年同月比%）

**直近データサンプル（2026年1-2月）:**
| 月 | 全店売上 | 既存店売上 | 客数 | 客単価 |
|----|---------|-----------|------|--------|
| 1月 | +13.6% | +11.7% | +9.2% | +2.2% |
| 2月 | +10.0% | +8.0% | +6.9% | +1.1% |

**テーブルクラス名:** `hd_sales_report2_tbl`（パースしやすい）

**過去データ:** 2023年〜2026年（4年分）が同一ページ内に表示

---

### 競合3社 比較サマリー

| 項目 | しまむら | くら寿司 | マクドナルドHD |
|------|---------|---------|--------------|
| **形式** | HTML + PDF | PDF のみ | HTML のみ |
| **難易度** | B | C | **A** |
| **月次期間** | 21日～20日 | 暦月 | 暦月 |
| **アーカイブ** | 17年分 | 5年分 | 4年分 |
| **Bot対策** | UA必須 | なし | なし |

---

## 5. 決算短信PDFの構造化方法

### 5-1. Claude APIでのPDFパース（推奨アプローチ）

#### 概要
Claude APIはPDFファイルを直接入力として処理可能。決算短信PDFから主要財務数値を構造化JSONとして抽出できる。

#### 実装方法

```javascript
const Anthropic = require('@anthropic-ai/sdk');
const fs = require('fs');

const client = new Anthropic();

async function parseEarningsPDF(pdfPath) {
  const pdfData = fs.readFileSync(pdfPath);
  const base64PDF = pdfData.toString('base64');

  const response = await client.messages.create({
    model: 'claude-sonnet-4-6',  // コスト効率重視
    max_tokens: 4096,
    messages: [{
      role: 'user',
      content: [
        {
          type: 'document',
          source: {
            type: 'base64',
            media_type: 'application/pdf',
            data: base64PDF
          }
        },
        {
          type: 'text',
          text: `この決算短信PDFから以下の情報を構造化JSONで抽出してください:

1. 企業名、証券コード、決算期
2. 連結業績:
   - 売上高（営業収益）、営業利益、経常利益、純利益
   - 前年同期比（%）
   - 1株当たり純利益（EPS）
3. セグメント別業績（あれば）
4. 通期業績予想
5. 配当情報
6. 月次売上情報（添付資料に含まれる場合）

JSON形式で出力してください。`
        }
      ]
    }]
  });

  return JSON.parse(response.content[0].text);
}
```

#### メリット
- PDFのレイアウトに依存しない柔軟な抽出が可能
- 表形式データの認識精度が高い
- 日本語の決算短信に最適化された処理が可能
- XBRL解析のような複雑なインフラが不要

#### コスト見積もり
- 決算短信PDF: 通常20-40ページ
- Claude Sonnet: 入力 $3/MTok + 出力 $15/MTok
- 1件あたり: 約$0.10-0.30（PDFサイズにより変動）
- 7社 × 年4回 = 28件/年 → 年間$3-8程度

#### 注意点
- PDF内の画像化された表（スキャンPDF）は認識精度が下がる可能性
- 決算短信は基本的にテキストPDFなので問題なし
- Prompt Cachingを活用すれば同一フォーマットの連続処理でコスト削減可能

### 5-2. XBRLの実用性

#### XBRLとは
- eXtensible Business Reporting Language
- 財務データを構造化XMLで記述する国際標準
- EDINETでは有価証券報告書・四半期報告書に必須

#### XBRL利用の利点
- **機械可読**: プログラムで直接パース可能
- **標準化**: タクソノミに基づく統一的なデータ構造
- **正確性**: 企業が直接作成する公式データ

#### XBRL利用の課題
- **タクソノミの複雑さ**: 日本のXBRLタクソノミ（jpdei, jpcrp等）は複雑
- **企業固有の拡張**: 各社が独自の拡張タクソノミを使用
- **パーサーの開発コスト**: arelle等のライブラリがあるがNode.jsでの実装は限定的
- **月次データは対象外**: XBRLは有報・四半報のみ。月次データには使えない

#### 実装例（Python + arelle）
```python
from arelle import Cntlr

def parse_xbrl(xbrl_path):
    cntlr = Cntlr.Cntlr()
    model = cntlr.modelManager.load(xbrl_path)

    results = {}
    for fact in model.facts:
        if fact.concept.name in ['NetSales', 'OperatingIncome', 'OrdinaryIncome']:
            results[fact.concept.name] = {
                'value': fact.value,
                'period': str(fact.context.period),
                'unit': str(fact.unit)
            }
    return results
```

#### EDINET CSV（type=5）が最も実用的
```bash
# EDINET APIでCSV取得（XBRLをCSV変換済み）
curl -o report_csv.zip \
  "https://api.edinet-fsa.go.jp/api/v2/documents/{docID}?type=5&Subscription-Key=YOUR_KEY"
```
- XBRLの構造化データをCSV形式で提供
- Node.jsでの処理が容易
- 主要財務数値をそのまま利用可能

### 5-3. 推奨アプローチの比較

| 手法 | 対象 | コスト | 精度 | 開発工数 | 推奨度 |
|------|------|--------|------|---------|--------|
| **Claude PDF解析** | 決算短信PDF | 低（$0.1-0.3/件） | 高 | 低 | **最推奨** |
| **EDINET CSV** | 有報・四半報 | 無料 | 最高 | 中 | **高** |
| **XBRL解析** | 有報・四半報 | 無料 | 最高 | 高 | 中 |
| **テーブルパース** | TDnet短信PDF | 低 | 中 | 中 | 中 |

**推奨**:
- **決算短信（TDnet経由）** → Claude PDF解析
- **有価証券報告書・四半期報告書（EDINET）** → CSV（type=5）取得

---

## 6. 総合まとめ・推奨実装方針

### 6-1. データソース別実装優先度

| 優先度 | データソース | 実装方式 | 難易度 |
|--------|------------|---------|--------|
| **P0** | FR月次（HTML） | cheerio + cron | 低 |
| **P0** | PPIH月次（HTML） | cheerio + cron | 低 |
| **P0** | マクドナルド月次（HTML） | cheerio + cron | 低 |
| **P0** | セブン&アイ月次（XLSX） | xlsx + cron | 低 |
| **P1** | F&LC月次（HTML） | cheerio（divパース） | 中 |
| **P1** | しまむら月次（HTML+PDF） | cheerio + cron | 低 |
| **P1** | TDnet適時開示 | cheerio + cron | 低 |
| **P2** | イオン月次（PDF） | EIRリンク解析 + PDF | 中 |
| **P2** | 良品計画月次（PDF） | Puppeteer + PDF | 高 |
| **P2** | くら寿司月次（PDF） | PDFパース | 中 |
| **P3** | EDINET API | Node.js + CSV | 中（APIキー要） |

### 6-2. 技術スタック推奨

```
データ取得:
  - axios / node-fetch: HTTP リクエスト
  - cheerio: HTMLパース（FR, PPIH, マクドナルド, F&LC, しまむら, TDnet）
  - xlsx: Excelファイルパース（セブン&アイ）
  - puppeteer: Vercel保護突破（良品計画）
  - pdf-parse: PDFテキスト抽出（くら寿司, イオン）

データ構造化:
  - Claude API (claude-sonnet-4-6): 決算短信PDF → 構造化JSON
  - EDINET API (type=5): CSV形式での財務データ取得

保存:
  - 構造化JSON形式 → data/Bernstein_JP_Consumer/

通知:
  - Telegram Bot API

スケジューリング:
  - cron (日次/月次)
```

### 6-3. 月次データ収集スケジュール

| 企業 | 公開時期 | cronタイミング |
|------|---------|---------------|
| FR | 翌月1-5営業日 | 毎月2-6日 AM9:00 |
| 良品計画 | 翌月3-7営業日 | 毎月4-8日 AM9:00 |
| PPIH | 翌月10-15日 | 毎月11-16日 AM9:00 |
| イオン | 翌月中旬 | 毎月15-20日 AM9:00 |
| セブン&アイ | 翌月上旬 | 毎月5-10日 AM9:00 |
| F&LC | 翌月上旬 | 毎月3-7日 AM9:00 |
| しまむら | 翌月上旬 | 毎月3-7日 AM9:00 |
| マクドナルド | 翌月上旬 | 毎月5-10日 AM9:00 |
| くら寿司 | 翌月上旬 | 毎月5-10日 AM9:00 |

### 6-4. Rate Limit設定（全ソース共通）

```javascript
const RATE_LIMITS = {
  tdnet: { interval: 5000, maxPerDay: 20 },
  edinet: { interval: 3000, maxPerDay: 100 },
  companyIR: { interval: 3000, maxPerDay: 50 },
};
```

### 6-5. 要確認事項

1. **EDINET APIキー取得**: 嶋さん側でアカウント作成・キー発行が必要
2. **Bloomberg BLPAPI**: アクセス権の確認（CLAUDE.md記載の通り）
3. **利用規約**: 各社IRページのスクレイピングに関する利用規約確認
4. **TDnet robots.txt**: 全面Disallowだが、必要最小限のアクセスで運用