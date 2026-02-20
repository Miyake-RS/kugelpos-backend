# Cart Service - Bulk Quantity Reduce API

**Version:** 1.0.0

カートサービスの複数商品一括数量削減エンドポイント。
商品登録中状態のカートに対して、複数商品の数量を1回のリクエストで削減する。

---

## エンドポイント

### `PATCH /api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction`

**概要:** 複数商品の数量を一括削減する

カートに登録済みの複数商品の数量を一括で削減する。

- リストは1件以上100件以下であること
- 同一商品コードが重複する場合は削減数量を累積合算して適用する
- いずれか1件でも不正な場合はカートを更新しない（アトミック処理）
- カートが商品登録中状態のときのみ受け付ける

---

## パラメータ

### パスパラメータ

| 名前 | 必須 | 型 | 説明 |
|------|------|----|------|
| `cart_id` | ✓ | string | カートID |

### クエリパラメータ

| 名前 | 必須 | 型 | 説明 |
|------|------|----|------|
| `terminal_id` | ✓ | string | 端末ID |

### ヘッダー

| 名前 | 必須 | 型 | 説明 |
|------|------|----|------|
| `X-Tenant-Code` | ✓ | string | テナントコード |

---

## リクエストボディ

**Content-Type:** `application/json`

`BulkQuantityReductionRequest` の配列（1件以上100件以下）。

### BulkQuantityReductionItem

| フィールド | 型 | 必須 | 説明 | 例 |
|------------|----|------|------|----|
| `itemCode` | string | ✓ | 削減対象の商品コード | `"49-01"` |
| `quantity` | integer (最小: 1) | ✓ | 削減する数量 | `2` |

### リクエスト例

**正常系（2商品を一括削減）**

```json
[
  { "itemCode": "49-01", "quantity": 2 },
  { "itemCode": "49-02", "quantity": 1 }
]
```

**重複コード（累積合算）**

```json
[
  { "itemCode": "49-01", "quantity": 2 },
  { "itemCode": "49-01", "quantity": 1 }
]
```

---

## レスポンス

### 200 - 一括削減成功

更新後のカート全体を返す。

```json
{
  "success": true,
  "code": 200,
  "message": "Bulk quantity reduction completed. cart_id: abc123",
  "data": {
    "cartId": "abc123",
    "status": "entering_item",
    "lineItems": [
      {
        "itemCode": "49-01",
        "quantity": 3,
        "unitPrice": 1000,
        "amount": 3000,
        "isCancelled": false
      },
      {
        "itemCode": "49-02",
        "quantity": 4,
        "unitPrice": 500,
        "amount": 2000,
        "isCancelled": false
      }
    ],
    "subtotal": 5000
  }
}
```

### 400 - 削減数量が現在数量以上

```json
{
  "success": false,
  "code": 400,
  "error_code": "402007",
  "message": "削減数量が現在数量以上です"
}
```

### 401 - 認証エラー

### 403 - 認可エラー

### 404 - 指定した商品コードがカート内に存在しない

```json
{
  "success": false,
  "code": 404,
  "error_code": "402006",
  "message": "指定した商品コードがカートに存在しません"
}
```

### 422 - バリデーションエラー

空リスト・100件超過など。

### 500 - 内部サーバーエラー

---

## スキーマ定義

### ApiResponseCart

| フィールド | 型 | 説明 |
|------------|----|------|
| `success` | boolean | 成功フラグ |
| `code` | integer | HTTPステータスコード |
| `message` | string | メッセージ |
| `data` | Cart | カートオブジェクト |

### Cart

| フィールド | 型 | 説明 |
|------------|----|------|
| `cartId` | string | カートID |
| `status` | string | カートの状態 |
| `lineItems` | LineItem[] | 明細リスト |
| `subtotal` | integer | 小計 |

### LineItem

| フィールド | 型 | 説明 |
|------------|----|------|
| `itemCode` | string | 商品コード |
| `quantity` | integer | 数量 |
| `unitPrice` | integer | 単価 |
| `amount` | integer | 金額 |
| `isCancelled` | boolean | キャンセル済みフラグ |

### ErrorResponse

| フィールド | 型 | 説明 |
|------------|----|------|
| `success` | boolean | 常に `false` |
| `code` | integer | HTTPステータスコード |
| `error_code` | string | エラーコード |
| `message` | string | エラーメッセージ |
