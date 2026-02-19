# Docker および Docker Compose

## コンテナ技術とオーケストレーション

---

## 1. Dockerとは？

### 従来の仮想化 vs Docker

```mermaid
block-beta
    columns 2
    block:vm:1
        columns 1
        A5["⬛ 従来の仮想化（VM）"]
        A4["アプリ1 / アプリ2 / アプリ3"]
        A3["ゲストOS1 / ゲストOS2 / ゲストOS3"]
        A2["ハイパーバイザー"]
        A1["ホストOS"]
    end
    block:docker:1
        columns 1
        B5["⬛ Docker（コンテナ）"]
        B4["アプリ1 / アプリ2 / アプリ3"]
        B3["コンテナ1 / コンテナ2 / コンテナ3"]
        B2["Docker Engine"]
        B1["ホストOS"]
    end

    style A5 fill:#333,color:#fff,font-weight:bold
    style B5 fill:#333,color:#fff,font-weight:bold
```

| 項目 | 従来の仮想化（VM） | Docker（コンテナ） |
|------|-------------------|-------------------|
| **起動時間** | 数分 | 数秒 |
| **リソース** | OS分のメモリ・CPU必要 | 最小限 |
| **サイズ** | 数GB〜数十GB | 数MB〜数百MB |
| **分離レベル** | 完全分離（別OS） | プロセス分離 |
| **ポータビリティ** | 低い（ハイパーバイザー依存） | 高い（Docker Engineがあればどこでも） |

---

## 2. Dockerの基本概念

```mermaid
graph LR
    A[Dockerfile] -->|docker build| B[Docker Image]
    B -->|docker run| C[Docker Container]

    subgraph "Dockerfile"
        D["FROM python:3.12
        COPY . /app
        RUN pip install -r requirements.txt
        CMD python app.py"]
    end

    subgraph "Image（設計図）"
        E[不変<br/>読み取り専用<br/>レイヤー構造]
    end

    subgraph "Container（実行環境）"
        F[実行中<br/>書き込み可能<br/>分離環境]
    end

    A -.-> D
    B -.-> E
    C -.-> F
```

### 主要な用語

| 用語 | 説明 | 例 |
|------|------|-----|
| **Dockerfile** | コンテナの設計図（テキストファイル） | `services/cart/Dockerfile` |
| **Image** | Dockerfileからビルドされた実行可能なパッケージ | `kugelpos-cart:latest` |
| **Container** | Imageを実行した際の実体（実行中のプロセス） | `cart_service_1` |
| **Volume** | データ永続化領域（コンテナ外のストレージ） | `mongodb_data` |
| **Network** | コンテナ間通信用の仮想ネットワーク | `kugelpos_net` |

---

## 3. Dockerfileの構造

### KugelPOS Cartサービスの例

```dockerfile
# ベースイメージ（Python 3.12公式イメージ）
FROM python:3.12.11

# 日本語ロケール設定
RUN apt-get update && apt-get install -y --no-install-recommends locales \
    && echo "ja_JP.UTF-8 UTF-8" > /etc/locale.gen \
    && locale-gen ja_JP.UTF-8 \
    && update-locale LANG=ja_JP.UTF-8 \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

ENV LC_ALL=ja_JP.UTF-8
ENV LANG=ja_JP.UTF-8
ENV PIPENV_VENV_IN_PROJECT=0
ENV PIPENV_IGNORE_VIRTUALENVS=1

# 作業ディレクトリ設定
WORKDIR /app

# アプリケーションコードをコピー
COPY . /app

# Pipenvインストール & 依存関係インストール（システムワイド）
RUN pip install -U pip && pip install pipenv
RUN pipenv install --deploy --ignore-pipfile --system

# ポート公開（全サービス共通で内部ポートは8000）
EXPOSE 8000

# 起動コマンド
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> **補足**: 全サービスのコンテナ内部ポートは8000で統一されています。外部からのアクセスポート（8000〜8006）は docker-compose.yaml のポートマッピングで変換されます。

---

### Dockerfileの主要命令

```mermaid
graph TD
    A[FROM<br/>ベースイメージ指定] --> B[WORKDIR<br/>作業ディレクトリ設定]
    B --> C[RUN<br/>コマンド実行<br/>パッケージインストール等]
    C --> D[COPY<br/>ホストからファイルコピー]
    D --> E[ENV<br/>環境変数設定]
    E --> F[EXPOSE<br/>公開ポート宣言]
    F --> G[CMD<br/>コンテナ起動時のコマンド]

    style A fill:#ffcccc
    style G fill:#ccffcc
