# Git および GitHub

## バージョン管理とチーム開発

---

## 1. Gitとは？

Git は、ソースコードの変更履歴を記録・管理する分散型バージョン管理システムです。
2005年にLinuxカーネルの開発者 Linus Torvalds によって作成され、現在では世界中のソフトウェア開発で最も広く使用されています。

### バージョン管理が解決する課題

ソフトウェア開発では、日々コードが変更されます。バージョン管理がないと以下のような問題が発生します：

- **ファイル名の混乱** — `report_v2_final_fix2.py` のようなファイルが増殖する
- **変更履歴が不明** — いつ、誰が、なぜ変更したのか分からない
- **巻き戻しが困難** — 「昨日の状態に戻したい」ができない
- **チーム作業の衝突** — 同じファイルを複数人が同時に編集すると上書きが発生する

### バージョン管理なし vs あり

```mermaid
graph LR
    subgraph "❌ バージョン管理なし"
        A1["report_v1.py"]
        A2["report_v2.py"]
        A3["report_v2_final.py"]
        A4["report_v2_final_fix.py"]
        A5["report_v2_final_fix2.py"]
        A1 --> A2 --> A3 --> A4 --> A5
    end

    subgraph "✅ Gitによるバージョン管理"
        B1["report.py<br/>commit: a1b2c3"]
        B2["report.py<br/>commit: d4e5f6"]
        B3["report.py<br/>commit: g7h8i9"]
        B1 --> B2 --> B3
    end

    style A1 fill:#ffcccc
    style A2 fill:#ffcccc
    style A3 fill:#ffcccc
    style A4 fill:#ffcccc
    style A5 fill:#ffcccc
    style B1 fill:#ccffcc
    style B2 fill:#ccffcc
    style B3 fill:#ccffcc
```

Gitを使えば、ファイルは1つのまま、すべての変更履歴がコミットとして記録されます。任意の時点に戻したり、変更の差分を確認することが容易になります。

### 集中型 vs 分散型

バージョン管理システムには大きく分けて「集中型」と「分散型」の2種類があります。Gitは分散型に分類されます。

```mermaid
graph TB
    subgraph "集中型（SVN）"
        S["中央サーバー<br/>リポジトリ"]
        S1["開発者A<br/>作業コピーのみ"]
        S2["開発者B<br/>作業コピーのみ"]
        S --> S1
        S --> S2
    end

    subgraph "分散型（Git）"
        G["GitHub<br/>リモートリポジトリ"]
        G1["開発者A<br/>完全なリポジトリ"]
        G2["開発者B<br/>完全なリポジトリ"]
        G --> G1
        G --> G2
    end

    style S fill:#ffddcc
    style G fill:#ccffcc
    style G1 fill:#ccffcc
    style G2 fill:#ccffcc
```

| 項目 | 集中型（SVN） | 分散型（Git） |
|------|--------------|--------------|
| **リポジトリ** | サーバーに1つだけ | 各開発者がローカルに完全コピーを保持 |
| **オフライン作業** | 不可（サーバー接続が必要） | 可能（ローカルでコミット・ブランチ操作） |
| **速度** | ネットワーク依存 | ローカル操作は高速 |
| **バックアップ** | サーバー障害で全履歴喪失リスク | 各開発者のローカルに完全な履歴 |
| **ブランチ** | 重い（ディレクトリコピー） | 軽い（ポインタ移動のみ） |
| **代表的ツール** | SVN, CVS | **Git**, Mercurial |

**ポイント**:
- 分散型では各開発者がリポジトリの完全なコピーを持つため、サーバーに接続できなくても作業を続けられる
- Gitのブランチはポインタの移動だけなので、非常に高速で軽量

---

## 2. Gitの基本概念

Gitでは、ファイルの変更が記録されるまでにローカルPC上の3つの領域を経由します。さらに、チームで共有するためにリモートリポジトリが加わり、合計4つの領域で構成されます。

### ローカルの3層構造とリモートリポジトリ

