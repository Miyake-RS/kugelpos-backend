# KugelPOS 動作環境

## マイクロサービスアーキテクチャとインフラストラクチャ

---

## 1. KugelPOS 全体アーキテクチャ

```mermaid
graph TB
    subgraph "Frontend (今回は対象外)"
        A[POSターミナルアプリ]
        B[管理画面]
    end

    subgraph "Backend Services (今回のセミナー対象)"
        C[Account Service<br/>Port 8000]
        D[Terminal Service<br/>Port 8001]
        E[Master Data Service<br/>Port 8002]
        F[Cart Service<br/>Port 8003]
        G[Report Service<br/>Port 8004]
        H[Journal Service<br/>Port 8005]
        I[Stock Service<br/>Port 8006]
    end

    subgraph "Infrastructure"
        J[MongoDB<br/>Port 27017<br/>Replica Set]
        L[Dapr Sidecar<br/>各サービスに1つずつ]
        K[Redis<br/>Port 6379]
    end

    A -->|REST API| C
    A -->|REST API| F
    B -->|REST API| G

    C --> J
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J

    F -->|Pub/Sub・State| L
    D -->|Pub/Sub| L
    G -->|Subscribe| L
    H -->|Subscribe| L
    I -->|Subscribe| L
    L -->|State Store・Pub/Sub| K
```

**ポイント**:
- **7つのマイクロサービス**: 各サービスが独立して動作
- **MongoDB**: データ永続化（テナントごとに独立したDB）
- **Dapr**: 各サービスにサイドカーが付き、Pub/Sub・State Store を仲介
- **Redis**: Daprのバックエンドとして Pub/Sub、State Store（カート状態のキャッシュ・イベント重複排除）を担当

---

## 2. サービス一覧と役割

| サービス | ポート | 役割 |
|---------|-------|------|
| **Account** | 8000 | ユーザー認証、JWT発行 |
| **Terminal** | 8001 | 店舗・端末管理、APIキー管理 |
| **Master Data** | 8002 | 商品、税率、支払方法マスター |
| **Cart** | 8003 | カート処理、取引完了（ステートマシン） |
| **Report** | 8004 | 売上レポート、日計処理 |
| **Journal** | 8005 | 電子ジャーナル、取引ログ保存 |
| **Stock** | 8006 | 在庫管理、入出庫処理 |

---

## 3. 認証方式

KugelPOS では用途に応じて2種類の認証方式を使い分けています。

### JWT Bearer トークン（管理者向け）

```mermaid
sequenceDiagram
    participant Admin as 管理者
    participant Account as Account Service
    participant Other as 他のサービス

    Admin->>Account: POST /accounts/token<br/>{username, password, client_id: tenant_id}
    Account->>Account: パスワード検証<br/>JWTトークン生成
    Account-->>Admin: access_token

    Admin->>Other: リクエスト<br/>Authorization: Bearer {token}
    Other->>Other: JWTトークン検証<br/>tenant_id・権限を取得
    Other-->>Admin: レスポンス
```

- **用途**: テナント管理、マスターデータ登録、端末登録など管理操作
- **発行元**: Account Service（`POST /accounts/token`）
- **ヘッダー**: `Authorization: Bearer {token}`
- **有効期限**: 30分（設定変更可能）
- **ペイロード**: `username`, `tenant_id`, `is_superuser`, `exp`
- **署名**: 全サービス共通の `SECRET_KEY`（HS256）で署名・検証

---

### API Key（POS端末向け）

```mermaid
sequenceDiagram
    participant POS as POSアプリ
    participant Cart as Cart Service
    participant Terminal as Terminal Service

    Note over POS,Cart: 端末登録時に発行された API Key を使用

    POS->>Cart: リクエスト<br/>X-API-KEY: {api_key}<br/>?terminal_id={terminal_id}
    Cart->>Terminal: API Key 検証要求
    Terminal-->>Cart: 端末情報（tenant_id, store_code 等）
    Cart-->>POS: レスポンス
```

