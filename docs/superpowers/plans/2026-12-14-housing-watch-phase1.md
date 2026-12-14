# housing-watch Phase 1 (ローカルのスクレイパー) 実装計画

> For agentic workers: REQUIRED SUB-SKILL: superpowers:subagent-driven-development (推奨) か superpowers:executing-plans で、タスク順に進める。ステップはチェックボックスで追う。

Goal: 手元で `housing-watch scrape` を流すと SUUMO の賃貸一覧を取ってパースし、日次 Parquet を書く。`--dry-run` で1ページ分を JSON で出す。

Architecture: 新規リポジトリ `C:\Users\k8489\git\housing-watch` に Python パッケージ `housing_watch` を作る。取得 (fetch)、サイト別パース (sources/suumo)、値の正規化 (normalize)、品質チェック (quality)、保存 (store) を分け、cli が束ねる。HTTP は httpx の Transport を差し替えてテストする。

Tech Stack: Python 3.12、uv、httpx、selectolax、duckdb、pyyaml、pytest。

Spec: `docs/superpowers/specs/2026-12-14-housing-watch-design.md` と `2026-12-14-housing-watch-original-spec.md` (どちらも homelab-services リポジトリ)。設計書が優先。

## Global Constraints

- リクエスト間隔 3〜6 秒のランダム待機、同時接続 1
- 1回の実行の上限は合計 300 リクエスト (robots.txt を含む)。超えたら打ち切り、`runs` に記録
- 429/503 は指数バックオフで最大3回リトライ。403 でその実行を中止
- 開始時に robots.txt を確認し、対象パスが禁止なら取得せずに失敗
- `sort=` を含む URL は取得しない
- User-Agent: `housing-watch/0.1 (+https://github.com/utibori-jp/housing-watch; personal, non-commercial)`
- 構造変更検知: HTML が返ったのに0件、または `listing_id` / `rent_yen` / `url` のどれかの NULL 率が 20% 超でその検索を失敗にする
- パーティションは `snapshots/dt=YYYY-MM-DD/<search_id>.parquet`、zstd。日付は JST
- 書き込みは一時ファイルから rename。同日再実行は上書き
- raw は 90 日で削除
- search id は `^[a-z0-9-]+$`
- 公開リポジトリ。実際の検索 URL と、それから採った HTML はコミットしない (`tests/fixtures/real/` は .gitignore)
- コミットは Conventional Commits、英語、タイトル1行、Co-Authored-By なし。スコープはディレクトリかコンポーネント (例: `feat(sources/suumo)`)

## Review Focus

1. 管理費・敷金・礼金の「-」は「なし」の意味。0 として扱う (NULL ではない)。賃料の「-」だけ NULL。Task 3 にテストあり
2. 「10.25万円」は 102500 ちょうど。浮動小数の誤差で 102499 にしない (Decimal を使う)。Task 3
3. 最終ページは「次へ」がない。max_pages 未満でもそこで止まる。Task 6
4. ページ送りの間に掲載順がずれ、同じ listing_id が2ページに出る。1日1検索の中では先に出た方だけ残す。Task 7
5. 「バス10分」「車5km」のような駅アクセスは walk_min を NULL にし、文字列は残す。Task 3

## ファイル構成

```
housing-watch/
  pyproject.toml                  console script housing-watch = housing_watch.cli:main
  .gitignore                      tests/fixtures/real/, data/, searches.local.yaml
  searches.example.yaml           地名を含まない例
  src/housing_watch/
    config.py                     Search, load_searches, validate_url
    normalize.py                  金額・面積・階・築年・駅の正規化
    keys.py                       room_key, building_key
    sources/suumo.py              parse_page
    quality.py                    check_quality
    fetch.py                      Fetcher (robots, UA, 待機, リトライ, 予算)
    store.py                      raw / snapshots / runs の書き込み、raw の掃除
    cli.py                        scrape, reparse, --dry-run
  tests/
    fixtures/suumo_list.html      手書きの合成フィクスチャ (コミットする)
    fixtures/suumo_list_last.html 「次へ」のない最終ページ
    fixtures/real/                実ページ (コミットしない)
    test_*.py
```

