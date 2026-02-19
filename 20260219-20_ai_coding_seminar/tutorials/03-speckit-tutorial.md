# 第3コマ: Specify + Claude Codeによる仕様駆動開発の実践

## 概要
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **目的**: AIエージェント（Claude Code）とSpecify (spec-kit)を組み合わせた仕様駆動開発フローを体験する

## 学習目標

このチュートリアルを完了すると、以下ができるようになります:
- [ ] Claude Codeの基本操作ができる
- [ ] Specifyで仕様書を生成できる
- [ ] AIエージェントと協働して技術計画を策定できる
- [ ] 仕様駆動開発のフローを理解している
- [ ] AIを活用した実装・テストができる

## 前提条件

- GitHub Codespaces環境へのアクセス（第2コマで確認済み）
- VS Code（Codespaces）で開発環境に接続済み
- KugelPOSが正常に起動している
- **Claude Code、GitHub CLI、Specifyがインストール済み**（第2コマで完了）
- **Specifyがプロジェクトで初期化済み**（第2コマで完了）
- 基本的なGit操作の知識

> **Spec Kitの概要については [説明資料: Claude Code + Spec Kit](../documents/05-claude-code-speckit.md) を参照してください。**

## Step 1: 環境の確認

### 1.1 ツールのバージョン確認

第2コマでインストールしたツールが正しく動作していることを確認:

```bash
# Claude Code
claude --version

# GitHub CLI
gh --version

# Specify
specify version
specify check

# 期待される出力（specify check）:
# Checking for installed tools...
# ├── ● Git version control (available)
# ├── ● Claude Code (available)
# ├── ...（その他の対応ツール一覧）
# Specify CLI is ready to use!
```

### 1.2 Claude Codeの基本操作

#### 対話モードの開始
```bash
cd /workspaces/kugelpos-backend/

# Claude Codeを起動
claude
```

#### 基本操作
Claude Code はスラッシュコマンドと自然言語プロンプトの2種類で操作します。

**スラッシュコマンド（主なもの）**:
```
/help                    # ヘルプ表示
/status                  # バージョン・モデル・アカウント情報を表示
/cost                    # トークン使用量・コストを表示
/model                   # 使用モデルを切り替え（Opus / Sonnet）
/clear                   # 会話履歴をクリア
Escape                   # 入力中のテキストを破棄
Escape × 2回             # 会話の巻き戻し（rewind）
Ctrl+C                   # AIの応答生成・実行中の操作を中断
/exit                    # 対話モードを終了
```

**自然言語プロンプトの例**:
```
CLAUDE.md を読んでプロジェクトの概要を教えて

services/cart/ 以下でstate machineに関連するファイルを探して

services/cart/app/main.py のルーター登録部分を説明して
```

### 1.3 簡単な動作確認

Claude Codeが正常に動作することを確認:

```bash
# Claude Codeを起動
claude
```

プロンプトで以下を入力:
```
cartサービスのディレクトリ構造と主要なファイルの役割を教えて
```

**期待される動作**:
- Claude Codeが `services/cart/` 以下のファイルを自動的に探索する
- ディレクトリ構成（models, routers, services など）と主要ファイルの説明を返す

動作確認ができたら、`/exit` で終了。

## Step 2: 作業準備

### 2.1 プロジェクト原則（constitution）の確認

セットアップ（第1-2コマ）で `specify init` による初期化と Language Policy の設定は完了しています。
現在の constitution の内容を確認しておきましょう:

```bash
cat .specify/memory/constitution.md
```

Language Policy セクションが含まれていることを確認してください。

## Step 3: 仕様書の生成

### 3.1 Claude Codeを起動して要件を伝える

```bash
cd /workspaces/kugelpos-backend/
claude
```

Claude Codeのプロンプトで `/speckit.specify` を実行し、要件を自然言語で伝えます:

