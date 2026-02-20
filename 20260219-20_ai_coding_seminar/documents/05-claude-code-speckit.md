# Claude Code + Spec Kit

## AI駆動開発と仕様駆動開発

---

## 用語について

本スライドでは「Spec Kit」「specify」「speckit」という似た名称が登場します。これらはすべて同じツールを指しますが、文脈によって使い分けられています。

| 表記 | 文脈 | 説明 |
|------|------|------|
| **Spec Kit** | プロダクト名 | GitHubが公開する仕様駆動開発（SDD）ツールキットの正式名称 |
| `specify` | CLIコマンド | ターミナルで実行するコマンド名（例: `specify init`, `specify check`） |
| `/speckit.*` | スラッシュコマンド | Claude Code内で使用するコマンドのプレフィックス（例: `/speckit.specify`） |
| `specify-cli` | パッケージ名 | `uv tool install specify-cli` でインストールする際のパッケージ名 |

> **補足**: Docker にたとえると、「Docker」がプロダクト名、`docker` がCLIコマンド名であるのと同様の関係です。

---

## 1. 全体像

Spec Kit と Claude Code を組み合わせると、「仕様を書く → 計画を立てる → タスクに分解する → AIが実装する」という仕様駆動開発（SDD）のワークフローを実現できます。

開発者が自然言語で要件を伝えると、Claude Code が `/speckit.*` スラッシュコマンドを通じて仕様書・計画書・タスクを順番に生成し、最後に実装まで行います。

### ワークフローの全体フロー

```mermaid
graph LR
    A["開発者<br/>要件を記述"] -->|"/speckit.specify"| B["spec.md<br/>仕様書"]
    B -->|"/speckit.plan"| C["plan.md<br/>実装計画"]
    C -->|"/speckit.tasks"| D["tasks.md<br/>タスク一覧"]
    D -->|"/speckit.implement"| E["実装コード<br/>テストコード"]

    style A fill:#ffffcc
    style B fill:#99ccff
    style C fill:#99ccff
    style D fill:#99ccff
    style E fill:#ccffcc
```

### 生成される成果物

各スラッシュコマンドを実行すると、`specs/{番号}-{機能名}/` ディレクトリに以下のファイルが生成されます。

| 成果物 | 生成コマンド | 内容 |
|--------|-------------|------|
| `spec.md` | `/speckit.specify` | ユーザーストーリー、受入条件、優先度 |
| `plan.md` | `/speckit.plan` | 技術スタック、アーキテクチャ、フェーズ別計画 |
| `tasks.md` | `/speckit.tasks` | 依存関係付きのタスクチェックリスト |
| 実装コード | `/speckit.implement` | FastAPI実装、Pydanticモデル、pytestテスト |

```
specs/
└── 001-add-daily-report/     ← /speckit.specify で自動作成
    ├── spec.md               ← 仕様書
    ├── plan.md               ← 実装計画
    ├── tasks.md              ← タスク一覧
    └── research.md           ← 調査結果（必要な場合）
```

**ポイント**:
- Claude Code が AI による実装を担当し、Spec Kit のスラッシュコマンドが開発のワークフローを構造化する
- 各ステップの成果物が次のステップの入力になるため、仕様と実装の一貫性が保たれる

---

## 2. Claude Code とは？

Claude Code は、Anthropic が提供する AI 駆動のコマンドライン開発ツールです。ターミナル上で自然言語の指示を与えると、プロジェクトの構造を理解した上でコードの生成・編集・テスト・デバッグを行います。さらに Git/GitHub 操作やシェルコマンドの実行にも対応しており、Azureへのデプロイやdocker操作など、ターミナルで実行できる操作は基本的にすべて Claude Code から指示できます。

```mermaid
graph LR
    A[開発者] -->|自然言語で指示| B[Claude Code CLI]

    B --> C[プロジェクト理解<br/>ファイル構造・依存関係分析]
    B --> D[コード生成・編集<br/>FastAPI/Pydantic/pytest]
    B --> E[テスト実行<br/>pytest自動実行]
    B --> F[デバッグ支援<br/>エラー解析・修正提案]
    B --> G[Git/GitHub操作<br/>commit/PR作成]
    B --> H[シェルコマンド実行<br/>デプロイ/Docker等]

    C --> I[成果物<br/>実装コード]
    D --> I
    E --> J[成果物<br/>テストコード]
    F --> K[成果物<br/>修正済みコード]
    G --> L[成果物<br/>コミット・PR]
```