### Task 1: リポジトリと設定の読み込み

Files:
- Create: `pyproject.toml`, `.gitignore`, `searches.example.yaml`, `src/housing_watch/__init__.py`, `src/housing_watch/config.py`
- Test: `tests/test_config.py`

Interfaces:
- Produces: `@dataclass(frozen=True) Search(id: str, name: str, url: str, source: str = "suumo", max_pages: int = 20, enabled: bool = True)`、`load_searches(path: Path) -> list[Search]` (enabled のものだけ返す)、`validate_url(source: str, url: str) -> None` (不正なら `ValueError`)、`class ConfigError(ValueError)`

- [ ] Step 1: `git init C:\Users\k8489\git\housing-watch`、`uv init --package --python 3.12`、依存 `httpx selectolax duckdb pyyaml`、dev に `pytest`。GitHub のリモートはまだ作らない (Phase 2 で持ち主に確認してから)
- [ ] Step 2: 失敗するテストを書く

```python
def test_load_searches_skips_disabled(tmp_path): ...       # enabled: false のエントリは返らない
def test_load_searches_rejects_bad_id(tmp_path): ...       # id "Shin_Yokohama" で ConfigError
def test_load_searches_rejects_duplicate_id(tmp_path): ... # ConfigError
def test_validate_url_accepts_chintai_list():
    validate_url("suumo", "https://suumo.jp/jj/chintai/ichiran/FR301FC001/?ar=030&bs=040")
def test_validate_url_rejects_sort():
    with pytest.raises(ValueError): validate_url("suumo", "https://suumo.jp/jj/chintai/ichiran/FR301FC001/?sort=1")
def test_validate_url_rejects_other_host(): ...            # https://example.com/jj/chintai/ichiran/ で ValueError
def test_validate_url_rejects_non_list_path(): ...         # https://suumo.jp/chintai/jnc_000000000001/ で ValueError
```

- [ ] Step 3: `uv run pytest tests/test_config.py -v` で FAIL を確認
- [ ] Step 4: 実装。suumo の許可パスは `/jj/chintai/ichiran/` で始まるもの。host は `suumo.jp` のみ。`sort=` はクエリのキーで判定
- [ ] Step 5: PASS を確認
- [ ] Step 6: コミット `feat(config): load and validate searches`

### Task 2: 名寄せキー

Files:
- Create: `src/housing_watch/keys.py`
- Test: `tests/test_keys.py`

Interfaces:
- Produces: `building_key(name: str | None, address: str | None) -> str`、`room_key(name, address, floor: int | None, layout: str | None, area_sqm: float | None) -> str`。どちらも sha1 の先頭 16 桁の hex

- [ ] Step 1: テスト

```python
def test_building_key_ignores_width_and_spaces():
    assert building_key("パークハイツ　Ａ棟", "神奈川県横浜市港北区新横浜１") == building_key("パークハイツ A棟", "神奈川県横浜市港北区新横浜1")
def test_room_key_differs_by_floor():
    assert room_key("X", "Y", 2, "1LDK", 40.1) != room_key("X", "Y", 3, "1LDK", 40.1)
def test_room_key_area_rounding():
    assert room_key("X", "Y", 2, "1LDK", 40.1) == room_key("X", "Y", 2, "1LDK", 40.10)
```

- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。正規化は NFKC、空白をすべて除去、小文字化。面積は小数2桁の文字列にしてから連結。区切りは `\x1f`
- [ ] Step 4: PASS を確認
- [ ] Step 5: コミット `feat(keys): add room and building keys`

### Task 3: 値の正規化

Files:
- Create: `src/housing_watch/normalize.py`
- Test: `tests/test_normalize.py`

