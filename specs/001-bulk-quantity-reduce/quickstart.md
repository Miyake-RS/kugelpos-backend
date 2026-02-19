# クイックスタート: 複数商品の一括数量削減API

**日付**: 2026-02-19

## 前提条件

- Dockerおよびdaprがインストールされていること
- サービスが起動済みであること（`./scripts/start.sh`）
- カートサービスのテスト用データがセットアップ済みであること

## ローカルでのテスト実行

```bash
# cartサービスのテストを実行
cd services/cart
pipenv run pytest tests/test_cart.py::test_bulk_quantity_reduction -v
```

## APIの手動テスト

### 1. 正常系: 2商品を一括削減

```bash
curl -X PATCH \
  "http://localhost:8003/api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction?terminal_id={terminal_id}" \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Code: {tenant_code}" \
  -d '[
    {"itemCode": "49-01", "quantity": 2},
    {"itemCode": "49-02", "quantity": 1}
  ]'
```

**期待レスポンス**: 200 OK + 更新後のカート全体

### 2. 異常系: 存在しない商品コード → 404

```bash
curl -X PATCH \
  "http://localhost:8003/api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction?terminal_id={terminal_id}" \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Code: {tenant_code}" \
  -d '[{"itemCode": "NONEXISTENT", "quantity": 1}]'
```

**期待レスポンス**: 404 Not Found / error_code: "402006"

### 3. 異常系: 削減数量 ≥ 現在数量 → 400

```bash
# 商品49-01の現在数量が3の場合
curl -X PATCH \
  "http://localhost:8003/api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction?terminal_id={terminal_id}" \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Code: {tenant_code}" \
  -d '[{"itemCode": "49-01", "quantity": 3}]'
```

**期待レスポンス**: 400 Bad Request / error_code: "402007"

### 4. 異常系: 空リスト → 422

```bash
curl -X PATCH \
  "http://localhost:8003/api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction?terminal_id={terminal_id}" \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Code: {tenant_code}" \
  -d '[]'
```

**期待レスポンス**: 422 Unprocessable Entity

### 5. 正常系: 同一商品コードを重複指定（累積合算）

```bash
# 49-01の現在数量が5の場合、合計3削減（2+1）して残2になる
curl -X PATCH \
  "http://localhost:8003/api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction?terminal_id={terminal_id}" \
  -H "Content-Type: application/json" \
  -H "X-Tenant-Code: {tenant_code}" \
  -d '[
    {"itemCode": "49-01", "quantity": 2},
    {"itemCode": "49-01", "quantity": 1}
  ]'
```

**期待レスポンス**: 200 OK + 49-01の数量が2（5-3）のカート

## 全テストの実行

```bash
# cartサービス全テスト
cd services/cart && pipenv run pytest tests/ -v

# 全サービステスト
./scripts/run_all_tests_with_progress.sh
```

## 実装変更の確認ポイント

| 変更箇所 | 確認内容 |
|---|---|
| `app/api/common/schemas.py` または `cart.py` | リストの min_length=1, max_length=100 アノテーション |
| `app/services/cart_service.py` | ループ前の重複コード累積合算ロジック |
| `tests/test_cart.py` | 空リスト・重複累積・100件超過のテストケース追加 |