### 主な機能

| 機能 | 説明 | 使用例 |
|------|------|--------|
| **コード生成** | 自然言語から実装コード生成 | 「売上レポートAPIを追加して」 |
| **コード編集** | 既存コードのリファクタリング | 「この関数を async/await に変更して」 |
| **テスト生成** | pytest テストケース生成 | 「このエンドポイントのテストを書いて」 |
| **デバッグ** | エラー解析と修正提案 | 「このエラーの原因を調べて」 |
| **Git/GitHub操作** | コミット、ブランチ、PR作成、Issue確認 | 「変更をコミットしてPRを作成して」 |
| **シェルコマンド実行** | ターミナルで実行可能な操作全般 | 「Azureにデプロイして」「dockerを再起動して」 |

---

## 3. Claude Code の動作メカニズム

Claude Code は「プロジェクト全体を読み取り → AI に問い合わせ → ファイルを操作する」という流れで動作します。開発者がターミナルで指示を入力すると、Claude Code はまずプロジェクトのファイル構造や既存コードを解析し、その情報とともにリクエストを Claude API へ送信します。API から返ってきたコードを、Claude Code がファイルへ書き込みます。

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant CLI as Claude Code CLI
    participant AI as Claude API<br/>(LLM)
    participant FS as ファイルシステム
    participant Git as Git

    Dev->>CLI: "カート作成APIを追加して"

    CLI->>FS: プロジェクト構造読み取り
    FS-->>CLI: services/cart/app/routers/<br>services/cart/app/schemas/

    CLI->>Git: git diff（最近の変更）
    Git-->>CLI: 最近のコミット情報

    CLI->>AI: プロンプト送信<br/>（要件 + プロジェクト構造 + 既存コード）

    AI->>AI: コード生成<br/>FastAPI + Pydantic

    AI-->>CLI: 生成コード<br/>router.py, schemas.py

    CLI->>FS: ファイル書き込み
    CLI->>Git: git add

    CLI-->>Dev: 完了報告<br/>「カート作成APIを追加しました」
```

**ポイント**:
- コンテキスト理解 — プロジェクト全体の構造を解析し、既存の命名規則やコードスタイルを踏襲する
- ファイル操作 — 必要なファイルの作成・編集を自動で行う（開発者に確認を求めたうえで実行する）
- テスト実行 — pytest などのテストコマンドを実行し、結果を確認できる

---

## 4. Spec Kit とは？

Spec Kit は GitHub が公開する仕様駆動開発（SDD: Specification-Driven Development）ツールキットです。`specify` CLI でプロジェクトを初期化すると、Claude Code 向けのスラッシュコマンドが `.claude/commands/` に配置されます。これらのコマンドを順番に実行することで、仕様書 → 実装計画 → タスク分解 → 実装という開発ワークフローを構造的に進められます。

```mermaid
graph TB
    subgraph "Spec Kit（Spec-Driven Development Toolkit）"
        A[specify CLI]
    end

    A --> B[init<br/>プロジェクト初期化]
    A --> C[check<br/>ツール確認]

    B --> D[.claude/commands/<br/>スラッシュコマンド配置]

    D --> E["/speckit.constitution"]
    D --> F["/speckit.specify"]
    D --> G["/speckit.plan"]
    D --> H["/speckit.tasks"]
    D --> I["/speckit.implement"]
