---
name: figure_contents
description: Read a markdown file, generate a Mermaid diagram, render it as PNG image via MCP, and save to figure_contents folder. Trigger when user says "図式化して", "ダイアグラムにして", "図にして", or when called from aggregate-urls skill after report generation.
---

# figure_contents

指定されたMarkdownファイルの内容を解析し、Mermaid MCP でダイアグラムを生成・画像としてレンダリングして保存します。

## 使い方

```sh
/figure_contents <mdファイルパス>
```

例：

```sh
/figure_contents report/2026/04/19_claude_api_docs.anthropic.com.md
```

## 手順

1. 対象のMarkdownファイルパスを受け取る

   ```js
   console.log(`[1/5] 📂 対象ファイル: ${filePath}`)
   ```

2. ファイルの存在を確認する：
   - **存在する** → 手順 3 へ進む
   - **存在しない** → エラーをユーザーに通知して処理を中断する

   ```js
   console.log(`[2/5] 🔎 ファイル存在確認中...`)
   // 存在する場合
   console.log(`[2/5] ✅ ファイル確認OK: ${filePath}`)
   // 存在しない場合
   console.log(`[2/5] ❌ ファイルが見つかりません: ${filePath}`)
   console.log(`  → aggregate-urls スキルでレポートを先に生成してください`)
   ```

3. ファイルの内容を読み込み、以下を抽出する：
   - 見出し構造（H1〜H3）
   - 要点（箇条書き）
   - キーワード・概念間の関係

   ```js
   console.log(`[3/5] 🔍 構造解析中...`)
   ```

4. 内容に応じて適切なダイアグラム種別を選択し、Mermaid 記法に変換する：

   | 内容の性質 | 使用するダイアグラム |
   |---|---|
   | 階層・目次構造 | `graph TD`（トップダウン） |
   | 手順・フロー | `flowchart LR` |
   | 概念の関係 | `graph LR` |
   | 時系列 | `timeline` |

   ```js
   console.log(`[4/6] 🖊️ Mermaid変換中... (種別: ${diagramType})`)
   ```

5. Mermaid MCP を使いダイアグラムを PNG 画像としてレンダリングする

   ```js
   console.log(`[5/6] 🖼️ PNG レンダリング中...`)
   ```

6. `{workspace}/figure_contents/` に画像を保存する：

   ```text
   {workspace}/figure_contents/YYYY/MM/DD_(キーワード)_(サイト名).png
   ```

   例：

   ```text
   figure_contents/2026/04/19_claude_api_docs.anthropic.com.png
   ```

   ```js
   console.log(`[6/6] ✅ 画像保存完了: ${outputPath}`)
   ```

## 出力フォーマット

````markdown
```mermaid
graph TD
    A[キーワード] --> B[概念1]
    A --> C[概念2]
    B --> D[要点1]
    B --> E[要点2]
    C --> F[要点3]
```
````

## 注意

- Mermaid MCP（`settings.json` の `mcpServers.mcp-mermaid`）が起動していることが前提
- MCP が未接続の場合はエラーをユーザーに通知して処理を中断する
- Mermaid 記法で表現できない複雑な関係は簡略化する
- 1ファイルにつき1ダイアグラムを生成する
- 元の md ファイルは変更しない
- `figure_contents/YYYY/MM/` ディレクトリが存在しない場合は自動作成する
