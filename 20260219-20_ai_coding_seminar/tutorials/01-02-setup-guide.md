# AI駆動開発セミナー ハンズオン環境構築ガイド

このガイドでは、AI駆動開発セミナーのハンズオン環境を一から構築する手順を説明します。
すべての手順を順番に実行することで、セミナーに必要な開発環境が整います。

> **注意**: このドキュメント内のパス例（`/workspaces/kugelpos-backend` など）は GitHub Codespaces 環境の例です。**ご自身の環境に合わせて適宜読み替えてください**。

---

## 目次

1. [事前準備（セミナー前に完了してください）](#1-事前準備セミナー前に完了してください)
2. [GitHub リポジトリの Fork](#2-github-リポジトリの-fork)
3. [GitHub Codespaces の起動（VS Code 接続）](#3-github-codespaces-の起動vs-code-接続)
4. [プロジェクトのビルドと起動（quick_start.sh）](#4-プロジェクトのビルドと起動quick_startsh)
5. [テストスイートの実行](#5-テストスイートの実行)
6. [MongoDB Compass で接続確認](#6-mongodb-compass-で接続確認)
7. [Redis Insight で接続確認](#7-redis-insight-で接続確認)
8. [Claude Code のインストール](#8-claude-code-のインストール)
9. [Specify（Spec Kit）のインストール](#9-specifyspec-kitのインストール)
10. [Serena MCP のインストール](#10-serena-mcp-のインストール)
11. [Git / GitHub 操作の確認](#11-git--github-操作の確認)
12. [環境構築完了チェックリスト](#12-環境構築完了チェックリスト)

---

## 1. 事前準備（セミナー前に完了してください）

以下をセミナー開始前までにご準備ください。

### 1.1 必要なアカウント・ソフトウェア

| 項目 | 説明 | 入手先 |
|------|------|--------|
| **GitHub アカウント** | Codespaces が利用できるもの | https://github.com/signup |
| **Visual Studio Code** | デスクトップ版 | https://code.visualstudio.com/ |
| **Anthropic API キー** | Claude Code 利用に必要 | https://console.anthropic.com/ |
| **MongoDB Compass** | MongoDB GUI クライアント | https://www.mongodb.com/try/download/compass |
| **Redis Insight** | Redis GUI クライアント | https://redis.io/insight/ |

### 1.2 Anthropic API キーの取得

1. https://console.anthropic.com/ にアクセス
2. サインアップまたはログイン
3. 「API Keys」セクションに移動
4. 「Create Key」で新しい API キーを作成
5. 表示されたキーをコピーし、安全な場所に保管

> **注意**: API キーは一度しか表示されません。必ずコピーして保管してください。

### 1.3 GitHub Codespaces の無料枠

- 個人アカウント: 月60時間（2コア環境）
- 詳細: https://docs.github.com/ja/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces

### 1.4 事前準備チェック

- [ ] GitHub アカウントを持っている
- [ ] GitHub Codespaces が利用可能である（https://github.com/codespaces で確認）
- [ ] Visual Studio Code がインストール済みである
- [ ] Anthropic API キーを取得している
- [ ] MongoDB Compass がインストール済みである
- [ ] Redis Insight がインストール済みである

---

## 2. GitHub リポジトリの Fork

### 2.1 リポジトリを Fork する

1. ブラウザで以下のリポジトリにアクセス:
   https://github.com/kugel-masa/kugelpos-backend

2. 画面右上の **「Fork」** ボタンをクリック

3. 「Create fork」画面で以下を確認:
   - **Owner**: 自分のアカウントが選択されていること
   - **Repository name**: `kugelpos-backend`（デフォルトのまま）

4. **「Create fork」** ボタンをクリック

5. Fork が完了すると、`https://github.com/<あなたのユーザー名>/kugelpos-backend` にリポジトリが作成されます

### 2.2 Fork の確認

- ブラウザのアドレスバーに `https://github.com/<あなたのユーザー名>/kugelpos-backend` と表示されている
- リポジトリ名の下に「forked from kugel-masa/kugelpos-backend」と表示されている

---

## 3. GitHub Codespaces の起動（VS Code 接続）

### 3.1 VS Code に GitHub Codespaces 拡張機能をインストール

1. VS Code を起動
2. 左サイドバーの拡張機能アイコン（四角形のアイコン）をクリック
3. 検索ボックスに `GitHub Codespaces` と入力
4. **GitHub Codespaces** 拡張機能の「Install」をクリック

### 3.2 VS Code で GitHub にサインイン

1. VS Code 左下のアカウントアイコン（人型のアイコン）をクリック
2. **「Sign in with GitHub to use GitHub Codespaces」** を選択
3. ブラウザが開くので、GitHub アカウントでサインイン
4. VS Code へのアクセスを承認

> 既にサインイン済みの場合はスキップできます。

### 3.3 Codespaces を作成して接続

1. ブラウザで **自分の Fork したリポジトリ** にアクセス:
   `https://github.com/<あなたのユーザー名>/kugelpos-backend`

2. 緑色の **「Code」** ボタンをクリック

3. **「Codespaces」** タブを選択

4. **「Create codespace on main」** をクリック

5. ブラウザでCodespacesが起動します。画面左下の **「Codespaces」** をクリックし、**「Open in VS Code Desktop」** を選択

6. VS Code デスクトップアプリが開き、Codespaces 環境に接続されます

### 3.4 接続の確認

VS Code のターミナルを開き（メニュー: **表示 → ターミナル**）、以下を実行:

```bash
pwd
```

**期待される出力**:
```
/workspaces/kugelpos-backend
```

VS Code の左下に **「Codespaces: <codespace名>」** と表示されていれば接続成功です。

### 3.5 セミナー用ブランチの作成

```bash
# セミナー用の新しいブランチを作成して切り替え
git checkout -b seminar-hands-on-$(date +%Y%m%d)
```

作成されたブランチを確認:

```bash
git branch
```

**期待される出力例**:
```
  main
* seminar-hands-on-20260210
```

> `*` が付いているブランチが現在の作業ブランチです。以降の作業はすべてこのブランチで行います。

---

## 4. プロジェクトのビルドと起動（quick_start.sh）

### 4.1 quick_start.sh を実行

プロジェクトルートで以下を実行します:

```bash
./quick_start.sh
```

### 4.2 スクリプトが実行する内容

`quick_start.sh` は以下のステップを自動で順番に実行します:

| ステップ | 内容 | 説明 |
|----------|------|------|
| Step 0 | 孤立コンテナのクリーンアップ | 残存する古いコンテナを削除 |
| Step 1 | スクリプト実行権限の設定 | シェルスクリプトに実行権限を付与 |
| Step 2a | hatch のインストール確認 | Python ビルドツールをインストール |
| Step 2b | kugel_common のビルドと配布 | 共通ライブラリをビルド |
| Step 3 | Docker イメージのビルド | 全7サービスの Docker イメージを作成 |
| Step 4 | サービスの起動 | MongoDB, Redis, 全サービスを起動 |

**所要時間**: 初回は約15〜20分（Docker イメージのビルドに時間がかかります）

### 4.3 起動完了の確認

以下のメッセージが表示されれば完了です:

```
=== Quick Start Completed Successfully! ===
```

### 4.4 サービスの動作確認

#### docs ページの表示

各サービスの API ドキュメント（Swagger UI）にアクセスして動作を確認します。
VS Code のターミナルで以下を実行:

```bash
curl -s http://localhost:8000/health | python3 -m json.tool
```

**期待される出力例**:
```json
{
    "status": "healthy",
    "service": "account",
    ...
}
```

各サービスの Swagger UI URL:

| サービス | URL |
|----------|-----|
| account | http://localhost:8000/docs |
| terminal | http://localhost:8001/docs |
| master-data | http://localhost:8002/docs |
| cart | http://localhost:8003/docs |
| report | http://localhost:8004/docs |
| journal | http://localhost:8005/docs |
| stock | http://localhost:8006/docs |

> **Codespaces でブラウザからアクセスする場合**: VS Code の「ポート」タブでポート番号をクリックすると、ブラウザで開けます。

---

## 5. テストスイートの実行

### 5.1 全サービスのテストを実行

```bash
./scripts/run_all_tests_with_progress.sh
```

### 5.2 テスト内容

以下の7サービスのテストが順番に実行されます:

1. account（認証サービス）
2. master-data（マスターデータサービス）
3. journal（ジャーナルサービス）
4. report（レポートサービス）
5. stock（在庫管理サービス）
6. terminal（ターミナル管理サービス）
7. cart（カートサービス）

**所要時間**: 約10〜15分

### 5.3 テスト結果の確認

すべてのテストが成功すると以下のように表示されます:

```
═══════════════════════════════════════════════════════════════
                        TEST SUMMARY
═══════════════════════════════════════════════════════════════
Passed: 7
  ✓ account
  ✓ master-data
  ✓ journal
  ✓ report
  ✓ stock
  ✓ terminal
  ✓ cart

All tests completed successfully.
kugelpos is ready!
```

> **テストが失敗した場合**: [トラブルシューティング](#トラブルシューティング)を参照してください。

---

## 6. MongoDB Compass で接続確認

MongoDB Compass を使って、ハンズオン環境の MongoDB に接続します。

### 6.1 VS Code のポート転送を確認

1. VS Code の下部パネルで **「ポート」** タブをクリック
2. ポート一覧から **MongoDB のポート（27017）** を探す
3. 「転送されたアドレス」列に表示されるローカルポート番号を確認する

> **ポイント**: Codespaces では、コンテナ内のポートが自動的にローカルに転送されます。転送先のポート番号がコンテナ内と異なる場合があります（例: 27017 → 27018）。

### 6.2 MongoDB Compass で接続

1. ローカル PC で **MongoDB Compass** を起動

2. 「New Connection」画面で接続文字列を入力:

   ```
   mongodb://localhost:27017/?directConnection=true
   ```

   > **注意**: ポート番号は VS Code の「ポート」タブで確認した番号に合わせてください。27018 等に転送されている場合は、その番号を使用します（例: `mongodb://localhost:27018/?directConnection=true`）。

3. **「Connect」** をクリック

### 6.3 接続の確認

接続に成功すると、以下のデータベースが表示されます:

- `admin`
- `config`
- `local`
- `db_account_T9999`（テスト実行後に作成される）
- `db_master_T9999`（テスト実行後に作成される）
- その他 `db_*_T9999` 系のデータベース

> テスト実行前は `admin`, `config`, `local` のみ表示されます。テスト実行後に各サービスのデータベースが作成されます。

---

## 7. Redis Insight で接続確認

Redis Insight を使って、ハンズオン環境の Redis に接続します。

### 7.1 VS Code のポート転送を設定

Redis はデフォルトではホストにポートが公開されていないため、手動でポート転送を追加します。

1. VS Code の下部パネルで **「ポート」** タブをクリック
2. **「ポートの転送」** ボタン（＋アイコン）をクリック
3. ポート番号に `6379` と入力して Enter キーを押す
4. 転送されたポート番号を確認する（`6379` または `6380` 等）

### 7.2 Redis Insight で接続

1. ローカル PC で **Redis Insight** を起動

2. **「Add Redis database」** をクリック

3. 以下の情報を入力:

   | 項目 | 値 |
   |------|-----|
   | Host | `127.0.0.1` |
   | Port | VS Code で確認した転送先ポート番号（例: `6379` または `6380`） |
   | Name | `Kugelpos Dev`（任意） |

4. **「Add Redis Database」** をクリック

### 7.3 接続の確認

接続に成功すると、Redis Insight のダッシュボードが表示されます。Dapr のステート管理やPub/Subに使用されるキーが確認できます。

---

## 8. Claude Code のインストール

### 8.1 npm でインストール

Codespaces のターミナルで以下を実行:

```bash
npm install -g @anthropic-ai/claude-code
```

### 8.2 インストールの確認

```bash
claude --version
```

バージョン番号が表示されればインストール成功です。

### 8.3 API キーの設定と初回起動

```bash
claude
```

初回起動時に API キーの入力を求められます:

1. **「Enter API Key」** または同様のプロンプトが表示される
2. [事前準備](#12-anthropic-api-キーの取得)で取得した API キーを貼り付け
3. Enter キーを押す

認証に成功すると、Claude Code の対話プロンプトが表示されます:

```
╭──────────────────────────────────────────────────╮
│ ✻ Welcome to Claude Code!                        │
│   /help for available commands                   │
╰──────────────────────────────────────────────────╯
```

### 8.4 動作テスト

Claude Code プロンプトで以下を入力して、応答があることを確認:

```
こんにちは。動作確認です。
```

確認後、`Ctrl+C` または `/exit` で Claude Code を終了します。

---

## 9. Specify（Spec Kit）のインストール

Specify は GitHub の仕様駆動開発（SDD）ツールキットです。

### 9.1 uv パッケージマネージャーのインストール

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

インストール後、シェルを再読み込み:

```bash
source ~/.bashrc
```

インストール確認:

```bash
uv --version
```

### 9.2 Specify CLI のインストール

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

インストール確認:

```bash
specify --help
```

以下のようなバナーが表示されれば成功です:

```
              ███████╗██████╗ ███████╗ ██████╗██╗███████╗██╗   ██╗
              ...
              GitHub Spec Kit - Spec-Driven Development Toolkit
```

> **既にインストール済みの場合**: エラーにはならず、再インストールされます。

### 9.3 プロジェクトへの初期化

プロジェクトルートで以下を実行します:

```bash
cd /workspaces/kugelpos-backend
specify init --here --ai claude
```

警告が表示されたら `y` を入力して続行:

```
Warning: Current directory is not empty (15 items)
Template files will be merged with existing content and may overwrite existing files
Do you want to continue? [y/N]: y
```

> **既に初期化済みの場合**: エラーにはなりません。既存ファイル（constitution 等）は保持され、テンプレートファイルのみ更新・マージされます。

### 9.4 初期化の確認

```bash
# speckit コマンドファイルを確認
ls .claude/commands/speckit.*.md

# テンプレートを確認
ls .specify/templates/
```

### 9.5 日本語ドキュメント生成の設定

Specify が生成する仕様書・計画書・タスク等を日本語にするため、プロジェクト憲章（constitution）に言語ポリシーを追加します。

#### 方法: Claude Code から constitution を更新

```bash
claude
```

Claude Code プロンプトで以下を入力:

```
.specify/memory/constitution.md に以下の「Language Policy」セクションを追加してください。
既存の内容は変更せず、末尾に追加してください。

## Language Policy

### Documentation Language (ドキュメント言語)
以下のドキュメントは日本語で作成すること:
- 仕様書 (spec.md)
- 実装計画書 (plan.md)
- タスク定義 (tasks.md)
- チェックリスト (checklist.md)
- コード内のコメント

### Code Language (コード言語)
以下は英語を使用すること:
- 変数名・関数名・クラス名
- ファイル名
- コミットメッセージ
```

#### 確認

```bash
cat .specify/memory/constitution.md | grep -A 5 "Language Policy"
```

「Language Policy」セクションが表示されれば設定完了です。

> **補足**: constitution への記載だけでは英語で出力される場合があります。その場合は、各コマンド実行時に「日本語で作成してください」と末尾に追記してください。
>
> ```
> /speckit.specify カートサービスにQRコード決済を追加
> 日本語で作成してください。
> ```

---

## 10. Serena MCP のインストール

Serena MCP は、コードベースを意味的に理解する MCP（Model Context Protocol）サーバーです。

### 10.1 Serena MCP のインストール

プロジェクトルートで以下を実行:

```bash
cd /workspaces/kugelpos-backend
claude mcp add-json "serena" '{"command":"uvx","args":["--from","git+https://github.com/oraios/serena","serena","start-mcp-server","--context","claude-code","--project","'"$(pwd)"'"]}'
```

**期待される出力**:
```
Added stdio MCP server serena to local config
```

> **既にインストール済みの場合**: `MCP server serena already exists in local config` というエラーが表示されます。この場合は既に設定済みなので、そのまま次のステップに進んでください。

### 10.2 インストールの確認

```bash
claude mcp list
```

**期待される出力**:
```
serena: uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context claude-code --project /workspaces/kugelpos-backend - ✓ Connected
```

### 10.3 オンボーディングの実行

Serena がプロジェクト構造を学習するためのオンボーディングを実行します。

```bash
claude
```

Claude Code プロンプトで以下を入力:

```
このプロジェクトのオンボーディングを実行してください
```

Claude Code が自動的に以下を実行します:
1. `mcp__serena__check_onboarding_performed` でオンボーディング状態を確認
2. `mcp__serena__onboarding` でプロジェクト構造を学習

「オンボーディングが完了しました」のような応答があれば成功です。

> **既にオンボーディング済みの場合**: リポジトリに `.serena/memories/` と `project.yml` が含まれているため、オンボーディング済みと判定される場合があります。その場合もエラーにはならず、正常に完了します。

### 10.4 動作確認

Claude Code プロンプトで以下を入力して、Serena が正しく動作するか確認:

```
CartServiceクラスにはどんなメソッドがありますか？
```

Serena の `find_symbol` ツールが使われ、CartService のメソッド一覧が表示されれば正常に動作しています。

確認後、`Ctrl+C` または `/exit` で Claude Code を終了します。

---

## 11. Git / GitHub 操作の確認

ここまでの環境構築で発生した変更を使って、Claude Code から git/GitHub の基本操作（commit → push → PR 作成）を確認します。

### 11.1 Claude Code を起動

```bash
claude
```

### 11.2 GitHub Issue を作成する

```
GitHub Issue を作成してください。
タイトル: セミナー環境セットアップ
本文: ハンズオン環境の初期セットアップを行う
```

Claude Code が `gh issue create` を実行し、Issue が作成されます。

**期待される動作**: Issue の URL と番号（例: `#1`）が表示されます。

> この Issue 番号を以降のコミットや PR で使用します。

### 11.3 変更内容を確認する

```
現在の git の変更状況を教えてください
```

Claude Code が `git status` や `git diff` を実行し、Specify の初期化や constitution の更新による変更ファイルを一覧表示します。

### 11.4 変更をコミットする（Issue 番号付き）

```
変更をすべてコミットしてください。
コミットメッセージに先ほど作成した Issue 番号を含めてください。
```

Claude Code が以下を自動で実行します:
1. `git add` で変更ファイルをステージング
2. Issue 番号を含むコミットメッセージで `git commit` を実行

**期待されるコミットメッセージ例**:
```
セミナー環境セットアップ完了 (#1)
```

> **ポイント**: コミットメッセージに `#1` のように Issue 番号を含めると、GitHub 上でコミットと Issue が自動的にリンクされます。

### 11.5 フォーク先にプッシュする

```
origin にプッシュしてください
```

Claude Code が `git push` を実行します。初回プッシュ時は上流ブランチの設定も自動で行われます。

**期待される動作**: フォーク先リポジトリにブランチがプッシュされます。

### 11.6 Pull Request を作成する（Issue 番号付き）

```
Pull Request を作成してください。
ベースブランチは main、本文に先ほどの Issue 番号を含めてください。
自分のフォークリポジトリ内で作成してください（元リポジトリには送らないでください）。
```

Claude Code が `gh pr create` コマンドを使用して PR を作成します。

**期待される動作**: PR の URL が表示されます。PR 本文に `Closes #1` 等の記載が含まれ、Issue との紐付けが行われます。

> **重要**: PR が元リポジトリ（`kugel-masa/kugelpos-backend`）ではなく、自分のフォークリポジトリに対して作成されていることを確認してください。

### 11.7 GitHub 上で確認する

表示された PR の URL をブラウザで開き、以下を確認します:

- **PR 画面**: タイトル、ブランチ名、本文に Issue へのリンクがあること
- **「Files changed」** タブ: 変更されたファイルの一覧
- **「Commits」** タブ: コミットメッセージに Issue 番号が含まれていること
- **Issue 画面**: Issue ページを開き、PR へのリンクが自動的に表示されていること

確認後、Claude Code を `Ctrl+C` または `/exit` で終了します。

### 11.8 チェックポイント

- [ ] Claude Code から GitHub Issue を作成できた
- [ ] Claude Code から Issue 番号付きで commit を実行できた
- [ ] Claude Code から push を実行できた
- [ ] Claude Code から Issue と紐付いた Pull Request を作成できた
- [ ] GitHub 上で Issue と PR が相互にリンクされていることを確認できた

---

## 12. 環境構築完了チェックリスト

すべての手順が完了したか、以下のチェックリストで確認してください:

### 基盤環境

- [ ] GitHub リポジトリを Fork した
- [ ] GitHub Codespaces を起動し、VS Code で接続できた
- [ ] セミナー用ブランチを作成した

### プロジェクト環境

- [ ] `quick_start.sh` が正常に完了した
- [ ] 各サービスの `/docs`（Swagger UI）にアクセスできた
- [ ] テストスイートが全サービスで PASSED（7/7）

### データベース接続

- [ ] MongoDB Compass でデータベースに接続できた
- [ ] Redis Insight で Redis に接続できた

### AI 開発ツール

- [ ] Claude Code がインストールされ、API キーで認証済み
- [ ] Specify（Spec Kit）がインストールされ、プロジェクトが初期化済み
- [ ] Serena MCP がインストールされ、オンボーディングが完了

### Git / GitHub（Claude Code 経由）

- [ ] Claude Code から GitHub Issue を作成できた
- [ ] Claude Code から Issue 番号付きで commit を実行できた
- [ ] Claude Code から push を実行できた
- [ ] Claude Code から Issue と紐付いた Pull Request を作成できた

**すべてにチェックが入れば、ハンズオン環境の構築は完了です！**

---

## トラブルシューティング

### quick_start.sh が失敗する

**対処法**:

1. Docker デーモンが起動しているか確認:
   ```bash
   docker ps
   ```

2. クリーンアップして再実行:
   ```bash
   cd services
   docker compose down -v
   cd ..
   ./quick_start.sh
   ```

### テストが失敗する

**対処法**:

1. サービスが正常に起動しているか確認:
   ```bash
   cd services
   docker compose ps
   ```
   すべてのサービスが `running` 状態であることを確認してください。

2. MongoDB が正常に動作しているか確認:
   ```bash
   docker exec -it mongodb mongosh --eval "db.adminCommand('ping')"
   ```

3. MongoDB をリセットして再実行:
   ```bash
   ./scripts/reset-mongodb.sh
   cd services && docker compose restart && cd ..
   ./scripts/run_all_tests_with_progress.sh
   ```

### MongoDB Compass で接続できない

**対処法**:

1. VS Code の「ポート」タブで MongoDB のポート（27017）が転送されているか確認
2. 転送されていない場合、「ポートの転送」から `27017` を追加
3. 接続文字列のポート番号が転送先と一致しているか確認

### Redis Insight で接続できない

**対処法**:

1. VS Code の「ポート」タブで Redis のポート（6379）が転送されているか確認
2. 転送されていない場合、「ポートの転送」から `6379` を追加
3. Redis Insight の接続先ポート番号が転送先と一致しているか確認

### Claude Code で API キーが認識されない

**対処法**:

```bash
# 環境変数で明示的に設定
export ANTHROPIC_API_KEY="your-api-key-here"

# Claude Code を再起動
claude
```

### Serena MCP が接続できない

**対処法**:

```bash
# uvx が利用可能か確認
which uvx

# 見つからない場合、uv を再インストール
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc

# MCP サーバーを削除して再追加
claude mcp remove serena
cd /workspaces/kugelpos-backend
claude mcp add-json "serena" '{"command":"uvx","args":["--from","git+https://github.com/oraios/serena","serena","start-mcp-server","--context","claude-code","--project","'"$(pwd)"'"]}'
```

### メモリ不足エラー

**対処法**:

GitHub Codespaces のマシンタイプを確認し、必要に応じてより大きなマシンを選択:
- 推奨: 4 cores, 16GB RAM
- 最小: 2 cores, 8GB RAM

---

## 参考: ポート番号一覧

| サービス/ツール | コンテナ内ポート | ホスト側ポート |
|----------------|-----------------|---------------|
| account | 8000 | 8000 |
| terminal | 8000 | 8001 |
| master-data | 8000 | 8002 |
| cart | 8000 | 8003 |
| report | 8000 | 8004 |
| journal | 8000 | 8005 |
| stock | 8000 | 8006 |
| MongoDB | 27017 | 27017 |
| Redis | 6379 | （要手動転送） |

> **Codespaces 環境での注意**: VS Code のポート転送機能により、ローカル PC から見えるポート番号が上記と異なる場合があります。必ず VS Code の「ポート」タブで実際の転送先ポート番号を確認してください。

---

## 参考: Claude Code で使える /コマンド

Claude Code 起動後、以下のスラッシュコマンドが利用できます。

### プロジェクト管理コマンド

| コマンド | 説明 |
|---------|------|
| `/build` | サービスのビルド（全体/個別/共通パッケージ） |
| `/service` | サービスの起動・停止・再起動（Dapr サイドカー含む） |
| `/test-guide` | テスト実行ガイド（Event Loop 問題対処含む） |
| `/deploy` | Azure Container Apps へのデプロイ手順 |
| `/db-review` | MongoDB aggregation pipeline のレビュー |
| `/code-review` | PR やファイルのコードレビュー |

### Spec Kit コマンド

| コマンド | 説明 |
|---------|------|
| `/speckit.specify` | 機能仕様を作成 |
| `/speckit.plan` | 実装計画を生成 |
| `/speckit.tasks` | 実行可能なタスクに分解 |
| `/speckit.implement` | 実装を実行 |
| `/speckit.constitution` | プロジェクト原則を確認・更新 |
| `/speckit.clarify` | 曖昧な要件を明確化 |
| `/speckit.analyze` | 一貫性分析 |
| `/speckit.checklist` | 品質チェックリストを生成 |