```

| 命令 | 用途 | 例 |
|------|------|-----|
| `FROM` | ベースイメージ指定 | `FROM python:3.12.11` |
| `WORKDIR` | 作業ディレクトリ | `WORKDIR /app` |
| `RUN` | ビルド時コマンド実行 | `RUN pip install pipenv` |
| `COPY` | ファイルコピー | `COPY . .` |
| `ENV` | 環境変数 | `ENV PYTHONUNBUFFERED=1` |
| `EXPOSE` | ポート公開宣言 | `EXPOSE 8000` |
| `CMD` | 起動コマンド | `CMD ["uvicorn", "app.main:app"]` |

---

## 4. Docker Composeとは？

### 単一コンテナ vs 複数コンテナ

```mermaid
graph TB
    subgraph "docker run（単一コンテナ）"
        A1[docker run -p 8003:8000<br/>--env MONGODB_URI=...<br/>kugelpos-cart]
    end

    subgraph "docker-compose（複数コンテナ）"
        B1[docker-compose.yaml]
        B2[MongoDB]
        B3[Redis]
        B4[Cart Service]
        B5[Report Service]
        B6[Journal Service]

        B1 --> B2
        B1 --> B3
        B1 --> B4
        B1 --> B5
        B1 --> B6
    end

    style A1 fill:#ffcccc
    style B1 fill:#ccffcc
```

**Docker Composeの利点**:
- **一括管理**: 複数コンテナを1つのYAMLファイルで定義
- **依存関係**: サービス間の起動順序制御
- **ネットワーク**: 自動で仮想ネットワーク作成
- **環境変数**: 一元管理
- **簡単起動**: `docker compose up` で全コンテナ起動

---

## 5. docker-compose.yamlの構造

```yaml
services:
  # サービス1: MongoDB
  mongodb:
    image: mongo:7.0
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    command: ["--replSet", "rs0"]
    networks:
      - kugelpos_net

  # サービス2: Redis
  redis:
    image: redis:7.0-alpine
    container_name: redis
    ports:
      - "6379:6379"
    networks:
      - kugelpos_net

  # サービス3: Cart Service
  cart:
    build:
      context: ./cart
      dockerfile: Dockerfile
    ports:
      - "8003:8000"    # ホスト:8003 → コンテナ内部:8000
    depends_on:
      - mongodb
      - redis
    networks:
      - kugelpos_net

# ボリューム定義
volumes:
  mongodb_data:

# ネットワーク定義
networks:
  kugelpos_net:
    driver: bridge
```

> **補足**: 環境変数（`MONGODB_URI` 等）は `docker-compose.override.yaml` で定義されており、基本定義ファイルには含まれていません。

---

## 6. docker-compose.yamlの主要セクション

| セクション | 用途 |
|-----------|------|
| `services` | コンテナサービスを定義するメインセクション |
| `volumes` | データ永続化領域の定義 |
| `networks` | コンテナ間の仮想ネットワーク定義 |

### services 内の主要キーワード

| キーワード | 用途 | 例 |
|-----------|------|-----|
| `image` | 既存イメージ指定 | `image: mongo:7.0` |
| `build` | Dockerfileからビルド | `build: ./cart` |
| `ports` | ポートマッピング | `"8003:8000"` |
| `environment` | 環境変数 | `MONGODB_URI=...` |
| `depends_on` | 起動順序制御 | `depends_on: [mongodb]` |
| `volumes` | ボリュームマウント | `mongodb_data:/data/db` |
| `networks` | ネットワーク接続 | `kugelpos_net` |

---

## 7. KugelPOSのDocker Compose構成

| ファイル | 役割 | 適用 |
|---------|------|------|
| `docker-compose.yaml` | 全サービス（7サービス + MongoDB + Redis）の基本定義 | 常時 |
| `docker-compose.override.yaml` | 開発環境用の上書き（環境変数、サービス間URL等） | 自動マージ |
| `docker-compose.mongodb-init.yaml` | MongoDB Replica Set 初期化 | 初回のみ |

**起動コマンド**:
```bash
# 基本起動（yamlとoverride.yamlを自動マージ）
docker compose up -d

# MongoDB Replica Set初期化（初回のみ）
docker compose -f docker-compose.yaml \
  -f docker-compose.mongodb-init.yaml \
  up mongodb-init