```

### 主な機能

| コマンド | 説明 | 生成物 |
|---------|------|--------|
| `specify init . --ai claude` | プロジェクト初期化 | `.claude/commands/` にスラッシュコマンド配置 |
| `specify check` | 必要なツールの確認 | （画面に確認結果を表示） |
| `/speckit.constitution` | プロジェクト原則定義 | `.specify/memory/constitution.md` |
| `/speckit.specify` | 仕様書作成 | `specs/{番号}-{機能名}/spec.md` |
| `/speckit.plan` | 実装計画策定 | `specs/{番号}-{機能名}/plan.md` |
| `/speckit.tasks` | タスク分解 | `specs/{番号}-{機能名}/tasks.md` |
| `/speckit.implement` | 実装実行 | 実装コード・テストコード |

---

## 5. Claude Code と Spec Kit の連携フロー

ここまでの内容をまとめて、実際の開発で Claude Code と Spec Kit をどう組み合わせて使うかを時系列で見てみましょう。開発者が Claude Code のターミナルでスラッシュコマンドを実行するたびに、仕様書や計画書が `specs/` ディレクトリに生成されていきます。

> **補足**: `/speckit.constitution` はプロジェクト全体の原則を定義するコマンドで、プロジェクト初期に一度だけ実行します。機能を追加するたびに実行する必要はありません。

### 機能追加時のフロー

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant Claude as Claude Code
    participant FS as specs/{番号}-{機能名}/

    Dev->>Claude: /speckit.specify<br/>「ポイント機能を追加したい」

    Claude->>FS: spec.md 生成<br/>ユーザーストーリー・受入条件

    Dev->>Claude: /speckit.plan<br/>「実装計画を策定」

    Claude->>FS: plan.md 生成<br/>Phase別の実装計画

    Dev->>Claude: /speckit.tasks<br/>「タスクに分解」

    Claude->>FS: tasks.md 生成<br/>依存関係付きタスクリスト

    Dev->>Claude: /speckit.implement<br/>「Phase 1を実装」

    Claude->>Claude: コード生成・テスト作成

    Claude-->>Dev: Phase 1実装完了
```

**ポイント**:
- Spec Kit のスラッシュコマンドが開発ワークフローの各ステップを構造化する
- Claude Code が仕様書・計画書の生成と、計画に基づく実装の両方を担当する
- 各ステップの成果物（spec.md → plan.md → tasks.md）が次のステップの入力になる

---

## 6. 仕様駆動開発 vs 実装駆動開発

ソフトウェア開発のアプローチには大きく「実装駆動」と「仕様駆動」の2つがあります。Spec Kit は仕様駆動のアプローチを採用しています。それぞれの特徴を比較してみましょう。

### 実装駆動開発（Implementation-First）

```mermaid
graph LR
    A[要件<br/>口頭・チャット] --> B[いきなり実装]
    B --> C[動作確認]
    C -->|問題あり| B
    C -->|OK| D[完了]

    style B fill:#ffcccc
```

- 仕様書がないまま実装を始める
- 要件の認識ずれが実装後に発覚しがち
- 「何を作るか」と「どう作るか」が混在する

---

### 仕様駆動開発（Specification-First）

```mermaid
graph LR
    A[要件] --> B["/speckit.specify<br/>仕様書作成"]
    B --> C["/speckit.plan<br/>実装計画策定"]
    C --> D["/speckit.tasks<br/>タスク分解"]
    D --> E["/speckit.implement<br/>実装実行"]
    E --> F[完了]

    style B fill:#ccffcc
    style C fill:#ccffcc
    style D fill:#ccffcc
```

- 仕様書を先に書くことで、要件の漏れや曖昧さを実装前に発見できる
- 計画とタスク分解により、作業の見通しが立つ
- 各ステップの成果物がレビュー可能なドキュメントとして残る

---

### 比較表

| 観点 | 実装駆動 | 仕様駆動（Spec Kit） |
|------|---------|---------------------|
| 開発の起点 | コードを書き始める | 仕様書（spec.md）を書く |
| 要件の明確化 | 実装しながら | 実装前に（/speckit.clarify） |
| 計画 | 頭の中で | plan.md として文書化 |
| タスク管理 | 都度判断 | tasks.md で一覧化 |
| レビュー | コードレビューのみ | 仕様→計画→コードの各段階で可能 |

---

## 7. 実践例: 売上レポートAPI追加

ここでは「Report Service に日次売上レポートAPI を追加する」という具体例を通じて、Spec Kit のワークフローを最初から最後まで見ていきます。

### Step 1: 仕様書作成（/speckit.specify）

Claude Code のターミナルで `/speckit.specify` を実行し、要件を伝えます。

```
> /speckit.specify
  Report Serviceに日次売上レポート取得APIを追加したい。
  テナント・店舗・日付範囲を指定して、売上合計と取引件数を返す。
```

Claude Code が対話的に要件を確認し、`specs/001-daily-sales-report/spec.md` を生成します。

```
specs/001-daily-sales-report/
└── spec.md          ← ユーザーストーリー、受入条件、優先度
```

---

### Step 2: 実装計画策定（/speckit.plan）

```
> /speckit.plan
```

spec.md を入力として、技術的な実装計画を生成します。

```
specs/001-daily-sales-report/
├── spec.md
├── plan.md          ← Phase別の実装計画
└── research.md      ← 調査結果（必要な場合）
```

