# Locust による負荷テスト

## 負荷テストの基礎と実践

---

## 1. 負荷テストとは？

ソフトウェアの開発では、単体テストや統合テストで機能の正しさを確認した後、実際の運用に近い負荷をかけてシステムの性能を検証する必要があります。負荷テストは「想定されるユーザー数でシステムが正しく動作するか」を確認するためのテストです。

```mermaid
graph TB
    subgraph "開発環境テスト"
        A[単体テスト<br/>pytest]
        B[統合テスト<br/>複数サービス連携]
        C[機能テスト<br/>E2Eテスト]
    end

    subgraph "性能テスト"
        D[負荷テスト<br/>通常運用時の性能]
        E[ストレステスト<br/>限界性能の確認]
        F[スパイクテスト<br/>急激な負荷変動]
        G[耐久テスト<br/>長時間運用]
    end

    A --> D
    B --> D
    C --> D

    style D fill:#ccffcc
    style E fill:#ffcccc
    style F fill:#ffddcc
    style G fill:#ffffcc
```

### 負荷テストの目的

| 目的 | 説明 | 例 |
|------|------|-----|
| **性能確認** | システムが要求性能を満たすか | 10 req/sec 処理可能か |
| **ボトルネック特定** | 性能劣化の原因箇所を特定 | MongoDB集約処理が遅い |
| **キャパシティ計画** | 必要なリソースを見積もる | 100ユーザーに4コア必要 |
| **安定性確認** | 高負荷時のエラー率確認 | エラー率1%以下か |

---

## 2. Locust とは？

Locust は Python で負荷テストシナリオを記述できるオープンソースのツールです。テストシナリオを Python コードで書けるため、条件分岐やランダム化など柔軟なユーザー行動を再現できます。Web UI でリアルタイムに結果を確認しながらテストを実行できるのも特徴です。

```mermaid
graph LR
    A[Pythonコード<br/>locustfile.py] --> B[Locust]

    B --> C[仮想ユーザー生成<br/>Greenlets]

    C --> F[KugelPOS<br/>Services]

    B --> G[Web UI<br/>http://localhost:8089]

    G --> H[グラフ・統計<br/>リアルタイム表示]
```

### Locust の特徴

| 特徴 | 説明 | メリット |
|------|------|---------|
| **Pythonベース** | テストシナリオをPythonで記述 | 柔軟なシナリオ作成 |
| **Web UI** | リアルタイムモニタリング | 視覚的な結果確認 |
| **軽量** | イベント駆動アーキテクチャ | 少ないリソースで多数のユーザー模擬 |
| **拡張性** | カスタムクライアント作成可能 | HTTP以外のプロトコルにも対応 |

### 起動コマンド

```bash
# Locust を起動（Web UI が http://localhost:8089 で開く）
locust -f locustfile.py

# ホスト指定で起動
locust -f locustfile.py --host=http://localhost:8003
```

---

## 3. Locustfile の構造

Locust のテストシナリオは `locustfile.py` という Python ファイルに記述します。`HttpUser` クラスを継承して仮想ユーザーを定義し、`@task` デコレータで各ユーザーが実行するアクションを指定します。

### KugelPOS の Locustfile

以下は実際のプロジェクト（`services/cart/performance_tests/locustfile.py`）の構造です。ヘルパーメソッドの中身は省略しています。

```python
from locust import HttpUser, task, between, events
import time
import random
import json
import os
from config import PerformanceTestConfig

# グローバル変数（テスト開始時にロード）
TERMINALS_CONFIG = None
TERMINAL_POOL = []

def load_terminals_config():
    """terminals_config.json からターミナル情報を読み込む"""
    global TERMINALS_CONFIG, TERMINAL_POOL
    config_path = os.path.join(os.path.dirname(__file__), "terminals_config.json")
    with open(config_path, "r") as f:
        TERMINALS_CONFIG = json.load(f)
    TERMINAL_POOL = TERMINALS_CONFIG["terminals"]

class CartPerformanceUserMultiTerminal(HttpUser):
    """マルチターミナルモードの仮想ユーザー"""

    wait_time = between(0, 1)
    _user_counter = 0  # ターミナル割り当て用カウンター

    def on_start(self):
        """認証設定とターミナル割り当て"""
        config = PerformanceTestConfig.from_env()

        # ラウンドロビンでターミナルを割り当て
        idx = self.__class__._user_counter % len(TERMINAL_POOL)
        self.__class__._user_counter += 1
        terminal = TERMINAL_POOL[idx]

        self.api_key = terminal["api_key"]
        self.terminal_id = terminal["terminal_id"]
        self.items_per_cart = config.items_per_cart        # デフォルト: 20
        self.item_add_interval = config.item_add_interval  # デフォルト: 3秒
        self.post_cancel_wait = config.post_cancel_wait    # デフォルト: 3秒
        self.headers = {"X-API-KEY": self.api_key}

    @task
    def cart_scenario(self):
        """カート作成→商品追加→キャンセルの一連の流れ"""
        cart_id = self._create_cart()
        if not cart_id:
            return
        self._add_items(cart_id)
        self._cancel_cart(cart_id)
        time.sleep(self.post_cancel_wait)

    def _create_cart(self) -> str: ...       # カート作成
    def _add_items(self, cart_id: str): ...  # 商品追加 × items_per_cart
    def _cancel_cart(self, cart_id: str): ... # カートキャンセル

@events.test_start.add_listener
def on_test_start(environment, **_kwargs):
    load_terminals_config()  # テスト開始時にターミナル設定をロード
```