Interfaces:
- Produces:
  - `parse_yen(text: str | None, dash: int | None) -> int | None` (`dash` は「-」のときに返す値)
  - `to_months(yen: int | None, rent_yen: int | None) -> float | None` (小数2桁に丸める)
  - `parse_area(text) -> float | None` (`"25.5m2"` → 25.5)
  - `parse_floor(text) -> int | None` (`"3階"` → 3、`"B1階"` → -1、`"3-4階"` → 3)
  - `parse_floors_total(text) -> int | None` (`"地下1地上5階建"` → 5、`"5階建"` → 5)
  - `parse_age_years(text) -> int | None` (`"築5年"` → 5、`"新築"` → 0)
  - `@dataclass Station(line: str | None, station: str | None, walk_min: int | None, raw: str)`、`parse_station(text) -> Station`

- [ ] Step 1: テスト

```python
@pytest.mark.parametrize("text,dash,expected", [
    ("10.2万円", None, 102000), ("10.25万円", None, 102500), ("6000円", 0, 6000),
    ("-", 0, 0), ("-", None, None), ("１０万円", None, 100000), ("", None, None),
])
def test_parse_yen(text, dash, expected): assert parse_yen(text, dash) == expected
def test_to_months(): assert to_months(204000, 102000) == 2.0
def test_to_months_no_rent(): assert to_months(204000, None) is None
def test_parse_floor_basement(): assert parse_floor("B1階") == -1
def test_parse_floor_range(): assert parse_floor("3-4階") == 3
def test_parse_floors_total_with_basement(): assert parse_floors_total("地下1地上5階建") == 5
def test_parse_age_new(): assert parse_age_years("新築") == 0
def test_parse_station_walk():
    s = parse_station("ＪＲ横浜線/新横浜駅 歩5分")
    assert (s.line, s.station, s.walk_min) == ("JR横浜線", "新横浜", 5)
def test_parse_station_bus():
    s = parse_station("相鉄本線/二俣川駅 バス10分 (バス停)停歩2分")
    assert s.station == "二俣川" and s.walk_min is None and s.raw.startswith("相鉄本線")
```

- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。先に NFKC をかける。金額は `Decimal` で計算して int にする。駅は `/` で路線と残りに分け、残りから `駅` の前を駅名、`歩(\d+)分` だけを walk_min にする。「バス」を含むなら walk_min は None
- [ ] Step 4: PASS を確認
- [ ] Step 5: コミット `feat(normalize): parse money, area, floor, age and stations`

### Task 4: SUUMO 一覧のパース

Files:
- Create: `src/housing_watch/sources/__init__.py`, `src/housing_watch/sources/suumo.py`, `tests/fixtures/suumo_list.html`, `tests/fixtures/suumo_list_last.html`
- Test: `tests/test_suumo_parse.py`

Interfaces:
- Consumes: Task 2 と Task 3 の関数
- Produces: `parse_page(html: str, page_url: str) -> ParsedPage`、`@dataclass ParsedPage(rows: list[dict], next_url: str | None)`。rows の各 dict のキーは設計書 5.1 の列から `snapshot_date`、`scraped_at`、`source`、`search_id`、`page_no` を除いたもの。加えて `rent_raw`、`admin_fee_raw`、`area_raw`、`floor_raw` を持つ。`built_ym` は一覧に出ないので常に None。`rank_in_page` は1始まり

- [ ] Step 1: 合成フィクスチャを書く。SUUMO の一覧と同じクラス名で、建物2つ、部屋は計3つ。地名は架空のものにする。使うセレクタは次のとおり
  - 建物 `div.cassetteitem`、種別 `.ui-pct--util1`、建物名 `.cassetteitem_content-title`、住所 `.cassetteitem_detail-col1`
  - 駅 `.cassetteitem_detail-col2 .cassetteitem_detail-text` (最大3つ)
  - 築年数と階建 `.cassetteitem_detail-col3 div` の1つ目と2つ目
  - 部屋 `table.cassetteitem_other tbody tr`。各行の値は次のクラスから取る
    - 階 3列目の `td`
    - 賃料 `.cassetteitem_price--rent`、管理費 `--administration`、敷金 `--deposit`、礼金 `--gratuity`
    - 間取り `.cassetteitem_madori`、面積 `.cassetteitem_menseki`
    - リンク `a.js-cassette_link_href`
  - 次ページ `.pagination-parts a` のうち、テキストが「次へ」のもの

  3部屋のうち1部屋は管理費と敷金を「-」にし、1部屋は駅の1つを「バス」にする。`suumo_list_last.html` は「次へ」のない1建物1部屋
