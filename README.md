# skills_paractice

Claude Code のカスタムスキル実装練習用ワークスペース。
`/aggregate-urls` をはじめとするスキルの定義・実行・出力をすべてこのフォルダで管理する。

---

## フォルダ構成

```
skills_paractice/
├── .claude/                    # Claude Code 設定ディレクトリ
│   ├── commands/               # スラッシュコマンド定義（/コマンド名 で呼び出す）
│   │   └── aggregate-urls.md  # /aggregate-urls コマンド本体
│   ├── skills/                 # スキル定義ファイル（Claude が自動トリガーする）
│   │   ├── aggregate-urls.md  # キーワード → URL検索 → Markdownレポート生成
│   │   ├── figma_contents.md  # MDファイル → Figma デザイン → PNG出力
│   │   ├── figure_contents.md # MDファイル → Mermaid ダイアグラム → PNG出力
│   │   └── notion_save.md     # MDファイル → Notion MCP で保存
│   └── settings.json          # プロジェクト設定（現在は空 {}）
│
├── claudecode/                 # スキル開発の雛形・プロトタイプ
│   ├── README.md              # フォルダの目的と使い方
│   ├── SKILL.md               # スキルメタ情報（name / version / description）
│   └── aggregate-search.prompt.md  # 2サイト比較レポート生成プロンプトテンプレート
│
├── figma_contents/             # figma_contents スキルの出力先（PNG/SVG）
├── figure_contents/            # figure_contents スキルの出力先（Mermaid PNG）
│
├── log/                        # スキル実行時の例外ログ
│   └── YYYY-MM-DD_(キーワード).log  # 関連度不足・fetch_error などを記録
│
├── report/                     # aggregate-urls が生成するレポートファイル
│   ├── (キーワード)/           # キーワードごとにサブディレクトリを分割
│   │   └── YYYY/MM/           # 年月でさらに分類
│   │       └── DD_(サイト名).md  # URL単位の Markdown レポート
│   │
│   └── (例) セキュリティ/2026/04/
│           ├── 19_www.jbsvc.co.jp.md
│           └── 19_www.security-next.com.md
│
└── README.md                   # このファイル
```

---

## 各ディレクトリの役割

### `.claude/commands/`
`/コマンド名` で呼び出すスラッシュコマンドの Markdown 定義を置く場所。
ファイル名がそのままコマンド名になる（例: `aggregate-urls.md` → `/aggregate-urls`）。

### `.claude/skills/`
Claude が自然言語トリガーや他スキルからの連携で自動実行するスキル定義。
各ファイルの frontmatter (`name`, `description`) がトリガー判定に使われる。

| スキル | トリガー例 | 出力先 |
|--------|-----------|--------|
| `aggregate-urls` | `/aggregate-urls <キーワード>`, "URL検索して" | `report/` |
| `figma_contents` | "Figmaで図式化して" | `figma_contents/` |
| `figure_contents` | "図式化して", "ダイアグラムにして" | `figure_contents/` |
| `notion_save` | "Notionに保存して" | Notion MCP |

### `claudecode/`
スキル実装のプロトタイプ・雛形を管理するディレクトリ。
`aggregate-search.prompt.md` は2サイト比較レポートのプロンプトテンプレート。

### `report/`
`aggregate-urls` スキルが生成するレポートの保存先。
パス規則: `report/(キーワード)/YYYY/MM/DD_(ドメイン名).md`

### `log/`
スキル実行中にスキップされた URL の記録。
関連度 < 80% または fetch_error の場合にエントリが追記される。
パス規則: `log/YYYY-MM-DD_(キーワード).log`

---

## Claude Code の設定（claude.json）

### 概要

`claude.json` は Claude Code の設定ファイルで、MCP（Model Context Protocol）サーバーを定義します。
**配置場所**: ワークスペースルート（`c:\Users\tryom\Code_dev\claude\`）

### 役割

- Claude Code が起動する際、MCP サーバーの場所と認証情報を読み込む
- スキルから外部サービス（Notion、Figma、Mermaid など）を呼び出せるようにする
- API キーなどの認証情報を管理

### 設定例

```json
{
  "mcpServers": {
    "notion": {
      "command": "node",
      "args": ["c:\\Users\\tryom\\Code_dev\\claude\\node_modules\\@notionhq\\notion-mcp-server\\bin\\cli.mjs"],
      "env": {
        "NOTION_API_KEY": "ntn_xxx..."
      }
    },
    "mermaid": {
      "command": "node",
      "args": ["c:\\Users\\tryom\\Code_dev\\claude\\node_modules\\mermaid-mcp-server\\build\\index.js"]
    },
    "figma": {
      "command": "node",
      "args": ["c:\\Users\\tryom\\Code_dev\\claude\\node_modules\\@rui.branco\\figma-mcp\\index.js"],
      "env": {
        "FIGMA_ACCESS_TOKEN": "APIトークン"
      }
    }
  }
}
```

### 設定の意味

| キー | 説明 |
|------|------|
| `mcpServers` | 使用する MCP サーバー一覧 |
| `command` | 実行コマンド（`node`、`python` など） |
| `args` | サーバー実行ファイルのパス |
| `env` | 環境変数（API キーなど） |

### インストール済み MCP サーバー

| MCP | パッケージ | スキル | 用途 |
|-----|-----------|--------|------|
| **Notion** | `@notionhq/notion-mcp-server` | `notion_save` | Markdown をスペースに保存 |
| **Mermaid** | `mermaid-mcp-server` | `figure_contents` | Markdown → Mermaid ダイアグラム → PNG |
| **Figma** | `@rui.branco/figma-mcp` | `figma_contents` | Markdown → Figma デザイン → PNG/SVG |

### スキルと MCP の連携フロー

```
スキル実行
   │
   ├─ notion_save ────→ Notion MCP ────→ Notion API (NOTION_API_KEY使用)
   │
   ├─ figure_contents ─→ Mermaid MCP ───→ Mermaid 処理
   │
   └─ figma_contents ──→ Figma MCP ─────→ Figma API (FIGMA_ACCESS_TOKEN使用)
```

### 設定に必要な API キー

各 MCP を使用する場合、以下のトークンが必要です：

- **Notion API KEY**: [Notion インテグレーション設定](https://www.notion.so/my-integrations) から取得
- **Figma ACCESS TOKEN**: [Figma 設定](https://www.figma.com/settings) の Personal access tokens から取得

---

## スキルの実行フロー（aggregate-urls）

```
/aggregate-urls <キーワード>
        │
        ▼
   WebSearch (3〜5件取得)
        │
        ▼
   URL候補をユーザーに提示・確認
        │
        ▼
   WebFetch + 関連度チェック (≥80% → PASS / <80% → log/ へ記録)
        │
        ▼
   レポート生成 → report/(キーワード)/YYYY/MM/DD_(サイト名).md
        │
        ├─ Notion保存? → notion_save スキルに委譲
        │
        └─ 図式化?    → figure_contents / figma_contents スキルに委譲
```

---

## 関連リンク

- [aggregate-urls スキル定義](.claude/skills/aggregate-urls.md)
- [aggregate-urls コマンド定義](.claude/commands/aggregate-urls.md)
- [claudecode スキル雛形](claudecode/SKILL.md)
