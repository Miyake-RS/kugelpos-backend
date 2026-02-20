# KugelPOS AI駆動開発セミナー チュートリアル

本ディレクトリには、KugelPOS AI駆動開発セミナーの各コマで使用するハンズオンチュートリアルが含まれています。

## チュートリアル一覧

### 1. [環境構築ガイド](./01-02-setup-guide.md)
**第1・2コマ共通（管理者事前検証 + 受講者ハンズオン）**

- GitHub リポジトリの Fork
- GitHub Codespaces の起動（VS Code 接続）
- プロジェクトのビルドと起動（quick_start.sh）
- テストスイートの実行
- MongoDB Compass / Redis Insight で接続確認
- Claude Code のインストール
- Specify（Spec Kit）のインストール
- Serena MCP のインストール
- Git / GitHub 操作の確認

**所要時間**: 第1コマ 2〜3時間（管理者）/ 第2コマ 2時間（全員）

---

### 2. [Specify + Claude Code による仕様駆動開発の実践](./03-speckit-tutorial.md)
**第3コマ**

- Claude Code の基本操作（起動、対話、終了）
- Specify で仕様書を生成（/speckit.specify）
- 技術計画の策定（/speckit.plan）
- AIエージェントと協働した実装
- コードレビューとテスト実行
- Git 操作（コミット、プッシュ、PR作成）

**所要時間**: 2時間

---

### 3. [Locust を用いた負荷試験の実践](./04-locust-tutorial.md)
**第4コマ**

- Locust のインストールと既存コードの確認
- 本番用イメージのビルドと起動
- テストデータの準備
- 負荷試験の実行とモニタリング（docker stats）
- 段階的負荷テスト（スモーク → ノーマル → ストレス）
- Claude Code による結果分析とレポート作成
- Claude Code によるシナリオ生成

**所要時間**: 2時間

---

### 4. [ラップアップと今後の展開](./05-wrapup-and-next-steps.md)
**第5コマ**

- CLAUDE.md — プロジェクトの知識をAIに共有する
- カスタムコマンド — 繰り返し作業を定型化する
- スキル — 再利用可能な手順をパッケージ化する
- Rules — ファイルパスに応じたルールを適用する
- MCP — 外部ツールと連携する
- Hooks — ツール実行を自動制御する
- Permission — AIの操作範囲を制御する
- Subagents / Agent Teams — 並行作業を加速する
- ヘッドレスモード — CI/CD やスクリプトで自動実行する

**所要時間**: 2時間

---

## 関連資料

各チュートリアルの背景知識については [説明資料](../documents/README.md) を参照してください。
