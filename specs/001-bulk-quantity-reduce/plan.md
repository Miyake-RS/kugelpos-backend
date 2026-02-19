# 実装計画書: 複数商品の一括数量削減API

**ブランチ**: `001-bulk-quantity-reduce` | **日付**: 2026-02-19 | **仕様書**: [spec.md](./spec.md)
**入力**: `/specs/001-bulk-quantity-reduce/spec.md`

## サマリー

カートサービスに `PATCH /api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction` エンドポイントを追加し、複数商品の数量削減を1回のリクエストで処理する。コアロジック（エンドポイント・サービス層・状態遷移・エラーコード）はすでに実装済み。本計画では、仕様確認フェーズで追加された3件の要件（空リスト拒否・重複コード累積・最大100件制限）の差分実装とテスト補完を行う。

## Technical Context

**Language/Version**: Python 3.12
**Primary Dependencies**: FastAPI, Pydantic v2, Motor (MongoDB), Dapr, kugel_common
**Storage**: MongoDB（Motor async）+ Redisキャッシュ（Dapr State）
**Testing**: pytest + pytest-asyncio
**Target Platform**: Linux コンテナ（Docker / Dapr サイドカー）
**Project Type**: マイクロサービス（cartサービス単体）
**Performance Goals**: 最大100件のリクエストに対してレスポンス1秒以内（P95）
**Constraints**: 商品登録中状態のみ受付可・最大100件/リクエスト・アトミック処理
**Scale/Scope**: 1カートあたり最大100件の一括削減操作

## Constitution Check

| 原則 | 状況 | 備考 |
|------|------|------|
| ドキュメント日本語 | ✅ Pass | spec.md / plan.md / tasks.md は日本語 |
| コード英語 | ✅ Pass | 変数名・関数名・クラス名・ファイル名・コミットメッセージは英語 |

違反なし。追加制約なし。

## Project Structure

### ドキュメント（本フィーチャー）

```text
specs/001-bulk-quantity-reduce/
├── plan.md              # 本ファイル
├── research.md          # Phase 0 出力
├── data-model.md        # Phase 1 出力
├── quickstart.md        # Phase 1 出力
├── contracts/           # Phase 1 出力（OpenAPI YAML）
│   └── bulk-quantity-reduce.yaml
└── tasks.md             # Phase 2 出力（/speckit.tasks コマンド）
```

### ソースコード（既存 cart サービス）

```text
services/cart/
├── app/
│   ├── api/
│   │   ├── common/schemas.py          # BaseBulkQuantityReductionItem（修正対象: バリデーター追加）
│   │   └── v1/
│   │       ├── cart.py                # bulk_reduce_item_quantity エンドポイント（修正対象: 型アノテーション）
│   │       └── schemas.py             # BulkQuantityReductionItem
│   ├── exceptions/
│   │   ├── cart_error_codes.py        # LINE_ITEM_NOT_FOUND_IN_CART, QUANTITY_REDUCTION_EXCEEDS_CURRENT ✅
│   │   └── cart_exceptions.py         # LineItemNotFoundInCartException, QuantityReductionExceedsException ✅
│   └── services/
│       ├── cart_service.py            # bulk_reduce_item_quantity_in_cart_async（修正対象: 重複累積ロジック追加）
│       ├── cart_service_event.py      # BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART ✅
│       ├── cart_service_interface.py  # abstract method ✅
│       └── states/
│           └── entering_item_state.py # BULK_REDUCE イベント登録済み ✅
└── tests/
    └── test_cart.py                   # test_bulk_quantity_reduction（修正対象: 追加ケース）
```

**Structure Decision**: 既存 cartサービス内の修正のみ。新規ファイル・モジュールの追加なし。

## 実装ステータス

### 実装済み ✅

| コンポーネント | 内容 |
|---|---|
| エンドポイント | `PATCH /api/v1/carts/{cart_id}/lineItems/bulkQuantityReduction` |
| リクエストスキーマ | `BulkQuantityReductionItem` (item_code, quantity) |
| サービスインターフェース | `ICartService.bulk_reduce_item_quantity_in_cart_async` |
| サービス実装 | コア削減ロジック（検索・バリデーション・削減・小計再計算） |
| エラーコード | `402006` (LINE_ITEM_NOT_FOUND_IN_CART), `402007` (QUANTITY_REDUCTION_EXCEEDS_CURRENT) |
| 例外クラス | `LineItemNotFoundInCartException`, `QuantityReductionExceedsException` |
| 状態遷移 | `BULK_REDUCE_LINE_ITEM_QUANTITY_IN_CART` イベント登録 |
| テスト | 正常系・異常系2件（存在しない商品コード・削減数量超過） |

### 差分実装が必要 ❌

| # | 要件 | 対象ファイル | 変更内容 |
|---|------|------|------|
| 1 | 空リスト → 422 | `app/api/common/schemas.py` または `app/api/v1/cart.py` | `min_length=1` バリデーター追加 |
| 2 | 重複コード累積合算 | `app/services/cart_service.py` | ループ前に item_code ごとの quantity を合算する前処理 |
| 3 | 最大100件 → 422 | `app/api/common/schemas.py` または `app/api/v1/cart.py` | `max_length=100` バリデーター追加 |
| 4 | 追加テストケース | `tests/test_cart.py` | 空リスト・重複累積・100件超過の各シナリオ |

## Phase 0 成果物

→ [research.md](./research.md) 参照

## Phase 1 成果物

→ [data-model.md](./data-model.md) 参照
→ [contracts/bulk-quantity-reduce.yaml](./contracts/bulk-quantity-reduce.yaml) 参照
→ [quickstart.md](./quickstart.md) 参照
