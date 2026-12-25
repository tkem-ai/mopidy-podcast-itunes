# Code Review — Mopidy-Podcast-iTunes 4.0.1

**Date:** 2026-12-25
**Reviewed:** `develop` at `1e9b847` ("Prepare v4.0.1.", not yet tagged) plus this
review commit; `__version__` 4.0.1.

**CI status:** All default `tox` environments pass locally on CPython 3.13.12 (`py`:
42 passed, also on 3.14.4) with Mopidy 4.0.5, Mopidy-Podcast 4.0.0 and requests
2.34.2; not run locally on 3.15. GitHub Actions is green on 3.13, 3.14 and 3.15 for
`1e9b847`; not run yet for this review commit. `tox -e pyright` fails with 36 errors
(Code #2). **Coverage:** 94 % with branches; gaps in `library.py` (93 %: `refresh()`,
skipped chart items) and the `translator.query()` errors.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Low | `client.py` `charts` | If a chart has a single entry, `feed.entry` is an object instead of a list, so iterating over it raises `AttributeError`; `browse()` logs this and returns `[]`. `charts_limit = 1` therefore always yields empty charts. Seen on 2026-12-25 with `/US/rss/toppodcasts/limit=1/genre=26/json`. |
| 2 | Low | whole package, `tests/` | pyright `standard` reports 36 errors: Mopidy 4's typed models (`Uri`, `ReleaseDate`, `DurationMs`, `frozenset` artists, `tuple` search results) reject plain `str`, `int` and `list` arguments, `self.backend.client` is unknown on `backend.Backend`, and the `root_directory` property overrides a class attribute. Blocks adding `pyright` to the envlist. |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | `refresh()` and the charts path that skips items with missing keys (lines 81–86) are untested, as are charts with a single entry (Code #1). |
| 2 | Info | `translator.query()` is tested only for supported queries; the three `NotImplementedError` branches and `search()` returning `None` for them are not. |
| 3 | Info | The `config` fixture still carries the removed `charts` key; two `DeprecationWarning`s come from `mopidy.types` at import time, not from this package. |

## Changelog

| # | Priority | Finding |
|---|----------|---------|
| 1 | Info | The heading of the 4.0.0 release lacks the "v" prefix that all other releases have. |
