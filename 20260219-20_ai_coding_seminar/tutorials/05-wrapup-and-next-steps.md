# 第5コマ: ラップアップと今後の展開

## 概要
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **目的**: Claude Code の高度な機能を理解し、チーム開発で効果的に活用するための設定方法を学ぶ

## 学習目標

このチュートリアルを完了すると、以下ができるようになります:
- [ ] CLAUDE.md でプロジェクトの知識をAIに共有できる
- [ ] カスタムコマンド・スキルで繰り返し作業を定型化できる
- [ ] Rules でファイルパスに応じたルールを適用できる
- [ ] MCP サーバーで外部ツールと連携できる
- [ ] Hooks でツール実行を自動制御できる
- [ ] Permission 設定でAIの操作範囲を制御できる

## セミナー振り返り

| コマ | テーマ | 学んだこと |
|------|--------|-----------|
| 第1-2コマ | 環境構築 | GitHub Codespaces、Git/GitHub、ツールのインストール |
| 第3コマ | 仕様駆動開発 | Claude Code の基本操作、Specify による仕様→計画→実装フロー |
| 第4コマ | 負荷試験 | Locust によるシナリオ作成・実行、Claude Code での結果分析 |

第3コマで使った `/speckit.specify` や `/speckit.plan` は、実はこのプロジェクトに定義された**カスタムスラッシュコマンド**です。Claude Code にはこのような拡張機能が多数あり、チーム開発の効率を大きく向上させることができます。

## Step 1: CLAUDE.md — プロジェクトの知識をAIに共有する

### 1.1 CLAUDE.md とは

CLAUDE.md は、プロジェクト固有のルール・アーキテクチャ・コマンドを Claude Code に伝えるためのファイルです。会話のたびに繰り返し説明する必要がなくなり、Claude Code がプロジェクトに精通した状態で作業を始められます。

### 1.2 本プロジェクトの CLAUDE.md

本プロジェクトのルートに置かれた `CLAUDE.md` を確認してみましょう:

```bash
cd /workspaces/kugelpos-backend/
claude
```

```
CLAUDE.md を読んで、どのような情報が記載されているか要約してください
```

**記載されている主な情報**:
- サービス構成（7つのマイクロサービスとポート番号）
- 開発コマンド（ビルド、テスト、起動）
- アーキテクチャパターン（ステートマシン、プラグイン、マルチテナント）
- コーディング規約（命名規則、言語ポリシー）
- 既知の問題と解決方法（Event Loop、Cartesian Product）

### 1.3 読み込みの階層

CLAUDE.md は複数の場所に配置でき、階層的に読み込まれます:

| 配置場所 | 用途 | 共有範囲 | 優先順位 |
|---------|------|---------|---------|
| `~/.claude/CLAUDE.md` | 全プロジェクト共通の個人設定 | 個人のみ | 最初に読み込み（ベース） |
| `./CLAUDE.md` | プロジェクト共通のルール | Git でチーム共有 | 上に追加 |
| `./.claude/CLAUDE.md` | 同上（.claude ディレクトリ内） | Git でチーム共有 | 上に追加 |
| `./CLAUDE.local.md` | 個人の設定・メモ | `.gitignore` に追加（非共有） | 最後に読み込み（上書き） |

すべてのファイルが結合されてコンテキストに読み込まれます。矛盾する指示がある場合、後から読み込まれたファイル（`CLAUDE.local.md`）の内容が優先されます。

### 1.4 コンテキストウィンドウの圧迫に注意

CLAUDE.md はセッション開始時に**すべてコンテキストウィンドウに読み込まれます**。内容が肥大化すると、実際の作業に使えるコンテキスト量が減り、Claude Code の応答品質や処理可能なコード量に影響します。

**回避策**:

| 方法 | 効果 |
|------|------|
| **Rules に分離** (Step 3) | `.claude/rules/` に移すと該当ファイル操作時のみ読み込まれる |
| **カスタムコマンドに移す** (Step 2) | `.claude/commands/` に移すとコマンド実行時のみ読み込まれる |
| **インポート（`@`）で外部参照** | 参照先はオンデマンドで読み込まれる |
| **不要な情報を削除** | 古い手順や解決済みの問題を定期的に整理する |

CLAUDE.md には「常に必要な情報」（プロジェクト構成、コーディング規約、主要コマンド）だけを残し、特定状況でのみ必要な情報は Rules やコマンドに分離するのがベストプラクティスです。

### 1.5 インポート機能

CLAUDE.md から他のファイルを `@` で参照でき、情報を分散管理できます:

```markdown
# プロジェクト概要
@README.md

# ビルド手順
@scripts/build.sh

# テストガイド
@docs/testing-guide.md
```