```
/speckit.specify

機能名: 複数商品の一括数量削減API

要件:
1. カートに登録済みの商品を複数行まとめて数量削減できるAPIを追加する
2. リクエストで商品コードと削減数量のリストを受け取る
   例: [{"item_code": "ITEM001", "quantity": 2}, {"item_code": "ITEM002", "quantity": 1}]
3. 内部的には既存の数量変更ロジック（update_line_item_quantity_in_cart_async）を再利用する
4. カートに存在しない商品コードを指定した場合はエラー
5. 登録数を超える削減数量を指定した場合はエラー
6. 既存のcartサービスのAPIパターン・コード規約に従う
```

### 3.2 生成された仕様書の確認

Claude Codeが `specs/` ディレクトリに仕様書を生成します。内容を確認しましょう:

```bash
ls specs/
# 例: specs/001-bulk-reduce-quantity/spec.md
```

**確認ポイント**:
- 要件が正しく反映されているか
- エラーケースが網羅されているか
- 既存のcartサービスとの整合性

### 3.3 曖昧な要件の明確化（clarify）

仕様書の内容に曖昧な点がないかをAIに分析させます:

```
/speckit.clarify
```

Claude Codeが仕様書を分析し、曖昧な箇所について質問を提示します（最大5つ）。

**質問の例**:
- 同一商品コードが複数行に登録されている場合、どの行から削減するか？
- 削減後に数量が0になった行はカートから削除するか、0のまま残すか？

質問に回答すると、回答内容が `spec.md` に反映されます。

## Step 4: 技術計画の策定

### 4.1 実装計画の生成

```
/speckit.plan
```

Claude Codeが既存のcartサービスのコードを分析し、実装計画を生成します。

**確認ポイント**:
- 変更対象のファイルが妥当か
- 既存のコードパターン（ステートマシン、リポジトリ等）に沿っているか

### 4.2 タスク分解

```
/speckit.tasks
```

計画がタスク単位に分解されます。

### 4.3 整合性の分析（analyze）

仕様書・計画書・タスクの間に矛盾や漏れがないかを検証します:

```
/speckit.analyze
```

Claude Codeが `spec.md`、`plan.md`、`tasks.md` を横断的にチェックし、分析レポートを表示します。

> **注意**: このコマンドはファイルを変更しません（読み取り専用）。問題が見つかった場合は、手動または対話的に修正します。

## Step 5: AIエージェントによる実装

### 5.1 実装の実行

```
/speckit.implement
```

Claude Codeがタスクに従って実装を進めます。

**Claude Codeが行うこと（例）**:
1. 既存のcartサービスのコード（エンドポイント、スキーマ、サービス層）を読み取り
2. 既存の数量変更ロジックを再利用した一括削減処理を実装
3. APIエンドポイントを追加
4. テストコードを生成

### 5.2 コードレビューをClaude Codeに依頼

実装が完了したら、Claude Code にコードレビューを依頼します:

```
今回の変更内容をレビューしてください。以下の観点で確認してほしい:
- 既存のcartサービスのコードパターンに沿っているか
- エラーハンドリングが適切か
- テストケースが十分か（正常系・異常系）
```

Claude Codeが `git diff` で変更内容を確認し、問題点や改善提案を報告します。

指摘があれば、そのまま修正を依頼できます:

```
指摘された点を修正してください
```

## Step 6: テストの実行

### 6.1 サービスのビルドと起動

テスト実行にはMongoDB等のインフラとサービスが起動している必要があります。
セットアップ（第1-2コマ）で `quick_start.sh` を実行済みであればサービスは起動しています。停止している場合は再度起動してください:

```bash
cd /workspaces/kugelpos-backend/

# 全サービスのビルドと起動（初回 or コード変更後）
./quick_start.sh

# すでにビルド済みで起動のみの場合
./scripts/start.sh
```

cartサービスのコードだけを変更した場合は、個別にビルド・再起動できます:

```bash
# cartサービスのみビルド
./scripts/build.sh cart

# cartサービスのみ再起動
cd services
docker compose restart cart dapr_cart
```

サービスの起動状態を確認:
```bash
docker compose ps
```

### 6.2 テストファイルの登録と実行