- **用途**: POS端末からの取引処理（カート操作、商品照会など）
- **発行元**: Terminal Service（端末登録時に `secrets.token_urlsafe(32)` で自動生成）
- **ヘッダー**: `X-API-KEY: {api_key}`
- **有効期限**: なし（端末が有効な限り使用可能）
- **テナント識別**: terminal_id の先頭セグメント（例: `T0001-001-01` → `T0001`）

---

### 認証方式の使い分け

| 認証方式 | ヘッダー | 用途 | 利用者 |
|---------|---------|------|-------|
| **JWT Bearer** | `Authorization: Bearer {token}` | 管理操作（ユーザー作成、マスター登録、端末登録） | 管理者 |
| **API Key** | `X-API-KEY: {api_key}` | 取引処理（カート操作、商品照会、決済） | POS端末 |

> **補足**: Master Data Service など一部のサービスは両方の認証方式に対応しており、管理者（JWT）からもPOS端末（API Key）からもアクセス可能です。

---

## 4. 代表的な処理フロー

### 4.1 テナント・ユーザー作成と初期データ登録

```mermaid
sequenceDiagram
    participant Admin as 管理者
    participant Account as Account Service
    participant Terminal as Terminal Service
    participant Master as Master Data<br/>Service

    Note over Admin,Account: Phase 1: テナント・スーパーユーザー作成（認証不要）

    Admin->>Account: POST /accounts/register<br/>{username, password, tenant_id}
    Account->>Account: テナント用DB作成<br/>パスワードをbcryptハッシュ化
    Account-->>Admin: tenant_id, is_superuser: true

    Note over Admin,Account: Phase 2: ログインしてJWTトークン取得

    Admin->>Account: POST /accounts/token<br/>{username, password, client_id: tenant_id}
    Account-->>Admin: access_token (JWT)

    Note over Admin,Master: Phase 3: マスターデータ登録（JWT認証）

    Admin->>Master: POST /tenants/{tenant_id}/items<br/>Authorization: Bearer {JWT}<br/>{item_code, description, unit_price, tax_code, ...}
    Master-->>Admin: 商品登録完了

    Admin->>Master: POST /tenants/{tenant_id}/payments<br/>Authorization: Bearer {JWT}<br/>{payment_code, description, ...}
    Master-->>Admin: 支払方法登録完了

    Note over Admin,Terminal: Phase 4: 端末登録（JWT認証）

    Admin->>Terminal: POST /terminals<br/>Authorization: Bearer {JWT}<br/>{store_code, terminal_no}
    Terminal->>Terminal: API Key 自動生成<br/>secrets.token_urlsafe(32)
    Terminal-->>Admin: terminal_id, api_key
```

**ポイント**:
1. **スーパーユーザー作成**: `POST /accounts/register` は認証不要（テナント初期化用）
2. **JWT認証**: 以降の管理操作はすべてJWTトークン（Bearer）で認証
3. **マスターデータ登録**: 商品・支払方法などをJWT認証で登録
4. **端末登録**: Terminal Serviceが API Key を自動生成。この API Key がPOS端末の認証に使われる

---

### 4.2 典型的な取引フロー

```mermaid
sequenceDiagram
    participant POS as POSアプリ
    participant Cart as Cart Service
    participant Master as Master Data<br/>Service
    participant Dapr as Dapr Sidecar
    participant Journal as Journal Service
    participant Report as Report Service
    participant Stock as Stock Service

    Note over POS,Cart: 認証: X-API-KEY ヘッダー + terminal_id

    POS->>Cart: POST /carts（カート作成）
    Cart-->>POS: cart_id

    POS->>Cart: POST /carts/{id}/lineItems（商品追加）
    Cart->>Master: GET /items/{code}/details（商品マスター取得）
    Master-->>Cart: 商品情報（価格・税区分等）
    Cart-->>POS: カート更新

    POS->>Cart: POST /carts/{id}/subtotal（小計計算）
    Cart-->>POS: 税込金額

    POS->>Cart: POST /carts/{id}/payments（支払い登録）
    Cart-->>POS: 支払い情報

    POS->>Cart: POST /carts/{id}/bill（取引確定）
    Cart->>Cart: ステートマシン遷移<br/>(paying→completed)
    Cart->>Cart: MongoDB に取引ログ保存

    Cart->>Dapr: publish_event<br/>topic: topic-tranlog
    Cart-->>POS: 取引完了レスポンス

    Note over Dapr,Stock: 以降は非同期（POSへのレスポンスとは独立）

    Dapr-->>Journal: 取引ログ受信
    Dapr-->>Report: 取引ログ受信
    Dapr-->>Stock: 取引ログ受信

    par 非同期並列処理
        Journal->>Journal: 電子ジャーナル保存
    and
        Report->>Report: 売上集計更新
    and
        Stock->>Stock: 在庫数更新
    end
```

