---
name: notion_save
description: Save markdown report files to Notion workspace under /claude_contents/ via Notion MCP. Trigger when user runs /notion_save <mdファイルパス>, or says "Notionに保存して", "Notionにアップして", "ノーションに保存して".
---

# notion_save

指定されたMarkdownファイルを Notion MCP で `/claude_contents/` 配下に保存します。

## 使い方

```sh
/notion_save <mdファイルパス> [キーワード]
```

例：

```sh
/notion_save report/2026/04/19_claude_api_docs.anthropic.com.md claude_api
```

複数ファイルをまとめて保存する場合：

```sh
/notion_save report/2026/04/ claude_api
```

## 手順

1. 対象ファイルパス（またはフォルダパス）とキーワードを受け取る

   ```js
   console.log(`[1/4] 📂 対象: ${targetPath}  キーワード: ${keyword}`)
   ```

2. ファイルの存在を確認する：

   ```js
   console.log(`[2/4] 🔎 ファイル確認中...`)
   ```

   - **存在する** → 手順 3 へ進む
   - **存在しない** → エラーをユーザーに通知して処理を中断する

   ```js
   // 存在する場合
   console.log(`[2/4] ✅ ${files.length} 件のファイルを確認`)
   // 存在しない場合
   console.log(`[2/4] ❌ ファイルが見つかりません: ${targetPath}`)
   console.log(`  → aggregate-urls スキルでレポートを先に生成してください`)
   ```

3. Notion MCP で `/claude_contents/` ページを確認・作成する：

   ```js
   console.log(`[3/4] 📓 Notion MCP 接続中...`)
   ```

   - 3a. `/claude_contents/` ページが存在するか確認する
     - 存在しない場合は自動作成する

   ```js
   console.log(`  [NOTION] /claude_contents/ ページを確認`)
   ```

   - 3b. 各ファイルについて `/claude_contents/` 配下に子ページを作成する：

     ```text
     /claude_contents/YYYY-MM-DD_(キーワード)_(サイト名)
     ```

   - 3c. report/ に保存した Markdown の内容をそのまま Notion ページに書き込む

   ```js
   files.forEach(f => console.log(`  [NOTION] ${f} → /claude_contents/`))
   ```

4. 保存完了をユーザーに通知する

   ```js
   console.log(`[4/4] ✅ Notion 保存完了 (${savedCount} 件)`)
   savedFiles.forEach(f => console.log(`  → ${f}`))
   ```

## 注意

- Notion MCP（`settings.json` の `mcpServers.notion`）の接続と OAuth 認証が必要
- 未認証の場合は `/mcp` → `notion` → `Authenticate` で認証してから再実行する
- Notion MCP が未接続の場合はエラーをユーザーに通知して処理を中断する
- 同名ページが既に存在する場合はユーザーに確認の上、上書きまたはスキップを選択させる
- フォルダパスを指定した場合は配下の `.md` ファイルを全て対象とする