---

### Step 3: タスク分解（/speckit.tasks）

```
> /speckit.tasks
```

plan.md と spec.md から、依存関係付きのタスクリストを生成します。

```
specs/001-daily-sales-report/
├── spec.md
├── plan.md
├── research.md
└── tasks.md         ← 実行可能なタスクチェックリスト
```

tasks.md の内容例:

```markdown
## Phase 1: Setup
- [ ] [T001] プロジェクト構成確認

## Phase 2: User Stories (P1)
- [ ] [T002] [US1] Pydantic レスポンスモデル作成 `schemas/reports.py`
- [ ] [T003] [US1] MongoDB aggregation パイプライン実装 `services/sales_report.py`
- [ ] [T004] [US1] FastAPI エンドポイント追加 `routers/reports.py`
- [ ] [T005] [US1] pytest テスト作成 `tests/test_sales_report.py`
```

---

### Step 4: 実装実行（/speckit.implement）

```
> /speckit.implement
```

Claude Code が tasks.md に従って Phase ごとに実装を進めます。完了したタスクは `[X]` に更新されます。

生成されるファイルの例:
- `services/report/app/schemas/reports.py` — Pydantic レスポンスモデル
- `services/report/app/services/sales_report.py` — ビジネスロジック
- `services/report/app/routers/reports.py` — FastAPI エンドポイント
- `services/report/tests/test_sales_report.py` — pytest テスト

---

### Step 5: 動作確認

```bash
# テスト実行
cd services/report
pipenv run pytest tests/test_sales_report.py -v

# Swagger UI で API 確認
# http://localhost:8004/docs
```

---

## 8. Claude Code のプロンプト例

Spec Kit のワークフロー以外にも、Claude Code は自然言語のプロンプトで直接指示を出してコード生成・リファクタリング・テスト生成・デバッグを行えます。効果的なプロンプトの書き方をいくつか紹介します。

### コード生成

```
「Report Serviceに以下のエンドポイントを追加してください：

エンドポイント: POST /api/v1/reports/generate
機能: 日次レポートを手動生成する
パラメータ:
  - tenant_code (string, required)
  - store_code (string, required)
  - report_date (date, required)
レスポンス:
  - report_id (string)
  - status (string)

実装要件:
  - ReportManagerを使用してレポート生成
  - MongoDB daily_reportsコレクションに保存
  - エラーハンドリング追加
  - pytest テストも一緒に生成」
```

---

### リファクタリング

```
「services/cart/app/services/cart_service.pyの
add_item_to_cartメソッドをリファクタリングしてください：

改善点:
  - 複雑なネストを減らす
  - エラーハンドリングを分離
  - ビジネスロジックと状態管理を分離
  - 型ヒントを追加
  - docstringを追加」
```

---

### テスト生成

```
「services/cart/app/routers/cart.pyの
全エンドポイントに対するpytestテストを生成してください：

テスト要件:
  - 正常系・異常系両方をカバー
  - モック使用（MongoDBは実際に接続）
  - エッジケースも含む
  - テストデータはfixtureで定義
  - テストファイル名: test_cart_router.py」
```

---

### デバッグ

```
「services/report/tests/test_sales_report.pyの
test_sales_report_multi_terminalテストが失敗します。

エラーメッセージ:
AssertionError: assert 8720 == 2180

原因を調査して修正してください。
MongoDB aggregation pipelineの問題の可能性があります。」
```

---

## 9. Spec Kit のコマンド詳細

Spec Kit には CLI コマンド（`specify`）と Claude Code のスラッシュコマンド（`/speckit.*`）の2種類があります。CLI はプロジェクトの初期化と環境確認に使い、スラッシュコマンドは Claude Code のターミナル内で開発ワークフローを進めるために使います。

### specify init（プロジェクト初期化）

```bash
# 既存プロジェクトを現在のディレクトリで初期化（セミナーで使用）
specify init --here --ai claude

# 既存プロジェクトを指定ディレクトリで初期化（上書き・Git操作なし）
specify init . --ai claude --no-git --force

# 新規プロジェクトを作成して初期化
specify init my-project --ai claude

# 対応AIエージェント: claude, gemini, copilot, cursor-agent, qwen 等
```

初期化すると以下が作成されます:
- `.claude/commands/speckit.*.md` — 9個のスラッシュコマンドファイル
- `.specify/memory/constitution.md` — プロジェクト原則テンプレート
- `.specify/templates/` — 仕様書・計画書のテンプレート
- `.specify/scripts/` — 内部処理用スクリプト

