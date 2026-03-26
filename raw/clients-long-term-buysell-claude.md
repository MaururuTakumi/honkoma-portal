# CLAUDE

---
Type: post
Date: 2026-03-26
Reading time: 1 min read
---

# BuySell Technologies — エントリーポイント

## 必ず読むファイル（順番通り）
1. `GOAL.md` — **最初に読む**。L3（今日のゴール）→ L2（スプリントゴール）→ L1（最終ゴール）の順
2. `_overview.md` — 今週のフォーカス・未完了Next
3. 作業テーマに応じて `references/` 配下を参照

## references/ マップ
| 知りたいこと | ファイル |
|------------|---------|
| 人物・役割 | `references/people.md` |
| システム仕様（HERP/奉行/カオナビ） | `references/systems.md` |
| 5テーマ詳細・スケジュール | `references/project-scope.md` |
| 特定人物とのやり取り履歴 | `episodic/slack/DM/{人名}.md` |
| テーマ別Slack発言ログ | `episodic/slack/channel/{テーマ}.md` |
| 議事録 | `meetings/{date}_*.md` |
| browser-use CLIの使い方 | `references/browser-use.md` |

## Gotchas（判断ミスから学んだこと）
- **山下さんにDMで確認するケース**: 自分が知りたいインサイトがあるが「誰に聞けばいいか分からない」とき。会議参加者の素性を非参加者に聞くのは不適切。まず議事録・文脈を確認する
- **不明な人物が出てきたら**: まず過去の議事録（meetings/）を確認。前回のMTGで言及されていることが多い

## Gotchas（技術）
- HERPはAPI非対応 → ブラウザ操作のみ
- Slack操作はChromeプロファイル **Profile 5** を使う（ログイン済み）
- **browser-use open** はブロッキングでハングする → **絶対に使わない**
- URL遷移は `browser-use eval "window.location.href = 'URL';"` を使う
- `browser-use state` の要素indexは毎回変わる。必ず state で最新index確認してからclick

## 禁止事項
- BuySell社内情報の外部漏洩
- Slackへの無断送信（作業前に中島さん確認）
- データファイルを `data/` 以外に置かない