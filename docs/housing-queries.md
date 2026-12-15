# housing-watch のクエリ

Claude Code から MCP (`housing`) 経由で投げるもの。地名と予算はここに書かない。条件は MCP の `add_search` で足していく。

登録は1回だけ:

```
claude mcp add --transport http housing https://housing-mcp.tail078c12.ts.net/mcp
```

まず `describe` を呼ぶと、ビューと列の意味が COMMENT ごと返る。

## 検索の追加

SUUMO で条件を絞って、結果ページの URL をコピーする。並び替えは `po1=` のまま (`sort=` は robots.txt で禁止なので登録できない)。Claude Code に「この URL を『〇〇』として毎日回して」と渡すと、`preview_search` で件数を確かめてから `add_search` する。翌朝 06:00 の実行から対象になる。

## よく使う SQL

掲載中で、徒歩7分以内・築15年以内を㎡単価の安い順:

```sql
SELECT building_name, layout, area_sqm, total_monthly_yen,
       round(total_monthly_yen / area_sqm) AS yen_per_sqm,
       nearest_walk_min, building_age_years, url
FROM latest
WHERE nearest_walk_min <= 7 AND building_age_years <= 15
ORDER BY yen_per_sqm
LIMIT 20;
```

直近7日の新着と値下げ:

```sql
SELECT * FROM events
WHERE event_date >= current_date - 7
  AND event_type IN ('new', 'price_down')
ORDER BY event_date DESC;
```

30日以上載り続けている部屋。交渉の余地があるかもしれない:

```sql
SELECT * FROM room_history
WHERE gone_date IS NULL AND days_listed >= 30;
```

2年住んだときの実質月額の安い順。礼金、清掃費、保証料、火災保険、更新料 (書いてあれば) を24で割って足したもの。仲介手数料は入れていないので、入れるなら `effective_monthly_with_brokerage_yen`。`cost_complete` が false の部屋は読めなかった費用があるので、実際はもう少し高い:

```sql
SELECT building_name, layout, area_sqm, total_monthly_yen, effective_monthly_yen,
       best_effective_monthly_yen, cost_complete, structure, gas, url
FROM latest
WHERE effective_monthly_yen IS NOT NULL
ORDER BY effective_monthly_yen
LIMIT 20;
```

同じ部屋でも仲介会社で初期費用が違う。`best_effective_listing_id` が一番安く済む掲載で、`details` を引けば URL が出る。

都市ガスで、鉄骨か鉄筋の部屋だけ:

```sql
SELECT building_name, structure, gas, effective_monthly_yen, url
FROM latest
WHERE gas = '都市ガス' AND (structure LIKE '鉄筋%' OR structure LIKE '鉄骨%');
```

取得がちゃんと回っているか:

```sql
SELECT started_at, search_id, status, pages_fetched, rows_parsed, message
FROM runs ORDER BY started_at DESC LIMIT 20;
```

`search_id` が `_details` の行は詳細ページの取得。1日のリクエスト上限に届くと残りは翌朝に回り、`message` にその件数が出る。

`gone` は検索結果から消えたという意味で、成約とは限らない。max_pages での打ち切りや、その日の取得失敗でも出る。失敗した日は `runs` に `failed` が残っている。

駅ごとの在庫の厚み。売買の件数は不動産情報ライブラリの過去5年分で、家賃ではなく売買価格。ファミリー向け分譲 (45㎡以上・2部屋以上) の売買が多い駅ほど、分譲賃貸として貸しに出る部屋も多いという目安:

```sql
SELECT station, family_trades, family_trades_last_4q, family_median_price_yen,
       rooms_listed_now, rooms_seen, median_effective_monthly_yen
FROM station_supply
ORDER BY family_trades DESC NULLS LAST;
```

駅の割り当ては SUUMO で見た部屋の住所から作るので、部屋を一度も見ていない地区は駅に結びつかない。地区そのものは `trade_districts` で全部見える。

分譲賃貸の部屋だけ:

```sql
SELECT building_name, layout, area_sqm, effective_monthly_yen, url
FROM latest WHERE list_contains(features, '分譲賃貸');
```

## 不動産情報ライブラリの API キー

`housing-trades` は月1回 (20日 03:00) 動く。キーがなければ何もせずに成功する。キーは国交省の不動産情報ライブラリで利用申請して発行してもらう。

キーを SealedSecret にするには、手元の Git Bash で次を実行する。キーは画面に出ず、ssh の標準入力で `home-lab-1` に渡って、出てくるのは暗号文だけ:

```
read -rsp "API key: " K; echo
printf %s "$K" | ssh master 'sudo kubectl create secret generic reinfolib-api-key -n housing \
    --from-file=api-key=/dev/stdin --dry-run=client -o yaml \
  | sudo env KUBECONFIG=/etc/rancher/k3s/k3s.yaml kubeseal \
    --controller-namespace kube-system --controller-name sealed-secrets-controller -o yaml' \
  > manifests/housing/reinfolib-api-key-sealedsecret.yaml
unset K
```

できたファイルを commit すれば `housing` Application が入れる。初回は手で流す (下の「手で動かす」と同じ手順で `housing-trades` を使う)。16区市 × 20四半期で320リクエスト、11分くらい。

## 手で動かす

クラスタに argo CLI は入っていないので、CronWorkflow の `spec.workflowSpec` をそのまま Workflow に包んで `kubectl create` する。reparse は `entrypoint` を `reparse` に、`arguments` の `from` と `to` を日付にする。

```
sudo kubectl -n housing get cronworkflow housing-scrape -o json > cwf.json
# cwf.json の .spec.workflowSpec を spec に入れ、metadata.generateName を housing-scrape-manual- にした Workflow を作る
sudo kubectl create -f wf.json
sudo kubectl -n housing get workflows
```
