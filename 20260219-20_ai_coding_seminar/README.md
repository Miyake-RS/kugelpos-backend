# AIコーディング・ハンズオンセミナー資料

## 概要
AIエージェント（Claude Code）を活用した最新の開発手法を実践的に習得するハンズオン形式のセミナーです。GitHub Codespaces環境において、GitHub Spec Kitによる仕様駆動開発（Spec-Driven Development）、Claude Codeを用いたAIエージェント開発支援、およびLocustによる負荷試験の実践を通じて、KugelPOSの開発効率向上と品質保証体制の強化を実現します。

## セミナー全体フロー

```mermaid
graph TB
    Start([セミナー開始]) --> Class1[第1コマ: 環境構築の事前検証<br/>管理者向け・2-3h]
    Class1 --> Class2[第2コマ: 環境構築ハンズオン<br/>全員・2h]
    Class2 --> Class3[第3コマ: Spec Kit実践<br/>全員・2h]
    Class3 --> Class4[第4コマ: Locust実践<br/>全員・2h]
    Class4 --> Class5[第5コマ: ラップアップ<br/>全員・2h]
    Class5 --> End([セミナー終了])

    Class1 -.->|環境検証済| Class2
    Class2 -.->|開発環境| Class3
    Class3 -.->|実装成果| Class4
    Class4 -.->|性能データ| Class5

    style Start fill:#e1f5e1
    style End fill:#e1f5e1
    style Class1 fill:#fff4e6
    style Class2 fill:#e3f2fd
    style Class3 fill:#f3e5f5
    style Class4 fill:#fce4ec
    style Class5 fill:#e8f5e9
```

## セミナー構成（全5コマ）

### 第1コマ：環境構築の事前検証（管理者向け）
- **所要時間**: 2～3時間
- **対象**: 久下＋ユーザー責任者
- **実施形態**: リモート
- **内容**: 管理者がセットアップ手順を事前に実施し、お客様の環境で正しく構築できるか検証する
- **資料**: [01-02-setup-guide.md](tutorials/01-02-setup-guide.md)

### 第2コマ：環境構築ハンズオン（全員）
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **内容**: 講師がセットアップ手順を説明し、参加者が各自の環境を構築する
- **資料**: [01-02-setup-guide.md](tutorials/01-02-setup-guide.md)（第1コマと同一資料）

### 第3コマ：Spec Kit + Claude Codeによる仕様駆動開発の実践
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **資料**: [tutorials/03-speckit-tutorial.md](tutorials/03-speckit-tutorial.md)

### 第4コマ：Locustを用いた負荷試験の実践
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **資料**: [tutorials/04-locust-tutorial.md](tutorials/04-locust-tutorial.md)

### 第5コマ：ラップアップと今後の展開
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **資料**: [tutorials/05-wrapup-and-next-steps.md](tutorials/05-wrapup-and-next-steps.md)

## ディレクトリ構成

```
full/
├── README.md                              # 本ファイル（セミナー全体概要）
├── tutorials/                             # 各コマのチュートリアル
│   ├── README.md                          # チュートリアル一覧
│   ├── 01-02-setup-guide.md              # 第1・2コマ: 環境構築ガイド
│   ├── 03-speckit-tutorial.md            # 第3コマ: Spec Kit
│   ├── 04-locust-tutorial.md             # 第4コマ: Locust
│   └── 05-wrapup-and-next-steps.md       # 第5コマ: ラップアップ
└── documents/                             # 説明資料（図ベース）
    ├── README.md                          # 説明資料一覧
    ├── 01-seminar-environment.md          # セミナー環境
    ├── 02-kugelpos-environment.md         # KugelPOS環境
    ├── 03-docker-compose.md               # Docker Compose
    ├── 04-git-github.md                   # Git & GitHub
    ├── 05-claude-code-speckit.md          # Claude Code & Spec Kit
    └── 06-locust-load-testing.md          # Locust負荷テスト
```

## 成果物一覧

### 1. 説明資料（基本的に図がベース）
- [セミナー受講環境](documents/01-seminar-environment.md)
- [KugelPOS動作環境](documents/02-kugelpos-environment.md)
- [Docker / Docker Compose](documents/03-docker-compose.md)
- [Git & GitHub](documents/04-git-github.md)
- [Claude Code + Spec Kit](documents/05-claude-code-speckit.md)
- [Locust負荷テスト](documents/06-locust-load-testing.md)

### 2. 手順書（環境構築）
- [ハンズオン環境構築ガイド](tutorials/01-02-setup-guide.md)（第1・2コマ共通）

### 3. Spec Kit仕様駆動開発チュートリアル
- [Spec Kitチュートリアル](tutorials/03-speckit-tutorial.md)

### 4. Locust負荷テストチュートリアル
- [Locustチュートリアル](tutorials/04-locust-tutorial.md)

### 5. ラップアップ
- [ラップアップと今後の展開](tutorials/05-wrapup-and-next-steps.md)

## 前提条件

### 受講者の前提知識
- 基本的なLinuxコマンドの知識
- Gitの基本操作
- Pythonの基礎知識
- REST APIの基本的な理解
- Dockerの基本概念

### 必要な環境
- GitHubアカウント（Codespaces利用可能なもの）
- 受講者のローカルPC（Windows/Mac/Linux）
- VS Code（GitHub Codespaces拡張機能）
- Webブラウザ
- Anthropic APIキー

## セミナーの目標

### 第1コマ終了時（管理者）
- お客様の環境でセットアップ手順が正しく動作することを確認できている

### 第2コマ終了時
- GitHub Codespaces環境で開発できる
- KugelPOSをビルド・起動できる
- テストを実行できる
- Claude Code / Specify / Serena が利用できる

### 第3コマ終了時
- Claude Codeの基本操作ができる
- Spec Kitで仕様書を生成できる
- AIエージェントと協働して開発できる
- 仕様駆動開発のフローを理解している

### 第4コマ終了時
- Locustで負荷試験シナリオを作成できる
- 負荷試験を実行・モニタリングできる
- 結果を分析・レポートできる
- AIを活用して試験シナリオを生成できる

### 第5コマ終了時
- 学習内容を実務に適用できる
- AIエージェント開発のベストプラクティスを理解している
- 継続的な学習リソースを知っている
- トラブルシューティングができる

## 参考資料

- [KugelPOS開発ガイドライン](../../../CLAUDE.md)
- [Claude Code公式ドキュメント](https://docs.claude.com/en/docs/claude-code)
- [GitHub Spec Kit](https://github.com/github/gh-speckit)
- [Locust公式ドキュメント](https://docs.locust.io/)