```mermaid
graph LR
    subgraph "ローカルPC"
        A["ワーキングツリー<br/>（作業ディレクトリ）"] -->|"git add"| B["ステージングエリア<br/>（インデックス）"]
        B -->|"git commit"| C["ローカルリポジトリ<br/>（.git/）"]
    end
    subgraph "リモート"
        D["リモートリポジトリ<br/>（GitHub）"]
    end
    C -->|"git push"| D
    D -->|"git pull"| A

    style A fill:#ffffcc
    style B fill:#ffddcc
    style C fill:#ccffcc
    style D fill:#99ccff
```

| 概念 | 説明 | 場所 |
|------|------|------|
| **ワーキングツリー** | 実際にファイルを編集する作業領域。普段目にするファイルそのもの | プロジェクトディレクトリ |
| **ステージングエリア** | 次のコミットに含める変更を準備する領域。`git add` で変更を登録する | `.git/index` |
| **ローカルリポジトリ** | コミット履歴が保存される領域。`git commit` で確定される | `.git/` ディレクトリ |
| **リモートリポジトリ** | チームで共有するサーバー上のリポジトリ。`git push` で送信する | GitHub等 |

ステージングエリアがあることで、1つのファイル内の一部の変更だけをコミットに含めたり、関連する変更だけをまとめて1つのコミットにすることができます。

**ポイント**:
- 変更の流れ: 編集 → `git add`（ステージング）→ `git commit`（記録）→ `git push`（共有）
- `git status` コマンドで、各領域にどの変更があるかを常に確認できる

---

## 3. コミットとは？

コミット（commit）は、ある時点でのプロジェクト全体のスナップショットです。ゲームの「セーブポイント」に例えると分かりやすく、いつでも過去のコミットの状態に戻ることができます。

コミットを重ねることで、プロジェクトの変更履歴が時系列で記録されていきます。

### コミットの連なり（履歴）

```mermaid
gitGraph
    commit id: "a1b2c3" tag: "初期コミット"
    commit id: "d4e5f6"
    commit id: "g7h8i9"
    commit id: "j1k2l3" tag: "HEAD"
```

各コミットは親コミット（直前のコミット）への参照を持っており、これによって履歴の連鎖が形成されます。`HEAD` は「現在自分がいるコミット」を示すポインタです。

### コミットに含まれる情報

| 項目 | 説明 | 例 |
|------|------|-----|
| **ハッシュ（SHA-1）** | コミットの一意な識別子 | `a1b2c3d4e5f6...` |
| **著者（Author）** | コミットを作成した人 | `Taro Yamada <taro@example.com>` |
| **日時** | コミット作成日時 | `2025-11-10 14:30:00 +0900` |
| **メッセージ** | 変更内容の説明 | `feat: Add sales report endpoint` |
| **差分（Diff）** | 前回コミットからの変更内容 | ファイルの追加・変更・削除 |
| **親コミット** | 直前のコミットへの参照 | `d4e5f6...` |

### 良いコミットメッセージの書き方

コミットメッセージは「なぜこの変更をしたか」が後から分かるように書きます。KugelPOSプロジェクトでは Conventional Commits の形式（`type: description`）を採用しています。

| プレフィックス | 用途 | 例 |
|--------------|------|-----|
| **`feat:`** | 新機能の追加 | `feat: Add daily sales summary endpoint` |
| **`fix:`** | バグ修正 | `fix: Correct tax calculation for mixed-rate items` |
| **`docs:`** | ドキュメントの変更 | `docs: Update API documentation for cart service` |
| **`refactor:`** | リファクタリング | `refactor: Simplify cart state machine logic` |
| **`test:`** | テストの追加・修正 | `test: Add unit tests for payment service` |

```bash
# ✅ 良い例（変更の意図が明確）
git commit -m "feat: Add daily sales summary endpoint"
git commit -m "fix: Correct tax calculation for mixed-rate items"
git commit -m "docs: Update API documentation for cart service"

# ❌ 悪い例（意図が不明）
git commit -m "fix"
git commit -m "update"
git commit -m "作業中"
```

**ポイント**:
- 小さく意味のある単位でコミットする — 1つのコミットに複数の無関係な変更を混ぜない
- メッセージは英語で書き、内容を簡潔に記述する（KugelPOSの慣習）