- [ ] Step 2: テスト

```python
def test_flattens_rooms():
    p = parse_page(read("suumo_list.html"), BASE)
    assert len(p.rows) == 3
    assert [r["rank_in_page"] for r in p.rows] == [1, 2, 3]
def test_listing_id_and_absolute_url():
    r = parse_page(read("suumo_list.html"), BASE).rows[0]
    assert r["listing_id"] == "jnc_000000000001"
    assert r["url"] == "https://suumo.jp/chintai/jnc_000000000001/"
def test_money_fields(): ...      # 1部屋目 rent_yen=102000, admin_fee_yen=8000, total_monthly_yen=110000, deposit_months=1.0
def test_dash_means_zero(): ...   # 「-」の部屋は admin_fee_yen == 0、deposit_months == 0.0、deposit_raw == "-"
def test_stations(): ...          # stations は dict のリスト、nearest_walk_min はバスを除いた最小値
def test_next_url():
    assert parse_page(read("suumo_list.html"), BASE).next_url.endswith("page=2")
def test_last_page_has_no_next():
    assert parse_page(read("suumo_list_last.html"), BASE).next_url is None
def test_real_fixture_smoke():    # tests/fixtures/real/*.html がなければ skip。各ファイルで rows > 0、listing_id の NULL 0
```

- [ ] Step 3: FAIL を確認
- [ ] Step 4: 実装。`listing_id` はリンクのパスにある `jnc_` で始まる部分。見つからなければ、クエリの `bc` の値を使う。url はクエリを落とした絶対 URL。`prefecture` / `city` は住所の先頭から都道府県と市区町村を正規表現で切り出す
- [ ] Step 5: PASS を確認
- [ ] Step 6: コミット `feat(sources/suumo): parse list pages into one row per room`

### Task 5: 品質チェック

Files:
- Create: `src/housing_watch/quality.py`
- Test: `tests/test_quality.py`

Interfaces:
- Produces: `class QualityError(Exception)`、`check_quality(rows: list[dict], html_pages: int) -> None`

- [ ] Step 1: テスト。`html_pages=1` で `rows=[]` なら `QualityError`。10行中 `rent_yen` が3行 None なら `QualityError`。2行 None (20% ちょうど) なら通る。`html_pages=0` で `rows=[]` なら通る (取得していない)
- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。閾値は「20% を超える」。メッセージには列名と率を入れる
- [ ] Step 4: PASS を確認
- [ ] Step 5: コミット `feat(quality): fail on empty pages and high null rates`

### Task 6: 取得

Files:
- Create: `src/housing_watch/fetch.py`
- Test: `tests/test_fetch.py`

Interfaces:
- Produces:
  - `class Forbidden(Exception)`、`class BudgetExceeded(Exception)`、`class RobotsDisallowed(Exception)`
  - `Fetcher(client: httpx.Client, budget: int = 300, sleep: Callable[[float], None] = time.sleep, rand: Callable[[float, float], float] = random.uniform)`
  - `Fetcher.check_robots(url: str) -> None`
  - `Fetcher.get(url: str) -> str`
  - 属性 `requests_made: int`、`http_errors: int`
  - `USER_AGENT: str`
  - `iter_pages(fetcher, first_url: str, max_pages: int, parse: Callable[[str, str], ParsedPage]) -> Iterator[tuple[int, str, ParsedPage]]` (page_no, html, parsed)

- [ ] Step 1: テスト (`httpx.MockTransport` を使い、sleep は記録するだけの関数を渡す)

