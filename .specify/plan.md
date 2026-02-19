# 実装プラン: 複数商品の一括数量削減API

## Context
カートに登録済みの商品を1件ずつ `PATCH /carts/{cart_id}/lineItems/{lineNo}/quantity` で更新する必要があり、
複数商品を一括で数量削減するユースケースに対応できていない。
item_code ベースで複数商品をまとめて数量削減できる新規エンドポイントを追加する。

---

## 新規エンドポイント

```
PATCH /api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction
```

### リクエスト
```json
[
  {"itemCode": "ITEM001", "quantity": 2},
  {"itemCode": "ITEM002", "quantity": 1}
]
```

### レスポンス
既存と同様の `ApiResponse[Cart]` を返す。

---

## 変更ファイル一覧（変更順）

### 1. エラーコード追加
**`app/exceptions/cart_error_codes.py`**
```python
LINE_ITEM_NOT_FOUND_IN_CART = "402006"   # カート内に指定 item_code の行が存在しない
QUANTITY_REDUCTION_EXCEEDS_CURRENT = "402007"  # 削減数量 >= 現在の数量
```

### 2. 例外クラス追加
**`app/exceptions/cart_exceptions.py`**
```python
class LineItemNotFoundInCartException(ServiceException):
    # status_code: HTTP_404_NOT_FOUND
    # error_code: CartErrorCode.LINE_ITEM_NOT_FOUND_IN_CART

class QuantityReductionExceedsException(ServiceException):
    # status_code: HTTP_400_BAD_REQUEST
    # error_code: CartErrorCode.QUANTITY_REDUCTION_EXCEEDS_CURRENT
```

### 3. イベント追加
**`app/services/cart_service_event.py`**
```python
BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART = "bulk_reduce_item_quantity_in_cart_async"
```

### 4. ステート許可リスト更新
**`app/services/states/entering_item_state.py`**
- `allowed_events` に `BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART` を追加

### 5. スキーマ追加
**`app/api/common/schemas.py`**
```python
class BaseBulkQuantityReductionItem(BaseSchemmaModel):
    item_code: str
    quantity: int  # 削減する数量（正の整数）
```

**`app/api/v1/schemas.py`**
```python
class BulkQuantityReductionItem(BaseBulkQuantityReductionItem):
    pass
```

### 6. サービスメソッド追加
**`app/services/cart_service.py`**

新メソッド `bulk_reduce_item_quantity_in_cart_async` を追加。
`update_line_item_quantity_in_cart_async` と同じパターンで実装し、一括処理に最適化する。

```python
async def bulk_reduce_item_quantity_in_cart_async(
    self,
    items: list[dict]  # [{"item_code": str, "quantity": int}]
) -> CartDocument:
    # 1. キャッシュからカートを1回取得
    cart_doc = await self.__get_cached_cart_async(self.cart_id)

    # 2. ステートチェック（1回）
    self.state_manager.check_event_sequence(self)

    # 3. 各商品に対してバリデーションと数量更新
    for item in items:
        item_code = item["item_code"]
        reduction_qty = item["quantity"]

        # item_code でアクティブな行を検索
        line_item = next(
            (li for li in cart_doc.line_items
             if li.item_code == item_code and not li.is_cancelled),
            None
        )
        if line_item is None:
            raise LineItemNotFoundInCartException(...)

        # 削減数量 >= 現在数量 はエラー（0以下になる）
        if reduction_qty >= line_item.quantity:
            raise QuantityReductionExceedsException(...)

        # 数量を更新
        line_item.quantity = line_item.quantity - reduction_qty

    # 4. 小計再計算（1回）
    cart_doc = await self.__subtotal_async(cart_doc)

    # 5. キャッシュ保存（1回）
    await self.__cache_cart_async(cart_doc=cart_doc, cart_status=CartStatus.NoUpdate)

    return cart_doc
```

> **設計方針**: `update_line_item_quantity_in_cart_async` と同じ処理フロー（キャッシュ取得→ステートチェック→量更新→小計→キャッシュ保存）を踏襲しつつ、N件を一括処理することでキャッシュ読み書きを1回に抑える。

### 7. サービスインターフェース更新
**`app/services/cart_service_interface.py`**
- 同メソッドシグネチャを追加

### 8. APIエンドポイント追加
**`app/api/v1/cart.py`**
```python
@router.patch(
    "/carts/{cart_id}/lineItems/bulkQuantityReduction",
    status_code=status.HTTP_200_OK,
    response_model=ApiResponse[Cart],
    responses={...},  # 既存エンドポイントと同じ responses 辞書
)
async def bulk_reduce_item_quantity(
    items: list[BulkQuantityReductionItem],
    cart_service: CartService = Depends(get_cart_service_with_cart_id_async),
):
    cart_id = cart_service.cart_id
    items_dict = [item.model_dump() for item in items]
    try:
        cart_doc = await cart_service.bulk_reduce_item_quantity_in_cart_async(items_dict)
    except Exception as e:
        raise e
    response = ApiResponse(
        success=True,
        code=status.HTTP_200_OK,
        message=f"Bulk quantity reduction completed. cart_id: {cart_id}",
        data=SchemasTransformerV1().transform_cart(cart_doc=cart_doc).model_dump(),
        operation=f"{inspect.currentframe().f_code.co_name}",
    )
    return response
```

> **注意**: このルートは `/carts/{cart_id}/lineItems/{lineNo}/...` より **前に定義** すること（FastAPIのルートマッチング順序）。

### 9. テスト追加
**`tests/test_cart.py`**

既存の `test_line_item_operations` に続いて `test_bulk_quantity_reduction` を追加:
- 正常系: 複数商品の数量が正しく削減されること
- 異常系1: カートに存在しない item_code → 404
- 異常系2: 削減数量 >= 現在数量 → 400

---

## 検証手順

```bash
# 1. ユニットテスト実行
cd services/cart && pipenv run pytest tests/test_cart.py -v -k "bulk_quantity"

# 2. 全テスト実行（既存機能の回帰確認）
cd services/cart && pipenv run pytest tests/ -v

# 3. lintチェック
pipenv run ruff check app/
```

---

## 実装済みファイル一覧

| ファイル | 変更内容 |
|---------|---------|
| `app/exceptions/cart_error_codes.py` | エラーコード 402006, 402007 追加 |
| `app/exceptions/cart_exceptions.py` | LineItemNotFoundInCartException, QuantityReductionExceedsException 追加 |
| `app/services/cart_service_event.py` | BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART イベント追加 |
| `app/services/states/entering_item_state.py` | allowed_events に新イベント追加 |
| `app/api/common/schemas.py` | BaseBulkQuantityReductionItem 追加 |
| `app/api/v1/schemas.py` | BulkQuantityReductionItem 追加 |
| `app/services/cart_service.py` | bulk_reduce_item_quantity_in_cart_async メソッド追加 |
| `app/services/cart_service_interface.py` | bulk_reduce_item_quantity_in_cart_async シグネチャ追加 |
| `app/api/v1/cart.py` | bulk_reduce_item_quantity エンドポイント追加 |
| `tests/test_cart.py` | test_bulk_quantity_reduction テスト追加 |