---

## 4. ブランチとは？

ブランチ（branch）は、開発の流れを分岐させる仕組みです。メインの開発ライン（`main` ブランチ）から独立した作業スペースを作ることで、他の開発者の作業に影響を与えずに新機能の開発やバグ修正を行えます。

Gitのブランチは内部的には「特定のコミットを指すポインタ」にすぎないため、作成・切り替え・削除が非常に高速です。

### ブランチの概念

```mermaid
gitGraph
    commit id: "初期"
    commit id: "機能A開始"
    branch feature/add-report
    commit id: "レポート追加"
    commit id: "テスト追加"
    checkout main
    commit id: "バグ修正"
    merge feature/add-report id: "マージ"
    commit id: "リリース"
```

上の図では、`main` ブランチから `feature/add-report` ブランチを分岐させ、レポート機能の開発を行っています。開発が完了したら `main` にマージ（統合）して、変更を本流に反映します。

### なぜブランチが必要か？

```mermaid
graph TB
    subgraph "❌ ブランチなし"
        A0["main（共有の1本）"]
        A1["開発者A: 機能追加中"]
        A2["開発者B: バグ修正中"]
        A0 --> A1
        A0 --> A2
        A1 --> A3["コンフリクト！<br/>同じファイルを同時に変更"]
        A2 --> A3
    end

    subgraph "✅ ブランチあり"
        B0["main"]
        B1["feature/add-report<br/>開発者A: 機能追加"]
        B2["fix/tax-calc<br/>開発者B: バグ修正"]
        B0 --> B1
        B0 --> B2
        B1 --> B3["順番にマージ<br/>（衝突を制御可能）"]
        B2 --> B3
    end

    style A0 fill:#ffddcc
    style A3 fill:#ffcccc
    style B0 fill:#ccffcc
    style B3 fill:#ccffcc
```

| ブランチの利点 | 説明 |
|--------------|------|
| **並行開発** | 複数の機能を同時に開発可能 |
| **安全な実験** | mainブランチに影響を与えずに新機能を試せる |
| **コードレビュー** | マージ前にレビューを行える |
| **リリース管理** | 安定版と開発版を分離できる |

---

## 5. GitHubとは？

GitHub は、Gitリポジトリをクラウド上でホスティングし、チーム開発を支援するプラットフォームです。単なるコード保管場所ではなく、Issues（課題管理）、Pull Request（コードレビュー）、Actions（CI/CD）など、ソフトウェア開発に必要な機能が統合されています。

> **補足**: Git ≠ GitHub です。Gitはローカルで動作するバージョン管理ツール、GitHubはそれをチームで活用するためのWebサービスです。GitHubの他にもGitLab、Bitbucketなどの類似サービスがあります。

### ローカルとリモートの関係

```mermaid
graph BT
    subgraph "開発者のPC（ローカル）"
        L1["ワーキングツリー"]
        L2["ローカルリポジトリ<br/>（.git/）"]
        L1 -->|"git add & commit"| L2
    end

    subgraph "GitHub（リモート）"
        R1["リモートリポジトリ"]
        R2["Issues"]
        R3["Pull Requests"]
        R4["Actions（CI/CD）"]
        R5["Wiki / Discussions"]
    end

    L2 -->|"git push"| R1
    R1 -->|"git pull"| L2

    style L1 fill:#ffffcc
    style L2 fill:#ccffcc
    style R1 fill:#99ccff
    style R2 fill:#99ccff
    style R3 fill:#99ccff
    style R4 fill:#99ccff
    style R5 fill:#99ccff
```

### GitHubの主要機能

| 機能 | 説明 | 用途 |
|------|------|------|
| **Repository** | プロジェクトのコードと履歴を管理 | ソースコード管理 |
| **Issues** | タスク・バグ・改善要望を管理 | プロジェクト管理 |
| **Pull Request** | コード変更のレビューとマージ依頼 | コードレビュー |
| **Actions** | CI/CDパイプラインの自動化 | テスト・ビルド・デプロイ |
| **Projects** | カンバンボードでタスク管理 | 進捗管理 |
| **Codespaces** | クラウド上の開発環境 | 統一された開発環境 |
| **Wiki** | プロジェクトのドキュメント管理 | 技術文書 |

