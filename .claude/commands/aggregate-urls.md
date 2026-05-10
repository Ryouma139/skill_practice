---
name: aggregate-urls
description: Given a keyword, search for related URLs, fetch their content, aggregate the results, and save as a markdown file. Trigger when user runs /aggregate-urls <keyword>, or says phrases like "URL検索して", "〜を検索してまとめて", "〜についてURLを集めて", "〜を調べてレポートにして".
---

# aggregate-urls

キーワードを受け取り、関連URLのコンテンツを取得・集約してMarkdownファイルとして保存します。

## 使い方

```sh
/aggregate-urls <キーワード>
```

例：

```sh
/aggregate-urls claude_api
```

## 手順

各ステップの開始・終了時に `console.log` でユーザーへ進捗を出力すること。

1. コマンド引数からキーワードを受け取る（未指定の場合はユーザーに入力を求める）

   ```js
   console.log(`[1/6] 🔑 キーワード受信: "${keyword}"`)
   ```

2. `WebSearch` でキーワードに関連する上位URLを検索する（目安：3〜5件）

   ```js
   console.log(`[2/6] 🔍 WebSearch 開始: "${keyword}"`)
   console.log(`[2/6] ✅ ${urls.length} 件のURLを取得`)
   ```

3. 検索結果のURLリストをユーザーに提示し、追加・除外の確認を行う

   ```js
   console.log(`[3/6] 📋 URL候補を提示中...`)
   console.log(`[3/6] ✅ ${confirmedUrls.length} 件のURLを確定`)
   ```

4. 各URLについて **関連度チェック** を行う（手順 4a・4b）

   ```js
   console.log(`[4/6] 🧪 関連度チェック開始 (${confirmedUrls.length} 件)`)
   ```

   - 4a. 取得したページのタイトル・概要・本文をキーワードと照合し、関連度スコア（0〜100%）を算出する

     ```js
     console.log(`  [CHECK] ${url} → スコア: ${score}%`)
     ```

   - 4b. **関連度 ≥ 80%** の場合 → 手順 5 へ進む

     ```js
     console.log(`  [PASS]  ${url} (${score}%) → レポート対象に追加`)
     ```

     **関連度 < 80%** の場合 → **例外処理**：`log/` に書き出してスキップ

     ```js
     console.log(`  [SKIP]  ${url} (${score}%) → 関連度不足。ログに記録`)
     ```

5. 関連度が通過した **各URL** について以下を繰り返す：

   ```js
   console.log(`[5/6] 📥 コンテンツ取得 & レポート生成 (${passedUrls.length} 件)`)
   ```

   - 5a. `WebFetch` でコンテンツを取得する

     ```js
     console.log(`  [FETCH] ${url}`)
     ```

   - 5b. サイト名をURLのドメイン部分から抽出する（例：`docs.anthropic.com`）
   - 5c. 保存パスを決定する：`{workspace}/report/(キーワード)/YYYY/MM/DD_(サイト名).md`
   - 5d. 取得内容を出力フォーマットに沿ってMarkdownに整形し `Write` で保存する

     ```js
     console.log(`  [SAVE]  ${filePath}`)
     ```

6. 全ファイルの保存が完了したら、生成したファイル一覧をユーザーに通知する

   ```js
   console.log(`[6/8] 🎉 レポート保存完了! ${savedFiles.length} 件`)
   savedFiles.forEach(f => console.log(`  → ${f}`))
   ```

7. `notion_save` スキルを呼び出して Notion に保存するかユーザーに確認する：

   ```js
   console.log(`[7/8] 📓 Notion へ保存しますか？ (y / n)`)
   ```

   - **y を選択** → `notion_save` スキルを保存済みレポートフォルダに対して実行する

     ```js
     console.log(`[7/8] → notion_save スキルを起動します`)
     ```

   - **n を選択** → Notion 保存をスキップして手順 8 へ進む

     ```js
     console.log(`[7/8] ⏭️ Notion 保存をスキップ`)
     ```

8. 図式化ツールをユーザーに選択させる：

   ```js
   console.log(`[8/8] 📊 図式化ツールを選択してください:`)
   console.log(`  [1] figure_contents — Mermaid ダイアグラム (PNG)`)
   console.log(`  [2] figma_contents  — Figma 画像 (PNG)`)
   console.log(`  [0] スキップ`)
   ```

   - **1 を選択** → `figure_contents` スキルを各MDファイルに適用する
   - **2 を選択** → `figma_contents` スキルを各MDファイルに適用する
   - **0 を選択** → 図式化をスキップして終了する

## 例外ログ仕様

関連度が 80% 未満のURLは処理をスキップし、以下のパスにログを追記する：

```text
{workspace}/log/YYYY-MM-DD_(キーワード).log
```

ログの1エントリ形式：

```text
[YYYY-MM-DD HH:MM:SS] SKIP url=<URL> score=<XX>% reason=関連度不足 keyword=<キーワード>
```

- `log/` フォルダはワークスペースルート直下に固定
- 同日・同キーワードのログは同一ファイルに追記する
- 全URLが関連度不足でスキップされた場合はレポートを生成せず、その旨をユーザーに通知する

## 保存先パス規則

URL単位で1ファイルずつ生成する：

```text
{workspace}/report/(キーワード)/YYYY/MM/DD_(サイト名).md
```

例：キーワード `claude_api`、実行日 2026-04-19、URL が 2件マッチした場合

```text
report/claude_api/2026/04/19_docs.anthropic.com.md
report/claude_api/2026/04/19_github.com.md
```

- サイト名はURLのドメイン部分をそのまま使用する（例：`docs.anthropic.com`）
- `report/` フォルダはワークスペースルート直下に固定
- キーワードディレクトリ（`report/(キーワード)/`）および日付ディレクトリ（`YYYY/MM/`）は自動生成
- キーワードのスペース・特殊文字はアンダースコアに変換

## 出力フォーマット（1ファイルあたり）

```markdown
# (サイト名) — (キーワード) レポート

> 生成日時: YYYY-MM-DD  
> ソースURL: <URL>  
> 関連度スコア: XX%

---

## 要約

取得したページの内容を3〜5文で簡潔にまとめる。

## 似たような事例

キーワードに関連する類似事例・比較対象・関連プロジェクトを列挙する。

- 事例1: ...
- 事例2: ...

## 原典

引用元・参考リンク・出典情報を記載する。

- [タイトル](<URL>)
- ...

## まとめ

このページから得られる示唆・結論を2〜3文で述べる。
```

## 注意

- URLが取得できない場合もスキップし、例外ログに `reason=fetch_error` として記録する
- 保存先ディレクトリ（`report/`・`log/`）が存在しない場合は自動作成する
- レポートファイルが既に存在する場合は上書き前にユーザーに確認する
- Notion への保存は手順 7 で確認後、`notion_save` スキルに委譲する（このスキルでは Notion 操作を行わない）
