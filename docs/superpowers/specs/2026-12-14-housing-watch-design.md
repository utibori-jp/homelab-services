# housing-watch 設計

2026-12-14。元になった仕様書は同じディレクトリの `2026-12-14-housing-watch-original-spec.md`。この文書はそこから変えた点と、決まったことをまとめたもの。書いていないことは元の仕様書に従う。

## 目的

自分の部屋探し。SUUMO で絞り込んだ賃貸の検索結果を1日1回取り、日次スナップショットとして貯める。新着、掲載終了、値上げ・値下げはその差分から出す。手元の Claude Code から MCP 経由で、自然言語でデータに聞く。検索条件の追加や停止も同じ MCP から行う。

将来、持ち主の PC で AI エージェントを動かし、スマホからそれに話しかける形にする予定がある。その時もこの MCP をそのまま使う。チャット画面はエージェント側で作るので、housing-watch には UI を持たせない。

やらないこと: 購入物件、画面 UI、詳細ページの巡回 (設計だけ、デフォルト無効)、通知 (後回し)、データの公開や再配布、駅名から SUUMO の URL を組み立てること。

失敗とみなすもの: SUUMO 側に負荷やブロックの原因を作ること。データが静かに壊れること (パーサが空振りしているのに成功扱いになる等)。持ち主がどこで部屋を探しているかが公開リポジトリから読めてしまうこと。

## 決まったこと

- ソースは別リポジトリ `utibori-jp/housing-watch` に置く。cowrie-honeypot と honeypot-analytics の関係と同じで、こちらのリポジトリは GitOps 定義だけ持つ。
- 名前はサイトに依存させない。SUUMO 固有のコードは `sources/suumo.py` のように取得元ごとのモジュールに閉じ込める。検索条件の各エントリに `source: suumo` を持たせ、snapshots の `source` 列はそこから入る。
- 賃貸のみ。列構成は元の仕様書の 5.1 のまま。
- 定期実行は Argo Workflows の CronWorkflow。素の CronJob は使わない。
- イメージは ghcr.io の公開イメージ `ghcr.io/utibori-jp/housing-watch`。imagePullSecret なし。
- 検索条件は git に置かない。PVC 上のデータとして持ち、MCP のツールで出し入れする。持ち主が SUUMO の画面で絞り込んだ結果ページの URL を持ってきて、名前を付けて登録する。
- 画面 UI は作らない。

## 検討した作り方

定期実行の仕組み。

- CronWorkflow (採用)。honeypot-normalize と同じ仕組みで、Workflows UI で履歴とログが見られる。失敗した Pod を残す GC 方針もそのまま効く。`reparse` を日付付きで流すのも `argo submit --from cronwf/... -p` で済む。
- 素の CronJob。元の仕様書の案。依存は少ないが、このクラスタではジョブの仕組みが2系統になり、見る場所が割れる。

検索条件の置き場所。

- PVC 上のデータにして MCP で管理する (採用)。公開リポジトリに何も載らず、Claude Code に URL を渡すだけで登録できる。git の履歴の代わりに変更ログを自前で残す。
- 平文の ConfigMap。元の仕様書の案。検索 URL に駅・区・予算が入るので、公開リポジトリでは使えない。
- SealedSecret。隠せるが、条件を変えるたびに `kubeseal` が要る。
- private の homelab-infra に置く。リポジトリをまたぐ依存ができる。

スマホから自然言語で聞く画面は、Claude API を呼ぶチャット画面を housing-watch に付ける案もあった。将来のエージェントと画面が二重になるので見送り。Claude のスマホアプリのカスタムコネクタは Anthropic 側から接続するため、tailnet 内の MCP には届かない。

MCP を Jupyter に相乗りさせる案も外した。AI から叩く入口としては筋が悪い。

## データの置き場所

PVC `housing-data` (Longhorn, RWX) に次を置く。元の仕様書の 3 章に `searches/` が加わる。

```
/data
  searches/searches.yaml          検索条件。書くのは MCP だけ
  searches/changes.jsonl          検索条件の変更ログ。追記のみ
  raw/ snapshots/ runs/           元の仕様書どおり
  catalog.duckdb                  VIEW と COMMENT のみ
```

検索条件を SQLite ではなく YAML ファイルにするのは、Longhorn の RWX が NFS 越しで、SQLite のロックが当てにならないため。書き手を MCP の1レプリカに限り、一時ファイルに書いて rename する。読み手の日次ジョブは開始時に一度読むだけ。中身の形は元の仕様書の 4.1 と同じで、`source` と `created_at` を足す。

## MCP

既製の `mcp-server-motherduck` ではなく、housing-watch に小さな MCP サーバーを自分で書く。検索条件の書き込みツールが要るので既製品では足りず、サーバーを2つ立てて登録先を2つにするよりは1つにまとめる。

ツール:

- `query(sql)`: catalog.duckdb を `read_only=True` で開いて SELECT を流す。返す行数に上限を付ける
- `describe()`: VIEW と列の一覧を COMMENT 付きで返す。AI が最初に呼ぶもの
- `list_searches()`
- `add_search(id, name, url, max_pages=20)`: URL が suumo.jp の賃貸一覧のパスであること、`sort=` を含まないこと、id が英数字とハイフンだけであることを確かめてから保存する
- `preview_search(url)`: 1ページだけ取って件数と先頭数件を返す。登録前の確認用。日次ジョブとは別に SUUMO へのアクセスが増えるので、1回の呼び出しで1リクエスト、1日の回数に上限を付ける
- `disable_search(id)` / `enable_search(id)`: 消さずに止める。過去のスナップショットとの対応を残すため