**ポイント**:
- `git push` でローカルの変更をGitHubに送信し、`git pull` でGitHub上の最新の変更をローカルに取り込む
- KugelPOSプロジェクトではGitHubのIssues、Pull Request、Codespacesを活用している

---

## 6. Fork と Clone

GitHubでは、他の人のリポジトリを自分の環境にコピーする方法が2つあります。Fork はGitHub上でリポジトリ全体を自分のアカウントにコピーする操作、Clone はリモートリポジトリをローカルPCにダウンロードする操作です。

本セミナーではForkとCloneを組み合わせて、受講者が本家リポジトリに直接影響を与えずに開発を行います。

### Fork vs Clone の違い

```mermaid
graph TB
    subgraph "GitHub上"
        O["オリジナルリポジトリ<br/>kugel-masa/kugelpos-backend"]
        F["フォークリポジトリ<br/>your-name/kugelpos-backend"]
        O -->|"Fork（GitHubのコピー）"| F
    end

    subgraph "ローカルPC"
        L["ローカルリポジトリ"]
    end

    F -->|"git clone"| L
    L -->|"git push"| F
    F -->|"Pull Request"| O

    style O fill:#99ccff
    style F fill:#ccffcc
    style L fill:#ffffcc
```

| 操作 | 説明 | 結果 |
|------|------|------|
| **Fork** | GitHub上でリポジトリをコピー | 自分のGitHubアカウントにコピーが作成される |
| **Clone** | リモートリポジトリをローカルにコピー | ローカルPCにリポジトリが作成される |

### セミナーでのフォーク運用

セミナーでは以下の3つのリポジトリを使い分けます。開発したコードは自分のフォーク先（`origin`）にpushし、Pull Requestを通じて本家（`upstream`）に提案します。

```mermaid
graph LR
    U["upstream<br/>（kugel-masa/kugelpos-backend）<br/>本家リポジトリ"]
    F["origin<br/>（your-name/kugelpos-backend）<br/>フォーク先"]
    L["local<br/>GitHub Codespaces上の<br/>ローカルリポジトリ"]

    U -->|"Fork"| F
    F -->|"git clone"| L
    L -->|"git push origin"| F
    F -->|"Pull Request"| U
    U -->|"git pull upstream"| L

    style U fill:#99ccff
    style F fill:#ccffcc
    style L fill:#ffffcc
```

> **補足**: 本セミナーでは「ローカルリポジトリ」は受講者各自のPCではなく、GitHub Codespaces 上のクラウド開発環境を指します。Codespaces にはGitが組み込まれており、ブラウザ上のVS Codeからそのまま `git push` や `git pull` が実行できます。

**ポイント**:
- `upstream`: 本家のリポジトリ（読み取り専用として利用）
- `origin`: 自分のフォーク先（ここにpush）
- Pull Requestは `origin` → `upstream` に対して作成

---

## 7. GitHub Flow

GitHub Flow は、GitHubが推奨するシンプルなブランチ戦略です。ルールは1つだけ：`main` ブランチは常にデプロイ可能な状態を保つこと。新しい作業はすべてfeatureブランチで行い、Pull Requestを経てmainにマージします。

KugelPOSプロジェクトではこのGitHub Flowを採用しています。

### GitHub Flowの全体フロー

```mermaid
graph TB
    A["① mainブランチから<br/>新しいブランチを作成"] --> B["② ブランチ上で<br/>コードを変更・コミット"]
    B --> C["③ GitHubに<br/>ブランチをpush"]
    C --> D["④ Pull Requestを<br/>作成"]
    D --> E["⑤ コードレビュー<br/>& ディスカッション"]
    E --> F["⑥ mainブランチに<br/>マージ"]

    style A fill:#99ccff
    style B fill:#ffffcc
    style C fill:#ffddcc
    style D fill:#ccffcc
    style E fill:#ccffcc
    style F fill:#99ccff
```