> **公式ドキュメント**: [Memory - Claude Code](https://docs.anthropic.com/en/docs/claude-code/memory)

### 1.6 演習: CLAUDE.local.md を作成する

個人用の設定ファイルを作成し、Claude Code の応答をカスタマイズしてみましょう。

#### 手順

1. プロジェクトルートに `CLAUDE.local.md` を作成:

```bash
cd /workspaces/kugelpos-backend/
```

以下の内容で `CLAUDE.local.md` を作成してください（好みに合わせて変更可）:

```markdown
# 個人設定

## 応答言語
- 応答は日本語で行うこと

## コミットメッセージ
- conventional commits 形式を使用（例: feat:, fix:, docs:）

## コーディングスタイルの好み
- 型ヒントを必ず付与すること
```

2. Claude Code を起動（既に起動中の場合は `/exit` で終了してから再起動）:

```bash
claude
```

3. 設定が反映されているか確認:

```
CLAUDE.local.md の内容を確認してください
```

4. `.gitignore` に追加されていることを確認:

```bash
grep "CLAUDE.local.md" .gitignore
```

> **ポイント**: `CLAUDE.local.md` は個人の好みや作業メモを書く場所です。Git にコミットせず、チームメンバーには影響しません。

## Step 2: カスタムスラッシュコマンドとスキル

### 2.1 カスタムスラッシュコマンド

`.claude/commands/` ディレクトリに Markdown ファイルを作成するだけで、`/コマンド名` で呼び出せるプロジェクト固有のコマンドを定義できます。

#### 本プロジェクトのコマンド一覧

```bash
ls .claude/commands/
```

| コマンド | ファイル | 用途 |
|---------|---------|------|
| `/build` | `build.md` | サービスのビルド実行 |
| `/test-guide` | `test-guide.md` | テスト実行ガイド |
| `/deploy` | `deploy.md` | Azure へのデプロイ手順 |
| `/db-review` | `db-review.md` | MongoDB pipeline のレビュー |
| `/speckit.specify` | `speckit.specify.md` | 仕様書の生成 |
| `/speckit.plan` | `speckit.plan.md` | 実装計画の策定 |
| `/speckit.tasks` | `speckit.tasks.md` | タスク分解 |
| `/speckit.implement` | `speckit.implement.md` | 実装の実行 |

#### コマンドの構造

カスタムコマンドは YAML frontmatter（ファイル先頭の `---` で囲まれたメタデータブロック）とMarkdown本文で構成されます:

```markdown
---
description: サービスのビルドを実行
---

## User Input

$ARGUMENTS

## 手順

1. 引数に応じたサービスを特定
2. ビルドスクリプトを実行
...
```

- `description`: コマンドの説明
- `$ARGUMENTS`: ユーザーがコマンドの後に入力したテキストが展開される
- 本文: Claude Code への指示（プロンプト）

#### 自作コマンドの例

チームで頻繁に行う操作をコマンド化できます:

```markdown
# .claude/commands/review.md
---
description: 変更内容のコードレビューを実施
---

## User Input

$ARGUMENTS

## 手順

1. `git diff` で変更内容を確認
2. 以下の観点でレビュー:
   - 既存のコードパターンとの整合性
   - エラーハンドリングの適切さ
   - テストカバレッジ
3. 問題点と改善提案をリストアップ
```

### 2.2 スキル（Skills）

スキルはカスタムコマンドの上位版で、より細かい制御が可能です。`.claude/skills/スキル名/SKILL.md` に配置します。

#### カスタムコマンドとの違い

| 機能 | カスタムコマンド | スキル |
|------|----------------|-------|
| 定義場所 | `.claude/commands/*.md` | `.claude/skills/スキル名/SKILL.md` |
| 許可ツール指定 | 不可 | `allowed-tools` で制限可能 |
| 自動呼出し | 不可（手動のみ） | Claude が状況に応じて自動使用可能 |
| サブエージェント | 不可 | `context: fork` で隔離実行可能 |
| 手動呼出し制御 | 常に表示 | `user-invocable: false` で非表示可能 |

#### スキルの定義例

```yaml
# .claude/skills/pr-review/SKILL.md
---
name: pr-review
description: Pull Request の変更内容をレビューする
user-invocable: true
allowed-tools: Read, Grep, Bash(git diff *)
argument-hint: "[branch-name]"
---

# PR レビュー手順

変更ファイル一覧: !`git diff --name-only main...HEAD`

以下の観点でレビューしてください:
1. コードパターンの整合性
2. テストカバレッジ
3. セキュリティリスク
```

#### frontmatter オプション

| フィールド | 説明 | 例 |
|-----------|------|-----|
| `name` | スラッシュコマンド名 | `pr-review` |
| `description` | 説明（Claudeが自動呼出し判断に使用） | `PRのレビューを実施` |
| `user-invocable` | `/` で手動呼出し可能にするか | `true` / `false` |
| `allowed-tools` | 実行時に許可するツール | `Read, Grep, Bash(git *)` |
| `context: fork` | 隔離サブエージェントで実行 | `fork` |
| `argument-hint` | 引数のヒント表示 | `[file-path]` |

#### コマンドとスキルの使い分け

| 判断基準 | コマンド | スキル |
|---------|---------|-------|
| ツール制限が不要（全ツール許可） | ✅ シンプルで作りやすい | 使えるが過剰 |
| ツールを制限したい（読み取り専用等） | 不可 | ✅ `allowed-tools` で制限 |
| コンテキストを消費したくない | 不可 | ✅ `context: fork` で隔離 |
| Claude に自動判断で使わせたい | 不可 | ✅ `user-invocable: false` |
| 作成の手軽さ | ✅ ファイル1つ | ディレクトリ＋ファイル |

**迷ったら**: まずコマンドで作成し、ツール制限や隔離実行が必要になったらスキルに昇格させるのが実用的です。

> **公式ドキュメント**: [Skills - Claude Code](https://docs.anthropic.com/en/docs/claude-code/skills)

### 2.3 演習: /health-check コマンドを自作する

全サービスのヘルスチェックを一括実行するカスタムコマンドを作成してみましょう。

#### 手順

1. Claude Code を起動:

```bash
cd /workspaces/kugelpos-backend/
claude
```

2. コマンドファイルの作成を依頼:

```
以下の内容で .claude/commands/health-check.md を作成してください:

---
description: 全サービスのヘルスチェックを実行して結果を一覧表示
---

## 手順

1. 以下の全7サービスに対して curl でヘルスチェックを実行:
   - account (localhost:8000)
   - terminal (localhost:8001)
   - master-data (localhost:8002)
   - cart (localhost:8003)
   - report (localhost:8004)
   - journal (localhost:8005)
   - stock (localhost:8006)

2. 各サービスの /health エンドポイントにリクエスト

3. 結果を表形式でまとめて表示（サービス名、ステータス、レスポンス概要）
```

3. 作成したコマンドを実行:

```
/health-check
```

4. 全サービスのヘルスチェック結果が一覧表示されることを確認

> **ポイント**: チームで頻繁に行う操作をコマンド化すると、手順を覚える必要がなくなり、チーム全員が同じ操作を正確に再現できます。

### 2.4 演習: /api-pattern-check スキルを自作する

新しいエンドポイントが既存の API パターンに沿っているかをチェックするスキルを作成してみましょう。読み取り専用の分析タスクなので、`allowed-tools` によるツール制限が活きます。

#### 手順

1. Claude Code を起動（前の演習から継続でも可）:

```bash
cd /workspaces/kugelpos-backend/
claude
```

2. スキル定義ファイルの作成を依頼:

```
以下の内容でスキルファイルを作成してください:

.claude/skills/api-pattern-check/SKILL.md

---
name: api-pattern-check
description: 指定されたエンドポイントファイルが既存のAPIパターンに沿っているかチェックする
user-invocable: true
allowed-tools: Read, Glob, Grep
context: fork
argument-hint: "[file-path]"
---

## 対象ファイル

$ARGUMENTS

## チェック手順

1. 対象ファイルを読み取る
2. 同じサービス内の既存エンドポイントファイル（app/api/v1/*.py）を読み取り、以下のパターンを把握:
   - ルーターの定義方法（APIRouter、prefix、tags）
   - リクエスト/レスポンスの Pydantic スキーマの使い方
   - Transformer クラスによるモデル変換
   - エラーハンドリング（例外クラス、エラーコード体系）
   - 認証・認可の適用方法
3. 対象ファイルを既存パターンと比較し、以下を報告:
   - ✅ パターンに沿っている点
   - ⚠️ パターンから逸脱している点（具体的な修正提案付き）
   - 💡 改善の提案
```

3. スキルを実行（cart サービスのエンドポイントをチェック）:

```
/api-pattern-check services/cart/app/api/v1/cart.py
```

4. カスタムコマンドとの違いを確認:
   - `allowed-tools: Read, Glob, Grep` により読み取りのみに制限され、ファイルの変更は行われない
   - `context: fork` により隔離されたサブエージェントで実行され、メインのコンテキストを消費しない

> **ポイント**: コードレビュー系のタスクは「分析するが変更しない」ことが重要です。スキルの `allowed-tools` でツールを読み取り専用に制限することで、意図しない編集を防げます。`context: fork` を使えば、大量のファイルを読む分析でもメインの会話を圧迫しません。

## Step 3: Rules — ファイルパスに応じたルール適用

### 3.1 Rules とは

`.claude/rules/*.md` に Markdown ファイルを作成し、`paths:` frontmatter で対象ファイルパスを指定すると、Claude Code がそのパスのファイルを扱う時だけルールが適用されます。CLAUDE.md の肥大化を防ぎ、関心事ごとにルールを分離できます。

### 3.2 定義例

#### MongoDB aggregation パイプラインのルール

```yaml
# .claude/rules/mongodb-aggregation.md
---
paths:
  - "services/*/app/services/plugins/*.py"
---

# MongoDB Aggregation Pipeline ルール

## Cartesian Product 対策

複数の配列を $unwind する場合、$group で再収集する際に $push ではなく $addToSet を使用すること。

❌ 間違い:
{"$group": {"payments": {"$push": "$payments"}}}

✅ 正しい:
{"$group": {"payments": {"$addToSet": "$payments"}}}

## テストチェックリスト

- 複数の payments（最小2個）でテスト
- 複数の taxes（最小2個）でテスト
- 金額が Cartesian product で乗算されていないことを検証
```

#### 非同期テストのルール

```yaml
# .claude/rules/async-testing.md
---
paths:
  - "services/*/tests/**/*.py"
---

# 非同期テストルール

## Event Loop クロージャー対策

cleanup_database_connection フィクスチャが autouse=True で定義されていることを確認。
テスト関数内で明示的な DB クリーンアップは不要。
```

### 3.3 CLAUDE.md との使い分け

| 内容 | 配置先 | 理由 |
|------|--------|------|
| プロジェクト全体の概要・構成 | `CLAUDE.md` | 常に参照が必要 |
| 開発コマンド・ワークフロー | `CLAUDE.md` | 常に参照が必要 |
| 特定ファイル種別のコーディングルール | `.claude/rules/` | 該当ファイル操作時のみ必要 |
| テスト固有の注意事項 | `.claude/rules/` | テストファイル操作時のみ必要 |

> **公式ドキュメント**: [Memory - Claude Code](https://docs.anthropic.com/en/docs/claude-code/memory)

### 3.4 演習: ルーターファイル用のルールを作成する

新しいエンドポイントを追加する際に、既存のコードパターンに従うよう指示するルールを作成してみましょう。このルールの内容は CLAUDE.md には記載されていないため、Rules の効果を確認できます。

#### 手順

1. Claude Code を起動:

```bash
cd /workspaces/kugelpos-backend/
claude
```

2. ルールファイルの作成を依頼:

```
以下の内容で .claude/rules/api-endpoint.md を作成してください:

---
paths:
  - "services/*/app/api/**/*.py"
---

# API エンドポイント実装ルール

## 必須パターン

新しいエンドポイントを追加する際は、以下のパターンに従うこと:

1. レスポンスモデルは必ず ApiResponse[T] でラップする
2. responses パラメータに 400, 401, 403, 422, 500 のステータスコードを StatusCodes.get() で定義する
3. ハンドラー関数の先頭で logger.debug() による操作ログを出力する
4. サービス層は Depends() で注入する（ハンドラー内でインスタンス化しない）
5. docstring は英語で記述し、Args / Returns を含める
```

3. ルールが適用される場面を確認。以下のプロンプトで、ルール**なし**の場合との違いを観察します:

```
cart サービスに GET /carts/{cart_id}/summary というエンドポイントのスケルトンコードを提案してください。
ファイルは services/cart/app/api/v1/cart.py に追加する想定です。
コードは提案のみで、実際には書き込まないでください。
```

提案されたコードに、ルールで指定したパターン（`ApiResponse[T]`、`StatusCodes.get()`、`logger.debug()`、`Depends()`、英語 docstring）が含まれていることを確認します。

> **ポイント**: このルールは `services/*/app/api/**/*.py` に一致するファイルを操作するときだけ読み込まれます。テストファイルや設定ファイルの操作時にはコンテキストを消費しません。

## Step 4: MCP サーバー連携 — 外部ツールとつなぐ

### 4.1 MCP (Model Context Protocol) とは

MCP サーバーを接続すると、Claude Code が外部ツールに直接アクセスできるようになります。GitHub、データベース、コード解析ツールなど、さまざまなサーバーが公開されています。

### 4.2 本プロジェクトの例: Serena（コード解析）

第1-2コマで [Serena](https://github.com/oraios/serena) をセットアップ済みです（[環境構築ガイド Section 10](01-02-setup-guide.md#10-serena-mcp-のインストール) 参照）。

Serena は Language Server Protocol（LSP）を利用してシンボルレベルのコード理解を提供する MCP サーバーです。テキスト検索よりも正確に、関数定義・参照の検索やリファクタリングを行えます。

接続状態を確認:

```bash
claude mcp list
# serena: ... - ✓ Connected と表示されれば OK
```

MCP サーバー接続後は、自然言語で操作できます:

```
update_line_item_quantity_in_cart_async のシンボル定義を探して

CartStateManager を参照しているファイルを一覧して
```

### 4.3 チームで共有する設定

プロジェクトルートに `.mcp.json` を配置すると、チーム全員が同じ MCP サーバーを利用できます:

```json
{
  "mcpServers": {
    "serena": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from", "git+https://github.com/oraios/serena",
        "serena", "start-mcp-server",
        "--context", "claude-code",
        "--project-from-cwd"
      ]
    }
  }
}
```

### 4.4 スコープの選択

| スコープ | 保存先 | 用途 |
|---------|--------|------|
| `local` | `~/.claude.json` | 個人用・実験的なサーバー |
| `project` | `.mcp.json` | チーム共有（Git にコミット） |
| `user` | `~/.claude.json` | 全プロジェクト共通の個人用 |

### 4.5 その他のMCPサーバー例

| サーバー | 用途 |
|---------|------|
| [GitHub MCP](https://github.com/github/github-mcp-server) | Issue・PR の操作 |
| [PostgreSQL MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) | データベースのクエリ実行 |
| [Sentry MCP](https://github.com/getsentry/sentry-mcp) | エラー監視の確認 |

> **公式ドキュメント**: [MCP - Claude Code](https://docs.anthropic.com/en/docs/claude-code/mcp)

### 4.6 演習: Serena でコードベースを探索する

Serena を使って、テキスト検索では難しいシンボルレベルの探索を体験しましょう。

#### 手順

1. Claude Code を起動:

```bash
cd /workspaces/kugelpos-backend/
claude
```

2. シンボル定義の検索:

```
CartStateManager クラスの定義を探して、どんなメソッドがあるか教えてください
```

Serena の `find_symbol` ツールが使われ、クラスの定義場所とメソッド一覧が表示されます。

3. 参照元の検索:

```
update_line_item_quantity_in_cart_async を呼び出しているファイルを一覧してください
```

Serena の `find_referencing_symbols` ツールにより、この関数を使っている箇所が正確に特定されます。

4. テキスト検索との比較:

```
"CartStateManager" という文字列を grep で検索した場合と、
Serena のシンボル検索の結果を比較してください
```

> **ポイント**: テキスト検索ではコメントや文字列内の一致も含まれますが、Serena のシンボル検索は LSP を利用するため、実際のコード上の定義・参照のみを正確に特定できます。

## Step 5: Hooks — ツール実行を自動制御する

### 5.1 Hooks とは

Claude Code のライフサイクルイベント（ファイル編集前後、セッション開始など）に、シェルスクリプトを自動実行させる仕組みです。`.claude/settings.json` に定義します。

### 5.2 主なイベント

| イベント | 発火タイミング | 用途例 |
|---------|--------------|--------|
| `PreToolUse` | ツール実行前 | 保護ファイルのブロック |
| `PostToolUse` | ツール実行成功後 | 自動フォーマット |
| `Notification` | 通知発生時 | デスクトップ通知 |

### 5.3 活用例: ファイル編集後の自動フォーマット

`.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(cat | jq -r '.tool_input.file_path') && cd $(dirname \"$FILE\") && pipenv run ruff format $(basename \"$FILE\") 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

この設定により、Claude Code がファイルを編集するたびに `ruff format` が自動実行されます。

### 5.4 活用例: 保護ファイルのブロック

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(cat | jq -r '.tool_input.file_path') && case \"$FILE\" in *.env*|*secrets*) echo '保護されたファイルです' >&2; exit 2;; esac"
          }
        ]
      }
    ]
  }
}
```

`exit 2` を返すと、Claude Code はそのツール実行をブロックします。

> **公式ドキュメント**: [Hooks - Claude Code](https://docs.anthropic.com/en/docs/claude-code/hooks)

### 5.5 演習: ruff 自動フォーマットの Hooks を設定する

ファイル編集後に ruff format が自動実行される Hooks を設定してみましょう。

#### 手順

1. `.claude/settings.local.json` に Hooks を追加:

```bash
cd /workspaces/kugelpos-backend/
claude
```

```
.claude/settings.local.json に以下の hooks 設定を追加してください。
既存の permissions 設定は維持してください。

{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "FILE=$(cat | jq -r '.tool_input.file_path') && cd $(dirname \"$FILE\") && pipenv run ruff format $(basename \"$FILE\") 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

2. Claude Code を再起動して動作を確認:

```
/exit
```

```bash
claude
```

3. Python ファイルを編集させてフォーマットが走ることを確認:

```
services/cart/app/api/v1/cart.py の先頭のインポート文にコメントを1行追加してください
```

編集後、ターミナルに ruff format の実行ログが表示されれば成功です。

4. 追加したコメントを元に戻す:

```
先ほど追加したコメントを削除してください
```

> **ポイント**: Hooks は `settings.local.json`（個人設定）に置けば自分だけに適用され、`settings.json`（プロジェクト共通）に置けばチーム全員に適用されます。

## Step 6: Permission 設定 — AIの操作範囲を制御する

### 6.1 設定ファイルの場所

| 配置場所 | 用途 | 共有範囲 | 優先順位 |
|---------|------|---------|---------|
| `~/.claude/settings.json` | 全プロジェクト共通の個人設定 | 個人のみ | 最初に読み込み（ベース） |
| `.claude/settings.json` | プロジェクト共通の権限設定 | Git でチーム共有 | 上にマージ |
| `.claude/settings.local.json` | 個人のローカル設定 | `.gitignore`（非共有） | 最後にマージ（最優先） |

すべてのファイルがマージされます。`deny` は `allow` より常に優先されます（どのファイルに書かれていても）。

### 6.2 allow / deny ルール

```json
{
  "permissions": {
    "allow": [
      "Bash(./scripts/*)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(docker compose *)",
      "Read(./services/**)",
      "Edit(./services/**)",
      "WebFetch(domain:github.com)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Read(.env*)",
      "Edit(.git/**)"
    ]
  }
}
```

#### ルール構文

| パターン | 意味 | 例 |
|---------|------|-----|
| `Tool` | そのツール全体を許可/拒否 | `Bash` |
| `Tool(pattern)` | パターンに一致する場合のみ | `Bash(git commit *)` |
| `Tool(path/**)` | ディレクトリ配下すべて | `Read(./services/**)` |
| `WebFetch(domain:*)` | ドメイン指定 | `WebFetch(domain:github.com)` |
| `mcp__server` | MCP サーバー全体 | `mcp__github` |

#### 全ツール操作を許可する設定

確認ダイアログなしで全操作を自動許可したい場合は、ツール名のみ（パターンなし）で主要ツールを列挙します:

```json
{
  "permissions": {
    "allow": [
      "Bash",
      "Read",
      "Edit",
      "Write",
      "WebSearch",
      "WebFetch",
      "mcp__serena"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)",
      "Bash(git reset --hard *)",
      "Read(.env*)",
      "Edit(.env*)",
      "Write(.env*)"
    ]
  }
}
```

> **注意**: 全許可設定は開発効率を上げますが、誤操作のリスクも高まります。個人設定（`settings.local.json`）で使用し、チーム共通設定（`settings.json`）には適用しないことを推奨します。

### 6.3 チーム開発での推奨設定

**プロジェクト共通** (`.claude/settings.json` — Git にコミット):

```json
{
  "permissions": {
    "allow": [
      "Bash(./scripts/*)",
      "Read(./services/**)",
      "Edit(./services/**)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Read(.env*)",
      "Edit(.env*)"
    ]
  }
}
```

**個人設定** (`.claude/settings.local.json` — 非共有):

```json
{
  "permissions": {
    "allow": [
      "WebSearch",
      "Bash(git add *)",
      "Bash(git commit *)"
    ]
  }
}
```

> **公式ドキュメント**: [Permissions - Claude Code](https://docs.anthropic.com/en/docs/claude-code/permissions)

### 6.4 演習: Permission を設定して動作を確認する

deny ルールが実際にツール実行をブロックすることを確認してみましょう。

#### 手順

1. `.claude/settings.local.json` に deny ルールを追加:

```bash
cd /workspaces/kugelpos-backend/
claude
```

```
.claude/settings.local.json の permissions に以下の deny ルールを追加してください。
既存の allow 設定と hooks 設定は維持してください。

"deny": [
  "Read(.env*)",
  "Edit(.env*)"
]
```

2. Claude Code を再起動:

```
/exit
```

```bash
claude
```

3. deny ルールが機能することを確認:

```
.env.test.sample の内容を読んでください
```

Claude Code がファイルの読み取りを拒否することを確認します。

4. 許可された操作は正常に実行できることを確認:

```
services/cart/app/main.py の概要を教えてください
```

5. 確認が終わったら、deny ルールを削除して元に戻す:

```
.claude/settings.local.json から deny ルールを削除してください
```

> **ポイント**: deny は allow より優先されます。チームで `.claude/settings.json` に deny ルールを設定すれば、秘密情報ファイルの誤読み取りを防止できます。

## Step 7: Subagents — タスクを専門エージェントに委譲する

### 7.1 Subagents とは

Subagent は、メインの Claude Code セッション内から起動される専門エージェントです。独立したコンテキストウィンドウで特定のタスクを実行し、結果をメインに報告します。

Claude Code には以下の組み込み Subagent があります:

| Subagent | 用途 | 特徴 |
|----------|------|------|
| Explore | コードベースの高速探索 | 読み取り専用、Haiku モデルで軽量 |
| Plan | 実装計画の調査・設計 | 読み取り専用 |
| general-purpose | 複雑なマルチステップ作業 | 全ツール利用可能 |

### 7.2 カスタム Subagent の定義

`.claude/agents/` にMarkdown ファイルを作成して、プロジェクト固有の Subagent を定義できます:

```yaml
# .claude/agents/code-reviewer.md
---
name: code-reviewer
description: コードの品質・セキュリティをレビューする
tools: Read, Glob, Grep
model: sonnet
---

あなたはシニアコードレビュアーです。
以下の観点でコードを分析し、具体的な改善提案を報告してください:

1. コード品質とベストプラクティス
2. セキュリティリスク
3. テストカバレッジ
```

#### frontmatter オプション

| フィールド | 説明 | 例 |
|-----------|------|-----|
| `name` | 一意の識別子 | `code-reviewer` |
| `description` | Claude が委譲判断に使用する説明 | `コードレビューを実施` |
| `tools` | 許可ツール | `Read, Glob, Grep` |
| `model` | 使用モデル | `sonnet`, `haiku`, `opus` |
| `maxTurns` | 最大ターン数 | `10` |

### 7.3 活用例

Subagent を定義すると、Claude Code が必要に応じて自動的に委譲するか、明示的に指示できます:

```
code-reviewer エージェントを使って、今回の変更をレビューしてください
```

Subagent は `Ctrl+B` でバックグラウンド実行に切り替えられます。メインの作業を続けながら並行して調査を進めさせることができます。

> **公式ドキュメント**: [Sub-agents - Claude Code](https://docs.anthropic.com/en/docs/claude-code/sub-agents)

### 7.4 演習: カスタム Subagent を作成してレビューを実行する

コードレビュー専用の Subagent を作成し、第3コマの実装をレビューさせてみましょう。

#### 手順

1. Claude Code を起動:

```bash
cd /workspaces/kugelpos-backend/
claude
```

2. Subagent 定義ファイルの作成を依頼:

```
以下の内容で .claude/agents/code-reviewer.md を作成してください:

---
name: code-reviewer
description: コードの品質・セキュリティ・テストカバレッジをレビューする
tools: Read, Glob, Grep
model: sonnet
---

あなたはシニアコードレビュアーです。
指定されたファイルやディレクトリのコードを分析し、以下の観点で具体的な改善提案を報告してください:

1. 既存のコードパターンとの整合性
2. エラーハンドリングの適切さ
3. セキュリティリスク（入力バリデーション、SQL/NoSQLインジェクション等）
4. テストカバレッジの十分さ
```

3. Subagent を使ってレビューを実行:

```
code-reviewer エージェントを使って、services/cart/app/api/v1/cart.py をレビューしてください
```

Subagent が独立したコンテキストで分析を行い、結果をメインセッションに報告します。

> **ポイント**: Subagent は独自のコンテキストウィンドウで動作するため、メインの会話を圧迫しません。`model: sonnet` を指定することでコストを抑えつつ、十分なレビュー品質が得られます。

## Step 8: Agent Teams — 複数エージェントの並行協調作業

### 8.1 Agent Teams とは

Agent Teams は複数の Claude Code インスタンスを並行して協調させる実験的機能です。1つのセッションが **Team Lead** として機能し、複数の **Teammates** を統括します。

#### Subagent との違い

| 特性 | Subagents | Agent Teams |
|------|-----------|-------------|
| 通信 | メインへ結果報告のみ | Teammate 同士で直接通信可能 |
| 調整 | メインがすべて管理 | 自律的にタスクを claim |
| 最適用途 | 単発タスクの委譲 | 複数領域の並行実装・議論 |

### 8.2 有効化

環境変数を設定します（実験的機能）:

```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
claude
```

または `.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

### 8.3 使い方

自然言語でチーム構成を指示します:

```
チームを作成して、以下のモジュールを並行リファクタリングしてください:
- Teammate 1: cart サービスの決済処理
- Teammate 2: report サービスの集計パイプライン
- Teammate 3: テストコードの追加

実装前に計画の承認を求めてください。
```

Claude が自動的に Teammate を起動し、タスクを分配します。

### 8.4 操作方法

| 操作 | 説明 |
|------|------|
| `Shift+Up/Down` | Teammate の切り替え |
| `Shift+Tab` | Delegate モード（Lead が調整役に専念） |
| `Ctrl+T` | タスクリスト表示 |
| `Enter` | 選択した Teammate の詳細表示 |

### 8.5 活用シーン

**並行コードレビュー**:
```
チームを作成して PR #142 をレビューしてください:
- セキュリティ観点のレビュアー
- パフォーマンス観点のレビュアー
- テストカバレッジ観点のレビュアー
```

**競合仮説での調査**:
```
アプリが特定条件でクラッシュする問題を調査してください。
5人のエージェントを起動して、それぞれ異なる仮説を検証してください。
エージェント同士で議論して仮説を絞り込んでください。
```

> **注意**: Agent Teams は実験的機能です。セッション再開（`/resume`）との併用や、ネストされたチーム作成はサポートされていません。

> **公式ドキュメント**: [Agent Teams - Claude Code](https://docs.anthropic.com/en/docs/claude-code/agent-teams)

## Step 9: ヘッドレスモード — CI/CD やスクリプトでの自動実行

### 9.1 ヘッドレスモードとは

`claude -p` でClaude Code を非対話的に実行できます。CI/CD パイプラインやシェルスクリプトに組み込んで、コードレビュー・テスト修正・コミットメッセージ生成などを自動化できます。

### 9.2 基本的な使い方

```bash
# プロンプトを直接指定して実行
claude -p "services/cart/app/api/v1/cart.py を読んでエンドポイント一覧を出力して"

# 許可ツールを指定
claude -p "テストを実行して失敗を修正してください" \
  --allowedTools "Read,Edit,Bash(pipenv run pytest *)"

# JSON 形式で出力
claude -p "このプロジェクトの概要を教えて" --output-format json | jq '.result'
```

### 9.3 CI/CD での活用例

#### PR のセキュリティレビュー自動化

```bash
# GitHub Actions から呼び出す例
gh pr diff "$PR_NUMBER" | claude -p \
  --append-system-prompt "セキュリティエンジニアとしてレビューしてください" \
  --allowedTools "Read,Grep,Glob" \
  --output-format json | jq '.result'
```

#### コミットメッセージの自動生成

```bash
claude -p "ステージされた変更を確認して適切なコミットメッセージを作成してください" \
  --allowedTools "Bash(git diff *),Bash(git status *),Bash(git commit *)"
```

### 9.4 セッションの継続

```bash
# 最初の実行
claude -p "このコードベースのパフォーマンス問題を調査してください"

# 前回のセッションを継続
claude -p "データベースクエリに焦点を当てて分析してください" --continue
```

### 9.5 構造化出力

JSON Schema を指定して、構造化されたデータを取得できます:

```bash
claude -p "services/cart/app/api/v1/cart.py からエンドポイント情報を抽出してください" \
  --output-format json \
  --json-schema '{
    "type": "object",
    "properties": {
      "endpoints": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "method": {"type": "string"},
            "path": {"type": "string"},
            "description": {"type": "string"}
          }
        }
      }
    }
  }'
```

> **公式ドキュメント**: [Headless Mode - Claude Code](https://docs.anthropic.com/en/docs/claude-code/headless)

### 9.6 演習: ヘッドレスモードでエンドポイント情報を抽出する

`claude -p` を使って、cart サービスのエンドポイント情報を構造化データとして抽出してみましょう。

#### 手順

1. 基本的なヘッドレス実行:

```bash
cd /workspaces/kugelpos-backend/
claude -p "services/cart/app/api/v1/cart.py を読んで、定義されているAPIエンドポイントを一覧してください"
```

結果がターミナルに直接出力されます。

2. JSON 形式で構造化データを取得:

```bash
claude -p "services/cart/app/api/v1/cart.py からエンドポイント情報を抽出してください" \
  --output-format json \
  --json-schema '{
    "type": "object",
    "properties": {
      "endpoints": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "method": {"type": "string"},
            "path": {"type": "string"},
            "description": {"type": "string"}
          }
        }
      }
    }
  }'
```

3. 出力を jq で整形:

```bash
claude -p "services/cart/app/api/v1/cart.py からエンドポイント情報を抽出してください" \
  --output-format json | jq '.result'
```

> **ポイント**: ヘッドレスモードはシェルスクリプトや CI/CD パイプラインに組み込めます。`--json-schema` を指定すると、決まった形式でデータを抽出でき、後続の処理に渡しやすくなります。

## 設定の全体像

本プロジェクトでの設定ファイル構成をまとめます:

```
kugelpos-backend/
├── CLAUDE.md                          # プロジェクトの知識（チーム共有）
├── CLAUDE.local.md                    # 個人メモ（非共有）
├── .mcp.json                          # MCP サーバー設定（チーム共有）
├── .claude/
│   ├── settings.json                  # Permission・Hooks（チーム共有）
│   ├── settings.local.json            # 個人の Permission（非共有）
│   ├── commands/                      # カスタムコマンド（チーム共有）
│   │   ├── build.md
│   │   ├── test-guide.md
│   │   ├── deploy.md
│   │   └── speckit.*.md
│   ├── skills/                        # スキル（チーム共有）
│   │   └── pr-review/
│   │       └── SKILL.md
│   ├── agents/                        # カスタム Subagent（チーム共有）
│   │   └── code-reviewer.md
│   └── rules/                         # パス別ルール（チーム共有）
│       ├── mongodb-aggregation.md
│       └── async-testing.md
└── services/
    └── ...
```

## 機能の選択ガイド

| やりたいこと | 使う機能 |
|------------|---------|
| プロジェクトの知識をAIに共有 | CLAUDE.md |
| 繰り返し作業の定型化 | カスタムコマンド / スキル |
| ファイル種別ごとのルール適用 | Rules |
| GitHub 等の外部ツール連携 | MCP サーバー |
| ファイル編集時の自動フォーマット | Hooks |
| AIの操作範囲の制御 | Permission 設定 |
| 単発タスクの委譲・並行調査 | Subagents |
| 複数領域の並行実装・協調作業 | Agent Teams |
| CI/CD やスクリプトでの自動実行 | ヘッドレスモード |

## 今後の学習リソース

- [Claude Code 公式ドキュメント（日本語）](https://docs.anthropic.com/ja/docs/claude-code/overview)
  - [Memory（CLAUDE.md・Rules）](https://docs.anthropic.com/ja/docs/claude-code/memory)
  - [Skills](https://docs.anthropic.com/ja/docs/claude-code/skills)
  - [Sub-agents](https://docs.anthropic.com/ja/docs/claude-code/sub-agents)
  - [Agent Teams](https://docs.anthropic.com/ja/docs/claude-code/agent-teams)
  - [MCP](https://docs.anthropic.com/ja/docs/claude-code/mcp)
  - [Hooks](https://docs.anthropic.com/ja/docs/claude-code/hooks)
  - [Permissions](https://docs.anthropic.com/ja/docs/claude-code/permissions)
  - [Headless Mode](https://docs.anthropic.com/ja/docs/claude-code/headless)
  - [Settings](https://docs.anthropic.com/ja/docs/claude-code/settings)

## まとめ

このセミナーで学んだこと:
- **環境構築**: GitHub Codespaces での開発環境
- **仕様駆動開発**: Specify + Claude Code による仕様→計画→実装→テストのフロー
- **負荷試験**: Locust によるシナリオ作成・実行・分析
- **Claude Code の活用**: CLAUDE.md、カスタムコマンド、スキル、Rules、MCP、Hooks、Permission、Subagents、Agent Teams、ヘッドレスモード

Claude Code は単なるコード生成ツールではなく、チームの開発プロセスに組み込むことで最大の効果を発揮します。CLAUDE.md でプロジェクトの知識を共有し、カスタムコマンドで作業を定型化し、Subagents や Agent Teams で並行作業を加速し、ヘッドレスモードで CI/CD に組み込むことで、AI と人間が協働する開発体制を構築できます。
