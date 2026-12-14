# SUUMO物件データパイプライン 仕様書 (原文)

2026-12-14 に持ち主が書いた仕様書のうち、実装に要る章を残したもの。検索条件の例は地名を伏せた。名前、置き場所、定期実行の仕組みなどはその後に変えた。変えた点は `2026-12-14-housing-watch-design.md` にあり、そちらが優先する。

## 1. 目的とスコープ
目的: 自分の住まい探しのため、指定したSUUMOの検索条件に合う物件を1日1回取得して蓄積し、DuckDBとAI（Claude Code）から自由にクエリできるようにする。

スコープ内
- 賃貸の検索結果一覧ページの取得とパース
- 日次スナップショットをParquetで保存し、そこから新着・掲載終了・賃料変更を導出する
- 読み取り専用のDuckDB MCPサーバーをクラスタ内に立て、tailnet経由でClaude Codeから接続する

スコープ外
- アットホームなど他サイト（`source` 列を持たせ、将来追加できる設計にはする）
- 詳細ページの巡回（設計のみ。デフォルト無効）
- 通知（Phase 4で任意）
- 個人利用以外の用途、データの公開・再配布

## 3. アーキテクチャ
```
[ConfigMap: searches.yaml]
        │
[定期ジョブ  毎日 06:00 JST] ──(低頻度HTTP)──> suumo.jp
        │ write
[PVC (Longhorn)]
   ├─ raw/dt=YYYY-MM-DD/<search_id>/page-NNN.html.gz   # 生HTML（90日保持）
   ├─ snapshots/dt=YYYY-MM-DD/<search_id>.parquet      # 本体
   ├─ runs/dt=YYYY-MM-DD/run.parquet                   # 実行ログ
   └─ catalog.duckdb                                   # VIEW定義とCOMMENTのみ（データは持たない）
        │ read-only
[Deployment (mcp-server-motherduck --read-only)]
        │ Ingress (IngressClass: tailscale)
[手元PCの Claude Code]
```
- 生HTMLを保存しておき、パーサを直したときに過去分を再パースできるようにする。
- VIEWはParquetのglobを参照する。新しいファイルは再起動なしで自動的にクエリ対象になる。

## 4. 収集仕様

### 4.1 検索条件の設定
`searches.yaml`
```yaml
searches:
  - id: example-1ldk           # 英数字とハイフンのみ。パーティション名・ファイル名に使う
    name: 例 1LDK
    url: "https://suumo.jp/jj/chintai/ichiran/FR301FC001/?..."  # SUUMOで絞り込んだ検索結果URLをそのまま貼る
    max_pages: 20
    enabled: true
```
- 並び順を固定するパラメータ（例: 新着順）が入っていなければ、付与するか警告を出す。
- 検索条件の追加・変更は、このファイルを編集してgit pushするだけで完結すること。

### 4.2 取得
- 対象は一覧ページのみ。「次へ」リンクをたどり、`max_pages` で打ち切る。
- リクエスト間隔は3〜6秒のランダム待機。並列化しない（同時接続は1）。
- 開始時に robots.txt を確認する。対象パスが禁止されていれば取得せずに失敗終了する。
- User-Agentは、個人の非商用クローラーであることと連絡先がわかる文字列にする。
- 429/503は指数バックオフで最大3回リトライする。403が出たらその実行は中止する。
- 1回の実行の上限は合計300リクエスト。超えたら打ち切り、`runs` に記録する。
- 詳細ページの取得は `fetch_details: false`（デフォルト）。有効にした場合も、新着物件のみ・1日50件までとする。

### 4.3 パース
- 一覧は建物ブロックの中に部屋の行が入れ子になった構造。これを1部屋1行に展開する。
- 金額（「10.2万円」「6000円」「-」）は円の整数に正規化する。敷金・礼金は月数（小数）で持ち、元の文字列も残す。
- 駅アクセスは最大3件。それぞれを（路線、駅、徒歩分）に分解する。
- パースできない値はNULLにし、元の文字列を `*_raw` 列に残す。
- 構造変更の検知: HTMLは返ってきたのに物件が0件、または必須列（`listing_id`, `rent_yen`, `url`）のNULL率が20%を超えた場合は、ジョブを失敗させる。
- パーサには、rawから採取したHTMLフィクスチャを使った単体テストを用意する。

## 5. データモデル

### 5.1 snapshots（1日 × 1掲載で1行）
パス: `snapshots/dt=YYYY-MM-DD/<search_id>.parquet`（Hiveパーティション、zstd圧縮）