### 具体的なコマンドフロー

上記の6ステップを実際のGitコマンドで表すと以下のようになります。

```bash
# ① mainブランチから新しいブランチを作成
git checkout main
git pull origin main
git checkout -b feature/add-daily-report

# ② コードを変更・コミット
# ... ファイルを編集 ...
git add app/services/plugins/daily_report.py
git commit -m "feat: Add daily sales report plugin"

# ③ GitHubにブランチをpush
git push -u origin feature/add-daily-report

# ④ Pull Requestを作成（GitHub UIまたはCLI）
gh pr create --title "feat: Add daily sales report" --body "日次売上レポートを追加"

# ⑤ レビュー後、⑥ mainブランチにマージ（GitHub UI上で実行）
```

### GitHub Flow vs Git Flow

ブランチ戦略にはGitHub Flow以外にも Git Flow と呼ばれるモデルがあります。Git Flow は `develop`、`release`、`hotfix` など多くのブランチを使い分ける複雑なモデルで、リリースサイクルが長いパッケージソフトウェアに向いています。Webアプリケーションのように頻繁にデプロイするプロジェクトにはGitHub Flowが適しています。

| 項目 | GitHub Flow | Git Flow |
|------|------------|----------|
| **ブランチ数** | 少ない（main + feature） | 多い（main, develop, feature, release, hotfix） |
| **複雑さ** | シンプル | 複雑 |
| **デプロイ頻度** | 高い（マージ即デプロイ） | 低い（リリースサイクルに依存） |
| **適したプロジェクト** | Webアプリ、継続的デプロイ | パッケージソフト、バージョンリリース |
| **KugelPOS** | **✅ 採用** | - |

**ポイント**:
- GitHub Flowは「mainは常にデプロイ可能」が原則
- シンプルで理解しやすく、チーム開発に最適

---

## 8. Pull Request（PR）

Pull Request（PR）は、「自分のブランチの変更をmainブランチにマージしてほしい」というリクエストです。GitHub上でPRを作成すると、変更内容の差分が一覧表示され、他の開発者がコードレビューやコメントを行えます。

PRはチーム開発においてコード品質を保つための最も重要な仕組みです。レビューなしにmainブランチへ直接pushすることは、通常のチーム開発では避けるべきとされています。

### PRの役割と流れ

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant GH as GitHub
    participant Rev as レビュアー
    participant Main as mainブランチ

    Dev->>Dev: featureブランチで開発
    Dev->>GH: git push origin feature/xxx
    Dev->>GH: Pull Request作成

    GH->>Rev: レビュー依頼通知
    Rev->>GH: コードレビュー
    Rev->>GH: コメント・修正依頼

    Dev->>Dev: 修正対応
    Dev->>GH: 追加コミットをpush

    Rev->>GH: Approve（承認）
    GH->>Main: マージ実行
    Note over Main: featureブランチ削除
```

### Pull Requestに含める情報

| 項目 | 説明 | 例 |
|------|------|-----|
| **タイトル** | 変更内容の簡潔な説明 | `feat: Add daily sales report endpoint` |
| **説明** | 変更の背景・目的・影響範囲 | 「Issue #45 に対応。日次売上レポートを追加」 |
| **関連Issue** | 紐づくIssue番号 | `Closes #45` |
| **テスト結果** | テストの実行結果 | 「全テストパス。新規テスト3件追加」 |
| **レビューポイント** | レビュアーに見て欲しい箇所 | 「aggregation pipelineの設計を確認してください」 |

**ポイント**:
- PRは「コード変更の品質を保証する仕組み」
- `Closes #45` と書くとマージ時にIssueが自動クローズされる

---

## 9. KugelPOSでのGit運用

ここまで学んだGit・GitHub・GitHub Flowの概念が、KugelPOSプロジェクトでは具体的にどのように運用されているかを紹介します。

KugelPOSではIssue駆動開発を採用しています。すべての作業はGitHub Issueから始まり、Issueに対応するブランチを作成し、Pull Requestを通じてmainブランチにマージする流れです。

