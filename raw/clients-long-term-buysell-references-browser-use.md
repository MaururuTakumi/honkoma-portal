# browser-use

---
Type: post
Date: 2026-03-26
Reading time: 1 min read
---

# browser-use 詳細仕様

## 概要
HERPやSlack等のブラウザ操作に使う。
既存のChromeプロファイル（ログイン済み）を使うことで、毎回ログイン不要。

## インストール済み
- `browser-use` (Python)
- `playwright` (Python)
- chromiumブラウザ

## BuySell用プロファイル
| プロファイル | パス | アカウント |
|-------------|------|----------|
| Profile 5 | `~/Library/Application Support/Google/Chrome/Profile 5` | kos.nakajima@buysell-technologies.com |

## 基本的な使い方（既存プロファイル使用）

**browser-use v0.12+ は `BrowserProfile` を使う（`BrowserConfig`/`Browser` は旧API）**

```python
import asyncio
from browser_use import Agent, BrowserProfile
from langchain_anthropic import ChatAnthropic
import os

CHROME_PATH = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
CHROME_USER_DATA = os.path.expanduser("~/Library/Application Support/Google/Chrome")

async def main(task: str):
    profile = BrowserProfile(
        executable_path=CHROME_PATH,
        user_data_dir=CHROME_USER_DATA,
        profile_directory="Profile 5",
        headless=False,  # ログイン済みセッション維持のためFalse推奨
        args=["--no-first-run", "--no-default-browser-check"],
    )
    agent = Agent(
        task=task,
        llm=ChatAnthropic(model="claude-sonnet-4-6"),
        browser_profile=profile,  # browser= ではなく browser_profile=
    )
    result = await agent.run()
    return result

if __name__ == "__main__":
    import sys
    task = sys.argv[1] if len(sys.argv) > 1 else "Slackを開いてチャンネル一覧を確認して"
    asyncio.run(main(task))
```

## Slack操作の例

```python
# Slackのチャンネル一覧を取得してファイルに保存する
task = """
Slackを開いて（https://app.slack.com）、
左サイドバーに表示されているチャンネル一覧を全て確認して、
チャンネル名の一覧をテキストとしてまとめてください。
"""

# 特定チャンネルにメッセージを送信
task = """
Slackを開いて、[チャンネル名]チャンネルに移動して、
以下のメッセージを送信してください：
[メッセージ内容]
送信前に必ず私（Claude Code）に確認を取ること。
"""
```

## 注意事項（Gotchas）
1. **Chromeが起動中の場合**: 同じプロファイルを使おうとすると競合する
   - 解決策: Chromeを一旦閉じるか、`--no-first-run` フラグを追加
2. **headless=True**: ログイン済みセッションが引き継がれないことがある → **False推奨**
3. **Slackの無断送信禁止**: 送信前に必ず中島さんまたはたくみの確認を取る
4. **タイムアウト**: browser-useのデフォルトは長めに設定されているが、
   複雑な操作は `max_steps` を増やす（デフォルト100）

## HERPブラウザ操作（参考）
- URL: BuySellのHERP URL（中島さんに確認）
- ログイン: Profile 5のGoogle/SSO経由で自動ログイン可能なはず
- 操作対象: 応募者一覧、ステータス変更、メール送信