---

### specify check（環境確認）

```bash
# 必要なツールがインストールされているか確認
specify check
```

Git、Claude Code、その他の依存ツールが正しくインストールされているかを確認します。

---

### スラッシュコマンド一覧

`specify init` 後、Claude Code で以下のスラッシュコマンドが利用可能になります。

| コマンド | 用途 | 生成物 |
|---------|------|--------|
| `/speckit.constitution` | プロジェクト原則定義 | `.specify/memory/constitution.md` |
| `/speckit.specify` | 仕様書作成 | `spec.md` + `checklists/requirements.md` |
| `/speckit.clarify` | 曖昧な要件の明確化 | `spec.md` を更新 |
| `/speckit.plan` | 実装計画策定 | `plan.md`, `research.md`, `data-model.md` |
| `/speckit.tasks` | タスク分解 | `tasks.md` |
| `/speckit.analyze` | 整合性分析（読み取り専用） | 分析レポートを表示 |
| `/speckit.checklist` | 品質チェックリスト生成 | `checklists/{domain}.md` |
| `/speckit.implement` | 実装実行 | 実装コード + tasks.md 更新 |
| `/speckit.taskstoissues` | GitHub Issue 作成 | tasks.md → GitHub Issues |

---

## 10. Claude Code + Spec Kit のベストプラクティス

実際の開発で Spec Kit を使う際の推奨ワークフローをまとめます。基本は「specify → plan → tasks → implement」の順に進め、テストが通ったらコミットします。

```mermaid
graph TB
    A[開発開始] --> B["Step 1: /speckit.constitution<br/>プロジェクト原則定義（初回のみ）"]

    B --> C[Step 2: /speckit.specify<br/>仕様書作成]

    C --> D[Step 3: /speckit.plan<br/>実装計画策定]

    D --> E[Step 4: /speckit.tasks<br/>タスク分解]

    E --> F[Step 5: /speckit.implement<br/>Phase別実装]

    F --> G[Step 6: テスト実行<br/>pytest]

    G -->|失敗| H[Claude Code<br/>デバッグ・修正]
    H --> G

    G -->|成功| I[次のPhase?]

    I -->|Yes| F
    I -->|No| J[Step 7: コミット<br/>git commit]

    J --> K[完了]
```

---

## 11. 開発効率の比較

同じタスク（売上レポートAPI追加）を従来の手動開発と Spec Kit を使った開発で比較すると、開発時間の大幅な短縮が見込めます。特に仕様設計・実装・テストコード作成の工程で AI による自動化の効果が大きくなります。

```mermaid
gantt
    title 売上レポートAPI追加 — 開発時間の比較
    dateFormat  HH:mm
    axisFormat %H:%M

    section 従来: 設計
    仕様設計                      :a1, 00:00, 30m

    section 従来: 実装
    Pydanticモデル作成             :a2, 00:30, 20m
    FastAPIエンドポイント          :a3, 00:50, 40m
    ビジネスロジック               :a4, 01:30, 60m

    section 従来: テスト
    テストコード作成               :a5, 02:30, 40m
    テスト実行・修正               :a6, 03:10, 30m

    section 従来: レビュー
    コードレビュー修正             :a7, 03:40, 30m

    section AI駆動: 設計
    仕様書作成（specify）          :b1, 00:00, 15m

    section AI駆動: 計画
    実装計画策定（plan）           :b2, 00:15, 10m
    タスク分解（tasks）            :b3, 00:25, 5m

    section AI駆動: 実装
    AI実装（implement）            :b4, 00:30, 20m

    section AI駆動: テスト
    テスト実行・修正               :b5, 00:50, 15m

    section AI駆動: レビュー
    コード確認                     :b6, 01:05, 10m
```

- 従来の手動開発: 約4時間10分
- Claude Code + Spec Kit: 約1時間15分

> **補足**: 上記は目安です。タスクの複雑さや開発者の経験によって所要時間は変わります。

---

## 12. 品質管理のためのオプショナルコマンド