---

### Locustfile の主要要素

```mermaid
graph TB
    A[locustfile.py] --> B[CartPerformanceUserMultiTerminal<br/>HttpUser クラス]

    B --> C[wait_time<br/>between 0, 1]
    B --> D[on_start<br/>ターミナル割り当て + 認証]
    B --> E["@task<br/>cart_scenario"]

    E --> F[_create_cart<br/>カート作成]
    E --> G[_add_items<br/>商品追加 × 20]
    E --> H[_cancel_cart<br/>カートキャンセル]

    A --> I["@events.test_start<br/>terminals_config.json 読み込み"]
```

| 要素 | 説明 | 実際のコードでの使われ方 |
|------|------|--------------------------|
| `HttpUser` | 仮想ユーザーの基底クラス | `class CartPerformanceUserMultiTerminal(HttpUser)` |
| `wait_time` | タスク間の待機時間 | `between(0, 1)` — 0〜1秒ランダム |
| `on_start()` | ユーザー起動時の初期化 | ターミナル割り当て + API キー設定 |
| `@task` | ユーザーが実行するタスク | `cart_scenario` — 1つのタスクで一連の操作 |
| `self.client` | HTTP クライアント | `self.client.post(...)` with `catch_response=True` |
| `@events` | テスト開始・終了のフック | `load_terminals_config()` を呼び出し |

---

## 4. ユーザー行動のシミュレーション

実際の `locustfile.py` では、1つの `@task` で POS 端末での一連の操作（カート作成 → 商品追加 → キャンセル）を再現しています。各仮想ユーザーはこのフローを繰り返し実行します。

```mermaid
graph TB
    A[仮想ユーザー起動] --> B[on_start<br/>ターミナル割り当て + 認証]

    B --> C[cart_scenario 開始]

    C --> D["カート作成<br/>POST /api/v1/carts"]
    D --> E["商品追加 × 20回<br/>POST /api/v1/carts/{id}/lineItems<br/>3秒間隔"]
    E --> F["カートキャンセル<br/>POST /api/v1/carts/{id}/cancel"]
    F --> G["待機 3秒"]

    G --> H[wait_time 0〜1秒]
    H --> C
```

1サイクルの所要時間（目安）:
- 商品追加: 20回 × 3秒間隔 ≒ 約57秒
- キャンセル後待機: 3秒
- 合計: 約60秒 + API レスポンス時間

> Locust では複数の `@task` を定義し、`@task(3)` や `@task(1)` のように重みを付けて実行頻度を制御できます。例えば「カート操作は75%、レポート取得は25%」のようにユーザー行動を再現できますが、今回のハンズオンでは割愛し、カート操作の一連の流れを1つの `@task` にまとめています。

---

## 5. 負荷テストシナリオ設計

負荷テストでは、目的に応じて異なるシナリオを使い分けます。セミナーでは主にシナリオ1（通常運用）を実践しますが、本番前にはストレステストやスパイクテストも実施することが望ましいです。

### シナリオ1: 通常運用時の負荷（平常時）

```mermaid
graph LR
    A[開始<br/>ユーザー: 0] -->|5分間で徐々に増加| B[定常状態<br/>ユーザー: 100]
    B -->|10分間維持| C[終了<br/>ユーザー: 0]

    style B fill:#ccffcc
```

- 目的 — 通常運用時の性能確認
- 設定 — ユーザー数: 100、起動率: 10 users/sec、実行時間: 15分
- 評価指標 — 平均レスポンスタイム < 150ms、95パーセンタイル < 200ms、エラー率 < 1%

---