```

---

## 8. Docker Networkの仕組み

### KugelPOS内部ネットワーク

```mermaid
graph TB
    subgraph "ホストOS (Codespace)"
        A[Port 8000]
        B[Port 8001]
        C[Port 8002]
        D[Port 8003]
    end

    subgraph "kugelpos_net"
        E[Account<br/>:8000]
        F[Terminal<br/>:8000]
        G[Master Data<br/>:8000]
        H[Cart<br/>:8000]
        I[MongoDB<br/>:27017]
        J[Redis<br/>:6379]
    end

    A -->|ポートマッピング| E
    B -->|ポートマッピング| F
    C -->|ポートマッピング| G
    D -->|ポートマッピング| H

    E -->|内部通信| I
    E -->|内部通信| J
    H -->|内部通信| I
    H -->|内部通信| J
```

**ネットワークの特徴**:
- **内部通信**: コンテナ間は高速な内部ネットワークで通信。自動DNSによりコンテナ名（サービス名）で名前解決可能
  - 例: `mongodb://mongodb:27017`, `http://terminal:8000`
- **分離**: 外部からは公開ポート（ポートマッピング）経由のみアクセス可能

> **補足: ポートマッピングの仕組み**
> 各コンテナは独立したネットワーク空間を持つため、**異なるコンテナ間**であれば内部ポート番号が同じでも問題ありません（同一コンテナ内での重複は不可）。KugelPOSでは全サービスのコンテナ内部ポートは `8000` で統一されています。ユニークでなければならないのは**ホスト側のポート**（`ports:` の左側）だけです。
> - `"8000:8000"` → ホスト8000 で Account にアクセス
> - `"8001:8000"` → ホスト8001 で Terminal にアクセス
> - `"8003:8000"` → ホスト8003 で Cart にアクセス

---

### サービス名による名前解決

```mermaid
sequenceDiagram
    participant Cart as Cart Service
    participant DNS as Docker DNS
    participant MongoDB as MongoDB Container

    Cart->>DNS: "mongodb" を名前解決
    DNS-->>Cart: MongoDBコンテナのIPアドレス
    Cart->>MongoDB: mongodb://mongodb:27017に接続
```

**設定例**:
```yaml
# docker-compose.yaml
services:
  mongodb:
    container_name: mongodb
    # ...

  cart:
    environment:
      # サービス名 "mongodb" で接続可能
      - MONGODB_URI=mongodb://mongodb:27017/?replicaSet=rs0
```

> **補足**: Docker DNSが返すIPアドレスは `172.x.0.0/16` 帯のプライベートIPで、Docker が自動的に採番します。コンテナの再起動時にIPアドレスが変わる可能性があるため、IPアドレスではなくサービス名で通信することが重要です。

---

## 9. Docker Volumeとデータ永続化

```mermaid
graph TB
    subgraph "コンテナ（揮発性）"
        A[MongoDB Container<br/>/data/db]
        B[コンテナ削除すると<br/>データも消える]
    end

    subgraph "Docker Volume（永続性）"
        C[mongodb_data<br/>ホストOSのディスク]
        D[コンテナ削除しても<br/>データは残る]
    end

    A -.->|ボリュームマウント| C
    A --> B
    C --> D

    style B fill:#ffcccc
    style D fill:#ccffcc
```

**KugelPOSで使用しているボリューム**:

| 種類 | 用途 | 例 |
|------|------|-----|
| **名前付きボリューム** | MongoDBデータ永続化 | `mongodb_data:/data/db` |
| **バインドマウント（読み取り専用）** | Dapr設定ファイル | `./dapr/components:/dapr/components:ro` |

```yaml
volumes:
  mongodb_data:  # 名前付きボリューム定義

services:
  mongodb:
    volumes:
      - mongodb_data:/data/db  # 名前付きボリューム（DBデータ永続化）

  dapr_cart:
    volumes:
      - ./dapr/config.yaml:/dapr/config.yaml:ro  # バインドマウント（読み取り専用）
      - ./dapr/components:/dapr/components        # バインドマウント
```

---

## 10. Docker Composeコマンド一覧

