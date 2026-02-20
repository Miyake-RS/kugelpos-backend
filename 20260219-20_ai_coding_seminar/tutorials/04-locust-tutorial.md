# 第4コマ: Locustを用いた負荷試験の実践

## 概要
- **所要時間**: 2時間
- **対象**: 受講者メンバー全員
- **目的**: Python製の負荷試験ツールLocustを使用し、KugelPOS APIに対する負荷試験を実施する

## 学習目標

このチュートリアルを完了すると、以下ができるようになります:
- [ ] Locustの基本的な使い方を理解している
- [ ] Claude Codeで試験シナリオを生成できる
- [ ] 負荷試験を実行・モニタリングできる
- [ ] 結果データを分析できる
- [ ] AIを活用してレポートを作成できる

## 前提条件

- KugelPOSが正常に起動している
- 基本的なREST APIの知識
- Claude Codeの基本操作（第3コマで習得）

> **Locustの概要・負荷テストの基礎知識・シナリオ設計・Web UIの見方・分析手法については [説明資料: Locust による負荷テスト](../documents/06-locust-load-testing.md) を参照してください。**

## Step 1: Locust環境のセットアップ

### 1.1 Locustのインストール

cartサービスのPipenv環境にLocustをインストールします:

```bash
cd /workspaces/kugelpos-backend/services/cart

# Locustを開発依存としてインストール
pipenv install --dev locust

# バージョン確認
pipenv run locust --version
# 期待される出力: locust 2.x.x
```

> **注意**: `pipenv install locust`（`--dev` なし）で実行すると、`Pipfile.lock` の `default` セクションの依存解決が変更され、本番用イメージのビルド時に必要なパッケージ（例: `sniffio`）が欠落する場合があります。Locust は負荷試験専用のツールなので、必ず `--dev` を付けて `develop` セクションにインストールしてください。

### 1.2 既存のLocustfileの確認

プロジェクトにはすでに負荷試験の実装があります。まず既存のコードを確認しましょう:

```bash
ls /workspaces/kugelpos-backend/services/cart/performance_tests/
# locustfile.py           # 負荷試験シナリオ
# config.py               # 設定クラス
# setup_test_data.py      # テストデータ作成スクリプト
# cleanup_test_data.py    # テストデータ削除スクリプト
# scripts/run_perf_test.sh  # 実行スクリプト
```