Spec Kit には、メインのワークフロー（specify → plan → tasks → implement）に加えて、仕様の品質を高めるためのオプショナルコマンドが用意されています。特に大きな機能や複数人で開発する場合に効果的です。

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant Claude as Claude Code
    participant FS as specs/{番号}-{機能名}/

    Dev->>Claude: /speckit.specify<br/>「要件を記述」

    Claude->>FS: spec.md 生成

    Dev->>Claude: /speckit.clarify<br/>「曖昧な要件を明確化」

    Claude->>Dev: 最大5つの質問を提示

    Dev->>Claude: 質問に回答

    Claude->>FS: spec.md 更新（回答を反映）

    Dev->>Claude: /speckit.plan

    Claude->>FS: plan.md 生成

    Dev->>Claude: /speckit.tasks

    Claude->>FS: tasks.md 生成

    Dev->>Claude: /speckit.analyze<br/>「整合性分析」

    Claude-->>Dev: 分析レポート表示<br/>（ファイルは変更しない）

    Dev->>Claude: /speckit.checklist<br/>「セキュリティ観点でチェック」

    Claude->>FS: checklists/security.md 生成
```

| コマンド | 目的 | タイミング |
|---------|------|-----------|
| `/speckit.clarify` | 曖昧な要件を質問形式で明確化し、spec.md に反映 | spec.md 作成後、plan の前 |
| `/speckit.analyze` | spec.md / plan.md / tasks.md 間の整合性を検証（読み取り専用） | tasks.md 作成後 |
| `/speckit.checklist` | 特定の観点（セキュリティ、UX 等）でのチェックリスト生成 | いつでも |

---

## 13. まとめ

Claude Code と Spec Kit はそれぞれ異なる役割を持ち、組み合わせることで「仕様に基づいた AI 駆動開発」を実現します。

### Claude Code の役割

| 役割 | 説明 | 効果 |
|------|------|------|
| **コード生成** | 自然言語から実装コード自動生成 | 開発時間短縮 |
| **リファクタリング** | コード品質向上の提案・実行 | 保守性向上 |
| **テスト生成** | pytest テストケース自動生成 | テストカバレッジ向上 |
| **デバッグ** | エラー解析と修正提案 | バグ修正時間短縮 |

---

### Spec Kit の役割

| 役割 | 説明 | 効果 |
|------|------|------|
| **ワークフロー管理** | 仕様駆動開発の標準化されたフローを提供 | 開発プロセスの統一 |
| **仕様書生成** | 自然言語から構造化された仕様書を生成 | 要件の明確化 |
| **計画策定** | 実装計画とタスク分解を自動化 | 計画の漏れ削減 |
| **品質管理** | 曖昧さの排除と整合性チェック | 仕様と実装の一貫性 |

---

### 組み合わせの価値

```mermaid
graph TB
    A[Claude Code<br/>AI駆動開発] --> C[開発速度向上]
    B[Spec Kit<br/>仕様駆動開発] --> C

    C --> D[統一されたワークフローで<br/>成果物の品質を維持]
    C --> E[仕様書による要件漏れの防止]

    style C fill:#ccffcc
```

---

### 場面による使い分け

| 場面 | アプローチ | 流れ |
|------|-----------|------|
| 新機能開発 | Spec Kit | spec.md で要件を明文化 → plan → tasks → implement |
| バグ修正・リファクタリング | GitHub Issue ドリブン | Claude Code と対話して修正プランを立案 → GitHub Issue 化 → 実装 |
| チーム開発 | 上記を統一運用 | 誰が開発しても同じワークフローを通るため、成果物の品質にばらつきが出にくい。仕様書や Issue に作業記録が残り、後から経緯を追跡できる |

---

## 14. 実践演習の流れ

セミナー第3コマでは、ここまで学んだ Claude Code + Spec Kit のワークフローを実際に体験します。以下の流れに沿って、KugelPOS に新しい API を追加する演習を行います。

### セミナー第3コマ（Claude Code + Spec Kit 実践）

```mermaid
graph TB
    A[演習開始] --> B[Step 1: 環境確認<br/>specify check]

    B --> C[Step 2: プロジェクト原則定義<br/>/speckit.constitution]

    C --> D[Step 3: 仕様書作成<br/>/speckit.specify]

    D --> E[Step 4: 実装計画策定<br/>/speckit.plan]

    E --> F[Step 5: タスク分解<br/>/speckit.tasks]

    F --> G[Step 6: 実装実行<br/>/speckit.implement]

    G --> H[Step 7: テスト実行<br/>pytest]

    H --> I[Step 8: 動作確認<br/>FastAPI /docs]

    I --> J[演習完了<br/>GitHubにPR作成]
```