| コマンド | 説明 | 使用場面 |
|---------|------|----------|
| `docker compose up -d` | 全コンテナをバックグラウンド起動 | 初回起動時 |
| `docker compose up --build -d` | ビルドしてからバックグラウンド起動 | Dockerfile変更後 |
| `docker compose down` | 全コンテナ停止・削除 | 終了時 |
| `docker compose down -v` | 全コンテナ停止・ボリュームも削除 | 完全リセット時 |
| `docker compose ps` | コンテナ状態確認 | 起動確認 |
| `docker compose logs -f cart` | Cartサービスのログをリアルタイム表示 | デバッグ時 |
| `docker compose exec cart bash` | Cartコンテナ内でBash起動 | デバッグ時 |
| `docker compose restart cart` | Cartサービスのみ再起動 | プロセス再起動時 |
| `docker compose build --no-cache cart` | Cartイメージをキャッシュなしでビルド | 完全再ビルド |

---

## 11. 起動順序制御とヘルスチェック

### depends_onとは

`depends_on` は、コンテナの起動順序を制御する仕組みです。

```yaml
services:
  cart:
    depends_on:
      - mongodb  # MongoDBコンテナが「起動」したらCartを起動
```

ただし、この書き方では **MongoDBのプロセスが起動した時点** でCartの起動が始まります。MongoDBが実際にリクエストを受け付けられる状態になったかどうかはチェックしません。

**問題点**:

```
1. docker compose up -d
2. MongoDBコンテナ起動（プロセス開始）← この時点でCartが起動開始
3. MongoDBが初期化中（まだ接続不可）
4. Cartサービスが接続試行 → 失敗（MongoDBがまだ準備中）
```

### ヘルスチェックによる解決

`healthcheck` を定義すると、コンテナ内部のサービスが実際に動作しているかを定期的に確認できます。`depends_on` と組み合わせることで、サービスが準備完了してから次のコンテナを起動できます。

```yaml
services:
  mongodb:
    image: mongo:7.0
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s      # チェック間隔
      timeout: 5s        # タイムアウト
      retries: 3         # 失敗許容回数（3回失敗でunhealthy）
      start_period: 10s  # 起動直後のチェック免除期間

  cart:
    depends_on:
      mongodb:
        condition: service_healthy  # MongoDBが「healthy」になるまで待機
```

**healthcheckパラメータの意味**:

| パラメータ | 説明 |
|-----------|------|
| `test` | ヘルスチェックコマンド（成功=exit 0） |
| `interval` | チェックの実行間隔 |
| `timeout` | コマンドのタイムアウト時間 |
| `retries` | 連続失敗の許容回数（超過で `unhealthy`） |
| `start_period` | コンテナ起動直後にチェックを免除する期間 |

### KugelPOSでの設定

KugelPOSでは、MongoDBと全7サービスにヘルスチェックが設定されています。

| 対象 | チェックコマンド | 間隔 | タイムアウト |
|------|-----------------|------|-------------|
| MongoDB | `mongosh --eval "db.adminCommand('ping')"` | 10秒 | 5秒 |
| 各サービス（7つ） | `curl -f http://localhost:8000/health` | 30秒 | 10秒 |

**依存関係の流れ**:

```
MongoDB (healthy) → 7つのサービス (healthy) → 各Daprサイドカー
```

- 全サービスが `depends_on: mongodb: condition: service_healthy` を指定
- DaprサイドカーはそれぞれのサービスとRedisに `depends_on` を指定

```mermaid
sequenceDiagram
    participant Compose as Docker Compose
    participant MongoDB as MongoDB
    participant Cart as Cart Service

    Compose->>MongoDB: コンテナ起動
    MongoDB->>MongoDB: 初期化中...

    loop healthcheck（10秒間隔）
        Compose->>MongoDB: mongosh --eval "db.adminCommand('ping')"
        MongoDB-->>Compose: 失敗（まだ準備中）
    end

    MongoDB->>MongoDB: 準備完了
    Compose->>MongoDB: mongosh --eval "db.adminCommand('ping')"
    MongoDB-->>Compose: 成功 → healthy状態

    Compose->>Cart: コンテナ起動（MongoDBがhealthyなので開始）
    Cart->>Cart: FastAPI起動中...

    loop healthcheck（30秒間隔）
        Compose->>Cart: curl -f http://localhost:8000/health
        Cart-->>Compose: 成功 → healthy状態
    end
```

---

## 12. KugelPOSの起動フロー

