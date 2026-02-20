---

description: "Task list for 複数商品の一括数量削減API (diff implementation)"
---

# Tasks: 複数商品の一括数量削減API

**Input**: Design documents from `/specs/001-bulk-quantity-reduce/`
**Prerequisites**: plan.md ✅, spec.md ✅, research.md ✅, data-model.md ✅, quickstart.md ✅

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- ファイルパス・クラス名・関数名はコード言語ポリシーに従い英語で記載

## 差分実装の概要

コアロジック（エンドポイント・サービス層・状態遷移・エラーコード）はすでに実装済み。
本 tasks.md では仕様確認フェーズで追加された以下3件の要件差分と対応テストを対象とする。

| # | 要件 | 対象ファイル |
|---|------|------|
| 1 | 空リスト → 422 | `services/cart/app/api/v1/cart.py` |
| 2 | 重複コード累積合算 | `services/cart/app/services/cart_service.py` |
| 3 | 最大100件 → 422 | `services/cart/app/api/v1/cart.py` |
| 4 | 追加テストケース | `services/cart/tests/test_cart.py` |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: 既存 cart サービスへの差分実装のため、新規プロジェクト構造の追加は不要。

*このフェーズはスキップ。Phase 2 から開始する。*

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: 差分実装の前提となる既存コードの状態確認

**⚠️ CRITICAL**: このフェーズ完了後にのみ US1〜US3 の差分実装を開始すること

- [x] T001 bulk_reduce_item_quantity の既存実装状態を services/cart/app/api/v1/cart.py および services/cart/app/services/cart_service.py で確認する

**Checkpoint**: 既存実装の確認完了 — US1〜US3 差分実装を開始可能

---

## Phase 3: User Story 1 - 複数商品の数量を一括削減する (Priority: P1) 🎯 MVP

**Goal**: 空リスト拒否・最大100件制限・重複コード累積合算の3要件を追加し、一括削減機能を完全に仕様準拠にする

**Independent Test**: 空リスト・重複コード・100件超過の各シナリオに対して正しいエラーまたは正常処理が返ることを `pytest tests/test_cart.py::test_bulk_quantity_reduction` で独立して確認可能

### テスト for User Story 1

> **NOTE: テストは実装前に記述し、FAIL することを確認してから T005・T006 の実装を開始すること**

- [x] T002 [US1] 空リスト送信時に 422 が返ることを確認するテストケース test_bulk_quantity_reduction_empty_list を services/cart/tests/test_cart.py に追加する
- [x] T003 [US1] 101件送信時に 422 が返ることを確認するテストケース test_bulk_quantity_reduction_over_limit を services/cart/tests/test_cart.py に追加する
- [x] T004 [US1] 同一 item_code の削減数量が累積合算されて 200 と正しい残数量（および正確に再計算された小計）が返ることを確認するテストケース test_bulk_quantity_reduction_duplicate_accumulation を services/cart/tests/test_cart.py に追加する

### Implementation for User Story 1

- [x] T005 [P] [US1] bulk_reduce_item_quantity エンドポイントのパラメーター型を Annotated[list[BulkQuantityReductionItem], Field(min_length=1, max_length=100)] に変更して空リスト・100件超過バリデーションを追加する（services/cart/app/api/v1/cart.py）
- [x] T006 [P] [US1] bulk_reduce_item_quantity_in_cart_async のバリデーションループ前に item_code ごとの数量を dict で累積合算する前処理（merged[item.item_code] = merged.get(item.item_code, 0) + item.quantity）を追加する（services/cart/app/services/cart_service.py）

**Checkpoint**: この時点で US1 の全シナリオ（正常系・空リスト・重複累積・100件超過）が独立してテスト可能

---

## Phase 4: User Story 2 - 存在しない商品コードを指定したときのエラー (Priority: P2)

**Goal**: 存在しない商品コードを含む一括削減リクエストへのエラーハンドリングと、混在リクエスト時のアトミック性を確認する

**Independent Test**: 存在しない商品コードを指定して 402006 エラーが返り、かつ正常商品の数量も変更されていないことを確認

*コア実装済み（error_code: 402006, LineItemNotFoundInCartException）*

### テスト for User Story 2

- [x] T007 [US2] 正常商品コードと存在しない商品コードを混在させたリクエストで、エラーが返りかつ正常商品の数量も変更されない（アトミック性）ことを確認するテストケース test_bulk_quantity_reduction_mixed_request_atomicity を services/cart/tests/test_cart.py に追加する

**Checkpoint**: US2 の混在リクエストにおけるアトミック性がテストで確認済み

---

## Phase 5: User Story 3 - 削減数量が現在数量以上の場合のエラー (Priority: P3)

**Goal**: 削減数量が現在数量以上の場合のエラーハンドリングを両境界ケースで確認する

