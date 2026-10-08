# Catalog Endpoints

The `expose` section of the main config adds read-only endpoints that list the configured databases, remotes, or both ("sources"), with their versions. Clients can use them to discover what the API serves. They are off unless `expose` is set.

```yaml
# api_dock_config/config.yaml
expose: true
```

```
GET /databases
[{"model": "birdnet", "version": "2.4"},
 {"model": "birdnet", "version": "3.0"},
 {"model": "owl", "version": "0.5"}]

GET /remotes
[{"model": "core", "version": "0.5.0"}]

GET /sources          # databases, then remotes
[{"model": "birdnet", "version": "2.4"}, ..., {"model": "core", "version": "0.5.0"}]
```

## What a listing contains

- One row per name and version. Versions are the version file names (or inline versions from `slugs` and `remotes/config.yaml`), sorted lowest first, so semver like `0.5.0` is kept as written. `latest` is not listed.
- Unversioned remotes and databases get one row with `"version": null` (or just the name in string form).
- `/sources` lists databases first, then remotes. Within each, names follow the order of the main config, and versions are sorted as strings.
- Remote names are the `name` from each remote file, the same names used in URLs.
- Listings are built on each request, so new version files appear without a restart. Which endpoints exist is decided at startup.

## Turning endpoints on

| `expose` value | Result |
|---|---|
| missing, `false` | No endpoints |
| `true` | `/databases`, `/remotes` and `/sources`, dict rows |
| a mapping | Only the kinds it names (`databases`, `remotes`, `sources`). An empty mapping, or one with only `dict`, adds nothing |
| anything else | No endpoints, plus a startup warning |

```yaml
expose:
  dict: false        # "model/version" strings instead of {model, version} dicts
  databases: true    # adds /databases
  remotes: true      # adds /remotes
  # sources not named, so /sources is not added
```

```
GET /databases
["birdnet/2.4", "birdnet/3.0", "owl/0.5"]
```

`dict` (default `true`) sets the row format for every endpoint. In string form an unversioned source is just its name, e.g. `"places"`.

## Forms of each entry

Each of `databases`, `remotes` and `sources` accepts:

| Form | Example | Meaning |
|---|---|---|
| `true` | `databases: true` | Endpoint at its default route (`/databases`), listing everything |
| `false` | `databases: false` | No endpoint |
| string | `remotes: list/remotes` | Endpoint at a custom route, listing everything |
| list | `databases: [birdnet, owl]` | Default route, listing only these names (an include filter) |
| mapping | see below | Route, filter and format set separately |

```yaml
expose:
  sources:
    route: list/sources          # default: the kind's name
    include: [birdnet, core]     # true (default) | false | list of names
    dict: true                   # overrides the top-level `dict` for this endpoint
```

`include: false` keeps the endpoint but it always returns `[]`. A leading `/` in a route is ignored; an empty route skips the endpoint with a warning.

## Include filters and versions

An `include` list holds names, or single-key mappings that limit a name to some versions:

```yaml
expose:
  databases:
    - birdnet                    # every version of birdnet
    - owl:
        versions: [4.0, "5.0"]   # only these versions of owl
```

- Version values match tolerantly: `4`, `4.0` and `"4.0"` all match a version named `4.0`. Non-numeric versions must match exactly.
- A mapping without a `versions` list includes every version of that name.
- An unversioned source is left out if you give it a `versions` list.
- For `sources`, the list can name both databases and remotes.

## Routes and trailing slashes

- Each listing is served both with and without a trailing slash (`/sources` and `/sources/`), under FastAPI and Flask.
- Custom routes can have several segments (`list/databases`). They take precedence over the `/<remote>/<path>` proxy.
- Listing routes are added to the `endpoints` list returned by `GET /`:

```json
{"name": "my-api", ..., "endpoints": ["/", "/databases", "/remotes", "/sources"], ...}
```

## Startup warnings

API Dock checks the `expose` section when it starts and reports problems as Python warnings. It still starts. You'll get a warning when:

- `expose` has a key other than `dict`, `databases`, `remotes`, `sources` (the key is ignored)
- `expose` is not a boolean or mapping (nothing is exposed)
- an entry has a value of the wrong type, or an empty route (that entry is skipped)
- a listing route's first segment is the name of a configured remote or database (for example `route: birdnet/list`), so the listing shadows that proxy
- two listings use the same route
- an `include` list names a remote or database that isn't configured

## Related

- [Versioning](Versioning): where versions come from.
- [Configuration](Configuration): the rest of the main config.