```python
def test_user_agent_header(): ...           # 送られた User-Agent == USER_AGENT
def test_waits_between_requests(): ...      # 2回目の get の前に sleep が呼ばれ、値は 3 以上 6 以下
def test_retries_503_then_ok(): ...         # 503, 503, 200 で成功。http_errors == 2
def test_gives_up_after_three_retries(): ...  # 503 が4回で httpx.HTTPStatusError
def test_403_raises_forbidden(): ...
def test_budget(): ...                      # budget=2 で3回目の get が BudgetExceeded。リトライも1リクエストとして数える
def test_robots_disallowed(): ...           # robots.txt に "Disallow: /jj/chintai/" で RobotsDisallowed
def test_robots_sort_rule(): ...            # "Disallow: /*?*sort=" があっても ?ar=030 の URL は通る
def test_iter_pages_stops_without_next(): ...   # 次ページなしで1ページで止まる
def test_iter_pages_stops_at_max_pages(): ...   # 次ページが無限に続いても max_pages=2 で2ページ
```

- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。robots は標準の `urllib.robotparser` がワイルドカードを解さないため、`*` と `$` を正規表現に直す小さな判定を自分で書く。ルールの選び方は Google と同じで、マッチした中で最長のものが勝つ。バックオフは 2^n × 5 秒 (n=1,2,3)。待機は2回目以降のリクエストの前に入れる
- [ ] Step 4: PASS を確認
- [ ] Step 5: コミット `feat(fetch): polite fetcher with robots, backoff and budget`

### Task 7: 保存

Files:
- Create: `src/housing_watch/store.py`
- Test: `tests/test_store.py`

Interfaces:
- Produces:
  - `SNAPSHOT_DDL: str` (設計書 5.1 の型どおりの CREATE TABLE。stations は `STRUCT(line VARCHAR, station VARCHAR, walk_min INTEGER)[]`)
  - `write_raw(data_dir: Path, dt: date, search_id: str, page_no: int, html: str) -> Path` (`page-001.html.gz`)
  - `write_snapshot(data_dir: Path, dt: date, search_id: str, rows: list[dict]) -> Path`
  - `write_runs(data_dir: Path, dt: date, runs: list[dict]) -> Path`
  - `prune_raw(data_dir: Path, today: date, keep_days: int = 90) -> list[Path]`
  - `dedupe_listings(rows: list[dict]) -> list[dict]`

- [ ] Step 1: テスト

```python
def test_snapshot_roundtrip(tmp_path): ...      # duckdb で読み戻し、件数と stations[1].station が一致
def test_snapshot_rewrite_same_day(tmp_path): ...   # 同じ dt/search_id に2回書いても行数は2回目の分だけ
def test_snapshot_atomic(tmp_path, monkeypatch): ...  # COPY の途中で例外を起こしても、既存ファイルは残り .tmp も残らない
def test_snapshot_compression(tmp_path): ...    # parquet_metadata の compression が ZSTD
def test_dedupe_keeps_first(): ...              # 同じ listing_id が2回出たら、先の行だけ残る
def test_prune_raw(tmp_path): ...               # dt=91日前は消え、dt=90日前は残る
```

- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。メモリ上の duckdb に `SNAPSHOT_DDL` でテーブルを作り、`executemany` で入れる。`COPY ... TO '<final>.tmp' (FORMAT parquet, COMPRESSION zstd)` で書いてから `os.replace` する。runs も同じやり方で、列は元の仕様書の 5.2
- [ ] Step 4: PASS を確認
- [ ] Step 5: コミット `feat(store): write raw, snapshots and runs atomically`

### Task 8: CLI

Files:
- Create: `src/housing_watch/cli.py`
- Test: `tests/test_cli.py`

Interfaces:
- Consumes: Tasks 1〜7 のすべて
- Produces: `main(argv: list[str] | None = None) -> int`
  - `scrape [--searches PATH] [--data-dir PATH] [--date YYYY-MM-DD] [--dry-run --search ID]`
  - `reparse --from DATE --to DATE [--data-dir PATH]`
  - 既定値は環境変数 `HOUSING_SEARCHES` (既定 `/data/searches/searches.yaml`) と `HOUSING_DATA_DIR` (既定 `/data`)

