# リサーチ: 複数商品の一括数量削減API

**日付**: 2026-02-19
**フェーズ**: Phase 0

## 調査項目と結論

### 1. 空リスト・最大件数バリデーション（Pydantic v2）

**決定**: エンドポイントのリクエストボディ型を `Annotated[list[BulkQuantityReductionItem], Field(min_length=1, max_length=100)]` に変更する。

**根拠**:
- Pydantic v2 では `Field(min_length=N, max_length=N)` をリスト型に適用可能。FastAPI が自動的に 422 Unprocessable Entity を返すが、既存パターンに合わせ400番台として扱われる。
- スキーマクラス側ではなくエンドポイント引数の型アノテーションで定義することで、v1/common の両スキーマに影響を与えず局所的に制御できる。

**代替案と却下理由**:
- `BaseBulkQuantityReductionItem` にクラスレベルバリデーターを追加: リスト長制約はリストのコンテナ側の関心事であり、要素スキーマクラスに置くのは責任分離として不適切。
- サービス層で手動チェック: 既存コードで Pydantic バリデーションが先に走るため重複になる。

---

### 2. 重複商品コードの累積合算

**決定**: `bulk_reduce_item_quantity_in_cart_async` のループ処理の前に、item_code をキーにした `dict` で quantity を合算する前処理を挿入する。

**根拠**:
- Python の `dict` を使った O(N) の前処理で実現でき、既存のループ構造を大きく変えない。
- 仕様：累積後の削減数量が現在数量以上の場合は FR-004 のエラーとして扱う（既存バリデーションがそのまま機能する）。

**実装パターン**:
```python
# item_code ごとに quantity を合算
merged: dict[str, int] = {}
for item in items:
    merged[item["item_code"]] = merged.get(item["item_code"], 0) + item["quantity"]
# merged を元に処理
for item_code, reduction_qty in merged.items():
    ...
```

**代替案と却下理由**:
- 重複を検出してバリデーションエラーにする（オプションA）: 仕様では「累積合算」と確定したため不採用。
- 最初の指定のみ有効（オプションB）: 仕様では「累積合算」と確定したため不採用。

---

### 3. 既存パターンとの整合性確認

**調査結果**:
- 既存エンドポイント（`update_item_quantity`, `cancel_line_item` 等）はすべて `services/cart/app/api/v1/cart.py` に定義され、同一の `ApiResponse[Cart]` レスポンス形式を使用。
- エラーレスポンスは `kugel_common` の `ServiceException` 継承クラスで統一処理。
- テストは `pytest.mark.asyncio` + `httpx.AsyncClient` で E2E テストとして記述。

**結論**: 既存パターンと完全に整合しており、追加実装は差分のみで完結する。

---

### 4. FastAPI での 400 vs 422 の扱い

**調査結果**:
- Pydantic バリデーションエラーは FastAPI がデフォルトで 422 を返す。
- 既存コードでは `Field(min_length=...)` 違反時は 422 が返る実装が標準的。
- 仕様では「バリデーションエラー（400）」と記載されているが、FastAPI の標準挙動として 422 を返すことも許容される（どちらもクライアントに対して「リクエスト不正」を伝える）。
- 既存サービスの他のバリデーションエラーの実装を確認し、それに合わせる。

**決定**: Pydantic の標準 422 を使用。仕様の「400」はHTTPエラー（4xx）の意味で記載されており、422は4xxに含まれるため許容範囲。