cartサービスのテストは `services/cart/run_all_tests.sh` にテストファイルを登録して実行します。
Claude Codeが生成したテストファイルを `test_files` 配列に追加してください:

```bash
# run_all_tests.sh の test_files 配列に追加（例）
    # Integration tests
    ...
    "tests/test_bulk_reduce.py"     # ← 追加

    # Unit tests
    ...
    "tests/unit/test_bulk_reduce_logic.py"  # ← 追加
```

全サービスのテストスイートを実行します。このスクリプトは `.env.test` が存在しない場合に `.env.test.sample` から自動作成するため、テスト環境のセットアップも兼ねています:

```bash
cd /workspaces/kugelpos-backend/
./scripts/run_all_tests_with_progress.sh
```

> **Note**: `run_all_tests_with_progress.sh` は全7サービスのテストを順次実行し、`.env.test` の自動生成も行います。cartサービスのみテストしたい場合は `cd services/cart && ./run_all_tests.sh` を使えますが、事前に `.env.test` がプロジェクトルートに存在している必要があります。

### 6.3 テスト失敗時の対処

テストが失敗した場合は、エラー内容をそのままClaude Codeに伝えます:

```
テストが失敗しました。修正してください

FAILED tests/test_bulk_reduce.py::test_reduce_nonexistent_item
AssertionError: assert 404 == 400
```

Claude Codeが原因を分析して修正します。

## Step 7: コミットとPR作成

### 7.1 Claude Codeにコミットを依頼

Claude Codeに自然言語で依頼するだけでコミットとPR作成ができます:

```
変更内容をコミットしてください
```

Claude Codeが `git status` / `git diff` を確認し、適切なコミットメッセージを提案します。

### 7.2 プルリクエストの作成

```
PRを作成してください
```

Claude Codeが `gh pr create` を実行し、仕様書の内容に基づいたPR本文を生成します。

## ベストプラクティス

### 1. 明確な指示を出す
❌ 悪い例:
```
商品の一括取消を作って
```

✅ 良い例:
```
カートに登録済みの商品を複数行まとめて数量削減できるAPIを追加してください。
- 商品コードと削減数量のリストを受け取る
- 内部では既存の update_line_item_quantity_in_cart_async を再利用する
- カートに存在しない商品コードはエラーにする
- 登録数を超える削減数量はエラーにする
```

### 2. 段階的に進める
Spec Kitのフロー（specify → plan → tasks → implement）に沿って段階的に確認しながら進める。

### 3. テストを重視
実装後は必ずテストを実行し、失敗したらすぐに修正。

### 4. コンテキストを提供
Claude Codeに既存コードのパターンを参照させる:
```
services/cart/app/api/v1/cart.py の既存エンドポイントと同じパターンで実装してください
```

### 5. レビューを忘れない
AIが生成したコードも必ず人間がレビュー。

## トラブルシューティング

### 生成されたコードが既存パターンと異なる
```
services/cart/app/api/v1/cart.py の既存エンドポイントを参考にして、
同じパターンで実装し直してください
```

### テストが通らない
```
テストエラーの内容をそのままClaude Codeに貼り付け:

FAILED tests/test_bulk_reduce.py::test_bulk_reduce_quantity
AssertionError: ...

このエラーを修正してください
```

### 仕様が曖昧
```
/speckit.clarify を実行して、曖昧な要件を明確化
```

## 学習リソース

- [Claude Code 公式ドキュメント（日本語）](https://code.claude.com/docs/ja/)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [FastAPI 公式ドキュメント（日本語）](https://fastapi.tiangolo.com/ja/)

## 次のステップ

第4コマで学ぶこと:
- [第4コマ: Locustを用いた負荷試験の実践](04-locust-tutorial.md)

## まとめ

このチュートリアルで学んだこと:
- ✅ Spec Kitで仕様駆動開発のフローを体験
- ✅ Claude Codeとの効果的な対話方法
- ✅ AIエージェントを活用した実装・テスト
- ✅ 段階的な開発とレビューの重要性

仕様駆動開発により、要件から実装までの流れが明確になり、AIエージェントと協働することで開発効率が向上します。