| 列 | 型 | 説明 |
|---|---|---|
| snapshot_date | DATE | 取得日（JST） |
| scraped_at | TIMESTAMP | 取得時刻 |
| source | VARCHAR | `suumo` |
| search_id | VARCHAR | searches.yaml のID |
| listing_id | VARCHAR | 掲載ID（URL中のID）。同じ部屋でも仲介会社ごとに別ID |
| room_key | VARCHAR | 同一部屋の名寄せキー。建物名＋住所＋階＋間取り＋面積を正規化してハッシュ化 |
| building_key | VARCHAR | 建物名＋住所のハッシュ |
| building_name / address / prefecture / city | VARCHAR | |
| building_type | VARCHAR | マンション / アパート など |
| rent_yen / admin_fee_yen | INTEGER | 賃料 / 管理費・共益費 |
| total_monthly_yen | INTEGER | 賃料＋管理費 |
| deposit_months / key_money_months | DOUBLE | 敷金 / 礼金（月数） |
| deposit_raw / key_money_raw | VARCHAR | 元の文字列 |
| layout | VARCHAR | `1LDK` など |
| area_sqm | DOUBLE | 専有面積 |
| floor / floors_total | INTEGER | 所在階（地下は負数） / 建物の階数 |
| built_ym | DATE | 築年月（月初日） |
| building_age_years | INTEGER | 築年数 |
| stations | LIST<STRUCT<line, station, walk_min>> | 駅アクセス |
| nearest_walk_min | INTEGER | 最寄り駅までの徒歩分の最小値 |
| url | VARCHAR | 掲載URL |
| page_no / rank_in_page | INTEGER | 掲載位置 |

### 5.2 runs
`run_id, started_at, finished_at, search_id, pages_fetched, rows_parsed, http_errors, status(ok/partial/failed), message`

### 5.3 catalog.duckdb のVIEW
- `snapshots`: `read_parquet('/data/snapshots/**/*.parquet', hive_partitioning=true, union_by_name=true)`
- `latest`: 最新日に掲載中の部屋を `room_key` 単位で名寄せしたもの。同じ部屋の複数掲載は最安のものを代表にし、掲載数を `listing_count` に入れる。
- `room_history`: `room_key` ごとの初出日、最終確認日、`gone_date`、`days_listed`、賃料の推移
- `events`: 日次差分。`event_date, event_type(new / gone / price_down / price_up), room_key, 変更前後の金額, url`
- `runs`
- すべてのVIEWと主要な列に `COMMENT ON` を付ける（単位、NULLの意味、名寄せの考え方）。AIがスキーマを読むだけで意味を理解できるようにするため。
- `gone` は「この検索結果から消えた」という意味であり、成約とは限らない（max_pagesでの打ち切りや、条件外への賃料変更でも起きる）。このことをCOMMENTに明記する。

## 6. ジョブ

- 書き込みはアトミックに行う（一時ファイルに書いてからrename）。同じ日に再実行した場合は当日分のパーティションを上書きする（冪等）。
- Parquetの書き込みは DuckDB の `COPY ... TO (FORMAT parquet, COMPRESSION zstd)` で行う。
- サブコマンド
  - `scrape`: 日次の本処理。最後に、90日を超えたrawを削除する
  - `reparse --from DATE --to DATE`: rawからsnapshotsを再生成する
  - `init-catalog`: catalog.duckdb を（再）作成する
  - `scrape --dry-run --search <id>`: 1ページだけ取得し、パース結果を標準出力に出す

## 7. クエリ例
```sql
-- 掲載中・徒歩7分以内・築15年以内を、総額の㎡単価が安い順に
SELECT building_name, layout, area_sqm, total_monthly_yen,
       round(total_monthly_yen / area_sqm) AS yen_per_sqm,
       nearest_walk_min, building_age_years, url
FROM latest
WHERE nearest_walk_min <= 7 AND building_age_years <= 15
ORDER BY yen_per_sqm
LIMIT 20;

-- 直近7日の新着と値下げ
SELECT * FROM events
WHERE event_date >= current_date - 7
  AND event_type IN ('new', 'price_down')
ORDER BY event_date DESC;

-- 30日以上掲載が続いている部屋（交渉余地の目安）
SELECT * FROM room_history
WHERE gone_date IS NULL AND days_listed >= 30;
```

## 8. 運用
- 容量: 1日あたり数百〜数千行、数百KB程度の見込み。rawは90日で削除する。
- 監視: `runs` に毎回の件数を残し、「前日比で件数が半減」なども検知できるようにする。

## 9. 実装フェーズと受け入れ基準
Phase 1: スクレイパー（ローカル）
- `--dry-run` で1ページ分の全部屋がパースされ、JSONで出力される。
- フィクスチャを使ったパーサのテストが通る。
- 手元で実行するとsnapshotsのParquetが出力され、DuckDBで読める。

Phase 2: クラスタでの定期実行
- GitHub Actionsでイメージがビルドされ、レジストリにpushされる。
- Argo CDで同期され、手動実行が成功する。
- 翌朝の定時実行で当日のパーティションができている。
- 同じ日に2回実行しても行が重複しない。

Phase 3: AIクエリ
- catalog.duckdb にVIEWとCOMMENTが作成されている。
- tailnet上の端末のClaude Codeから、MCP経由で `SELECT count(*) FROM latest` が実行できる。
- `CREATE` / `INSERT` が拒否される（読み取り専用の確認）。
- 2日分以上のデータで、`events` に new / gone が出る。

Phase 4（任意）: 通知、詳細ページの取得、他サイトの追加