**ポイント**:
1. **API Key認証**: POSターミナルは `X-API-KEY` ヘッダーで認証（Terminal Serviceで発行されたAPIキーを使用）
2. **商品マスター取得**: Cart Serviceが内部でMaster Data Serviceを呼び出して商品情報を取得（POSアプリは商品コードを送るだけ）
3. **ステートマシン**: カート作成から取引確定まで状態遷移で管理
4. **非同期配信**: 取引確定時にDapr Pub/Sub経由でJournal、Report、Stockに並列配信

---

## 5. マルチテナント構成

```mermaid
graph TB
    subgraph "Tenant A (T0001)"
        A1[db_cart_T0001]
        A2[db_report_T0001]
        A3[db_journal_T0001]
    end

    subgraph "Tenant B (T0002)"
        B1[db_cart_T0002]
        B2[db_report_T0002]
        B3[db_journal_T0002]
    end

    subgraph "Shared Services"
        D[Cart Service<br/>DB_NAME_PREFIX=db_cart]
        E[Report Service<br/>DB_NAME_PREFIX=db_report]
        F[Journal Service<br/>DB_NAME_PREFIX=db_journal]
    end

    D -->|T0001| A1
    D -->|T0002| B1

    E -->|T0001| A2
    E -->|T0002| B2

    F -->|T0001| A3
    F -->|T0002| B3
```

**ポイント**:
- **テナント分離**: 各テナント × 各サービスごとに独立したMongoDBデータベースを持つ
- **DB命名規則**: `{DB_NAME_PREFIX}_{tenant_id}`（例: `db_cart_T0001`）
- **共有サービス**: 同じサービスインスタンスが全テナントに対応
- **テナント識別**: `X-API-KEY` ヘッダーから terminal_id を取得し、先頭セグメントが tenant_id（例: `T0001-001-01` → `T0001`）。またはJWTトークンの claims から取得
- **データ分離**: データベースレベルで完全分離（セキュリティ）

---

## 6. Dapr + Redis の役割

### 役割1: Pub/Sub メッセージング

```mermaid
graph TB
    subgraph "Publisher"
        A[Cart Service<br/>取引完了]
        A2[Terminal Service<br/>現金出納・開閉設]
    end

    subgraph "Dapr Layer"
        B[Dapr Sidecar]
    end

    C[Redis<br/>Pub/Sub Backend]

    subgraph "Subscribers"
        D[Journal Service<br/>電子ジャーナル保存]
        E[Report Service<br/>売上集計]
        F[Stock Service<br/>在庫更新]
    end

    A -->|Publish| B
    A2 -->|Publish| B
    B --> C
    C --> B
    B -->|Subscribe| D
    B -->|Subscribe| E
    B -->|Subscribe| F
```

**ポイント**:
- サービスは Redis に直接接続せず、**Dapr Sidecar 経由** でPub/Subを利用
- Dapr がバックエンドとして Redis を使用（サービスからは抽象化されている）

---

### 主なトピックとコンポーネント