### シナリオ2: ストレステスト（限界負荷）

```mermaid
graph LR
    A[開始<br/>ユーザー: 0] -->|10分間で徐々に増加| B[限界点探索<br/>ユーザー: 500]
    B -->|さらに増加| C[限界超過<br/>ユーザー: 1000]
    C -->|エラー率上昇| D[限界点特定<br/>ユーザー: 700]

    style C fill:#ffcccc
    style D fill:#ffffcc
```

- 目的 — システムの限界性能を把握
- 設定 — ユーザー数: 0 → 1000（段階的に増加）、起動率: 50 users/sec
- 評価指標 — エラー率が5%を超える時点のユーザー数、レスポンスタイムが2秒を超える時点

---

### シナリオ3: スパイクテスト（急激な負荷変動）

```mermaid
graph LR
    A[開始<br/>ユーザー: 50] -->|1分で急増| B[ピーク<br/>ユーザー: 500]
    B -->|5分維持| C[ピーク終了<br/>ユーザー: 500]
    C -->|1分で急減| D[通常<br/>ユーザー: 50]

    style B fill:#ffcccc
```

- 目的 — セール開始時などの急激な負荷増加に耐えられるか確認
- 設定 — 初期: 50ユーザー → ピーク: 500ユーザー（1分で急増）→ 5分維持
- 評価指標 — スパイク時のエラー率 < 5%

---

## 6. Locust Web UI とモニタリング

Locust を起動すると `http://localhost:8089` で Web UI が開きます。ここからテストの開始・停止、リアルタイムの統計情報やグラフの確認、結果データのダウンロードを行えます。

```mermaid
graph TB
    subgraph "Locust Web UI"
        A[Statistics タブ]
        B[Charts タブ]
        C[Failures タブ]
        D[Download Data タブ]
    end

    A --> E["エンドポイント別統計<br/>リクエスト数・レスポンスタイム・エラー率"]

    B --> F["リアルタイムグラフ<br/>RPS・レスポンスタイム推移・ユーザー数推移"]

    C --> G["失敗したリクエスト<br/>HTTPステータスコード・エラーメッセージ"]

    D --> H["結果ダウンロード<br/>CSV形式"]
```

---

### Statistics タブ

| カラム | 説明 | 評価基準 |
|--------|------|---------|
| **Method** | HTTPメソッド | - |
| **Name** | エンドポイント名 | - |
| **# Requests** | リクエスト総数 | 多いほど高負荷 |
| **# Fails** | 失敗数 | 少ないほど良い |
| **Median** | 中央値レスポンスタイム | < 100ms 理想 |
| **95%ile** | 95パーセンタイル | < 200ms 許容 |
| **Average** | 平均レスポンスタイム | 参考値 |
| **Min** | 最小レスポンスタイム | - |
| **Max** | 最大レスポンスタイム | 異常値チェック |
| **RPS** | Requests Per Second | 目標値と比較 |

---

### Charts タブ

Charts タブでは3つのリアルタイムグラフを確認できます。

| グラフ | 表示内容 | 確認ポイント |
|--------|---------|-------------|
| **Total Requests per Second** | 成功（緑）と失敗（赤）の RPS | RPS が安定しているか、失敗が増えていないか |
| **Response Times** | 中央値・95パーセンタイルの推移 | 時間経過で悪化していないか |
| **Number of Users** | アクティブユーザー数の推移 | ランプアップが想定通りか |

---

## 7. ヘルパーメソッドの実装詳細

セクション3では `_create_cart`, `_add_items`, `_cancel_cart` の中身を省略しました。ここでは各メソッドの実装を示します。`catch_response=True` を使うと、HTTP ステータスコードだけでなくレスポンス内容に基づいて成功・失敗を判定できます。

### _create_cart — カート作成

```python
def _create_cart(self) -> str:
    create_req = {
        "transaction_type": 101,  # 101 = sales
        "user_id": f"perf_user_{self.terminal_no}_{int(time.time())}",
        "user_name": f"Performance Test User T{self.terminal_no}"
    }

    with self.client.post(
        f"/api/v1/carts?terminal_id={self.terminal_id}",
        json=create_req,
        headers=self.headers,
        catch_response=True,
        name="POST /api/v1/carts (Create Cart)"
    ) as response:
        if response.status_code == 201:
            cart_id = response.json()["data"]["cartId"]
            response.success()
            return cart_id
        else:
            response.failure(f"Failed: {response.status_code} - {response.text}")
            return None
```

### _add_items — 商品追加

