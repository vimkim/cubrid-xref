<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/hero-light.svg">
    <img src="./assets/readme/hero-light.svg" width="100%" alt="cubrid-xref: bidirectional lookup and caching CLI for CUBRID GitHub PRs and JIRA issues">
  </picture>
</p>

<p align="center"><strong>English</strong> · <a href="./README.ko.md">한국어</a></p>

`cubrid-xref` is a bidirectional cross-reference and caching CLI linking CUBRID GitHub PRs (`CUBRID/cubrid`, `CUBRID/cubrid-testcases-private-ex`, `CUBRID/cubrid-testcases-private`, `CUBRID/cubrid-testcases`) with CUBRID JIRA issues (`CBRD-*`, `LETS-*`, `APIS-*`, etc.).

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/how-it-works-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/how-it-works-light.svg">
    <img src="./assets/readme/how-it-works-light.svg" width="100%" alt="cubrid-xref workflow from target parsing and SQLite WAL cache lookup to parallel GitHub and JIRA queries, bundle cross-caching, output formatting, and error exit codes">
  </picture>
</p>

The CLI parses a PR URL, PR number, or JIRA key and checks the local SQLite WAL cache first unless `--refresh` or `--no-cache` is set. On a cache miss, it queries GitHub and JIRA in parallel to pair engine PRs with sibling `tc/pr-<N>` testcase PRs, cross-populates single-issue PR entries when resolving a JIRA issue, and suppresses cache writes whenever warnings occur. Output renders as human-readable text, `--json`, or `--plain` TSV, with explicit exit codes for misses, usage errors, retries, and auth failures.

## Quickstart

Requires Python 3.10+, [uv](https://docs.astral.sh/uv/), and optionally `just`.

```bash
just sync
cubrid-xref CBRD-28257
just --choose
```

`just sync` (alias `just install`) installs the CLI via `uv tool install --reinstall .` and installs the bundled `skills/cubrid-xref` agent skill. To install only the CLI from GitHub:

```bash
uv tool install git+https://github.com/vimkim/cubrid-xref
```

## Usage and caching

Auto-detect PR vs JIRA targets:

```bash
cubrid-xref https://github.com/CUBRID/cubrid/pull/8693
cubrid-xref 8693
cubrid-xref cubrid-testcases-private-ex#5098
cubrid-xref CBRD-28257
cubrid-xref https://jira.cubrid.org/browse/CBRD-28257
```

Explicit modes and follow-ups:

```bash
cubrid-xref pr 8693
cubrid-xref pr --repo CUBRID/cubrid-testcases 4400
cubrid-xref jira CBRD-26357 --follow-links
cubrid-xref jira 28257
```

Cache management and refresh:

```bash
cubrid-xref --refresh CBRD-28257     # force live fetch and update cache
cubrid-xref --cache-only CBRD-28257  # read cached entry offline (even if expired)
cubrid-xref --no-cache 8693          # bypass cache read and write
cubrid-xref cache status             # show cache file location, size, and counts
cubrid-xref cache clear --expired    # remove expired entries
cubrid-xref cache clear              # remove all cached entries
```

Lookup results persist in an XDG SQLite database (WAL mode):

- Default path: `${CUBRID_XREF_CACHE_DIR:-${XDG_CACHE_HOME:-$HOME/.cache}/cubrid-xref}/cache.sqlite3`
- Permissions: directory `0700`, database file `0600` (cached data may include private TC PR titles and URLs)
- Default TTL: **24 hours** (override with `--ttl HOURS` or `CUBRID_XREF_CACHE_TTL_HOURS`)
- Cross-population: JIRA lookups also cache individual single-issue PR entries from their bundles so later `cubrid-xref <PR>` calls hit the cache immediately.

## Flags and authentication

| Flag | Purpose |
|---|---|
| `--json` | Structured JSON (`{"ok": true, "schema_version": 1, "data": ...}` on stdout; errors on stderr) |
| `--plain` | Grep/awk-friendly tab-separated rows |
| `--no-color` | Disable ANSI colors |
| `-r`, `--refresh`, `-u`, `--update` | Force live fetch and update cache |
| `--cache-only`, `--offline` | Read from cache without network access |
| `--no-cache` | Bypass cache read and write |
| `--ttl HOURS` | Cache TTL in hours (default: `$CUBRID_XREF_CACHE_TTL_HOURS` or `24`) |
| `--cache-dir PATH` | Override cache directory |
| `--no-jira` | Skip JIRA API queries (GitHub only) |
| `--include-mentions` | Include PRs that only mention the issue in body/comments |
| `--follow-links` | Resolve PRs for linked and subtask JIRA issues |
| `--max-related N` | Limit related JIRA issues resolved with `--follow-links` (default: `10`) |
| `--repo OWNER/REPO` | Default repository for bare PR numbers (default: `CUBRID/cubrid`) |
| `--jira-server URL` | JIRA server base URL (default: `$CUBRID_JIRA_SERVER` or `https://jira.cubrid.org`) |
| `--timeout SECONDS` | HTTP timeout in seconds (default: `15`) |

Authentication:

- **GitHub**: `GH_TOKEN`, `GITHUB_TOKEN`, or `gh auth token`.
- **JIRA**: `CUBRID_JIRA_USER` + `CUBRID_JIRA_PASSWORD`, `~/.netrc` for the JIRA host, or anonymous GET fallback.

## Exit codes and agent skill

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Target not found, cache miss (`--cache-only`), or domain failure |
| `2` | Invalid CLI usage or target syntax |
| `75` | Temporary upstream or rate-limit failure (retry-safe) |
| `78` | Missing or invalid authentication or configuration |

`just install-skills` (called by `just sync`) copies `skills/cubrid-xref/SKILL.md` into `~/.agents/skills/cubrid-xref` and symlinks it into `~/.claude/skills`, `~/.codex/skills`, and `~/.gemini/config/skills`.

## Development and license

```bash
just check
just test
just install-editable
```

The README diagram source lives at `assets/readme/source/how-it-works.json` and renders to `assets/readme/how-it-works-light.svg` and `assets/readme/how-it-works-dark.svg` via Archify.

License: MIT (declared in `pyproject.toml`; no standalone `LICENSE` file is currently present in this repository).