| Dapr コンポーネント名 | トピック名 | Publisher | Subscribers |
|----------------------|-----------|-----------|-------------|
| `pubsub-tranlog-report` | `topic-tranlog` | Cart | Journal, Report, Stock |
| `pubsub-cashlog-report` | `topic-cashlog` | Terminal | Journal, Report |
| `pubsub-opencloselog-report` | `topic-opencloselog` | Terminal | Journal, Report |

**メリット**:
- サービス間疎結合
- 非同期処理で性能向上
- 新サービス追加が容易（Subscribe追加のみ）
- バックエンド変更（Redis → Kafka等）がサービスコードに影響しない

---

### 役割2: State Store（状態管理）

```mermaid
graph LR
    subgraph "Services"
        A[Cart Service]
        B[Journal / Report / Stock]
    end

    subgraph "Dapr Layer"
        C[Dapr Sidecar]
    end

    D[Redis<br/>State Store Backend]

    A -->|カート状態の保存・取得<br/>cartstore| C
    B -->|イベント重複排除<br/>statestore| C
    C -->|state.redis| D
```

**State Store コンポーネント**:

| Dapr コンポーネント名 | 用途 | 利用サービス |
|----------------------|------|-------------|
| `statestore` | イベント重複排除（冪等性保証） | Journal, Report, Stock |
| `cartstore` | カート状態のキャッシュ | Cart |

**ポイント**:
- サービスは Dapr の State Store API 経由で状態を保存・取得
- バックエンドは Redis（`statestore`: DB 1 / TTL 3600秒、`cartstore`: DB 2 / TTL 36000秒）
- サービスコードから Redis の存在は抽象化されている

---

## 7. Cartサービスのステートマシンパターン

```mermaid
stateDiagram-v2
    [*] --> initial
    initial --> idle: カート作成

    idle --> entering_item: 商品追加開始
    entering_item --> idle: 商品追加完了

    idle --> paying: 決済開始
    paying --> completed: 決済成功
    paying --> cancelled: 決済失敗/キャンセル

    completed --> [*]
    cancelled --> [*]

    note right of initial
        初期状態
    end note

    note right of idle
        待機状態
        商品追加・決済可能
    end note

    note right of entering_item
        商品入力中
        バーコードスキャン待ち
    end note

    note right of paying
        決済処理中
        金額確定・支払い処理
    end note

    note right of completed
        取引完了
        ジャーナル・レポート送信
    end note

    note right of cancelled
        取引中止
    end note
```

**実装クラス**:
- `AbstractState`: 全状態の基底クラス
- `InitialState`: 初期状態
- `IdleState`: 待機状態
- `EnteringItemState`: 商品入力中
- `PayingState`: 決済処理中
- `CompletedState`: 取引完了
- `CancelledState`: 取引中止

**状態管理**:
- `CartStateManager`: 状態遷移を制御
- 各状態クラスが許可される操作を定義
- 不正な状態遷移を防止

---

## 8. プラグインアーキテクチャ

Report Service と Cart Service で `plugins.json` + `importlib` による動的プラグインロードを採用しています。

### Report Service — レポート生成プラグイン

```mermaid
graph TB
    A[Report Service] --> B[ReportPluginManager]

    B -.->|設定読み込み| H[plugins.json]
    B -->|importlib で動的ロード| C{Report Type}

    C -->|sales| D[SalesReportMaker<br/>売上レポート]
    C -->|payment| E[PaymentReportMaker<br/>支払方法別レポート]
    C -->|category| F[CategoryReportMaker<br/>カテゴリ別レポート]
    C -->|item| G[ItemReportMaker<br/>商品別レポート]

    D --> I[MongoDB<br/>Aggregation Pipeline]
    E --> I
    F --> I
    G --> I
```

---

### プラグインのエントリーポイント一覧

| サービス | エントリーポイント | 抽象基底クラス | 登録済みプラグイン |
|---------|-------------------|---------------|------------------|
| Report | `report_makers` | `IReportPlugin` | SalesReportMaker, CategoryReportMaker, ItemReportMaker, PaymentReportMaker |
| Cart | `payment_strategies` | `AbstractPayment` | PaymentByCash（現金）, PaymentByCashless（キャッシュレス）, PaymentByOthers（その他） |
| Cart | `sales_promo_strategies` | `AbstractSalesPromo` | SalesPromoSample（サンプル実装） |
| Cart | `receipt_data_strategies` | `AbstractReceiptData` | ReceiptDataSample（レシートデータ生成） |

