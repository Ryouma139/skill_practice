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

### [0] キーワード履歴の読み込みと選択（自動実行時のみ）

キーワードが未指定の場合（ルーティンからの自動実行）、`keywords_aggregate.txt` と `keywords_history.json` を参照してキーワードを自動選択する。

```js
console.log(`[0/8] 📋 キーワード履歴を確認中...`)
```

- **0a. `keywords_history.json` を読み込む**

  ```js
  const history = readJson('keywords_history.json')
  // { retention_days: 7, consecutive_limit: 2, history: [...] }
  ```

- **0b. 直近 `consecutive_limit`（2）日に使用したキーワードを除外リストに追加する**

  ```js
  const today = new Date().toISOString().slice(0, 10) // YYYY-MM-DD
  const recentDays = history.history
    .filter(e => dayDiff(today, e.date) < history.consecutive_limit)
    .flatMap(e => e.keywords)
  console.log(`[0/8] ⛔ 除外キーワード (直近${history.consecutive_limit}日): ${recentDays.join(', ')}`)
  ```

- **0c. `keywords_aggregate.txt` から全キーワードを読み込み、除外リストを差し引いた候補からランダムに3〜5件選択する**

  ```js
  const allKeywords = readLines('keywords_aggregate.txt')
  const candidates = allKeywords.filter(k => !recentDays.includes(k))
  const selected = shuffle(candidates).slice(0, randomInt(3, 5))
  console.log(`[0/8] ✅ 選択キーワード: ${selected.join(', ')}`)
  ```

- **0d. 全候補が除外されている場合は除外ルールをリセットして再選択する**

  ```js
  if (candidates.length === 0) {
    console.log(`[0/8] ⚠️ 有効な候補がないため除外ルールをリセットして再選択`)
    // allKeywords からランダム選択
  }
  ```

