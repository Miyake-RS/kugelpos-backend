# セミナー受講環境

## GitHub Codespaces によるクラウド開発

---

## 1. 全体構成

```mermaid
graph TB
    subgraph "受講者ローカルPC"
        A[VS Code<br/>with GitHub Codespaces Extension]
        A2[Webブラウザ / MongoDB Compass / Redis Insight]
    end

    subgraph "GitHub Cloud"
        subgraph "GitHub Codespaces"
            B[Codespace<br/>Ubuntu 22.04 LTS<br/>2 cores / 8GB RAM]
            C[Dev Container<br/>事前構成済み開発環境]
        end
        D[GitHub Repository<br/>kugelpos-backend]
    end

    A -->|Codespaces接続| B
    A2 -->|ポート転送| B
    B --> C
    D -->|自動クローン| B

    subgraph "Codespace内部環境"
        subgraph "事前構成済み"
            E[Docker Engine]
            F[Docker Compose]
            G[Git]
            H[Python 3.12]
            I[Node.js 20.x]
        end
        subgraph "追加インストール"
            J[Claude Code]
            K[Specify]
        end
    end

    C --> E
    C --> F
    C --> G
    C --> H
    C --> I
```

**ポイント**:
- GitHub CodespacesでクラウドベースのLinux開発環境を即座に利用
- VS CodeからCodespacesに接続して開発
- リポジトリが自動的にクローンされ、開発ツールも事前構成済み
- Webブラウザ、MongoDB Compass、Redis Insightはポート転送によりCodespace内のサービスに接続

---

## 2. Codespaces接続フロー

```mermaid
sequenceDiagram
    participant User as 受講者
    participant GitHub as GitHub.com
    participant CS as Codespace<br/>(クラウドVM)
    participant VSCode as VS Code<br/>(ローカルPC)

    User->>GitHub: リポジトリページを開く
    User->>GitHub: "Code" → "Codespaces" → "Create codespace"
    GitHub->>CS: Codespace作成・起動
    CS-->>GitHub: 起動完了

    alt ブラウザで利用
        GitHub-->>User: ブラウザ版VS Codeが開く
    else VS Codeで利用
        User->>VSCode: "Codespaces: Connect to Codespace"
        VSCode->>CS: 接続確立
        CS-->>VSCode: リモートファイルシステム情報
    end

    User->>VSCode: ファイル編集・ターミナル操作
    VSCode->>CS: 操作コマンド送信
    CS-->>VSCode: 実行結果を返却
```

**ポイント**:
- SSH鍵やパスワードの設定は不要（GitHubアカウントで認証）
- Codespaceは数分で起動し、すぐに開発を開始できる
- ブラウザだけでも利用可能（VS Codeのインストールが不要）

---

## 3. GitHub Codespaces の仕組み

```mermaid
graph TB
    subgraph "GitHub"
        A[リポジトリ]
        B[.devcontainer/devcontainer.json<br/>環境定義ファイル]
    end

    subgraph "Codespace (クラウドVM)"
        C[Dev Container]
        D[ソースコード<br/>自動クローン]
        E[開発ツール<br/>自動インストール]
        F[VS Code Server]
    end

    A -->|クローン| D
    B -->|環境構築| C
    C --> D
    C --> E
    C --> F
```

**ポイント**:
- `.devcontainer/devcontainer.json` で開発環境を定義
- Codespace起動時に必要なツールが自動的にインストールされる
- 全員が同一の環境定義から環境を作成するため、差異が発生しない

---

## 4. 受講者ごとの独立環境

```mermaid
graph LR
    subgraph "GitHub Codespaces"
        subgraph "受講者A"
            A1[Codespace A<br/>独立したVM]
            A2[Docker環境]
            A3[KugelPOS]
        end

        subgraph "受講者B"
            B1[Codespace B<br/>独立したVM]
            B2[Docker環境]
            B3[KugelPOS]
        end

        subgraph "受講者C"
            C1[Codespace C<br/>独立したVM]
            C2[Docker環境]
            C3[KugelPOS]
        end
    end

    A1 --> A2 --> A3
    B1 --> B2 --> B3
    C1 --> C2 --> C3

    style A1 fill:#99ccff
    style B1 fill:#99ccff
    style C1 fill:#99ccff
```