**共通の仕組み**:
- `plugins.json` で `module`・`class`・`args` を定義し、`importlib` で動的ロード
- 抽象基底クラスでプラグイン契約を定義
- 新しいプラグインは `plugins.json` に追加するだけで既存コードに影響なし

---

## 9. 環境変数とコンテナ起動順序

### Docker Compose起動順序

```mermaid
graph TD
    A[docker compose up] --> B[MongoDB起動]
    B --> C[MongoDB Replica Set<br/>初期化待機 10秒]
    C --> D{Replica Set<br/>初期化済み?}
    D -->|No| E[mongodb-init実行<br/>rs.initiate]
    D -->|Yes| F[スキップ]
    E --> G[Redis起動]
    F --> G

    G --> H[7つのサービス並列起動]

    H --> I[Account Service]
    H --> J[Terminal Service]
    H --> K[Master Data Service]
    H --> L[Cart Service]
    H --> M[Report Service]
    H --> N[Journal Service]
    H --> O[Stock Service]
```

**起動順序制御**:
- `depends_on`: サービス間依存関係
- `healthcheck`: コンテナ健全性チェック
- `scripts/start.sh`: 起動スクリプトで制御

---

### 重要な環境変数

| 変数名 | 用途 | デフォルト値 |
|-------|------|-------------|
| `MONGODB_URI` | MongoDB接続先 | `mongodb://mongodb:27017/?replicaSet=rs0` |
| `DB_NAME_PREFIX` | DB名プレフィックス | サービスごとに異なる（例: `db_cart`） |
| `SECRET_KEY` | JWT署名鍵 | `test-secret-key-for-development-only` |
| `DAPR_HTTP_PORT` | Daprポート | `3500` |

**設定箇所**:
1. `docker-compose.override.yaml` (最優先)
2. `docker-compose.yaml` (デフォルト)
3. `.env` ファイル (サービス個別)
4. `settings.py` (コード内デフォルト)

---

## 10. ヘルスチェックエンドポイント

```mermaid
sequenceDiagram
    participant User as 管理者
    participant Script as check_service_health.sh
    participant Service as サービス
    participant MongoDB as MongoDB
    participant Dapr as Dapr Sidecar

    User->>Script: 実行
    Script->>Service: GET /health

    Service->>MongoDB: 直接接続確認
    MongoDB-->>Service: OK

    Service->>Dapr: Sidecar確認（/v1.0/healthz）
    Dapr-->>Service: OK

    Service->>Dapr: State Store 読み書きテスト
    Dapr-->>Service: OK

    Service-->>Script: {"status": "healthy",<br/>"mongodb": "connected",<br/>"dapr": "connected"}

    Script-->>User: ✓ service: HEALTHY
```

**ヘルスチェック内容**:
- MongoDB 直接接続確認
- Dapr Sidecar 疎通確認
- Dapr State Store 読み書きテスト（Redis はDapr経由で間接確認）
- Dapr Pub/Sub 確認
- バックグラウンドジョブ確認（Reportサービス）

**使用例**:
```bash
./scripts/check_service_health.sh -v
```

**出力例**:
```
=== Service Health Check ===
✓ account: HEALTHY
✓ terminal: HEALTHY
✓ master-data: HEALTHY
✓ cart: HEALTHY
✓ report: HEALTHY
✓ journal: HEALTHY
✓ stock: HEALTHY

All services are healthy!
```

---

## 11. ログとデバッグ

### ログ確認方法

```mermaid
graph TB
    A[ログ確認したい] --> B{どのサービス?}

    B -->|全サービス| C[docker compose logs -f]
    B -->|特定サービス| D[docker compose logs -f cart]
    B -->|最新100行のみ| E[docker compose logs --tail=100 cart]

    C --> F[ログストリーム表示]
    D --> F
    E --> F
```

