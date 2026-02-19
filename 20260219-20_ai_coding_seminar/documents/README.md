# KugelPOS AI駆動開発セミナー 説明資料

本ディレクトリには、KugelPOS AI駆動開発セミナーで使用する技術説明資料が含まれています。

## 説明資料一覧

### 1. [セミナー受講環境](./01-seminar-environment.md)
**GitHub Codespaces によるクラウド開発**

- 全体構成
- Codespaces接続フロー
- GitHub Codespacesの仕組み
- 受講者ごとの独立環境
- 受講者の作業フロー
- リモート開発のメリット
- VS Code + Codespacesの便利機能
- トラブルシューティング

**対象**: 全受講者（セミナー開始前の環境理解）

---

### 2. [KugelPOS 動作環境](./02-kugelpos-environment.md)
**マイクロサービスアーキテクチャとインフラストラクチャ**

- KugelPOS全体アーキテクチャ
- 7つのマイクロサービスの役割
- 典型的な取引フロー
- マルチテナント構成
- MongoDB Replica Setとデータベース設計
- Redisの役割（キャッシュ + Pub/Sub）
- Cartサービスのステートマシンパターン
- Reportサービスのプラグインアーキテクチャ
- サービス間通信パターン
- スケーラビリティと将来展望

**対象**: 全受講者（セッション1-2）

---

### 3. [Docker および Docker Compose](./03-docker-compose.md)
**コンテナ技術とオーケストレーション**

- Dockerとは？（従来の仮想化との比較）
- Dockerの基本概念（Dockerfile, Image, Container）
- Dockerfileの構造と主要命令
- Docker Imageのレイヤー構造
- Docker Composeとは？
- docker-compose.yamlの構造
- KugelPOSのDocker Compose構成
- Docker Networkの仕組み
- Docker Volumeとデータ永続化
- Docker Composeコマンド一覧
- 起動順序制御とヘルスチェック
- 開発時のワークフロー
- トラブルシューティング
- ベストプラクティス

**対象**: 全受講者（セッション1-2）

---

### 4. [Git および GitHub](./04-git-github.md)
**バージョン管理とチーム開発**

- Gitとは？（バージョン管理の基礎、集中型 vs 分散型）
- Gitの基本概念（ワーキングツリー、ステージングエリア、リポジトリ）
- コミットとは？（履歴、コミットメッセージ）
- ブランチとは？（並行開発、マージ）
- GitHubとは？（リモートリポジトリ、主要機能）
- Fork と Clone（セミナーでのフォーク運用）
- GitHub Flow（全体フロー、Git Flowとの比較）
- Pull Request（PRの役割と流れ）
- KugelPOSでのGit運用（ブランチ命名規則、Issue駆動開発）
- よく使うGitコマンド一覧
- トラブルシューティング

**対象**: 全受講者（セッション2-3）

---

### 5. [Claude Code + Spec Kit](./05-claude-code-speckit.md)
**AI駆動開発と仕様駆動開発**

- 用語整理（Spec Kit / specify / speckit の関係）
- 全体像（Claude Code と Spec Kit の役割）
- Claude Codeとは？（機能と動作メカニズム）
- Spec Kitとは？（仕様駆動開発ツールキット）
- Claude Code と Spec Kit の連携フロー
- 仕様駆動開発 vs 実装駆動開発
- 実践例: 売上レポートAPI追加
- Claude Codeのプロンプト例
- Spec Kitのコマンド詳細
- ベストプラクティス
- 開発効率の比較（従来 vs AI駆動）
- 品質管理のためのオプショナルコマンド
- 実践演習の流れ

**対象**: 全受講者（セッション3）

---

### 6. [Locust による負荷テスト](./06-locust-load-testing.md)
**負荷テストの基礎と実践**

- 負荷テストとは？（目的と種類）
- Locustとは？（特徴とアーキテクチャ）
- Locustfileの構造（実際のlocustfile.pyベース）
- ユーザー行動のシミュレーション
- 負荷テストシナリオ設計（通常運用・ストレス・スパイク）
- Locust Web UIとモニタリング
- ヘルパーメソッドの実装詳細（catch_responseパターン）
- パフォーマンス指標の分析
- Claude Codeを使った負荷テスト分析
- 負荷テスト実践の流れ
- ベストプラクティス
- まとめ

**対象**: 全受講者（セッション4）

---

## 更新履歴

- 2026-02-12: 初版作成（6つの説明資料ファイル）