その他:

- 同じ `housing-watch` イメージの別サブコマンド (`serve-mcp`) として起動する。HTTP (stream) トランスポート
- PVC は `/data` に `readOnly: true` でマウントし、`searches/` だけ subPath で書き込み可にもう一度マウントする。`query` に `COPY TO` を流されてもデータを壊せないようにするため
- catalog.duckdb は initContainer で作る (なければ `init-catalog`)。initContainer だけ PVC を書き込み可でマウントする
- 日次ジョブは catalog.duckdb を開かない。VIEW は Parquet の glob を参照するので、新しい日のファイルは再起動なしで見える
- レプリカは1。検索条件の書き手を1つに保つため
- Ingress は `charts/tailscale-ingresses` に `housing-mcp` として追加する。tailnet 内のみで、ログインはない。他の UI と同じ扱い
- 登録: `claude mcp add --transport http housing https://housing-mcp.<tailnet>.ts.net/mcp`

## このリポジトリ側の構成

```
apps/housing.yaml               manifests/housing を指す。namespace と PVC の持ち主
apps/housing-pipeline.yaml      charts/housing-pipeline を指す
apps/housing-mcp.yaml           charts/housing-mcp を指す
manifests/housing/
  namespace.yaml
  pvc.yaml                      housing-data, longhorn, RWX, 2Gi
charts/housing-pipeline/        CronWorkflow
charts/housing-mcp/             Deployment と Service
charts/tailscale-ingresses/     housing-mcp の Ingress を1つ追加
docs/housing-queries.md         よく使う質問と SQL。地名や予算は書かない
```

`apps/argo-workflows.yaml` の `workflowNamespaces` に `housing` を足す。これで `argo-workflow` ServiceAccount と Role が housing namespace にも作られる。

PVC をどちらのワークロード chart にも持たせないのは、片方を作り直したときにデータが巻き込まれないようにするため。検索条件もこの PVC に入るので、なおさら。

`storageClassName: longhorn` は明示する。default マークが `local-path` と `longhorn` の両方に付いているため。

## CronWorkflow

元の仕様書の 6.2 を CronWorkflow に読み替える。

- `schedules: ["0 6 * * *"]`、`timezone: Asia/Tokyo`
- `concurrencyPolicy: Forbid`、`startingDeadlineSeconds: 3600`
- リトライしない。同じ日に何度もアクセスしないため。Workflow 全体に `activeDeadlineSeconds: 3600`
- resources: requests cpu 100m / memory 256Mi、limits memory 512Mi
- `runAsUser: 1000`、`fsGroup` を付けて非 root。`readOnlyRootFilesystem: true`、書き込み先は `/data` と emptyDir の `/tmp`
- 検索条件は `/data/searches/searches.yaml` から読む。ファイルがない、または有効な検索が0件なら、何も取らずに成功で終わり、`runs` にその旨を残す
- 引数 `date` を持たせ、空なら当日 (JST)。`reparse` 用には別の WorkflowTemplate か、同じ CronWorkflow の entrypoint 切り替えで対応する。どちらにするかは実装時に決めてよい

## 取得のマナー

元の仕様書の 4.2 をそのまま守る。補足は次のとおり。

- robots.txt は 2026-12-14 に確認した。`User-agent: *` に対して `/jj/chintai/ichiran/` は禁止されていない。`Disallow: /*?*sort=` があるため、`sort=` を含む URL は登録時に拒否し、取得時にも念のため弾く。並び順は `po1=` で指定する
- ページ送りは「次へ」のリンクをたどる
- User-Agent には連絡先としてリポジトリの URL を入れる。メールアドレスは公開リポジトリに置かないので入れない。例: `housing-watch/0.1 (+https://github.com/utibori-jp/housing-watch; personal, non-commercial)`
- SUUMO の利用規約は robots.txt とは別物で、着手前に持ち主が自分で確認する

## イメージとリリース

- タグは `vX.Y.Z`。git SHA ではなく honeypot と揃える。タグを打ったら `charts/housing-pipeline` と `charts/housing-mcp` の values で上げる
- GitHub Actions は housing-watch 側に置く。amd64 単一アーキ
- Python 3.12 + uv、httpx、selectolax、duckdb、pyyaml、mcp (公式 Python SDK)

## まだ決まっていないこと

- 通知。入れるなら honeypot と同じく Discord webhook を SealedSecret で渡す

## フェーズ

元の仕様書の 9 章を次のように読み替える。

Phase 1 (housing-watch リポジトリだけ): 元の仕様書どおり。検索条件はローカルの `searches.yaml` を指定して動かす。テスト用フィクスチャを採るのに、持ち主の検索 URL が1本要る。フィクスチャは公開リポジトリに入るので、地名が残っても構わない URL を選んでもらうか、住所や建物名を置き換えてから入れる。

Phase 2 (クラスタでの定期実行): 手動実行は `argo submit --from cronwf/housing-scrape -n housing`。PVC 上の `searches.yaml` は、MCP ができるまで `kubectl cp` で置く。

Phase 3 (MCP): 元の仕様書の受け入れ基準に加えて、Claude Code から `add_search` で登録した条件が翌朝のジョブで取得されること。`query` で `CREATE`、`INSERT`、`COPY TO` が失敗すること。