1. コマンド引数からキーワードを受け取る（未指定の場合は手順 0 で選択済みのキーワードを使用する）

   ```js
   console.log(`[1/8] 🔑 キーワード受信: "${keyword}"`)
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

7. **MCPサーバー起動確認** → Notion に保存するかユーザーに確認する：

   ```js
   console.log(`[7/8] 📓 Notion へ保存しますか？ (y / n)`)
   ```

   - **y を選択** → 以下のMCPサーバー確認を実行

     ```js
     console.log(`[7/8.1] 🔍 Notion MCPサーバー状態を確認中...`)
     ```

     - **7a. サーバー起動状態確認**
       - `ps aux | grep notion-mcp-server` でプロセス確認
       - または `Get-Process | Where-Object {$_.ProcessName -like "*node*"}` で確認

     ```js
     // サーバー起動確認
     const notionServerRunning = checkMCPServer('notion')
     ```

     - **7b. 起動していない場合**

       ```js
       console.log(`[7/8.1] ⚠️ Notion MCPサーバーが起動していません`)
       console.log(`[7/8.1] 🚀 自動で起動します...`)
       // 以下のコマンドで自動起動
       startMCPServer('notion', {
         command: 'node',
         args: ['path/to/notion-mcp-server/bin/cli.mjs'],
         env: { NOTION_API_KEY: process.env.NOTION_API_KEY }
       })
       console.log(`[7/8.1] ✅ Notion MCPサーバーを起動しました (PID: ${pid})`)
       ```

     - **7c. 起動している場合**

       ```js
       console.log(`[7/8.1] ✅ Notion MCPサーバーは起動済み (PID: ${pid})`)
       ```

     - **7d. notion_save コマンドを自動実行**

       ```js
       console.log(`[7/8.2] 💾 Notion に保存中...`)
       // MCPコマンド実行
       executeMCPCommand('notion', 'save', {
         targetPath: reportPath,
         keyword: keyword,
         destination: '/claude_contents/'
       })
       console.log(`[7/8.2] ✅ Notion 保存完了 (${savedCount} 件)`)
       savedFiles.forEach(f => console.log(`  → /claude_contents/${f}`))
       ```

   - **n を選択** → Notion 保存をスキップして手順 8 へ進む

     ```js
     console.log(`[7/8] ⏭️ Notion 保存をスキップ`)
     ```

8. **MCPサーバー起動確認** → 図式化ツールをユーザーに選択させる：

   ```js
   console.log(`[8/8] 📊 図式化ツールを選択してください:`)
   console.log(`  [1] figure_contents — Mermaid ダイアグラム (PNG)`)
   console.log(`  [2] figma_contents  — Figma 画像 (PNG)`)
   console.log(`  [0] スキップ`)
   ```

   - **1 を選択** → **Mermaid MCPサーバー確認** → ダイアグラム生成

     ```js
     console.log(`[8.1] 🔍 Mermaid MCPサーバー状態を確認中...`)
     ```

     - **8a. サーバー起動状態確認**
       - `ps aux | grep mermaid-mcp-server` でプロセス確認
       - または `Get-Process | Where-Object {$_.ProcessName -like "*node*"}` で確認

     ```js
     const mermaidServerRunning = checkMCPServer('mermaid')
     ```

     - **8b. 起動していない場合**

       ```js
       console.log(`[8.1] ⚠️ Mermaid MCPサーバーが起動していません`)
       console.log(`[8.1] 🚀 自動で起動します...`)
       // 以下のコマンドで自動起動
       startMCPServer('mermaid', {
         command: 'node',
         args: ['path/to/mermaid-mcp-server/build/index.js']
       })
       console.log(`[8.1] ✅ Mermaid MCPサーバーを起動しました (PID: ${pid})`)
       ```

     - **8c. 起動している場合**

       ```js
       console.log(`[8.1] ✅ Mermaid MCPサーバーは起動済み (PID: ${pid})`)
       ```

     - **8d. figure_contents コマンドを自動実行**

       ```js
       console.log(`[8.2] 🖊️ Mermaidダイアグラム生成中...`)
       // MCPコマンド実行
       executeMCPCommand('mermaid', 'generate', {
         files: mdFiles,
         outputDir: 'figure_contents',
         format: 'png'
       })
       console.log(`[8.2] ✅ ダイアグラム生成完了 (${generatedCount} 件)`)
       generatedFiles.forEach(f => console.log(`  → ${f}`))
       ```

   - **2 を選択** → **Figma MCPサーバー確認** → Figma画像生成

     ```js
     console.log(`[8.1] 🔍 Figma MCPサーバー状態を確認中...`)
     const figmaServerRunning = checkMCPServer('figma')
     if (!figmaServerRunning) {
       console.log(`[8.1] 🚀 Figma MCPサーバーを自動起動します...`)
       startMCPServer('figma', { ... })
     }
     console.log(`[8.2] 🎨 Figma画像生成中...`)
     executeMCPCommand('figma', 'render', { ... })
     ```

   - **0 を選択** → 図式化をスキップして終了する

## MCPサーバー起動確認関数

### checkMCPServer(serverName)
指定されたMCPサーバーがプロセスで起動しているか確認

```js
function checkMCPServer(serverName) {
  // PowerShell: Get-Process | Where-Object {$_.ProcessName -like "*node*"}
  // Linux/Mac: ps aux | grep mermaid-mcp-server
  // 戻り値: { running: boolean, pid?: number }
}
```

### startMCPServer(serverName, config)
MCPサーバーを自動起動

```js
function startMCPServer(serverName, config) {
  // config.command, config.args, config.env を使用
  // 起動後、PIDをユーザーに通知
  // 戻り値: { success: boolean, pid?: number }
}
```

### executeMCPCommand(serverName, command, params)
MCPサーバーに対してコマンド実行

```js
function executeMCPCommand(serverName, command, params) {
  // stdin/stdout で MCPサーバーと通信
  // JSON形式でリクエスト送信
  // 戻り値: { success: boolean, result?: any, error?: string }
}
```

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

## キーワード履歴の更新（実行後）

全レポートの保存が完了したら `keywords_history.json` を更新して GitHub に push する。

```js
console.log(`[POST] 📝 キーワード履歴を更新中...`)
```

### 1. 今日のエントリを追記する

```js
history.history.push({
  date: today,         // YYYY-MM-DD
  keywords: selected   // 今回使用したキーワード配列
})
```

### 2. `retention_days`（7日）より古いエントリを削除する

```js
history.history = history.history.filter(
  e => dayDiff(today, e.date) < history.retention_days
)
console.log(`[POST] 🗑️ 7日以上前のエントリを削除`)
```

### 3. `keywords_history.json` を保存する

```js
writeJson('keywords_history.json', history)
console.log(`[POST] ✅ keywords_history.json を更新`)
```

### 4. GitHub に push する（自動実行時のみ）

```js
// git add keywords_history.json
// git commit -m "chore: update keywords history YYYY-MM-DD"
// git push origin main
console.log(`[POST] 🚀 GitHub に push 完了`)
```

## 注意

- URLが取得できない場合もスキップし、例外ログに `reason=fetch_error` として記録する
- 保存先ディレクトリ（`report/`・`log/`）が存在しない場合は自動作成する
- レポートファイルが既に存在する場合は上書き前にユーザーに確認する
- Notion への保存は手順 7 で確認後、`notion_save` スキルに委譲する（このスキルでは Notion 操作を行わない）
- 手動実行時（キーワードを引数で渡した場合）は履歴の自動選択（手順 0）をスキップし、終了後の GitHub push も省略する
