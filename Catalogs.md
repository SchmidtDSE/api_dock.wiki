A catalog is a local copy of an SQL query result. API Dock runs the query itself, at startup and then on a schedule or on demand, and keeps the rows in a parquet file on the server's disk. Each row names one file in its `uri` column. A **file-from table** reads the files whose rows match the request.

Use a catalog when the files a request reads are listed in an index, and the index is too large for a [lookup](Lookups). For example, an index of detection files with one row per model and recording, where a request asks for some recordings:

```yaml
# api_dock_config/databases/config.yaml
catalogs:
  recording_files:
    sql: SELECT model, recording_id, uri FROM [[file_index]]
    columns: [model, recording_id]      # the columns a file-from table can match on
    key: [model, recording_id]          # optional: no two rows have the same values
    allow: ["s3://my-bucket/runs/"]     # every uri must start with one of these
    refresh: 1d

database:
  file_index: {uri: s3://my-bucket/index/files.parquet}
  detections:
    file_from: recording_files
    values: {model: m1}                 # a row must have this value
    params: {recording_id: recording}   # a row must have one of the request's values
```

```yaml
# api_dock_config/databases/detections.yaml
routes:
  - route: detections/
    sql: SELECT [[detections]].* FROM [[detections]]
    query_params:
      - recording: {required: true}
```

`GET /detections/detections/?recording=a&recording=b` reads the files of the rows where `model` is `m1` and `recording_id` is `a` or `b`. The catalog is read from the server's disk, so finding the files takes a few milliseconds even for millions of rows.

The [catalog endpoints](Catalog-Endpoints) (`/databases`, `/remotes`) are a different thing: they list what API Dock serves.

## Defining catalogs

Catalogs go under `catalogs:` in `databases/config.yaml` (in `remotes/config.yaml` they are ignored, with a warning). Names are letters, digits and underscores. A catalog can't have the same name as a lookup, and two catalog names can't differ only in case.