動作:
- scrape は検索ごとに処理し、1つの検索の失敗 (QualityError、HTTP エラー) は runs に `failed` と書いて次の検索へ進む
- Forbidden、BudgetExceeded、RobotsDisallowed では全体を止める。止まる前に、終わった検索の分は書く
- 全部 ok なら 0、1つでも failed があれば 1 を返す。budget で途中まで取れた検索は `partial`
- 最後に prune_raw を呼ぶ
- 有効な検索が0件なら何も取らずに 0 を返す
- dry-run は1ページだけ取り、rows を JSON で標準出力に出す。何も書き込まない

- [ ] Step 1: テスト (fetch を MockTransport に差し替え、合成フィクスチャを返す)

```python
def test_scrape_writes_partition(tmp_path): ...       # snapshots/dt=2026-12-14/test-a.parquet ができ、snapshot_date が 2026-12-14
def test_scrape_twice_same_day_no_duplicates(tmp_path): ...
def test_one_search_fails_other_continues(tmp_path): ...  # 片方を空ページにすると戻り値 1、もう片方の parquet はある、runs に failed と ok
def test_forbidden_stops_run(tmp_path): ...
def test_dry_run_prints_json_and_writes_nothing(tmp_path, capsys): ...
def test_no_searches_is_ok(tmp_path): ...
def test_reparse_rebuilds_from_raw(tmp_path): ...     # raw だけ置いて reparse で snapshots ができる
```

- [ ] Step 2: FAIL を確認
- [ ] Step 3: 実装。日付の既定値は `datetime.now(ZoneInfo("Asia/Tokyo")).date()`
- [ ] Step 4: `uv run pytest -v` で全件 PASS を確認
- [ ] Step 5: コミット `feat(cli): add scrape, reparse and dry-run`

### Task 9: 実ページでの受け入れ確認

持ち主の検索 URL を使う。実ページの HTML と URL はコミットしない。

- [ ] Step 1: 持ち主から検索 URL を1本もらい、`searches.local.yaml` に書く (.gitignore 済み)
- [ ] Step 2: `uv run housing-watch scrape --searches searches.local.yaml --data-dir ./data --dry-run --search <id>` を実行。JSON に1ページ分の部屋が並び、listing_id と rent_yen に null がないことを確認する。ページ上の件数と目で突き合わせる
- [ ] Step 3: その1ページを `tests/fixtures/real/` に保存し、`test_real_fixture_smoke` が skip ではなく PASS になることを確認する。合わないセレクタがあれば Task 4 に戻って直し、合成フィクスチャも実物に合わせる
- [ ] Step 4: `max_pages: 2` で `scrape` を本番どおりに1回流す。`data/snapshots/dt=<今日>/<id>.parquet` ができることと、`duckdb -c "select count(*), count(distinct listing_id) from 'data/snapshots/**/*.parquet'"` で2つの数が一致することを確認する
- [ ] Step 5: 同じコマンドをもう一度流し、件数が増えていないことを確認する
- [ ] Step 6: 直した点があればコミット `fix(sources/suumo): match selectors to live markup`

## Phase 2 と 3

Phase 1 の Task 9 が通ってから着手する。外に出る操作 (GitHub リポジトリの作成、push、homelab-services の main への push) はそれぞれ持ち主に確認してから行う。

### Task 10: catalog と MCP サーバー (housing-watch)

Files:
- Create: `src/housing_watch/catalog.py`, `src/housing_watch/searches_store.py`, `src/housing_watch/mcp_server.py`
- Test: `tests/test_catalog.py`, `tests/test_searches_store.py`, `tests/test_mcp_tools.py`