> **既存の `locustfile.py` の構造と実装詳細は [説明資料 セクション3, 7](../documents/06-locust-load-testing.md#3-locustfile-の構造) で解説しています。**

## Step 2: 負荷試験用のサービス起動

負荷試験では本番用イメージ（`Dockerfile.prod`）を使用します。開発用イメージとの主な違い:

| 項目 | 開発用（`Dockerfile`） | 本番用（`Dockerfile.prod`） |
|------|----------------------|--------------------------|
| uvicorn ワーカー数 | 1（固定） | `UVICORN_WORKERS` 環境変数で指定可能 |
| イメージサイズ | 大（フル Python イメージ） | 小（マルチステージビルド、slim イメージ） |
| gRPC | 開発用 override で切替可能 | デフォルト有効 |

### 2.1 本番用イメージのビルドと起動

```bash
cd /workspaces/kugelpos-backend/

# 本番用イメージをビルド（初回のみ。所要時間: 数分）
./scripts/build.sh --prod

# 本番モードで起動（prodイメージ未ビルドなら自動ビルドされる）
./scripts/start.sh --prod
```

起動確認:

```bash
cd /workspaces/kugelpos-backend/services
docker compose -f docker-compose.prod.yaml ps
```

停止・再起動:

```bash
cd /workspaces/kugelpos-backend/

# 本番モードを停止
./scripts/stop.sh --prod

# 本番モードで再起動
./scripts/start.sh --prod
```

### 2.2 本番用の環境設定

`docker-compose.prod.yaml` では以下の設定が適用されます:

| 設定 | 対象サービス | prod の値 | 影響 |
|-----|------------|----------|------|
| `UVICORN_WORKERS` | cart | 8 | マルチプロセスで同時リクエストを処理 |
| `UVICORN_WORKERS` | terminal | 4 | 同上 |
| `UVICORN_WORKERS` | master-data | 4 | 同上 |
| `USE_GRPC` | cart, master-data | true | 商品マスタ取得がgRPC通信に切替 |
| `USE_ITEM_CACHE` | cart | false | キャッシュ無効（負荷試験で実際のDB負荷を計測） |
| `USE_TERMINAL_CACHE` | cart | true | ターミナル情報をキャッシュ |

### 2.3 ワーカー数の調整

#### ワーカー数の一般的な目安

uvicorn のワーカー数は、一般に `2 × CPUコア数 + 1` が目安とされます。ただしこれは**単一プロセス**向けの指標です。本プロジェクトのように複数サービス + Dapr サイドカー + MongoDB + Redis が同一マシンで稼働する構成では、全サービスのワーカー合計がコア数を大幅に超えると CPU 競合が発生し、負荷試験の結果が不正確になります。

#### 実行環境のCPUコア数を確認

```bash
# ホストのCPUコア数を確認
nproc

# Docker が利用可能なCPUコア数を確認
docker info --format '{{.NCPU}}'
```

#### Codespaces 環境（2コア）向けの推奨設定

Codespaces（2コア）では、`docker-compose.prod.yaml` のデフォルト値（ワーカー合計23）は過剰です。以下の推奨値に変更してください:

| サービス | デフォルト | 推奨（2コア） | 理由 |
|---------|----------|-------------|------|
| cart | 8 | **2** | 負荷試験のメインターゲット。コア数に合わせる |
| terminal | 4 | **1** | 負荷試験中はほぼ未使用（セットアップ時のみ） |
| master-data | 4 | **1** | gRPC 経由の商品マスタ参照のみ |
| account | 2 | **1** | 負荷試験中は未使用 |
| report | 2 | **1** | Dapr pub/sub 受信のみ |
| journal | 2 | **1** | Dapr pub/sub 受信のみ |
| stock | 1 | **1** | 変更なし |
| **合計** | **23** | **8** | |

`docker-compose.prod.yaml` の `UVICORN_WORKERS` を編集します:

```bash
cd /workspaces/kugelpos-backend/services

# 各サービスの UVICORN_WORKERS を推奨値に変更
# cart: 8 → 2
# terminal: 4 → 1
# master-data: 4 → 1
# account: 2 → 1
# report: 2 → 1
# journal: 2 → 1
# stock: 1 → 1（変更なし）
```

> **ヒント**: Claude Code に `docker-compose.prod.yaml の UVICORN_WORKERS を2コア環境向けに調整して` と依頼すると、上記の変更を一括で行えます。

変更後、サービスを再起動して反映します:

```bash
cd /workspaces/kugelpos-backend/

# 本番モードを再起動
./scripts/stop.sh --prod
./scripts/start.sh --prod
```

## Step 3: テストデータの準備

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests

# テストデータを作成（引数はターミナル数。商品は100件が自動登録される）
./scripts/run_perf_test.sh setup 50

# セットアップ内容:
# - テナント・店舗マスタの作成
# - 指定数のターミナル作成・オープン（デフォルト: 50）
# - 商品マスタ100件の登録（ITEM000〜ITEM099）
# - 設定ファイル terminals_config.json の生成
```

> **注意**: 商品数は `setup_test_data.py` 内で100件に固定されています。変更したい場合は `_register_items` メソッドの `total_items` を直接編集してください。

## Step 4: 基本的な負荷試験の実行

負荷試験は `run_perf_test.sh` を使って実行します。このスクリプトは環境変数のロード、API認証、結果の保存を自動的に行います。

### 4.1 軽い負荷での動作確認

まず少数ユーザーで動作確認を行います:

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests

# custom <ユーザー数> <実行時間> で任意の負荷を指定できる
# spawn-rate はユーザー数÷10で自動計算（最小1、最大10）
./scripts/run_perf_test.sh custom 5 1m
```

### 4.2 サーバー側のモニタリング

負荷試験中はサーバー側のリソース（CPU/メモリ）を記録し、後から Locust の結果と合わせて分析します。

別ターミナルで以下のコマンドを実行し、`docker stats` の出力を CSV ファイルに定期記録します:

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests

# 5秒間隔で docker stats を CSV 形式で results/ に記録（バックグラウンド実行）
mkdir -p results
STATS_FILE="results/docker_stats_$(date +%Y%m%d_%H%M%S).csv"
echo "timestamp,container,cpu_percent,mem_usage,mem_limit,mem_percent" > "$STATS_FILE"
while true; do
  docker stats --no-stream --format '{{.Name}},{{.CPUPerc}},{{.MemUsage}},{{.MemPerc}}' \
    | grep -E 'kugelpos-(cart|master-data|terminal)-prod|mongodb|redis' \
    | while read line; do echo "$(date +%Y-%m-%dT%H:%M:%S),$line"; done \
    >> "$STATS_FILE"
  sleep 5
done &
STATS_PID=$!
echo "Monitoring started (PID: $STATS_PID) → $STATS_FILE"
```

負荷試験が終わったらモニタリングを停止します:

```bash
kill $STATS_PID
echo "Monitoring stopped"
```

> **ヒント**: `grep` のフィルタを変更すれば、監視対象のコンテナを増減できます。全コンテナを記録したい場合は `grep` 行を削除してください。

## Step 5: 段階的な負荷増加試験

段階的にユーザー数を増やし、システムの限界を探ります。Step 4.2 のモニタリングを忘れずに開始してください。

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests

# ---- モニタリング開始（別ターミナル、または同一ターミナルでバックグラウンド実行） ----
# Step 4.2 の手順でモニタリングを開始しておく

# ---- 負荷試験実行 ----
# フェーズ1: 10ユーザー、5分間
./scripts/run_perf_test.sh custom 10 5m

# フェーズ2: 50ユーザー、5分間
./scripts/run_perf_test.sh custom 50 5m

# フェーズ3: 100ユーザー、5分間
./scripts/run_perf_test.sh custom 100 5m

# ---- モニタリング停止 ----
kill $STATS_PID
```

Locust の結果（HTML/CSV）と docker stats の記録が `results/` ディレクトリに保存されます。

> **負荷シナリオの設計指針（通常運用・ストレステスト・スパイクテスト）は [説明資料 セクション5](../documents/06-locust-load-testing.md#5-負荷テストシナリオ設計) を参照してください。**

## Step 6: 結果の分析

### 6.1 結果ファイルの確認

各フェーズの結果が `results/` ディレクトリに保存されています:

```bash
ls -lh results/
# Custom_*_stats.csv         : 統計情報（平均・中央値・パーセンタイル等）
# Custom_*_stats_history.csv : 時系列統計
# Custom_*_failures.csv      : 失敗情報
# Custom_*.html              : HTMLレポート
# docker_stats_*.csv         : コンテナのCPU/メモリ使用状況（5秒間隔）
```

### 6.2 Claude Codeで結果を分析

```bash
claude
```

Claude Codeに結果分析を依頼:

```
results/ 以下のCSVファイル（Locust の stats/stats_history と docker_stats）を読んで、
負荷試験結果を分析してください。

API エンドポイントごとに分析し、レポートを作成してください:

1. Add Item（POST /api/v1/carts/[cart_id]/lineItems）
   - ユーザー数ごと（10/50/100）の平均・Median・95%ile・99%ile・Max の比較
   - パーセンタイル値から標準偏差とCV値（変動係数）を推定算出
   - ユーザー数増加に伴うばらつきの変化傾向
   - スループット（RPS）とエラー率の変化

2. Create Cart（POST /api/v1/carts）
   - 同上の指標で比較

3. Cancel Cart（POST /api/v1/carts/[cart_id]/cancel）
   - 同上の指標で比較

4. サーバーリソース使用状況
   - docker_stats CSVから、ユーザー数増加に伴うCPU/メモリ使用率の変化
   - コンテナ別（cart, master-data, mongodb, redis）のリソース消費傾向
   - CPU飽和やメモリ逼迫が発生しているタイミングの特定

5. 総合分析
   - 各APIのレスポンスタイム劣化とリソース使用状況の相関
   - 最もボトルネックとなっているAPIとその原因
   - 改善提案
```

> **標準偏差・CV値の目安（商品登録処理）**
>
> 本プロジェクトの商品登録（Add Item）は、レジでの商品スキャンに対応する対話的な処理です。1取引あたり5〜30商品を連続登録するため、ばらつきが大きいと遅延が累積し体感速度に直接影響します。
>
> | 指標 | 良好 | 許容範囲 | 要改善 |
> |------|------|---------|--------|
> | 標準偏差 | < 50ms | 50〜200ms | > 200ms |
> | CV値（変動係数） | < 0.3 | 0.3〜0.7 | > 0.7 |
>
> - **SD 50ms未満**: 応答が安定しており、レジ担当者が速度差を感じない水準
> - **SD 50〜200ms**: 多少のばらつきはあるが運用上は許容できる水準
> - **SD 200ms超**: 「速い時と遅い時の差」がレジ担当者に知覚され、オペレーション品質に影響する
>> - **CV 0.7超**: 応答時間が予測不能となり、ピーク時にレジ待ち行列の原因になりうる
>
> **参考: 一般的なWebリクエストのCV値の目安**
>
> | 処理の種類 | 典型的なCV値 | 特性 |
> |-----------|------------|------|
> | 静的コンテンツ（HTML/CSS/画像） | 0.1〜0.3 | キャッシュが効くため安定 |
> | 単純なCRUD API | 0.3〜0.5 | DB1回のread/writeで比較的安定 |
> | 複数サービス連携のAPI | 0.5〜1.0 | 外部呼出しの遅延が変動要因になる |
> | 重い集計・検索処理 | 1.0以上 | データ量やキャッシュ状態で大きく変動 |
>
> 本プロジェクトの商品登録処理は「複数サービス連携のAPI」に該当します（Cart → Dapr → Master Data → MongoDB）。CV 0.3〜0.7 を許容範囲としたのは、単純CRUDより広めに設定しつつ、POS操作の体感品質を考慮した値です。
>
> **具体例: 平均100ms・CV 0.7 の場合**
> - 標準偏差 = 100ms × 0.7 = 70ms
> - 約68%のリクエスト: 30ms〜170ms（平均 ± 1SD）
> - 95パーセンタイル: 約215ms（平均 + 1.645×SD）
> - 99パーセンタイル: 約263ms（平均 + 2.326×SD）
> - 平均100msの操作で30ms〜170msのばらつきが生じるが、いずれも体感上は瞬時に応答する範囲であり許容できる

> **パフォーマンス指標の評価基準・典型的なボトルネックとその対策は [説明資料 セクション8](../documents/06-locust-load-testing.md#8-パフォーマンス指標の分析) を参照してください。**

## Step 7: クリーンアップ

### 7.1 テストデータの削除

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests
./scripts/run_perf_test.sh cleanup
```

### 7.2 本番モードの停止と開発モードへの復帰

```bash
cd /workspaces/kugelpos-backend/
./scripts/stop.sh --prod
./scripts/start.sh
```

## ベストプラクティス

> **詳細は [説明資料 セクション11](../documents/06-locust-load-testing.md#11-ベストプラクティス) を参照してください。**

- **段階的な負荷増加**: 一度に大量のユーザーを投入せず、段階的に増やす
- **サーバー側モニタリング**: `docker stats` でCPU/メモリを同時監視
- **結果の保存**: タイムスタンプ付きでHTML/CSVを保存する
- **本番環境への配慮**: 本番での負荷試験は事前通知・非ピーク時間に実施

## トラブルシューティング

### Locustが起動しない
```bash
# Pipenv環境にLocustがインストールされているか確認
cd /workspaces/kugelpos-backend/services/cart
pipenv run locust --version

# 再インストール（必ず --dev を付ける）
pipenv install --dev locust
```

### サービスが応答しない
```bash
# サービスの状態を確認（本番モード）
cd /workspaces/kugelpos-backend/services
docker compose -f docker-compose.prod.yaml ps

# ログでエラーを確認
docker compose -f docker-compose.prod.yaml logs cart --tail 100

# サービスを再起動
docker compose -f docker-compose.prod.yaml restart cart cart-dapr
```

### 大量のエラーが発生
- ユーザー数を減らす
- スポーンレートを下げる
- タイムアウト設定を調整

## オプション: Claude Codeで試験シナリオをカスタマイズ

時間に余裕がある場合、Claude Code を使って既存シナリオをカスタマイズしてみましょう。

### Claude Codeを起動

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests
claude
```

### 既存シナリオの改善を依頼

既存の `locustfile.py` をベースに、カスタマイズしたシナリオの生成を依頼します:

```
locustfile.py を読んで、食品スーパーの実態に沿った混合シナリオを作成してください。

ファイル名: locustfile_mixed.py

要件:
1. 食品スーパーの顧客パターンを反映した混合シナリオ
   - 少量購入客 (30%): 1-3商品を購入して決済（昼食・飲料などの少量買い）
   - 通常購入客 (50%): 5-15商品を購入して決済（日常の買い物）
   - まとめ買い客 (15%): 20-30商品を購入して決済（週末のまとめ買い）
   - 取消客 (5%): 数商品を追加後にカートをキャンセル
2. 既存の認証・ターミナル割り当て方式を踏襲
3. 各顧客タイプで異なる重み付けを設定
4. コメントは日本語
```

### 生成されたシナリオのレビュー

Claude Codeにレビューも依頼:

```
生成した locustfile_mixed.py をレビューしてください。
既存の locustfile.py のパターンと整合しているか確認してください。
```

### カスタムシナリオの実行

`run_perf_test.sh` は `locustfile.py` を実行するため、生成したシナリオを実行するにはファイル名を差し替えます:

```bash
cd /workspaces/kugelpos-backend/services/cart/performance_tests

# 既存ファイルをバックアップして差し替え
cp locustfile.py locustfile_original.py
cp locustfile_mixed.py locustfile.py

# 実行
./scripts/run_perf_test.sh custom 10 3m

# 元に戻す場合
cp locustfile_original.py locustfile.py
```

## 学習リソース

- [Locust 公式ドキュメント](https://docs.locust.io/)

## 次のステップ

第5コマで学ぶこと:
- [第5コマ: ラップアップと今後の展開](05-wrapup-and-next-steps.md)

## まとめ

このチュートリアルで学んだこと:
- Locust環境の確認と既存シナリオの理解
- Web UIでリアルタイム監視しながらの負荷試験実行
- Claude Codeを使ったシナリオのカスタマイズ
- 段階的な負荷増加と結果分析
- AIを活用したボトルネック特定と改善提案