**ポイント**:
- 各受講者が独立したCodespaceを持つ（他の受講者の操作に影響されない）
- 各Codespaceに独自のDocker環境が含まれる
- リソースの競合が発生しない

---

## 5. 受講者の作業フロー

```mermaid
graph TD
    A[セミナー開始] --> B[GitHubにログイン]
    B --> C[リポジトリページを開く]
    C --> D["Code → Codespaces → Create codespace"]
    D --> E[Codespace起動待ち<br/>約2-3分]
    E --> F[VS Codeが開く<br/>ブラウザ or ローカル]

    F --> G[ターミナルを開く]
    G --> H[quick_start.sh実行<br/>環境構築 40-50分]
    H --> I[KugelPOSサービス起動確認]
    I --> J[Claude Codeでコード編集・分析]
    J --> K[Locustで負荷テスト]

    K --> L{セミナー終了?}
    L -->|No| J
    L -->|Yes| M[Codespace停止]
```

**ポイント**:
- GitHubアカウントがあればすぐに開始できる
- Codespace停止後も環境は保持される（再開可能）
- ローカルPCのスペックに依存しない

---

## 6. リモート開発のメリット

### 従来の開発環境（ローカルPC）

```mermaid
graph TB
    subgraph "受講者A PC"
        A1[Windows<br/>8GB RAM]
        A2[Docker Desktop]
        A3[メモリ不足で起動失敗]
    end

    subgraph "受講者B PC"
        B1[macOS<br/>M1 Chip]
        B2[Docker Desktop]
        B3[アーキテクチャ違いでエラー]
    end

    subgraph "受講者C PC"
        C1[Ubuntu<br/>4GB RAM]
        C2[Docker Engine]
        C3[メモリ不足でビルド失敗]
    end

    A1 --> A2 --> A3
    B1 --> B2 --> B3
    C1 --> C2 --> C3

    style A3 fill:#ff9999
    style B3 fill:#ff9999
    style C3 fill:#ff9999
```

**問題点**:
- PCスペックのばらつき
- OSの違いによる動作差異
- 環境構築のトラブルシューティングに時間がかかる

---

### GitHub Codespaces（本セミナー）

```mermaid
graph TB
    subgraph "受講者A PC"
        A1[VS Code or ブラウザ]
    end

    subgraph "受講者B PC"
        B1[VS Code or ブラウザ]
    end

    subgraph "受講者C PC"
        C1[VS Code or ブラウザ]
    end

    subgraph "Codespace A"
        DA[Ubuntu 22.04<br/>2 cores / 8GB RAM]
    end
    subgraph "Codespace B"
        DB[Ubuntu 22.04<br/>2 cores / 8GB RAM]
    end
    subgraph "Codespace C"
        DC[Ubuntu 22.04<br/>2 cores / 8GB RAM]
    end

    A1 -->|Codespaces| DA
    B1 -->|Codespaces| DB
    C1 -->|Codespaces| DC

    style DA fill:#99ff99
    style DB fill:#99ff99
    style DC fill:#99ff99
```

**メリット**:
- 全員が同一スペックのクラウド環境を利用
- OS差異なし（全員Ubuntu 22.04）
- 各受講者が独立した環境を持つため、干渉なし
- ローカルPCのスペックに依存しない
- SSH鍵やVPN等のネットワーク設定が不要

---

## 7. VS Code + Codespacesの便利機能

### ファイルエクスプローラー

```mermaid
graph LR
    A[VS Code UI<br/>ローカルPC or ブラウザ] -->|Codespaces| B[Codespace上のファイルシステム]
    B --> C[/workspaces/kugelpos-backend/]
    C --> D[services/]
    C --> E[scripts/]
    C --> F[docs/]
```

- リモートファイルをローカルと同じ感覚で操作
- ドラッグ&ドロップでファイルアップロード可能

