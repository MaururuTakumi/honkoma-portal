# systems

---
Type: post
Date: 2026-03-26
Reading time: 1 min read
---

# システム仕様・制約

## 採用管理: HERP
- **API**: 非対応 → ブラウザ操作のみ
- **操作方法**: browser-use CLI + Chrome Profile 5（kos.nakajima@buysell-technologies.com）
- **主な用途**: 書類選考スクリーニング、合否入力、不合格通知メール送信

## 給与・異動: 奉行クラウド
- **データ出力**: CSV出力対応（出力方式は要件定義フェーズで確認済み）
- **主な用途**: 月次異動データ取得、人件費モニタリング
- **テーマ**: ④異動管理・人件費モニタリング

## 人事サーベイ: カオナビ
- **データ出力**: CSVエクスポート対応
- **主な用途**: サーベイ結果集計、組織別フィードバックレポート生成
- **テーマ**: ③サーベイ集計・レポート

## ブラウザ自動化
- **ツール**: browser-use CLI（`-b real --profile "Profile 5"`）
- **重要制約**: `browser-use open` コマンドはブロッキングでハングするため**絶対使わない**
- **URL遷移**: `browser-use eval "window.location.href = 'URL';"` を使う
- **要素index**: `browser-use state` の要素indexは毎回変わる。必ず state で最新index確認してからclick

## Mac mini（インフラ）
- **用途**: Claude Code + ブラウザ自動操作の常設サーバー
- **設置場所**: 情シス・山下さん部門
- **ステータス**: 未購入（3/24時点）

## Slack
- **組織ID**: E04PLDKMYKG
- **監視チャンネル**: `#tmp-claudeコンサル-人事労務総務`
- **監視DM**: 山下/江藤/杉山/阿部/金山
- **操作アカウント**: kos.nakajima@buysell-technologies.com（Chrome Profile 5）

## カレンダー
- **種別**: Google / Outlook（どちらか確認中 → ②面接調整の要件定義で確認）