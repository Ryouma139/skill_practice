---
name: figma_contents
description: Read a markdown file, create a Figma design via MCP, export it as PNG/SVG image and save to figma_contents folder. Trigger when user says "Figmaで図式化して", "Figmaに出力して", "画像として保存して", or when selected as option 2 after aggregate-urls execution.
---

# figma_contents

指定されたMarkdownファイルの内容を解析し、Figma MCP でデザインを生成・画像としてエクスポートして保存します。

## 使い方

```sh
/figma_contents <mdファイルパス>
```

例：

```sh
/figma_contents report/2026/04/19_claude_api_docs.anthropic.com.md
```

## 手順

1. 対象のMarkdownファイルパスを受け取る

   ```js
   console.log(`[1/6] 📂 対象ファイル: ${filePath}`)
   ```

2. ファイルの存在を確認する：
   - **存在する** → 手順 3 へ進む
   - **存在しない** → エラーをユーザーに通知して処理を中断する

   ```js
   console.log(`[2/6] 🔎 ファイル存在確認中...`)
   // 存在する場合
   console.log(`[2/6] ✅ ファイル確認OK: ${filePath}`)
   // 存在しない場合
   console.log(`[2/6] ❌ ファイルが見つかりません: ${filePath}`)
   console.log(`  → aggregate-urls スキルでレポートを先に生成してください`)
   ```

3. ファイルの内容を読み込み、以下を抽出する：
   - 見出し構造（H1〜H3）→ Figma フレーム階層にマッピング
   - 要点（箇条書き）→ テキストノードに変換
   - キーワード → ラベルコンポーネントに変換

   ```js
   console.log(`[3/6] 🔍 構造解析中...`)
   ```

4. Figma MCP を使いデザインを生成する：
   - フレーム・テキスト・バッジを Figma 上に直接作成する
   - レイアウトは自動整列（Auto Layout）を使用する

   | Markdown要素 | Figma要素 |
   |---|---|
   | H1 | 最上位フレーム |
   | H2 | セクションフレーム |
   | H3 | グループ |
   | 箇条書き | テキストノード |
   | キーワード | バッジコンポーネント |

   ```js
   console.log(`[4/6] 🎨 Figma MCP でデザイン生成中...`)
   ```

5. Figma MCP でデザインを画像としてエクスポートする：
   - 形式：**PNG**（デフォルト）または **SVG**
   - 解像度：2x（高解像度）

   ```js
   console.log(`[5/6] 📤 画像エクスポート中... (形式: ${format})`)
   ```

6. `{workspace}/figma_contents/` に画像を保存する：

   ```text
   {workspace}/figma_contents/YYYY/MM/DD_(キーワード)_(サイト名).png
   ```

   例：

   ```text
   figma_contents/2026/04/19_claude_api_docs.anthropic.com.png
   ```

   ```js
   console.log(`[6/6] ✅ 画像保存完了: ${outputPath}`)
   ```

## 注意

- Figma MCP（`settings.json` の `mcpServers.figma`）が起動していることが前提
- MCP が未接続の場合はエラーをユーザーに通知して処理を中断する
- エクスポート形式はユーザーが PNG / SVG を選択可能（未指定時は PNG）
- 元の md ファイルは変更しない
- `figma_contents/YYYY/MM/` ディレクトリが存在しない場合は自動作成する
