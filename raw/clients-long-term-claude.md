# CLAUDE

---
Type: post
Date: 2026-03-26
Reading time: 2 min read
---

# Bernstein（嶋さん）— Claude Code エントリーポイント

## ⚡ TL;DR（300字）
Bernstein（SCB）のエクイティリサーチ向けに、日本コンシューマーセクター7社のデータ収集を自動化するシステム。
嶋さん（Bernsteinアナリスト）が直接使う分析ツール。
作業はすべて **このディレクトリ（vault内）** で完結させる。
スクリプトは `scripts/`、成果物は `deliverables/`、議事録は `meetings/`。

→ 詳細は `references/` 配下・`docs/` 参照。

## 作業ベース
```
~/vault/honkoma/clients/long-term/嶋/
├── CLAUDE.md           # このファイル（エントリー）
├── _overview.md        # 進捗・ネクストアクション（常に最新を保つ）
├── scripts/            # 自動化スクリプト（Node.js等）
├── data/               # 収集データ格納
├── deliverables/       # 成果物・設計書・レポート
├── meetings/           # 議事録・MTGメモ
├── tasks/              # タスク管理
├── docs/               # 仕様書・設計ドキュメント
└── references/         # API調査・Gotchas
    ├── 01_market_macro_api.md
    ├── 02_company_ir_api.md
    └── 03_news_industry_api.md
```

## Claude Code 起動コマンド
```bash
cd ~/vault/honkoma/clients/long-term/嶋
claude --dangerously-skip-permissions --max-turns 50 -p "指示"
```

## カバレッジ7社
| 証券コード | 企業名 | セクター | 決算期 | 月次開示 |
|-----------|--------|---------|--------|---------|
| 9983 | ファーストリテイリング（FR） | グローバルアパレル | 8月 | ○ |
| 7936 | アシックス | スポーツ用品 | 12月 | × |
| 7453 | 良品計画 | ライフスタイル小売 | 8月 | ○ |
| 7532 | PPIH | ディスカウント小売 | 6月 | ○ |
| 8267 | イオン | 総合小売 | 2月 | ○ |
| 3382 | セブン&アイ | CVS/総合小売 | 2月 | ○ |
| 3563 | F&LC | 回転寿司/外食 | 9月 | ○ |

## Task構成
- **Task A-1**: 決算データ収集（四半期/半期）
- **Task A-2**: 月次データ収集（SSS等）
- **Task A-3**: 競合データ収集（Tier 1/2）
- **Task A-4**: 業界データ・ニュース収集

## 11エージェント体制
1. AIマネージャー（統括）
2. Market/Macroエージェント
3. Bernstein Researchエージェント
4〜10. 個社エージェント×7
11. ドラッグストア業界エージェント

## 技術スタック
- OpenClaw + Claude Code（サブエージェント）
- Node.js（データ収集スクリプト）
- Telegram通知
- cron（定期実行）

## 重要な制約・Gotchas
- Bloomberg BLPAPIのアクセス権は嶋さん側で確認が必要
- 詳細調査結果は `references/` 参照

## 禁止事項
- メール送信（下書きまで）
- 外部への情報漏洩