```mermaid
sequenceDiagram
    participant User as 開発者
    participant Script as scripts/start.sh
    participant Compose as Docker Compose
    participant MongoDB as MongoDB
    participant Redis as Redis
    participant Services as 7つのサービス

    User->>Script: ./start.sh

    Script->>Compose: docker compose ps mongodb<br/>（起動中か確認）

    alt MongoDBが未起動
        Script->>Compose: docker compose up -d mongodb redis
        Compose->>MongoDB: 起動
        Compose->>Redis: 起動

        Script->>Script: sleep 10秒<br/>（MongoDB起動待機）

        Script->>MongoDB: mongosh rs.status().ok<br/>（Replica Set確認）

        alt Replica Set未初期化
            Script->>Compose: docker compose -f ... up mongodb-init<br/>（初期化コンテナ起動）
        else 初期化済み
            Script->>Script: スキップ
        end
    else MongoDBが起動中
        Script->>Script: スキップ
    end

    Script->>Compose: docker compose up -d<br/>（全サービス起動）

    Compose->>Services: 7サービス並列起動

    Script->>Script: sleep 10秒<br/>（サービス起動待機）

    Script->>Compose: docker compose ps<br/>状態確認

    Script->>User: サービスURL表示<br/>起動完了
```

---

## 13. 開発時のワークフロー

### コード変更→反映の手順

ソースコードはビルド時にイメージへコピーされるため（`COPY . /app`）、ホスト側の編集だけでは反映されません。変更後は `build` でイメージを再作成します。

| 変更対象 | コマンド |
|---------|---------|
| Pythonコード / Dockerfile | `docker compose build cart && docker compose up -d cart dapr_cart` |
| docker-compose.yaml | `docker compose up -d` |

> **補足**: Daprサイドカーはサービスとネットワークを共有（`network_mode: "service:cart"`）しているため、サービス再作成時はサイドカー（`dapr_cart`）も合わせて起動し直します。

---

## 14. トラブルシューティング

### よくあるエラーと対処法

| エラー | 原因 | 対処法 |
|--------|------|--------|
| `port is already allocated` | ポート競合 | `lsof -i :8003` で確認、プロセス停止 |
| `Connection refused` | サービス未起動 | `docker compose ps` で状態確認 |
| `failed to build` | Dockerfile構文エラー等 | `docker compose build --no-cache cart` で再ビルド |
| `No space left on device` | ディスク容量不足 | `docker system prune -a` でクリーンアップ |
| `cannot connect to MongoDB` | MongoDB未起動 | `docker compose logs mongodb` で確認 |
| `Network not found` | ネットワーク削除済み | `docker compose down && docker compose up -d` |

> **調査の基本**: まず `docker compose logs <サービス名>` でログを確認します。

---

## 15. Docker Composeのベストプラクティス

### 環境変数の管理

```mermaid
graph TD
    A[環境変数] --> B{どこで定義?}

    B --> C[docker-compose.yaml<br/>デフォルト値]
    B --> D[docker-compose.override.yaml<br/>開発環境上書き]
    B --> E[.env ファイル<br/>機密情報]
    B --> F[環境変数<br/>CI/CD環境]

    C --> G[services:<br/>  cart:<br/>    environment:<br/>      - LOG_LEVEL=info]

    D --> H[services:<br/>  cart:<br/>    environment:<br/>      - LOG_LEVEL=debug]

    E --> I[SECRET_KEY=dev-key-xxx<br/>PUBSUB_API_KEY=dev-api-xxx]

    F --> J[export SECRET_KEY=prod-key-xxx<br/>docker compose up]

    style E fill:#ffcccc
    style I fill:#ffcccc
```

**推奨事項**:
- 機密情報は `.env` ファイル（Git管理外）
- デフォルト値は `docker-compose.yaml`
- 開発環境の上書きは `docker-compose.override.yaml`
- 本番環境は環境変数で注入

---

## 16. まとめ

### Dockerの利点

| 利点 | 説明 |
|------|------|
| **ポータビリティ** | どの環境でも同じように動作 |
| **分離性** | アプリケーションごとに独立した環境 |
| **軽量** | VMより起動が速く、リソース効率的 |
| **バージョン管理** | Dockerfileでインフラをコード化 |
| **スケーラビリティ** | コンテナ複製で簡単にスケール |

---

### Docker Composeの利点

| 利点 | 説明 |
|------|------|
| **一括管理** | 複数コンテナをYAMLファイルで管理 |
| **依存関係** | サービス間の起動順序を自動制御 |
| **ネットワーク** | コンテナ間通信を自動構成 |
| **再現性** | 同じ環境を簡単に再現可能 |
| **開発効率** | `docker compose up` 1コマンドで起動 |