### ブランチ命名規則

ブランチ名はプレフィックスで変更の種類を表し、内容が一目で分かるようにします。

| プレフィックス | 用途 | 例 |
|--------------|------|-----|
| **`feature/*`** | 新機能の追加 | `feature/add-daily-report` |
| **`bugfix/*`** | バグ修正 | `bugfix/fix-tax-calculation` |
| **`hotfix/*`** | 緊急の本番修正 | `hotfix/fix-payment-crash` |
| **`docs/*`** | ドキュメントの更新 | `docs/update-api-reference` |
| **`refactor/*`** | リファクタリング | `refactor/simplify-cart-state` |

### Issue駆動開発のフロー

Issue駆動開発では、作業の発端から完了まで一貫して追跡できます。Issueで「何をするか」を定義し、ブランチで「どう実装するか」を記録し、PRで「なぜこの実装か」をレビューします。

```mermaid
graph LR
    A["Issue作成<br/>#123: 日次レポート追加"] --> B["ブランチ作成<br/>feature/123-daily-report"]
    B --> C["開発 & コミット"]
    C --> D["PR作成<br/>Closes #123"]
    D --> E["レビュー & マージ"]
    E --> F["Issue自動クローズ"]

    style A fill:#99ccff
    style B fill:#ffffcc
    style C fill:#ffffcc
    style D fill:#ccffcc
    style E fill:#ccffcc
    style F fill:#99ccff
```

### 実際のブランチ例（KugelPOS）

```bash
# 現在のブランチを確認
git branch -a

# 出力例:
#   main
# * feature/94-ai-coding-tutorial
#   feature/78-fix-report-aggregation
#   bugfix/fix-event-loop-closure
#   docs/update-claude-md
```

**ポイント**:
- ブランチ名にIssue番号を含めると追跡が容易（例: `feature/123-daily-report`）
- 1つのIssueに対して1つのブランチが基本

---

## 10. よく使うGitコマンド一覧

日常の開発で頻繁に使用するGitコマンドをカテゴリ別にまとめます。すべてを暗記する必要はありません。まずは基本操作を覚え、必要に応じてこのページを参照してください。

### 基本操作

| コマンド | 説明 | 使用場面 |
|---------|------|---------|
| `git clone <url>` | リポジトリをローカルにコピー | プロジェクト開始時 |
| `git status` | 変更状態を確認 | 作業中に頻繁に使用 |
| `git diff` | 変更差分を表示 | コミット前の確認 |
| `git add <file>` | ステージングエリアに追加 | コミット対象の選択 |
| `git commit -m "msg"` | 変更をコミット | 変更の記録 |
| `git log --oneline` | コミット履歴を簡潔に表示 | 履歴の確認 |

### ブランチ操作

| コマンド | 説明 | 使用場面 |
|---------|------|---------|
| `git branch` | ブランチ一覧を表示 | 現在のブランチ確認 |
| `git checkout -b <name>` | 新しいブランチを作成して切り替え | 機能開発の開始 |
| `git checkout <name>` | 既存のブランチに切り替え | ブランチ間の移動 |
| `git merge <branch>` | ブランチをマージ | 機能の統合 |

### リモート操作

| コマンド | 説明 | 使用場面 |
|---------|------|---------|
| `git push origin <branch>` | リモートに変更を送信 | 作業内容の共有 |
| `git pull origin <branch>` | リモートから変更を取得 | 最新の変更を反映 |
| `git fetch` | リモートの情報を取得（マージなし） | リモートの状態確認 |
| `git remote -v` | リモートリポジトリのURL確認 | 接続先の確認 |

### GitHub CLI（`gh`コマンド）

GitHub CLI は GitHub の操作をターミナルから行えるコマンドラインツールです。PR作成やIssue確認など、ブラウザを開かずに操作できます。

| コマンド | 説明 | 使用場面 |
|---------|------|---------|
| `gh pr create` | Pull Requestを作成 | PR作成時 |
| `gh pr list` | PR一覧を表示 | PR状況の確認 |
| `gh pr checkout <number>` | PRのブランチをチェックアウト | レビュー時 |
| `gh issue list` | Issue一覧を表示 | タスク確認 |