Interfaces:
- Produces:
  - `init_catalog(data_dir: Path) -> Path`。VIEW `snapshots`、`latest`、`room_history`、`events`、`runs` と COMMENT を作る。中身は元の仕様書 5.3 どおり。`gone` が成約とは限らないことを COMMENT に書く
  - `SearchStore(dir: Path)`。メソッドは `list() -> list[Search]`、`add(id, name, url, max_pages=20) -> Search`、`set_enabled(id, enabled: bool) -> Search`。書き込みは tmp から rename し、変更ごとに `changes.jsonl` へ1行追記する
  - `run_query(db_path: Path, sql: str, max_rows: int = 500) -> dict` (`columns`、`rows`、`truncated`)
  - `describe(db_path: Path) -> str`
  - MCP ツールは `query`、`describe`、`list_searches`、`add_search`、`preview_search`、`disable_search`、`enable_search`。サーバーは公式 SDK の FastMCP で、streamable HTTP の `/mcp` に出す
  - preview の上限は1日 20 回。回数は `searches/preview-count.json` に数える
- テストの要点:
  - 2日分の合成 snapshots で events に new、gone、price_down が出る
  - 同じ room_key に掲載が2つあると、latest は安い方を代表にして listing_count が 2 になる
  - `run_query` に `CREATE TABLE`、`INSERT`、`COPY (select 1) TO 'x.csv'` を流すと失敗する (read_only 接続で `enable_external_access` を切る。read_parquet は VIEW 定義側にあるので、切る前に VIEW を参照できるか確認する。参照できない場合は、マウントの readOnly だけで COPY を防ぐ)
  - `add_search` は `sort=` 入りの URL、重複した id、パターン外の id を拒否する
- コミット `feat(mcp): add catalog views and mcp server`

### Task 11: イメージと CI (housing-watch)

- `Dockerfile` は cowrie-honeypot/analytics と同じ形にする。python:3.12-slim、uid 1000 / gid 100、`ENTRYPOINT ["housing-watch"]`。サブコマンドに `serve-mcp` と `init-catalog` を足す
- `.github/workflows/image.yml` も analytics-image.yml と同じ形。タグ `v*` で `ghcr.io/utibori-jp/housing-watch:vX.Y.Z`、main で `edge`
- 持ち主に確認してから `gh repo create utibori-jp/housing-watch --public`、push、`v0.1.0` タグを打つ。ghcr のパッケージを public にするのは持ち主が UI で行う
- コミット `ci(.github/workflows): build and push image`

### Task 12: homelab-services 側

- `manifests/housing/` (namespace、PVC housing-data: longhorn、RWX、2Gi)、`apps/housing.yaml`
- `charts/housing-pipeline/` に CronWorkflow `housing-scrape`。設計書の CronWorkflow 節どおり
- `charts/housing-mcp/` に Deployment (replicas 1、initContainer で init-catalog、`/data` を readOnly、`/data/searches` を subPath で書き込み可) と Service (port 8000)
- `charts/tailscale-ingresses/` に `housing-mcp` の Ingress と values
- `apps/housing-pipeline.yaml`、`apps/housing-mcp.yaml`、`apps/kustomization.yaml`、`apps/argo-workflows.yaml` の workflowNamespaces に `housing`
- `docs/housing-queries.md`。地名と予算は書かない
- 検証: 各 chart を `helm template` で描画でき、`kubectl kustomize apps` が通る
- 持ち主に確認してから push。コミットはファイル群ごとに分ける (`feat(apps/housing)`、`feat(charts/housing-pipeline)` など)

### Task 13: クラスタでの受け入れ

- Argo CD で housing、housing-pipeline、housing-mcp が Synced / Healthy
- `claude mcp add --transport http housing https://housing-mcp.tail078c12.ts.net/mcp`
- `add_search` で検索を1本登録し、`argo submit --from cronwf/housing-scrape -n housing` で手動実行が成功する。同日にもう一度流して行が増えない
- MCP 経由で `SELECT count(*) FROM latest` が返る。`CREATE` と `INSERT` は失敗する
- 翌朝の定時実行でパーティションができている。2日目以降に events に new / gone が出る