**コマンド例**:
```bash
# 全サービスのログをリアルタイム表示
docker compose logs -f

# Cartサービスのみ
docker compose logs -f cart

# Reportサービスの最新100行
docker compose logs --tail=100 report

# エラーのみフィルタ
docker compose logs cart | grep ERROR
```

---

### コンテナ内でのデバッグ

```mermaid
graph LR
    A[VS Code Terminal] -->|docker compose exec| B[コンテナ内Bash]
    B --> C[プロセス確認<br/>ps aux]
    B --> D[ポート確認<br/>netstat -tlnp]
    B --> E[環境変数確認<br/>env sort]
    B --> F[Pythonデバッグ<br/>pipenv run python -m pdb]
```

**デバッグコマンド**:
```bash
# コンテナに入る
docker compose exec cart bash

# 中で実行
ps aux
netstat -tlnp
env | sort
pipenv run pytest tests/ -v
```

---

## 12. Azure Container Apps へのデプロイ

### デプロイ構成

```mermaid
graph TB
    subgraph "開発環境（Codespaces）"
        A[ソースコード] --> B[Docker Build<br/>linux/amd64]
    end

    subgraph "Azure Container Registry"
        C[コンテナイメージ<br/>7サービス分]
    end

    subgraph "Azure Container Apps（Japan East）"
        D[account]
        E[terminal]
        F[master-data]
        G[cart]
        H[report]
        I[journal]
        J[stock]
    end

    B -->|push| C
    C -->|deploy| D
    C -->|deploy| E
    C -->|deploy| F
    C -->|deploy| G
    C -->|deploy| H
    C -->|deploy| I
    C -->|deploy| J
```

### デプロイ手順

```bash
# Step 1: Docker イメージのビルド & プッシュ（約35-40分）
./scripts/build-and-push-azure.sh -t v0.2.0 --push

# Step 2: Container Apps の更新（約2-5分、ローリングアップデート）
./scripts/update-azure-container-apps.sh -t v0.2.0

# Step 3: ヘルスチェック
./scripts/check_service_health.sh -a <app-domain> -v
```

**ポイント**:
- Docker Compose と同じコンテナイメージを Azure Container Apps にデプロイ
- ローリングアップデートによるゼロダウンタイム更新
- ヘルスチェックスクリプトで全サービスの稼働状態を一括確認

### スケーラビリティ

- **水平スケール**: 各サービスが独立してインスタンス数を増減可能（Container Apps の機能）
- **ステートレス設計**: セッション状態は MongoDB と Redis（Dapr経由）に保存されているため、インスタンスを増やすだけでスケールアウト可能
- **自動スケーリング**: HTTP リクエスト数や CPU 使用率に基づく自動スケールルールを設定可能

---

## 13. まとめ

### KugelPOS動作環境の特徴

| 項目 | 内容 |
|------|------|
| **アーキテクチャ** | マイクロサービス（7サービス） |
| **データベース** | MongoDB Replica Set（テナント分離） |
| **Dapr + Redis** | Pub/Sub（非同期メッセージング）+ State Store（状態管理） |
| **認証** | JWT Bearer（管理者）+ API Key（POS端末） |
| **状態管理** | ステートマシンパターン（Cart） |
| **拡張性** | プラグインアーキテクチャ（Report, Cart） |
| **通信** | 同期（REST API）+ 非同期（Dapr Pub/Sub） |
| **デプロイ** | Docker Compose（開発）/ Azure Container Apps（本番） |
| **スケーラビリティ** | 水平スケール可能（ステートレス設計） |

### 設計思想

1. **マイクロサービス**: 単一責任の原則、独立デプロイ可能
2. **疎結合**: Pub/Subで非同期通信、サービス間依存最小化
3. **マルチテナント**: データベースレベルでテナント分離
4. **拡張性**: プラグインパターンで機能追加容易
5. **信頼性**: Replica Set、ヘルスチェック、エラーハンドリング