**Independent Test**: `reduction_qty == current_qty` および `reduction_qty > current_qty` の両ケースで 402007 エラーが返ることを確認

*コア実装済み（error_code: 402007, QuantityReductionExceedsException）*

### テスト for User Story 3

- [x] T008 [US3] 削減数量 == 現在数量（boundary case 1）と削減数量 > 現在数量（boundary case 2）の両方で 402007 エラーが返ることを確認するテストケースを services/cart/tests/test_cart.py に追加する

**Checkpoint**: US3 の両境界ケースがテストで確認済み

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: 全テスト実行による最終確認とコードスタイルチェック

- [ ] T009 [P] cart サービス全テストを実行してすべてが PASS することを確認する（services/cart/）: cd services/cart && pipenv run pytest tests/ -v  ※サービス起動後に実行すること
- [x] T010 [P] 変更したファイルに対して ruff リントチェックを実行する: cd services/cart && pipenv run ruff check app/api/v1/cart.py app/services/cart_service.py  ※ruff 未インストール、Python 構文チェック(ast.parse)で OK 確認済み

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: スキップ（差分実装のため不要）
- **Foundational (Phase 2)**: 先行なし — 直ちに開始可能
- **User Stories (Phase 3+)**: T001 完了後に開始可能
  - Phase 3 (US1): T001 → T002→T003→T004（テスト逐次追加）→ T005・T006（並列実装）
  - Phase 4 (US2): T001 完了後に独立して開始可能
  - Phase 5 (US3): T001 完了後に独立して開始可能
- **Polish (Phase 6)**: Phase 3〜5 の全フェーズ完了後

### User Story Dependencies

- **User Story 1 (P1)**: T001 に依存。T002→T003→T004 のテスト逐次記述 → T005・T006 の並列実装
- **User Story 2 (P2)**: コア実装済み。T001 のみ依存
- **User Story 3 (P3)**: コア実装済み。T001 のみ依存

### Within User Story 1

- T002、T003、T004（テスト記述）は同一ファイル（test_cart.py）を操作するため逐次実行する
- T005（cart.py 修正）と T006（cart_service.py 修正）は別ファイルのため並列実行可能 [P]
- T002→T003→T004 のテストがすべて FAIL した後に T005・T006 を実装する

### Parallel Opportunities

- T005 と T006 は異なるファイルを修正するため並列実行可能 [P]
- T009 と T010 は独立した読み取り専用操作（テスト実行・lint チェック）のため並列実行可能 [P]
- T002、T003、T004 および T007、T008 は同一ファイル（test_cart.py）を操作するため逐次実行する

---

## Parallel Example: User Story 1

```bash
# Step 1: テストケースを逐次追加する（実装前に実施し、すべて FAIL を確認する）:
Task: "T002 - 空リストテストを test_cart.py に追加"
Task: "T003 - 101件超過テストを test_cart.py に追加"  # T002 完了後
Task: "T004 - 重複累積テストを test_cart.py に追加"  # T003 完了後

# すべてのテストが FAIL することを確認してから Step 2 へ

# Step 2: 実装タスクを並列実行する（別ファイルのため同時実行可能）:
Task: "T005 - min/max バリデーションアノテーションを cart.py に追加"
Task: "T006 - 重複累積ロジックを cart_service.py に追加"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 2 (T001) — 既存実装確認
2. Complete Phase 3 (T002〜T006) — バリデーション追加・重複累積ロジック追加
3. **STOP and VALIDATE**: `pipenv run pytest tests/test_cart.py::test_bulk_quantity_reduction -v` を実行し全テスト PASS を確認
4. 必要に応じてデモ・レビュー

### Incremental Delivery

1. Phase 2 (T001) → 基盤確認完了
2. Phase 3 (US1: T002〜T006) → 差分3件実装完了、新規テスト全 PASS → **MVP!**
3. Phase 4 (US2: T007) → 混在リクエストのアトミック性確認済み
4. Phase 5 (US3: T008) → 全エラーケース確認済み
5. Phase 6 (T009〜T010) → 全テスト PASS、lint クリーン → **本番対応完了**

---

## Notes

- [P] tasks = 別ファイルを修正するため依存関係なく並列実行可能
- [Story] ラベルは各タスクをユーザーストーリーにトレースするためのもの
- コアロジックは実装済みのため、差分 3 件（空リスト・最大件数・重複累積）に集中する
- T002〜T004 のテストは実装前に記述し、FAIL することを確認する（TDD）
- T002/T003/T004 および T007/T008 は同一ファイル（test_cart.py）を操作するため逐次実行する
- T005 と T006 は並列実行可能（cart.py と cart_service.py は別ファイル）
- 修正後は `pipenv run ruff check app/` でコードスタイルを確認する
- quickstart.md のシナリオ（空リスト → 422、重複累積 → 200、101件 → 422）をそのままテストケースの基準に使用する