```python
def _add_items(self, cart_id: str):
    # 100種類の商品からランダムに items_per_cart 個を選択（重複なし）
    item_indices = random.sample(range(100), self.items_per_cart)

    for i, item_idx in enumerate(item_indices):
        item_data = [{
            "item_code": f"ITEM{item_idx:03d}",
            "quantity": 1,
            "unit_price": 100 + item_idx
        }]

        with self.client.post(
            f"/api/v1/carts/{cart_id}/lineItems?terminal_id={self.terminal_id}",
            json=item_data,
            headers=self.headers,
            catch_response=True,
            name="POST /api/v1/carts/[cart_id]/lineItems (Add Item)"
        ) as response:
            if response.status_code != 200:
                response.failure(f"Failed: {response.status_code} - {response.text}")
                raise Exception(f"Failed to add item {i+1}")

        # 最後の商品以外は間隔を空ける
        if i < self.items_per_cart - 1:
            time.sleep(self.item_add_interval)
```

### _cancel_cart — カートキャンセル

```python
def _cancel_cart(self, cart_id: str):
    with self.client.post(
        f"/api/v1/carts/{cart_id}/cancel?terminal_id={self.terminal_id}",
        headers=self.headers,
        catch_response=True,
        name="POST /api/v1/carts/[cart_id]/cancel (Cancel Cart)"
    ) as response:
        if response.status_code == 200:
            response.success()
        else:
            response.failure(f"Failed: {response.status_code} - {response.text}")
            raise Exception("Failed to cancel cart")
```

---

## 8. パフォーマンス指標の分析

負荷テストの結果は、エラー率とレスポンスタイムの2つの指標で評価します。以下のフローチャートに沿って、結果が合格基準を満たしているかを判断します。

```mermaid
graph TB
    A[負荷テスト結果] --> B{エラー率}

    B -->|< 1%| C[正常]
    B -->|1-5%| D[要注意]
    B -->|> 5%| E[問題あり]

    C --> F{95%ileレスポンスタイム}
    D --> F
    E --> G[原因調査必須]

    F -->|< 200ms| H[合格]
    F -->|200-1000ms| I[改善推奨]
    F -->|> 1000ms| J[改善必須]

    H --> K[本番デプロイ可能]
    I --> L[ボトルネック特定<br/>最適化実施]
    J --> L

    style C fill:#ccffcc
    style H fill:#ccffcc
    style K fill:#ccffcc
    style E fill:#ffcccc
    style G fill:#ffcccc
    style J fill:#ffcccc
```

---

### 典型的なボトルネック

| ボトルネック | 兆候 | 対策 |
|-------------|------|------|
| **データベース** | レスポンスタイムが徐々に悪化<br/>MongoDB CPU使用率高 | インデックス追加<br/>集約パイプライン最適化 |
| **メモリ不足** | 時間経過で性能劣化<br/>OOMエラー | メモリリーク修正<br/>キャッシュサイズ調整 |
| **CPU不足** | 全体的に遅い<br/>CPU使用率100% | 水平スケール<br/>非同期処理導入 |
| **ネットワーク** | タイムアウトエラー多発 | コネクションプール調整<br/>Keep-Alive有効化 |

---

## 9. Claude Code を使った負荷テスト分析

負荷テストでボトルネックが見つかった場合、Claude Code を使って原因調査と最適化を行えます。テスト結果を伝えるだけで、コードベースを解析してボトルネックの原因を特定し、改善案を実装してくれます。

```mermaid
sequenceDiagram
    participant Dev as 開発者
    participant Locust as Locust
    participant Claude as Claude Code
    participant Code as コードベース

    Dev->>Locust: 負荷テスト実行
    Locust-->>Dev: 結果: 95%ile 3000ms

    Dev->>Claude: 「Report Serviceのレスポンスタイムが遅い。<br/>ボトルネックを調査して」

    Claude->>Code: sales_report_maker.py分析
    Claude->>Code: MongoDB aggregation pipeline確認

    Claude-->>Dev: 「原因特定:<br/>- インデックス不足<br/>- $unwindによるCartesian product<br/>- メモリ上での大量データ処理」

    Dev->>Claude: 「最適化案を実装して」

    Claude->>Code: インデックス追加<br/>パイプライン最適化<br/>ページネーション追加

    Dev->>Locust: 再テスト
    Locust-->>Dev: 改善: 95%ile 800ms
```

---

## 10. 負荷テスト実践の流れ

負荷テストは「目標設定 → シナリオ作成 → 実行 → 分析 → 改善」のサイクルで進めます。性能要件を満たすまでこのサイクルを繰り返します。

