# イベントシーケンス図: 複数商品の一括数量削減API

**日付**: 2026-02-19
**対象エンドポイント**: `PATCH /api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction`

---

## 正常系: 一括削減成功

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI<br/>(cart.py)
    participant SVC as CartService<br/>(cart_service.py)
    participant SM as StateManager<br/>(entering_item_state.py)
    participant Cache as Daprキャッシュ<br/>(Redis State)

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[{itemCode, quantity}, ...]

    Note over API: Pydanticバリデーション<br/>min_length=1, max_length=100

    API->>SVC: bulk_reduce_item_quantity_in_cart_async(items_dict)

    SVC->>Cache: get_cart(cart_id)（単一読み込み）
    Cache-->>SVC: cart_doc

    SVC->>SM: check_event_sequence(BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART)
    SM-->>SVC: OK（entering_item状態）

    Note over SVC: 重複item_codeの<br/>quantity累積合算処理

    loop 各 item_code（合算後）
        SVC->>SVC: アクティブな行商品を item_code で検索<br/>（is_cancelled=false のみ対象）
        SVC->>SVC: reduction_qty < current_qty を検証
        SVC->>SVC: line_item.quantity -= reduction_qty
    end

    SVC->>SVC: __subtotal_async(cart_doc)<br/>小計を再計算

    SVC->>Cache: save_cart(cart_doc)（単一書き込み）
    Cache-->>SVC: 保存完了

    SVC-->>API: cart_doc（更新済み）
    API-->>Client: 200 OK<br/>ApiResponse[Cart]（更新後のカート全体）
```

---

## 異常系1: 存在しない商品コード（404）

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI
    participant SVC as CartService
    participant SM as StateManager
    participant Cache as Daprキャッシュ

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[{itemCode: "NONEXISTENT", quantity: 1}]

    Note over API: Pydanticバリデーション OK

    API->>SVC: bulk_reduce_item_quantity_in_cart_async(items_dict)
    SVC->>Cache: get_cart(cart_id)
    Cache-->>SVC: cart_doc
    SVC->>SM: check_event_sequence(...)
    SM-->>SVC: OK

    Note over SVC: 重複累積合算処理

    SVC->>SVC: item_code "NONEXISTENT" を行商品から検索
    Note over SVC: 一致する行商品なし（or is_cancelled=true）

    SVC--xAPI: LineItemNotFoundInCartException<br/>（error_code: 402006）
    Note over SVC: カートは更新されない

    API-->>Client: 404 Not Found<br/>{"error_code": "402006"}
```

---

## 異常系2: 削減数量 ≥ 現在数量（400）

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI
    participant SVC as CartService
    participant SM as StateManager
    participant Cache as Daprキャッシュ

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[{itemCode: "49-01", quantity: 5}]<br/>（現在数量が3のため超過）

    Note over API: Pydanticバリデーション OK

    API->>SVC: bulk_reduce_item_quantity_in_cart_async(items_dict)
    SVC->>Cache: get_cart(cart_id)
    Cache-->>SVC: cart_doc
    SVC->>SM: check_event_sequence(...)
    SM-->>SVC: OK

    Note over SVC: 重複累積合算処理

    SVC->>SVC: item_code "49-01" を行商品から検索 → 発見
    SVC->>SVC: 5 >= 3（reduction_qty >= current_qty）を検証

    SVC--xAPI: QuantityReductionExceedsException<br/>（error_code: 402007）
    Note over SVC: カートは更新されない

    API-->>Client: 400 Bad Request<br/>{"error_code": "402007"}
```

---

## 異常系3: 空リスト / 最大件数超過（422）

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[] または 101件以上のリスト

    Note over API: Pydanticバリデーション<br/>min_length=1 または max_length=100 違反

    API-->>Client: 422 Unprocessable Entity<br/>（バリデーションエラー詳細）
    Note over API: サービス層まで到達しない
```

---

## 異常系4: カートが商品登録中以外の状態（4xx）

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI
    participant SVC as CartService
    participant SM as StateManager
    participant Cache as Daprキャッシュ

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[{itemCode: "49-01", quantity: 1}]<br/>（カートが支払中などの状態）

    Note over API: Pydanticバリデーション OK

    API->>SVC: bulk_reduce_item_quantity_in_cart_async(items_dict)
    SVC->>Cache: get_cart(cart_id)
    Cache-->>SVC: cart_doc

    SVC->>SM: check_event_sequence(BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART)
    Note over SM: BULK_REDUCE は許可イベントに含まれない<br/>（paying / completed / cancelled 状態）
    SM--xSVC: EventBadSequenceException

    SVC--xAPI: 状態遷移エラー
    Note over SVC: カートは更新されない

    API-->>Client: 4xx エラー（状態遷移違反）
```

---

## 重複商品コードの累積合算フロー

```mermaid
sequenceDiagram
    autonumber
    actor Client as クライアント
    participant API as CartAPI
    participant SVC as CartService
    participant Cache as Daprキャッシュ

    Client->>API: PATCH /carts/{cart_id}/lineItems/bulkQuantityReduction<br/>[{itemCode:"49-01", qty:2}, {itemCode:"49-01", qty:1}]<br/>（同一商品コードを重複指定）

    Note over API: Pydanticバリデーション OK

    API->>SVC: bulk_reduce_item_quantity_in_cart_async(items_dict)
    SVC->>Cache: get_cart(cart_id)
    Cache-->>SVC: cart_doc（49-01: 数量5）

    Note over SVC: 重複累積合算処理<br/>"49-01" → 2 + 1 = 3

    SVC->>SVC: item_code "49-01" を検索 → 発見（数量5）
    SVC->>SVC: 3 < 5 → バリデーション OK
    SVC->>SVC: 5 - 3 = 2 を適用

    SVC->>SVC: 小計再計算
    SVC->>Cache: save_cart（49-01: 数量2）
    Cache-->>SVC: 保存完了

    SVC-->>API: cart_doc
    API-->>Client: 200 OK（49-01の数量が2のカート）
```
