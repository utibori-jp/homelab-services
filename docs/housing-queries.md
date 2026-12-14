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

取得がちゃんと回っているか:

```sql
SELECT started_at, search_id, status, pages_fetched, rows_parsed, message
FROM runs ORDER BY started_at DESC LIMIT 20;
```

`gone` は検索結果から消えたという意味で、成約とは限らない。max_pages での打ち切りや、その日の取得失敗でも出る。失敗した日は `runs` に `failed` が残っている。

## 手で動かす

```
sudo kubectl -n housing get cronworkflows,workflows
argo submit --from cronwf/housing-scrape -n housing
argo submit --from cronwf/housing-scrape -n housing --entrypoint reparse -p from=2026-12-14 -p to=2026-12-20
```
