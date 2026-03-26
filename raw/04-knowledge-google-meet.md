# Google_Meet_自動化パイプライン

---
Type: post
Date: 2026-03-26
Reading time: 3 min read
---

# Google Meet → Notion 自動格納パイプライン

**最終更新**: 2026-03-19  
**担当**: 山田理沙（CTO）  
**ステータス**: 実装済み・スコープ追加待ち（documents.readonly）

---

## 概要

Google Meetの会議が終わると、Geminiが自動生成した議事録を検知し、**EX（外部クライアント）/ IN（社内）** に振り分けてNotionとObsidianに自動格納する仕組み。

**人間側の作業はゼロ。唯一のルールは「Meetの予定タイトルの命名規則を守ること」だけ。**

---

## 命名規則（Google Calendarの予定タイトル）

| タイトル形式 | 意味 | 例 |
|------------|------|-----|
| `EX_クライアント名_種別_N回目` | 外部クライアント商談 | `EX_LegalOn_新規提案_2回目` |
| `IN_テーマ` | 社内MTG | `IN_honkoma定例` |
| `IN_テーマ` | 社内MTG | `IN_採用戦略会議` |

### 種別の例
- 新規、新規提案、継続、フォローアップ、契約確認、キックオフ など

### 接触回数
- 1回目、2回目、3回目、初回 など

---

## 自動処理の流れ

```
Google Meet終了（Geminiメモ自動生成）
    ↓ 10分ポーリング（PM2: meet-to-notion-v2）
    ↓ Drive APIで新規Geminiメモを検知
    ↓ Calendarからイベント情報取得
    ↓
  EX（外部）                    IN（社内）
    ↓                              ↓
営業パイプラインDB照合          📋 社内MTGログDBに格納
1回目 → 新規エントリ作成        ・MTGタイトル
2回目以降 → 既存ページに追記    ・参加者
    ↓                             ・決定事項
商談ログに議事録追記             ・TODO
ステータス自動更新               ・関連案件
最終MTG日更新                     ↓
    ↓                        Obsidian: 05_meetings/internal/
Obsidian: 05_meetings/external/
    ↓                              ↓
Telegram 📝提案書トピックへ通知  Telegram 🔧開発トピックへ通知
```

---

## ステータス自動更新ルール

| 条件 | 自動設定ステータス |
|------|----------------|
| 1回目のMTG | 🟣 リード |
| 2回目以降のMTG | 🔵 商談中 |
| 種別に「提案」を含む | 🟠 提案済み |

---

## システム構成

### サービスアカウント
- **プロジェクト**: honkoma-agent（Google Cloud Console）
- **SA名**: honkoma-agent-sa@honkoma-agent.iam.gserviceaccount.com
- **クライアントID**: 118203713402125740138
- **キーJSON保存先**: `~/.config/gws/service_account.json`

### 監視対象アカウント
| アカウント | 用途 |
|-----------|------|
| ta.hayashi@ltdhonkoma.com | たくみ個人のMTG |
| quickclip@ltdhonkoma.com | 会社の共有MTG |

### 承認済みスコープ（admin.google.com）
| スコープ | 用途 | ステータス |
|---------|------|----------|
| calendar.readonly | Meetイベント情報取得 | ✅ 承認済み |
| drive.readonly | Geminiメモファイル検知 | ✅ 承認済み |
| gmail.readonly | Gmail監視（予備） | ✅ 承認済み |
| documents.readonly | Geminiメモ本文取得 | ⚠️ **追加必要** |

### スクリプト
- **メインスクリプト**: `~/projects/honkoma/pipeline/meet_to_notion_v2.py`
- **PM2設定**: `~/projects/honkoma/pipeline/ecosystem-meet.config.js`
- **ログ**: `~/projects/honkoma/pipeline/logs/meet-v2.log`
- **状態管理**: `~/projects/honkoma/pipeline/state/meet_v2_state.json`

---

## Notion設計

### 外部クライアント（EX）
```
営業パイプラインDB（Portal）
└── クライアントページ
    └── ## 📝 商談ログ
        ├── ### 2026-03-19 MTG (1回目) - 新規
        │   議事録テキスト
        │   アクションアイテム
        └── ### 2026-03-25 MTG (2回目) - 提案
```

### 社内MTG（IN）
```
📋 社内MTGログ（Portal HQ直下）
└── 意思決定ログ DB（ID: 328b86ba-600c-814b-bb5e-cece3a0aa345）
    ├── MTGタイトル（title）
    ├── MTG日（date）
    ├── 参加者（rich_text）
    ├── 決定事項（rich_text）
    ├── TODO（rich_text）
    └── 関連案件（rich_text）
```

---

## Obsidian設計

```
~/vault/honkoma/
├── 05_meetings/
│   ├── external/
│   │   ├── _index.md（外部MTG一覧）
│   │   └── YYYY-MM-DD_クライアント名.md
│   └── internal/
│       ├── _index.md（社内MTG一覧）
│       └── YYYY-MM-DD_テーマ.md
```

---

## 新しいメンバーが追加されたら

1. Google WorkspaceでGWSアカウントを作成
2. admin.google.com → ドメイン全体委任で、同じサービスアカウント（118203713402125740138）が新アカウントにもアクセスできることを確認
3. `meet_to_notion_v2.py` の `ACCOUNTS` リストに追加:
   ```python
   ACCOUNTS = [
       "ta.hayashi@ltdhonkoma.com",
       "quickclip@ltdhonkoma.com",
       "新メンバー@ltdhonkoma.com",  # ← 追加
   ]
   ```
4. PM2をリスタート: `pm2 restart meet-to-notion-v2`

---

## 起動・停止コマンド

```bash
# 起動（初回）
pm2 start ~/projects/honkoma/pipeline/ecosystem-meet.config.js

# 状態確認
pm2 status meet-to-notion-v2

# ログ確認
pm2 logs meet-to-notion-v2

# 手動1回実行
python3 ~/projects/honkoma/pipeline/meet_to_notion_v2.py --once

# 過去30日分一括処理
python3 ~/projects/honkoma/pipeline/meet_to_notion_v2.py --backfill

# テスト実行（Notionへの書き込みなし）
python3 ~/projects/honkoma/pipeline/meet_to_notion_v2.py --dry-run
```

---

## 残タスク（2026-03-19時点）

- [ ] admin.google.com で `documents.readonly` スコープを追加（quickclip権限で）
- [ ] `pm2 start ecosystem-meet.config.js` で本番起動
- [ ] 次のMTGでEX_命名規則を使って動作確認

---

## クライアント名マッピング（エイリアス）

| Meetタイトルに含まれる名前 | 営業パイプラインDB上の名前 |
|--------------------------|------------------------|
| 大塚 | 大塚一樹 |
| LegalOn | LegalOn Technologies（YouTube収録・業務委託） |
| UNPLAN / FIKA | UNPLAN　口コミ収集 |
| 無上 | 無上様（個人投資家） |
| 内田 / 医療クリニック | 医療クリニック　内田さん |
| 嶋 / 島 / Bernstein | Bernstein |
| 植島 | 植島様（Mac mini 5台）　契約書作成 |
| 養田 | 養田様（採用支援） |
| リライズ | リライズエナジー 提案書類 |
| 福本 | 福本様（大規模）提案書類3/22 |
| 杉原 / ユアクリニック / お茶の水 | お茶の水クリニック　提案書類おくる |