```mermaid
graph TB
    A[Step 1: 目標設定<br/>要求性能定義] --> B[Step 2: シナリオ作成<br/>locustfile.py]

    B --> C[Step 3: 環境準備<br/>KugelPOS起動]

    C --> D[Step 4: 負荷テスト実行<br/>Locust起動]

    D --> E[Step 5: 結果分析<br/>Web UI確認]

    E --> F{性能要件<br/>満たしているか?}

    F -->|Yes| G[Step 6: レポート作成<br/>結果ドキュメント化]

    F -->|No| H[Step 7: ボトルネック特定<br/>Claude Code分析]

    H --> I[Step 8: 最適化実施<br/>コード改善]

    I --> D

    G --> J[完了]
```

---

### セミナー第4コマでの実践

```mermaid
graph TB
    A[演習開始] --> B[Step 1: Locustfile理解<br/>既存シナリオ確認]

    B --> C[Step 2: KugelPOS起動<br/>./scripts/start.sh]

    C --> D[Step 3: テストデータ作成<br/>run_perf_test.sh setup 50]

    D --> E[Step 4: 負荷テスト実行<br/>run_perf_test.sh pattern1]

    E --> F[Step 5: Web UI監視<br/>http://localhost:8089]

    F --> G[Step 6: 結果分析<br/>グラフ・統計確認]

    G --> H[Step 7: Claude Code分析<br/>ボトルネック特定]

    H --> I[Step 8: クリーンアップ<br/>run_perf_test.sh cleanup]

    I --> J[演習完了]
```

---

## 11. ベストプラクティス

### テストシナリオ設計

負荷テストのシナリオを設計する際は、以下の3つの観点を意識します。

| 観点 | ポイント | 具体例 |
|------|---------|--------|
| **実際のユーザー行動を模擬** | 現実的な待機時間 | `between(0, 1)` |
| | 重み付けされたタスク | 頻度の高い操作を重く |
| | ランダム性の導入 | 同時に同じ操作をしない |
| **段階的な負荷増加** | ランプアップ期間 | 5〜10分で目標ユーザー数へ |
| | 定常状態の維持 | 最低10〜15分 |
| | クールダウン期間 | 徐々にユーザー削減 |
| **エラーハンドリング** | `catch_response` 使用 | 詳細なエラー記録 |
| | リトライロジック | 一時的エラーの処理 |

---

### モニタリングとの組み合わせ

Locust が計測するのは HTTP リクエストの統計（レスポンスタイム、RPS、エラー率）です。CPU やメモリの使用率は Locust の範囲外ですが、`docker stats` の出力をログファイルに記録しておけば、Locust の結果と時間軸を合わせて分析できます。

```bash
# docker stats をタイムスタンプ付きでログに記録（テスト中にバックグラウンド実行）
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}" \
  | while read line; do echo "$(date +%H:%M:%S) $line"; done \
  > resource_log.txt &
```

```mermaid
graph TB
    subgraph "負荷テスト側"
        A[Locust]
        B[リクエスト数<br/>レスポンスタイム<br/>エラー率]
    end

    subgraph "システム側"
        C[docker stats ログ]
        D[CPU使用率<br/>メモリ使用率]
    end

    subgraph "アプリケーション側"
        E[FastAPI Logs]
        F[エンドポイント別処理時間<br/>データベースクエリ時間]
    end

    A --> B
    C --> D
    E --> F

    B --> G[総合分析<br/>ボトルネック特定]
    D --> G
    F --> G
```

| 情報ソース | 取得できる指標 | 役割 |
|-----------|--------------|------|
| **Locust** | リクエスト数、レスポンスタイム、エラー率 | 症状の把握（どこが遅いか） |
| **docker stats ログ** | CPU使用率、メモリ使用率 | 原因の特定（リソース不足か） |
| **FastAPI ログ** | エンドポイント別処理時間、DBクエリ時間 | 原因の深掘り（どの処理が遅いか） |

---

## 12. まとめ

### Locust の強み

| 強み | 説明 |
|------|------|
| **Pythonベース** | Pythonで柔軟にシナリオ作成。KugelPOS と同じ言語で書ける |
| **軽量** | 少ないリソースで多数の仮想ユーザーを模擬できる |
| **Web UI** | リアルタイムで結果を可視化しながらテストできる |

---

### 負荷テストの価値

- 本番前の問題発見 — リリース前にボトルネックを発見・修正できる
- キャパシティ計画 — 必要なサーバーリソースを正確に見積もれる
- 性能改善の検証 — 最適化施策の効果を定量的に評価できる
