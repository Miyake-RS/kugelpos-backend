# データモデル: 複数商品の一括数量削減API

**日付**: 2026-02-19

## エンティティ

### BulkQuantityReductionItem（リクエスト要素）

1リクエスト項目として送信される商品コードと削減数量のペア。

| フィールド | 型 | 必須 | 制約 | 説明 |
|---|---|---|---|---|
| item_code | str | ✅ | 空文字不可 | 対象商品コード |
| quantity | int | ✅ | ≥ 1 | 削減する数量 |

**リスト制約**:
- 最小件数: 1件（空リストは 422 エラー）
- 最大件数: 100件（超過は 422 エラー）
- 重複 item_code: 許容（quantity を累積合算して処理）

---

### Cart（カート・レスポンス）

一括削減後に返却されるカート全体。

| フィールド | 型 | 説明 |
|---|---|---|
| cartId | str | カート識別子 |
| terminalId | str | 端末識別子 |
| tenantCode | str | テナントコード |
| status | str | カートステータス（商品登録中 = entering_item） |
| lineItems | list[LineItem] | 行商品リスト（全件） |
| subtotal | int | 小計金額（削減後に再計算） |

---

### LineItem（行商品）

カート内の個別商品エントリ。一括削減操作で quantity が更新される。

| フィールド | 型 | 説明 |
|---|---|---|
| itemCode | str | 商品コード |
| quantity | int | 現在数量（削減後の値） |
| unitPrice | int | 単価 |
| amount | int | 小計（unitPrice × quantity） |
| isCancelled | bool | 取消フラグ（true の行は削減対象外） |

---

## 状態遷移

```
initial → idle → entering_item ← ここでのみ一括削減APIを受け付ける
                      ↓
                  (subtotal)
                      ↓
                   paying → completed / cancelled
```

一括削減操作は `entering_item` 状態でのみ有効。それ以外の状態からの呼び出しは `EventBadSequenceException` となる。

---

## バリデーションルール

| ルール | 判定 | エラー |
|---|---|---|
| リスト空 | `len(items) == 0` | 422 |
| リスト超過 | `len(items) > 100` | 422 |
| 商品コード不存在 | is_cancelled=false の行に item_code がない | 404 (error code: 402006) |
| 削減数量 ≥ 現在数量 | `reduction_qty >= line_item.quantity` | 400 (error code: 402007) |
| 重複コード累積後超過 | 合算後の削減数量 ≥ 現在数量 | 400 (error code: 402007) |