| Key | Meaning |
|---|---|
| `sql` | The query (required). `[[table]]` references work as in routes; `{{variables}}` aren't allowed |
| `columns` | The columns a file-from table can match on (required). Only these and `uri` are stored |
| `key` | Columns whose values must be unique, from `columns` (optional, recommended) |
| `allow` | Prefixes that every `uri` must start with (required; see [Safety](#safety)) |
| `refresh` | How often to re-run: `30s`, `15m`, `12h`, `7d`, `2w` or a number of seconds. Omit it, or set `false`, to run only at startup (and on demand) |
| `required` | `true`: the catalog loads before the server starts, and a failure stops startup (default `false`) |
| `description` | Notes; not used by API Dock |

The query must return `uri` and every column in `columns`. It can return other columns; they aren't stored. Catalogs read only `sql` sources: `url` and `remote` aren't allowed.

The query runs on DuckDB and can read any table the shared config defines, as a [lookup's SQL](Lookups#defining-lookups) can. It can't read a file-from table.

**Every stored column is text.** A column of another type (a number, a date, a UUID, a list) fails the refresh with a message that asks you to `CAST` it in the query:

```sql
SELECT CAST(site_id AS VARCHAR) AS site_id, uri FROM [[file_index]]
```

### Where the files go

Each server process makes its own directory for its catalog files, in the system temp directory by default. To choose the parent directory:

```yaml
# api_dock_config/config.yaml
settings:
  catalogs:
    directory: /var/lib/api_dock
```

Choose a directory on disk, not a memory file system (tmpfs). A refresh needs room for a second copy of a catalog while it runs. The directory is deleted when the process ends.

## File-from tables

A file-from table is a table definition with `file_from:`, in the same places as other tables: a version file's `tables:`, a schema, or the shared `database` mapping.

| Key | Meaning |
|---|---|
| `file_from` | The catalog that names the files |
| `values` | Catalog column -> fixed text a row must have |
| `params` | Catalog column -> the request param whose values a row must have |
| `max_files` | The most files one request can read (default 50). Only on a table with `params` |

Other keys, such as `region` and `public`, are storage settings for the files, as on a [file table](SQL-Database-Support). A file-from table can't also have `uri`, `path` or `table`.

A row matches when every condition holds: each `values` column equals its text, and each `params` column equals one of the request's values for its param. The table reads the files of every matching row, as one `read_parquet([...])`. **The files must be parquet.**

### Where request values come from

A param in `params` gets its values from:
- **a path variable**: `route: sites/{{site}}/detections` gives one value. A query param with the same name can't replace it.
- **a declared query param**: `?site=a&site=b` gives two values. The route must list it under `query_params`, and it can't have a `default`. A default would read files the request didn't ask for; use `values:` for a fixed value.
- **`self.name`, `self.version` or `self.schema`**: the database's name, version or schema. `self.version` needs a versioned database, and `self.schema` needs a database with a `schema`.

```yaml
tables:
  readings:
    file_from: site_files
    params: {site_id: site, release: self.version}
```

A value in `values` is text, so quote numbers: `values: {year: "2024"}`.

### Startup checks

These stop startup, with a message that names the route and the table:
- The catalog doesn't exist, or the table also has `uri`, `path` or `table`.
- A `values` or `params` column isn't one of the catalog's `columns`, or a column is in both.
- The table has no condition at all.
- The catalog has a `key`, and the table doesn't match on every `key` column. Matching the whole key means the table reads at most one file per set of values.
- The route doesn't supply a param, or the param has a `default`.
- `max_files` isn't a positive integer, or is set on a table with only `values`.

### Responses

| Status | When |
|---|---|
| 400 | A param has no value, or has more than `max_files` values, or more than `max_files` files match |
| 404 | No row matches |
| 500 | Two different files match the same values. The catalog has no `key`, and the table leaves out a column it should match on. The server logs the catalog, the table and the files |
| 503 | The catalog hasn't loaded yet. Only routes that read it get 503 |

### Limits

- A file-from table can't be part of a union (`[[*.table]]`).
- Catalog and lookup SQL can't read a file-from table.
- `api-dock describe` doesn't load catalogs. It shows a file-from table as `<files from site_files where model=m1, recording_id=<recording>>`.

## Safety

Catalog rows come from outside the config, so every row is checked when the catalog refreshes, not on each request:
- Each stored value is visible text with no spaces (no whitespace, control or zero-width characters).
- Each `uri` starts with one of the catalog's `allow` prefixes, at a boundary, as for [lookups](Lookups#safety).
- Each `uri` has no quotes, backslashes, control characters or `..` segment.
- Each `uri` names one file: no glob characters (`*`, `?`, `[`, `{`), and it ends in `.parquet`.
- With a `key`, no two rows have the same key values.

One bad row fails the whole refresh, and the error names the catalog and the row. Request values are never written into SQL: they are compared to the stored values as bound parameters.

## When catalogs refresh

- **At startup.** A `required` catalog loads before the server starts. The other catalogs load in the background right after startup. The FastAPI server starts them in its lifespan, Flask on the first request, and a `RouteMapper` you create yourself after `await mapper.start()`.
- **On refresh.** Catalogs with `refresh` re-run when due. Catalogs have their own timer and thread, so a slow catalog never delays a lookup.
- **If one never loads,** it is retried every 5 minutes (or on its `refresh`, if that is shorter).
- **On demand.** Use the [refresh endpoint](Lookups#refresh-endpoint) or the CLI, and name the catalog.

A refresh writes a new file, checks every row, and then makes it the current file in one step. A refresh that fails deletes its new file, and the catalog keeps its current rows. A request that is running keeps reading the rows it started with. Only one catalog refresh runs at a time.

While the query runs, a refresh holds one of the `settings.duckdb.max_concurrent_queries` slots.

## Refresh endpoint and CLI

Catalogs use the [lookup refresh endpoint](Lookups#refresh-endpoint) (`settings.lookups.refresh_route`).

| Request | Result |
|---|---|
| `GET /admin/lookups` | The status of each lookup, and a `catalogs` list: `name`, `source`, `columns`, `key`, `rows` (count), `fetched_at`, `attempted_at`, `next_refresh` (Unix epoch seconds) and the last `error` |
| `POST /admin/lookups` | Refreshes every lookup, **but no catalog** |
| `POST /admin/lookups?name=recording_files` | Refreshes the named lookups and catalogs. Returns `refreshed`, `failed` and the new status |

```bash
api-dock lookups --url http://localhost:8000/admin/lookups                                     # status
api-dock lookups --url http://localhost:8000/admin/lookups --refresh --name recording_files    # refresh a catalog
```

A local `api-dock lookups` run (without `--url`) doesn't run catalogs.

## Python

```python
mapper = RouteMapper("api_dock_config/config.yaml")   # loads the required catalogs
await mapper.start()                                   # loads the others, then refreshes on schedule
report = mapper.refresh_catalogs(["recording_files"])  # blocking; returns the report
mapper.catalogs.status()                               # the catalogs list from the endpoint
await mapper.aclose()                                  # waits for a running refresh, then deletes the files

RouteMapper("api_dock_config/config.yaml", open_catalogs=False)   # no catalog files, no loading
```

See [Python API and Deployment](Python-API-and-Deployment) for using `RouteMapper` in your own app.

## Deployment

- **Several worker processes:** each process loads its own copy of every catalog, in its own directory, and refreshes it on its own timer. Disk use and source queries grow with the number of workers.
- **Startup time:** a `required` catalog delays startup by its whole load. As a guide, 1,000,000 rows took 3 s and made a 9 MiB file on a laptop. Time it on your host.
- **Shutdown** waits for a catalog refresh that is running.