---

## 11. トラブルシューティング

Git操作中にエラーが発生しても、ほとんどの場合は簡単に対処できます。ここでは初学者がよく遭遇するエラーとその解決方法を紹介します。

### よくあるエラーと対処法

| エラー | 原因 | 対処法 |
|--------|------|--------|
| `fatal: not a git repository` | Gitリポジトリ外でコマンド実行 | `cd` でリポジトリのルートに移動 |
| `error: failed to push some refs` | リモートに新しいコミットがある | `git pull` してから `git push` |
| `CONFLICT (content): Merge conflict` | 同じ箇所を複数人が編集 | ファイルを開いてコンフリクトを手動解決 |
| `error: Your local changes would be overwritten` | 未コミットの変更がある状態でpull | `git stash` で一時退避してから `git pull` |
| `fatal: remote origin already exists` | リモートが既に設定済み | `git remote set-url origin <url>` で更新 |

### コンフリクトの解決手順

コンフリクト（競合）は、複数の開発者が同じファイルの同じ箇所を変更した場合に発生します。Gitは自動でマージできない部分をファイル内にマーカーで示すので、手動で正しい内容に修正します。

```bash
# 1. コンフリクトが発生したファイルを確認
git status

# 2. ファイルを開いてコンフリクト箇所を手動修正
#    <<<<<<< HEAD
#    自分の変更
#    =======
#    相手の変更
#    >>>>>>> feature/xxx

# 3. 修正後、ステージングしてコミット
git add <修正したファイル>
git commit -m "fix: Resolve merge conflict in report service"
```

### 操作を取り消したい場合

Gitの大きなメリットの1つは、ほとんどの操作を安全に取り消せることです。ただし、コマンドによっては変更が失われるものもあるため、注意点を理解しておきましょう。

| やりたいこと | コマンド | 注意点 |
|------------|---------|--------|
| `git add` を取り消す | `git restore --staged <file>` | ファイル内容は変更されない |
| 編集内容を元に戻す | `git restore <file>` | **変更が失われる**（注意） |
| 直前のコミットメッセージを修正 | `git commit --amend` | pushした後は使わない |
| 特定のコミットの変更を打ち消す | `git revert <commit>` | 新しいコミットとして記録（安全） |

---

## 12. まとめ

このスライドでは、Git・GitHub・GitHub Flowの基本概念からKugelPOSでの実際の運用まで解説しました。以下に要点を整理します。

### Gitの利点

| 利点 | 説明 |
|------|------|
| **履歴管理** | すべての変更を記録し、いつでも過去の状態に戻れる |
| **並行開発** | ブランチにより複数人が同時に作業できる |
| **安全性** | 分散型のため、データ喪失リスクが低い |
| **追跡性** | 誰が、いつ、なぜ変更したかを追跡できる |

### GitHub Flowの利点

| 利点 | 説明 |
|------|------|
| **シンプル** | 覚えるルールが少なく、すぐに実践できる |
| **品質保証** | Pull Requestによるコードレビューが組み込まれている |
| **自動化** | CI/CDと組み合わせてテスト・デプロイを自動化できる |
| **透明性** | 変更の経緯がPR上で可視化される |

### 本セミナーでの実践

セミナーでは以下の流れで、ここまで学んだGit/GitHub/GitHub Flowを実際に体験します。

```mermaid
graph LR
    A["Issueを確認"] --> B["ブランチ作成"]
    B --> C["Claude Codeで<br/>コーディング"]
    C --> D["テスト実行"]
    D --> E["コミット & Push"]
    E --> F["PR作成 & レビュー"]
    F --> G["mainにマージ"]

    style A fill:#99ccff
    style C fill:#ccffcc
    style F fill:#ccffcc
    style G fill:#99ccff
```

> **補足**: セミナーではClaude Codeを活用してGit操作（コミット、PR作成）も行います。詳しくはスライド5「Claude Code + Spec Kit の相互関係」を参照してください。