---

### 統合ターミナル

```mermaid
graph TB
    A[VS Code UI<br/>ターミナルパネル] -->|Codespaces| B[Codespace上のBashシェル]
    B --> C[docker compose up]
    B --> D[./quick_start.sh]
    B --> E[git status]
    B --> F[pipenv run pytest]
```

- ターミナルは自動的にCodespace上で実行
- 複数ターミナルを開いて並行作業可能

---

### ポートフォワーディング

```mermaid
graph LR
    subgraph "ローカルPC"
        A[ブラウザ<br/>localhost:8003]
        A2[MongoDB Compass<br/>localhost:27017]
        A3[Redis Insight<br/>localhost:6379]
        A ~~~ A2 ~~~ A3
    end

    subgraph "Codespace"
        B[:8003 Cart Service]
        B2[:27017 MongoDB]
        B3[:6379 Redis]
    end

    A -->|ポートフォワード| B
    A2 -->|ポートフォワード| B2
    A3 -->|ポートフォワード| B3
```

- Codespace内で起動したサービスにローカルのアプリからアクセス可能
- VS Codeが自動的にポートフォワーディングを設定
- MongoDB Compassから `localhost:27017` でCodespace内のMongoDBに接続
- Redis Insightから `localhost:6379` でCodespace内のRedisに接続

---

### VS Code拡張機能

```mermaid
graph TB
    subgraph "ローカルにインストール"
        A[GitHub Codespaces]
        B[Japanese Language Pack]
    end

    subgraph "Codespaceにインストール"
        C[Python]
        D[Docker]
        E[YAML]
        F[Markdown Preview]
    end

    A --> G[Codespace接続]
    G --> C
    G --> D
    G --> E
    G --> F
```

- 拡張機能はローカル/リモートで自動的に適切に配置される
- devcontainer.json で拡張機能を事前定義可能
- Python拡張はCodespace上のPython環境を認識

---

## 8. トラブルシューティング

### Codespaceが起動しない場合

```mermaid
graph TD
    A[Codespace起動失敗] --> B{エラーメッセージ確認}
    B -->|タイムアウト| C[ページをリロードして再試行]
    B -->|権限エラー| D[リポジトリへのアクセス権限を確認]
    B -->|リソース上限| E[不要なCodespaceを削除]

    C --> F[再作成]
    D --> G[管理者にアクセス権付与を依頼]
    E --> F
```

---

### 接続が切れた場合

```mermaid
graph TD
    A[接続断] --> B{状況確認}
    B -->|ネットワーク切断| C[インターネット接続を確認し再接続]
    B -->|Codespace停止| D["GitHub.com → Codespaces → 再開"]
    B -->|VS Codeエラー| E[VS Codeを再起動してCodespaceに再接続]

    C --> F[作業再開]
    D --> F
    E --> F
```

**ポイント**: Codespaceは停止しても環境が保持されるため、再開すれば作業を継続できる

---

## 9. まとめ

### セミナー受講環境の特徴

| 項目 | 内容 |
|------|------|
| **環境** | GitHub Codespaces (Ubuntu 22.04 LTS) |
| **スペック** | 2 cores / 8GB RAM |
| **接続方式** | VS Code Codespaces拡張 or ブラウザ |
| **認証** | GitHubアカウント |
| **利点** | 統一環境、独立環境、セットアップ不要 |

### 受講者が準備するもの

- GitHubアカウント（リポジトリへのアクセス権付与済み）
- ローカルPC（Windows/macOS/Linux いずれでも可）
- VS Code（GitHub Codespaces拡張機能インストール済み）※ブラウザのみでも可
- MongoDB Compass（ローカルPCにインストール）
- Redis Insight（ローカルPCにインストール）
- インターネット接続
- Anthropic APIキー（講師から配布）

---

## 参考資料

- [GitHub Codespaces公式ドキュメント](https://docs.github.com/ja/codespaces)
- [VS Code + Codespaces](https://code.visualstudio.com/docs/remote/codespaces)
- [Dev Containers仕様](https://containers.dev/)
