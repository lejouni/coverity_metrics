# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-02

### Changed
- **Major performance improvement for large (multi-hundred-GB to multi-TB) Coverity databases: the Active/Fixed anchoring join no longer re-scans the entire `snapshot` table on every query.** Every Active/Fixed-aware metric in `CoverityMetrics` (60+ call sites, all sharing the `_ACTIVE_JOIN_SQL` constant) embedded its `sn_latest` lookup as an inline `SELECT stream_id, MAX(id) ... FROM snapshot GROUP BY stream_id` subquery with no project filter. Because that subquery covers every stream in the entire instance regardless of which project is being queried, Postgres recomputed a full aggregate over the whole `snapshot` table on every single one of those 60+ queries — repeated for every project in a multi-project `coverity-export` or `coverity-dashboard` run. On an instance with hundreds of projects that's thousands of redundant full-table scans, and was the dominant cost behind multi-hour exports against very large databases. `_ACTIVE_JOIN_SQL` is now a cached property: it fetches the stream_id → latest non-deleted snapshot id mapping exactly once per DB connection (cached by host/port/database/user, shared across all `CoverityMetrics` instances/workers in the process, same pattern as the existing LDS-freshness cache) and inlines it as a literal `VALUES` list at the exact same textual position the subquery used to occupy. No call site, SQL shape, or bind-parameter order changed, and the Active/Fixed/Dismissed CASE logic is untouched — counts are identical to before, only the redundant recomputation is gone.
- **`get_database_statistics()` no longer runs exact `COUNT(*)` over `stream_defect`, `snapshot`, `stream_file`, and `stream_function`.** These tables can hold hundreds of millions of rows on a multi-TB database, and an exact count forces a full sequential/index scan that can itself take minutes. Those four fields are now `pg_class.reltuples` estimates — refreshed by Postgres on ANALYZE/VACUUM, typically within a percent or two of the true count, and effectively an instant catalog lookup. `total_users` and `total_projects` are unchanged (exact `COUNT(*)`): those tables are small regardless of overall DB size and need the `deleted = false` filter, which `reltuples` can't express. The dashboard's "Total Snapshots" card (single-instance and aggregated views) is now labeled "Total Snapshots (est.)" to reflect this.
- **Dropped `plotly` as a declared dependency — it was never imported anywhere in `coverity_metrics/` and was being force-bundled into every standalone binary for nothing.** All dashboard charting is done via the `Plotly.js` CDN `<script>` tag, client-side in the browser (the same pattern already documented for the 1.0.x removal of `matplotlib`/`seaborn`/`openpyxl`); the Python `plotly` package itself has zero call sites in this repo. It was still declared in `requirements.txt` / `pyproject.toml` and force-included via `hiddenimports += collect_submodules('plotly')` in `packaging/coverity-metrics.spec`, so every release shipped the entire package (and whatever BDBA findings come with it) inside the binary for no reason. Removed from both dependency manifests and the spec's `hiddenimports`; comments referencing `plotly` in the spec's `excludes` rationale updated accordingly.
- **Bumped dependency floors to the latest published release:** `pg8000` `>=1.31.5` → `>=1.31.7`, `pandas` `>=3.0.5` → `>=3.1.2` (no change to the `>=3.11` Python floor — `pandas` 3.1.2 still requires Python `>=3.11`), `python-dateutil` `>=2.9.0.post0` → `>=4.0.0` (dateutil 4.0 drops the `six` dependency and Python <3.11 support; not imported directly in this repo, only used transitively by `pandas`, which declares `python-dateutil>=2.9.0` with no upper cap), `tqdm` `>=4.70.0` → `>=4.70.1`. `jinja2>=3.1.6` was already current.

### Added
- `USAGE_GUIDE.md`'s "Slow queries" troubleshooting section now also recommends a partial index, `CREATE INDEX ON snapshot(stream_id, id) WHERE NOT deleted`, for users who own their Coverity Connect read replica — it lets Postgres answer the "latest snapshot per stream" lookup above via an index scan instead of a sequential scan.
- **Dashboard tables no longer render unreadably long pages for projects/instances with hundreds or thousands of streams.** Metrics like "Codebase Metrics by Stream" and "Defect Density" have no row limit by design (they're meant to show every stream), but the HTML template previously rendered every row straight into the page with no way to navigate it — a project with 1,000+ streams produced a dashboard page tens of thousands of pixels tall. Any `table.data-table` / `table.leaderboard-table` whose body has more than `--table-row-cap` rows (new flag, default 50) now automatically gets a toolbar above it with a live text filter (matches any column, e.g. type part of a stream name) and a "Show all N" / "Show first N" toggle, plus a row-count label. All rows stay in the HTML (nothing is removed from the page or the export, and existing column sorting still works against the full row set) — this only controls what's visible by default. Pass `--table-row-cap 0` to disable capping entirely, or a different number to tune the threshold. No Python/SQL changes to the metrics themselves; the cap is wired through `generate_html_dashboard(..., table_row_cap=...)` and rendered into `dashboard.html` as `ROW_CAP_THRESHOLD`.

### Fixed
- **`build-binaries.yml`'s "Build newer zlib for bundling (Linux only)" step started failing with `curl: (22) The requested URL returned error: 404` on both Linux matrix legs.** The step downloads a pinned zlib release straight from `https://zlib.net/zlib-${ZLIB_VER}.tar.gz` (`ZLIB_VER: "1.3.2"`), but zlib.net only serves the tarball for the *current* release at that top-level URL — zlib 1.4 (released 2026-11-04, with several CVE and buffer-overflow fixes over 1.3.2) replaced 1.3.2 there, so the pinned 1.3.2 URL started 404ing. Bumped `ZLIB_VER` to `"1.4"` (same `./configure && make && make install` flow, soname stays `libz.so.1` so no ABI concerns) and updated the matching comments in `build-binaries.yml` and `packaging/README.md` that mentioned "zlib 1.3.2".

## [1.1.12] - 2026-10-23

### Added
- Added `fetch_all` parameter to metrics methods for retrieving all data instead of just top N results
- Enhanced CLI parameter documentation in README

### Changed
- Updated Python library usage examples in README

### Fixed
- Bug fixes and improvements

## [1.1.11] - 2026-10-23

### Added
- Added `fetch_all` parameter to metrics methods for retrieving all data instead of just top N results
- Enhanced CLI parameter documentation in README

### Changed
- Updated Python library usage examples in README

### Fixed
- Bug fixes and improvements

## [Unreleased]

### Fixed
- **CWE Top 25 tab: "Total Defects" summary didn't match the defect count in the table beneath it (e.g. a weakness showing 38 total defects but only 3 rows in its breakdown table).** `CoverityMetrics.get_cwe_top25_metrics()` counted `COUNT(DISTINCT sd.id)` — one row per `stream_defect` occurrence — while `get_cwe_top25_details()` (which powers the per-weakness breakdown table) deduplicates to one row per `sd.merged_defect_id`. A defect present on multiple streams within the same project inflated the header total without adding rows to the table. Changed the summary query to `COUNT(DISTINCT sd.merged_defect_id)` with `sd.merged_defect_id IS NOT NULL`, matching the pattern already used by the OWASP Top 10 2025 metrics (`get_owasp_top10_metrics()`). Both numbers now count the same unique defects.
- **CWE Top 25 totals could still over-count after the fix above when a defect's severity varies across streams.** `get_cwe_top25_metrics()` grouped `COUNT(DISTINCT sd.merged_defect_id)` by `(cwe, severity)` and summed the groups into `total_defects`; a merged defect recorded with more than one severity value across its occurrences was still counted once per severity bucket. Rewrote the query around a `defect_severity` CTE that first dedupes to exactly one row per `(cwe, merged_defect_id)` — picking a severity the same way `get_cwe_top25_details()` does (`DISTINCT ON ... ORDER BY de.name DESC`) — then aggregates from that deduped set, so `total_defects` is always exactly the number of distinct defects, matching the details table 1:1.
- **CWE Top 25 table: clicking a column header to sort silently did nothing.** The table's hidden, expandable defect-detail rows (`<tr data-detail-row>`, one `colspan="9"` cell) sit directly inside `<tbody>` next to the normal data rows. The shared `sortTable()` helper indexed every `<tr>` in the body by `cells[columnIndex]`, which threw for any column past index 0 on a detail row (it has no cell there) and aborted the sort. `sortTable()` and `detectColumnType()` now exclude `[data-detail-row]` rows from the sort/type-detection set and re-attach each detail row immediately after its owner row once sorting finishes, so expand/collapse keeps working regardless of sort order.
- **Release workflow: `Stage release files` step failed with `cp: cannot stat 'artifacts/coverity-metrics-linux-v*/coverity-metrics': No such file or directory`, aborting the GitHub Release step of `build-binaries.yml`.** The preflight `build` job only ever runs via `workflow_dispatch` on a branch (`release.ps1` dispatches `gh workflow run build-binaries.yml --ref $Branch`), so `GITHUB_REF_TYPE` is never `"tag"` inside that job — the `Determine artifact name` step's tag/short-SHA branch always fell through to the short-SHA name, e.g. `coverity-metrics-linux-abc1234` instead of `coverity-metrics-linux-v1.1.11`. The release job's Linux globs (`coverity-metrics-linux-v*`, `coverity-metrics-linux-glibc2.35-v*`) are anchored on the `-v` tag prefix to disambiguate the two Linux variants, so they never matched; the looser Windows glob (`coverity-metrics-windows-*`) happened to match anyway, masking the bug for that OS. Fixed by dropping the version/SHA suffix from the intermediate artifact names entirely (`coverity-metrics-${artifact_os}`, e.g. `coverity-metrics-linux`) — each matrix leg's `artifact_os` is already unique within a run, so no suffix was needed — and updating `Stage release files` to copy from the fixed, deterministic directory names.

## [1.1.10] - 2026-09-07

### Added
- **`INSTALL.md` now documents a plain `python -m venv` install recipe alongside `pipx`.** The previous "Installing without admin or root rights" section covered `pip install --user` and `pipx`, but had no explicit walkthrough for users who prefer managing their own virtual environment (e.g. one venv per project, or wanting to see exactly what pipx does under the hood). New subsection between "From PyPI" and "Installing without admin or root rights" gives copy-paste-ready snippets for Linux/macOS bash/zsh, Windows PowerShell, and Windows cmd.exe — venv creation, activation, install, CLI verification, deactivate — plus the standard pins/notes (Python 3.10+ required, delete `.venv/` to wipe the install, `pip install coverity-metrics==X.Y.Z` for a specific version). Points at `pipx` for readers who want the same isolation without hand-managing venvs.
- **`INSTALL.md` now covers air-gapped install (no internet on the target host).** Motivated by the removal of the `coverity-metrics-linux-glibc2.28-<version>` binary this release — RHEL/Rocky/Alma 8/9 users can no longer grab a self-contained binary, so they need a doc-supported way to `pip install` without PyPI access. New "Air-gapped install" section in [INSTALL.md](INSTALL.md) walks through the standard three-step wheelhouse workflow: (1) on an internet-connected machine, `pip download --dest wheelhouse --only-binary=:all: coverity-metrics pip setuptools wheel`, optionally pinned to the target's platform / Python via `--platform / --python-version / --abi` (table of common tags: `manylinux2014_x86_64`, `manylinux_2_28_x86_64`, `win_amd64`, `macosx_11_0_arm64`, `macosx_10_9_x86_64`); (2) `tar czf` (or `Compress-Archive` on Windows) and transfer; (3) on the target, `pip install --no-index --find-links wheelhouse coverity-metrics` inside a venv. Includes a troubleshooting block for the three common failure modes (missing platform-specific wheel during download, wheelhouse ABI mismatch during install, sdist accidentally slipping in when `--only-binary=:all:` is dropped) and notes on `pipx` compatibility + upgrade / storage-footprint expectations. No workflow / CI change: the recipe uses stock `pip` and standard PyPI, so `pip install coverity-metrics` on Python 3.11+ is the single supported install surface.

### Changed
- **Release flow now refuses to tag, publish to PyPI, or attach anything to the GitHub Release page until every binary build succeeds — and the tag-triggered path no longer rebuilds the binaries.** Three coordinated changes:
  - **Workflow-side gate** (`.github/workflows/build-binaries.yml`): the `build` job now runs *only* on `workflow_dispatch` (via `if: github.event_name == 'workflow_dispatch'`), so pushing a tag doesn't kick off a duplicate matrix build. A new `find-preflight-run` job runs on tag push, calls `gh run list --workflow=build-binaries.yml --status=success --json databaseId,headSha` to locate the preflight run that produced artifacts for the tag's commit, and hands its `run_id` to the `release` job. `release` now uses `actions/download-artifact@v5` with `run-id:` + `github-token:` for a cross-run download instead of re-building everything. `publish-pypi` still runs but only builds the sdist/wheel (fast) — it no longer needs the matrix `build`. Net effect: tag push time drops from ~15 min (build + publish + release) to ~2 min (find + publish + release). If someone pushes a tag against a commit that never had a green preflight, `find-preflight-run` fails loudly with a message pointing at `release.ps1`. Added `permissions: actions: read` at workflow scope so the `gh run list` + cross-run download have the token scopes they need (`contents: write` was already there for GitHub Release attachment).
  - **Client-side gate** (`release.ps1`): after pushing the version-bump commit and before creating the tag, the script triggers a `workflow_dispatch` of `build-binaries.yml` on the just-pushed SHA and waits (`gh run watch --exit-status`) for every build job to finish green. Only then are `git tag` and `git push $Remote $tag` allowed to run. If preflight fails, the script aborts with a clear error, nothing is tagged, and PyPI / GitHub Release stay untouched. A `-SkipPreflightCI` switch falls back to the legacy "tag and hope" flow for exceptional cases; `-DryRun` narrates the preflight without dispatching.
  - **Half-release protection**: even if a tag is pushed by hand (skipping `release.ps1` entirely), `find-preflight-run` still refuses to hand a run-id to `publish-pypi` / `release` unless a green preflight run exists for that exact commit SHA. There is no code path where PyPI publishes without matching binaries.
  - Requires the [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated (`gh auth login`) — the script emits an actionable error if `gh` isn't on PATH.

### Removed
- **The `coverity-metrics-linux-glibc2.28-<version>` binary is gone.** The `build-manylinux` container job that produced it (`quay.io/pypa/manylinux_2_28_x86_64`) is removed from `.github/workflows/build-binaries.yml`, `publish-pypi.needs` drops back to `[build]`, `release.needs` drops back to `[build, publish-pypi]`, and the third `cp artifacts/coverity-metrics-linux-glibc2.28-v*/…` staging line is deleted. The 1.1.8/1.1.9/1.1.10 attempts to ship this variant collectively hit five distinct failures inside that job (`ldd | head` SIGPIPE, `Can't locate IPC/Cmd.pm`, `Can't locate Time/Piece.pm`, `LD_LIBRARY_PATH` failing to override the `libssl.so.1.1` SONAME `_ssl.so` was linked against, and finally the OpenSSL assertion still tripping after the fresh source-build was dropped) — see the 1.1.8 / 1.1.9 changelog entries and the removed CI logs for the trail. Root cause is structural, not fixable in-workflow: manylinux_2_28's pre-built CPython 3.14 is linked against `libssl.so.1.1` from AlmaLinux 8's system OpenSSL 1.1.1k, and no combination of `LD_LIBRARY_PATH`, `perl-core`, or venv-based bootstrap can retarget an already-compiled `_ssl.so` at a different SONAME. Shipping the binary anyway would have baked EOL OpenSSL 1.1.1k into every RHEL/Rocky/Alma 8 install and lit up BDBA every scan. **Users on glibc 2.28 – 2.34 (RHEL/Rocky/Alma 8+9, Amazon Linux 2023, older enterprise hosts) now install via `pip install coverity-metrics` from PyPI** — the wheel works on any Python 3.10+ regardless of host glibc. `INSTALL.md` and `packaging/README.md` were updated to document the `pip install` fallback in the coverage table, and the new "Into a Python virtual environment" section in `INSTALL.md` gives the exact recipe. The two remaining standalone Linux binaries (`coverity-metrics-linux-<version>` on glibc ≥ 2.38 and `coverity-metrics-linux-glibc2.35-<version>` on glibc ≥ 2.35) still ship with source-built OpenSSL 3.5.7 + zlib 1.3.2, unchanged. If the CPython 3.14 baseline in manylinux_2_28 ever moves to `libssl.so.3`, the third variant can come back with the existing job template.


## [1.1.9] - 2026-09-07

### Fixed
- **1.1.8 release shipped without the `coverity-metrics-linux-glibc2.28-<version>` binary because the new `build-manylinux` job died at the diagnostic step with `exit code 141`.**
  - Root cause: the `build-manylinux` job runs under GitHub Actions' default bash flags (`bash --noprofile --norc -e -o pipefail {0}`). Its diagnostic step contained `ldd --version | head -n1`, which on AlmaLinux 8's `ldd` emits more than one pipe-buffer's worth of text. When `head` exits after the first line, `ldd`'s next `write()` gets SIGPIPE and — because `pipefail` is on — the whole pipeline is reported as exit 141 (128 + SIGPIPE 13), failing the step. The same code passes on the Ubuntu 22.04 / 26.04 matrix jobs only by coincidence: Ubuntu's shorter `ldd --version` output fits in the pipe buffer before `head` closes, so no SIGPIPE ever fires. As a result, the `release` job's `needs: [build, build-manylinux, publish-pypi]` never fired for v1.1.8, and none of the three Linux binaries were attached to the 1.1.8 release page. `publish-pypi` is independent of `build-manylinux`, so the PyPI wheel for 1.1.8 published normally and the tag was left intact — the missing artefacts are what motivated cutting 1.1.9.
  - Fix: override the diagnostic step's shell to `bash -e {0}` (drops `-o pipefail`) so a SIGPIPE inside an informational pipeline no longer fails the step. The other `ldd "$(python -c '…')"` invocations already carried `|| true`; they're now purely defensive rather than load-bearing.
  - Also switched the Enable-Python step to create a venv at `$HOME/venv` and prepend `$HOME/venv/bin` to `$GITHUB_PATH` before the `pip install .[build]` step. `/opt/python/cp314-cp314/lib/python3.14/site-packages/` is root-writable inside the manylinux image and GitHub Actions runs the container as root, so the previous "install straight into the interpreter's site-packages" path *should* have worked — but writing to `/opt` under container root is fragile enough on locked-down runners that a self-owned venv is the right default. The venv references the same `/opt/python/cp314-cp314/` interpreter, so the glibc 2.28 floor is preserved and `packaging/build_binary.sh` still picks up the manylinux CPython via `PYTHON=python`.
  - Net effect for users: 1.1.9 is the first release with all three Linux binaries actually published — `coverity-metrics-linux-<version>` (glibc 2.38), `coverity-metrics-linux-glibc2.35-<version>` (glibc 2.35), and `coverity-metrics-linux-glibc2.28-<version>` (glibc 2.28) — even though the third variant was designed in 1.1.8. No source, CLI, config, or dependency changes; the `pip install coverity-metrics` install path is unaffected.

## [1.1.8] - 2026-09-07

### Added
- **Third Linux binary for glibc 2.28 hosts (`coverity-metrics-linux-glibc2.28-<version>`).**
  - Trigger: on RHEL/Rocky/Alma 8 (glibc 2.28), RHEL/Rocky/Alma 9 (2.34), Amazon Linux 2023 (2.34), and other enterprise hosts pinned below glibc 2.35, both binaries added in 1.1.7 — `coverity-metrics-linux-<version>` (glibc 2.38 floor) and `coverity-metrics-linux-glibc2.35-<version>` (glibc 2.35 floor) — abort at launch with the same `[PYI-...:ERROR] Failed to load Python shared library '.../libpython3.14.so.1.0': /lib64/libm.so.6: version 'GLIBC_2.XX' not found` pattern. glibc 2.28 is the manylinux_2_28 baseline and the lowest floor still reachable with a stock CPython 3.14 that ships in the manylinux images.
  - Fix: added a dedicated `build-manylinux` job to `.github/workflows/build-binaries.yml` that runs inside the `quay.io/pypa/manylinux_2_28_x86_64` container (AlmaLinux 8 userland, glibc 2.28) and publishes a new release artifact `coverity-metrics-linux-glibc2.28-<version>`. The job uses the container's pre-built CPython 3.14 at `/opt/python/cp314-cp314/bin/` (NOT `actions/setup-python`, which would install a Python compiled against a newer glibc and defeat the whole point). OpenSSL 3.5.7 and zlib 1.3.2 are still built from source and prepended to `LD_LIBRARY_PATH` the same way the Ubuntu jobs do, so BDBA findings track the modern binary. `packaging/build_binary.sh` is invoked with `PYTHON=python` because `/opt/python/cp314-cp314/bin/` ships `python` / `python3.14` but not `python3`.
  - Release-page staging updated to `cp artifacts/coverity-metrics-linux-glibc2.28-v*/coverity-metrics release/coverity-metrics-linux-glibc2.28-${GITHUB_REF_NAME}` alongside the existing glob-anchored copies for the 2.38 and 2.35 artifacts. The three globs (`linux-v*`, `linux-glibc2.35-v*`, `linux-glibc2.28-v*`) are mutually exclusive so nothing collides in the release folder. The `release` job now lists `build-manylinux` in `needs:` so a container-build regression fails the whole release rather than silently missing an asset.
  - Documentation updated in [INSTALL.md](INSTALL.md) — the "Which Linux binary?" callout is now a four-row coverage table with the exact `ldd --version` boundaries and an example `GLIBC_2.XX not found` line pointing readers at the next-older variant — and in [packaging/README.md](packaging/README.md) — the download list, "Notes" block, and the "Neither variant runs on RHEL/Rocky 9 …" caveat all reflect the third artifact.
  - RHEL 7 (glibc 2.17) and older remain uncovered by any standalone binary — a manylinux2014 (glibc 2.17) build would need a separately pre-built CPython 3.14 outside the standard manylinux images, so those users still need `pip install coverity-metrics` from PyPI.

## [1.1.7] - 2026-09-07

### Fixed
- **Relative links in `README.md` did not resolve on the PyPI project page.**
  - Root cause: `pyproject.toml` declares `readme = "README.md"`, so the README ships verbatim as the PyPI long description. Relative markdown links such as `[CHANGELOG.md](CHANGELOG.md)` or `[MULTI_ZIP_GUIDE.md](MULTI_ZIP_GUIDE.md)` are resolved by PyPI relative to its own project page, not to the GitHub repo, so every one of them 404'd for anyone reading the package page on <https://pypi.org/project/coverity-metrics/>. GitHub itself was unaffected because it resolves the same relative paths within the repo.
  - Fix: rewrite every relative markdown link in `README.md` to an absolute `https://github.com/lejouni/coverity_metrics/blob/main/<path>` (or `/tree/main/<path>` for directory links). In-page anchors (`#quick-start`, `#trend-comparison-coverity-delta`, …) are preserved unchanged — they already work on PyPI because they anchor within the same rendered page. 28 links updated; the surrounding prose is untouched.
  - GitHub still resolves the absolute URLs (they point back at itself), so nothing regresses for readers on the repo page or in local IDE previews.

### Added
- **Second Linux binary for older glibc hosts (`coverity-metrics-linux-glibc2.35-<version>`).**
  - Trigger: on hosts running RHEL/Rocky/Alma 9-era or Ubuntu 22.04-era userland, the primary `coverity-metrics-linux-<version>` binary (built on Ubuntu 26.04) aborts at launch with `[PYI-...:ERROR] Failed to load Python shared library '.../libpython3.14.so.1.0': /lib64/libm.so.6: version 'GLIBC_2.38' not found`. That's PyInstaller loading the bundled CPython 3.14 shared object, which was linked against the Ubuntu 26.04 runner's glibc 2.38. Any host below 2.38 (Ubuntu 22.04 → 2.35, Debian 12 → 2.36, RHEL/Rocky 9 → 2.34, RHEL 8 → 2.28) refuses to load it.
  - Fix: added a second matrix entry to `.github/workflows/build-binaries.yml` that runs on `ubuntu-22.04` and publishes the artifact as `coverity-metrics-linux-glibc2.35-<version>`. The runner's glibc 2.35 caps the symbol requirements on the bundled `libpython3.14.so.1.0`, so the resulting binary runs on Ubuntu 22.04+, Debian 12+, Fedora 36+ and any newer host. The OpenSSL 3.5.7 / zlib 1.3.2 source-build steps are still applied (their `if:` guards were widened from `matrix.artifact_os == 'linux'` to `runner.os == 'Linux'`), so BDBA findings track the modern binary. The original `coverity-metrics-linux-<version>` still ships unchanged for hosts on the newer glibc line.
  - Release-page globbing was tightened: `coverity-metrics-linux-v*` now matches only the modern-glibc artifact folder (anchoring on the `-v` prefix of the tag), and a second `coverity-metrics-linux-glibc2.35-v*` copy line stages the legacy binary next to it. Both binaries are `chmod +x`-ed and attached to the release with self-documenting filenames.
  - Documentation updated in [INSTALL.md](INSTALL.md) (new "Which Linux binary?" callout with an `ldd --version` check and the coverage matrix) and [packaging/README.md](packaging/README.md) (revised download list and "Notes" block; dropped the stale "built on `ubuntu-latest` (glibc 2.39)" claim that predated the current pin to Ubuntu 26.04).
  - Neither binary covers RHEL/Rocky/Alma 9 (glibc 2.34) or RHEL 8 (2.28) — those hosts still need `pip install coverity-metrics` from PyPI. A future manylinux_2_28 container build is tracked as a follow-up.
- **`INSTALL.md` now covers the standalone Linux binary and the "`libz.so.1`: failed to map segment from shared object" startup error on hardened hosts.**
  - Trigger: the standalone Linux binary is a PyInstaller onefile bundle that extracts its bundled shared libraries (Python runtime, `libz`, etc.) into `/tmp/_MEIxxxxxx/` and `dlopen()`s them from there. On hosts where `/tmp` is mounted with `noexec` (common on corporate / regulated Linux images), `mmap` of the shared object with executable pages fails and the binary aborts on the first launch with `libz.so.1: failed to map segment from shared object`. `ldconfig -p | grep libz.so.1` still reports a system copy — a red herring, since the binary is loading its own bundled copy from `_MEIPASS`, not the system one.
  - New `INSTALL.md` section documents the standalone-binary distribution channel (Windows `.exe` and Linux binary naming, pointer to `packaging/README.md` for downloads and the command reference) and the noexec-`/tmp` failure mode. Troubleshooting steps, in order: (1) confirm `mount | grep ' /tmp '` shows `noexec`; (2) set `TMPDIR` to an exec-allowed directory such as `$HOME/.cache/coverity-metrics-tmp` — PyInstaller honours `TMPDIR` for the `_MEI` extraction dir, so no rebuild and no admin is required; (3) or, with root, `sudo mount -o remount,exec /tmp`; (4) if `/tmp` is already `exec`, rule out `df -h /tmp` full and SELinux/AppArmor `AVC` denials against `execmem` on tmpfs.
  - The Windows binary is not affected — Windows has no equivalent of a `noexec` mount for the user-writable temp directory.
  - No code change and no rebuild of shipped binaries; existing 1.1.6 (and earlier) Linux binaries work once `TMPDIR` is set to an exec-allowed directory.

### Changed
- **`MULTI_INSTANCE_GUIDE.md` rewritten to match the 1.1.x code — the previous copy described the 1.0.x design.**
  - **Output layout.** Guide showed a flat `output/dashboard_Production.html` / `output/dashboard_Production_MyApp.html` layout that hasn't shipped since 1.0.x. Current layout is one folder per instance (`.replace(' ', '_')`-sanitised) with `dashboard.html` at the folder root and `dashboard_<Project>.html` per project — see `coverity_metrics/cli/dashboard.py` around L1746 / L1889 / L2307. The "Generated Dashboards" tree, the per-instance and per-project bullet lists, and the "Migration from Single Instance" step-5 note were all updated to reflect the folder layout, including the space-to-underscore folder rule.
  - **Python API import path.** Every `from multi_instance_metrics import MultiInstanceMetrics` in the guide (three code blocks — connection pooling, programmatic access, scheduled reporting) rewritten to `from coverity_metrics import MultiInstanceMetrics`, matching the actual re-export in `coverity_metrics/__init__.py`. The bare-module import path never worked from an installed package; it only worked in-repo when `PYTHONPATH` happened to include the `coverity_metrics/` directory.
  - **`${VAR}` interpolation section deleted.** The old "Environment Variables (Alternative)" recipe told users to put `"password": "${COVERITY_PROD_PASSWORD}"` in `config.json` and export the variable. Nothing in `InstanceConfig.__init__` or `_load_config` calls `os.path.expandvars` / does `${…}` substitution — the string was passed through verbatim to pg8000, so the recipe never actually worked. Replaced with an honest note that `config.json` reads passwords verbatim, plus a pointer at the env-var mode that does exist: `coverity-export --env` reading `COVERITY_DB_HOST / COVERITY_DB_NAME / COVERITY_DB_USER / COVERITY_DB_PASSWORD` (and optional `COVERITY_DB_PORT`, `COVERITY_INSTANCE_NAME`) for a single instance. Cross-references `EXPORT_QUICKSTART.md` and `MULTI_ZIP_GUIDE.md` for the ZIP-based downstream workflow.
  - **`default_instance` removed from the example JSON.** The guide advertised a `default_instance: "Production"` field. `grep default_instance **/*.py` finds no consumer — it was never wired. Dropped from the example.
  - **"Migration from Single Instance" section rewritten.** Old copy told users to `cp db_config.ini db_config.ini.backup`; no `db_config.ini` file has existed in the repo for many releases. Rewrote as "Growing a single-instance setup into a cluster" — auto-detection is the whole migration story, `config.json` is the authoritative single-instance shape too, and `--single-instance-mode` on the CLI overrides auto-detection.
  - **Troubleshooting connectivity check corrected.** Old copy said `python multi_instance_metrics.py`; the file lives inside the package with no `__main__` block, so that command errored. Replaced with `coverity-dashboard --instance Production --no-browser` (or the `python -m coverity_metrics dashboard …` equivalent) plus a `psql` line for the raw connectivity test.
  - **API reference link corrected.** Was `[multi_instance_metrics.py](multi_instance_metrics.py)`; now `[coverity_metrics/multi_instance_metrics.py](coverity_metrics/multi_instance_metrics.py)` with a one-liner reminding readers the public surface is re-exported from the package root.
  - **New content that was missing.** Called out `--instance-only` (skip per-project dashboards); linked out to `MULTI_ZIP_GUIDE.md` for the ZIP-mode aggregated-view opt-in (`--aggregated-view` or `zip_files_config.aggregated_view.enabled`); noted the 1.1.6 duplicate-instance-name disambiguation and space-to-underscore folder rule inline.
- **`config.json.example` — dropped the unused `default_instance` field.** Same reason as the guide: no code path reads it. Removing it prevents new users from wiring config around a knob that does nothing.

### Fixed
- **`MultiInstanceMetrics._load_config()` fallback path was wrong: `config.example.json` doesn't exist, the shipped filename is `config.json.example`.**
  - When `config.json` was missing, `_load_config()` in `coverity_metrics/multi_instance_metrics.py` printed a warning and pointed `self.config_file` at `config.example.json` before the `open(...)` call. The repo ships `config.json.example` (with the `.example` suffix at the end, matching how every other tool in this space names it). The fallback therefore always raised `FileNotFoundError` from the subsequent `open(...)`, so the warning "using config.example.json" was never actionable.
  - Fix: rename the fallback string to `config.json.example` and refresh the surrounding comment to say what the code cannot show on its own (i.e. that this is the file the repo actually ships). Behaviour with a caller-supplied `config.json` present is unchanged.

## [1.1.6] - 2026-09-02

### Added
- **`coverity-dashboard --aggregated-view` — opt in to the cross-instance aggregated dashboard in ZIP mode without needing `config.json`.**
  - Historically, `dashboard_aggregated.html` was only generated when `--config` pointed at a JSON file whose `zip_files_config.aggregated_view.enabled` was `true`. Users who ran ZIP-mode workflows (no database, no config) had no way to opt in from the CLI. `config.json` also became a de-facto requirement for behaviour that had nothing to do with database connection details.
  - The new `--aggregated-view` flag (default `False`) enables the aggregated dashboard directly. The config-file switch still works — either source alone is enough. There is no `--no-aggregated-view`; to force off, omit the flag and/or set `enabled: false` in the config.
  - Instance colors on the aggregated dashboard remain auto-assigned from the built-in palette. No CLI or config knob for colors.
  - Scoped to ZIP mode only. Database mode continues to read `aggregated_view.enabled` from `config.json` (the config is already required there for connection details).

### Fixed
- **`coverity-dashboard --zip-file archive/*.zip` failed on Windows with `[ERROR] ZIP file not found: archive/*.zip` because PowerShell and `cmd` do not expand globs.**
  - Root cause: on Windows, unlike POSIX shells, the shell hands `*` / `?` / `[…]` to the tool verbatim. The old code fed the literal pattern straight into `os.path.exists(...)` and exited. The multi-ZIP workflow documented across the README, MULTI_ZIP_GUIDE.md and EXPORT_QUICKSTART.md was effectively broken on Windows.
  - Fix: expand `--zip-file` entries with `glob.glob(pattern)` immediately after argv parsing. Literals (no glob metacharacters) pass through unchanged. Matches are sorted for deterministic ordering; the surrounding argv order is preserved. Patterns that match nothing are left in place so the existing "ZIP file not found" line reports them with the offending pattern rather than silently dropping them. Each expanded glob prints a `[OK] Glob '<pattern>' matched N ZIP(s)` line for transparency. Works identically on Linux (where the shell would have expanded it) and on Windows.
- **Multiple `--zip-file` inputs that carried the same internal instance name silently collapsed into a single row in the aggregated dashboard.**
  - Root cause: the multi-ZIP loading loop in `coverity_metrics/cli/dashboard.py` did `zip_loaders[instance_name] = loader`, using the first available instance name from each ZIP's metadata as the dict key. When two or more ZIPs shared that name (for example, every ZIP labelled `Production` even though the exports came from different Coverity servers), later entries overwrote earlier ones. Only one row appeared in the aggregated defect / user / DB tables, per-instance folders collided, and the losers' totals were silently dropped from every summed metric.
  - Fix: extract the loading loop into `_build_zip_loader_map(zip_files, loader_cls=ZipDataLoader, logger=None)`. It runs a two-pass build — first collects `(zip_file, raw_name, loader)` tuples, then counts duplicates and assigns a `display_name` per entry. Unique names pass through unchanged; duplicates get the ZIP filename's stem appended in parentheses (e.g. `Production (prod_us)`, `Production (prod_eu)`). One `[INFO]` line per collision reports the raw name and the ZIP basenames involved. The disambiguated label is exposed as `loader.display_name` and flows through the dict key + `all_instances` list into per-instance output folders, dashboard titles, and colors. `loader.instance_name` deliberately stays at the raw ZIP-metadata value because `ZipDataLoader` doubles it as the folder prefix inside the archive (`f"{instance_name}/{metric_name}.json"`) — overwriting it with the display name would make every downstream metric read empty. Argv order of ZIPs is preserved so the color-palette rotation stays deterministic across runs.
  - Belt-and-braces: if two ZIPs also share a stem (someone passed the same ZIP twice under different paths), an ordinal `(2)` / `(3)` is appended so display names stay unique.
- **Links from `dashboard_aggregated.html` to per-instance dashboards were broken whenever an instance name contained a space.**
  - Root cause: the aggregated template emitted hrefs as `{{ inst.name }}/dashboard.html` and `{{ inst.instance_name }}/dashboard.html` — the raw label with spaces preserved. Per-instance folders on disk are created with `.replace(' ', '_')`, so the browser looked for `Production (NAM)/dashboard.html` while the actual folder was `Production_(NAM)/dashboard.html`. Latent for years for DB-mode users with space-containing instance names (e.g. `"Production Coverity"`), and freshly exposed in 1.1.6 by the duplicate-instance-name disambiguation, which always injects spaces into the display name (`Production (prod_us)`).
  - Fix: apply `.replace(' ', '_')` to every `inst.name` / `inst.instance_name` used as a URL segment inside `coverity_metrics/templates/dashboard_aggregated.html` (Jump-to-Instance dropdown, Quick Instance Cards, per-instance table row `onclick` + hyperlink). Visible labels (`{{ inst.name }}` / `{{ inst.instance_name }}` in the surrounding text and `<option>` display strings) keep their spaces, so users still see the pretty `Production (prod_us)` name. Same convention the per-instance `dashboard.html` template already uses for project links at [dashboard.html#L80](coverity_metrics/templates/dashboard.html#L80).
- **Per-instance ZIP-mode dashboards showed a "🌐 Back to All Instances" button linking to `../dashboard_aggregated.html` even when the aggregated dashboard hadn't been generated (i.e. `--aggregated-view` was omitted and no config file enabled it).**
  - Root cause: five `generate_html_dashboard(...)` call sites in the ZIP branches of `coverity_metrics/cli/dashboard.py` didn't forward `has_aggregated_dashboard` and fell back to the argument's default of `True`. The template guard `{% if current_instance and not current_project and has_aggregated_dashboard %}` therefore still rendered the button, and clicking it produced a broken link to a file that was never created. DB-mode already forwarded `aggregated_view_enabled` at every site — this was purely a ZIP-mode omission.
  - Fix: pass `has_aggregated_dashboard=zip_aggregated_view_enabled` to every `generate_html_dashboard(...)` call in the ZIP branches (multi-ZIP instance-level + per-project, single-ZIP instance-level + sequential per-project + parallel `_render` worker). Per-project dashboards never render the button (the template gate also requires `not current_project`), so the extra kwarg on them is belt-and-braces — but it means the plumbing stays consistent and any future template that surfaces the same button at project level will Just Work.
  - Same fix applied to the "🌐 All Instances" breadcrumb link at the top of every ZIP-mode per-instance and per-project dashboard — it was rendered whenever `current_instance` was truthy, without checking `has_aggregated_dashboard`. Wrapped the link segment (`<a href="../dashboard_aggregated.html">🌐 All Instances</a>` + trailing `›` separator) in `{% if has_aggregated_dashboard %}` inside `coverity_metrics/templates/dashboard.html`. The rest of the breadcrumb (`{{ current_instance }} › {{ current_project }}`) still renders, so users see where they are — just without the misleading link when there's nowhere to go back to.
- **`coverity-dashboard` crashed with `TypeError: '>' not supported between instances of 'NoneType' and 'int'` when rendering the Trends / Scan activity / Snapshot performance tables against a ZIP whose per-period `new_defects` (or `total_new_defects`) column was `None`**
  - Root cause: three `<td class="metric-number {% if row.new_defects > 10 %}metric-increase{% endif %}">` guards in `coverity_metrics/templates/dashboard.html` compared the raw column value against `10` without a null coalesce. The 1.1.5 `_sanitize_for_template` NaN→`None` rewrite made this reachable on real data — any `NULL`-bearing aggregate row that survived sanitization now reached the Jinja comparison as literal `None`, and `None > 10` raises `TypeError` in Jinja's Python-mode expression evaluator, aborting the whole `template.render(...)` call before any HTML was written. The nearby `{{ row.new_defects or 0 }}` interpolation already handled the display side; only the CSS-class conditional was missing the same guard.
  - Fix: wrap each comparison in `(row.<col> or 0) > 10` so `None` collapses to `0` before the comparison. Three sites patched, all in `dashboard.html`: `total_new_defects` on the scan-activity table (~line 957), `new_defects` on the defect-trends table (~line 1050), and `new_defects` on the snapshot-performance table (~line 1426). No template-model change, no CLI-flag change, no cache-key change — existing dashboards regenerate cleanly on affected datasets.

## [1.1.5] - 2026-08-31

### Fixed
- **Dashboard tabs (instance-level and project-level) sometimes did nothing when clicked — every non-default tab was stuck on the default view**
  - Root cause: aggregate metrics that group by date (e.g. `get_defect_discovery_rate` — a `SUM(...) ... GROUP BY DATE(snapshot_date)` query) return `NULL` for empty groups. Pandas upcasts the resulting integer column to float and stores `NULL` as `numpy.nan`. `.to_dict('records')` preserved that `nan`, and the Jinja template interpolated it as the bare token `nan` inside a Plotly `y: [...]` array literal at the top of the dashboard's `<script>` block. `nan` is an undefined reference in JavaScript, so the parser raised `ReferenceError: nan is not defined` on the very first chart definition — aborting the entire script tag before any `DOMContentLoaded` listeners could register. Result: tab click handlers, sortable-header autoloader, and filter buttons all silently failed to attach; the default tab was the only one that appeared to work because it's the tab that's already visible.
  - The template's existing `{{ row.foo or 0 }}` guards did **not** rescue this because `float('nan')` is truthy in Python (`nan or 0` returns `nan`, not `0`). Every guard in the trend charts had this hidden failure mode waiting for the first NaN-producing snapshot.
  - Fix in `coverity_metrics/cli/dashboard.py` at a single, load-bearing point instead of patching every JS array literal in the template:
    - New `_sanitize_for_template(value)` recursively walks dicts / lists / tuples and rewrites any `float` that fails the `value == value` NaN check to `None`. Catches both `float('nan')` and `numpy.nan` uniformly.
    - New `_render_template(template, **kwargs)` scrubs every kwarg through `_sanitize_for_template` before calling `template.render(...)`.
    - All three dashboard render sites now route through the wrapper: per-project / per-instance `dashboard.html`, and both `dashboard_aggregated.html` renders (DB-mode and ZIP-mode paths).
  - After sanitization, `{{ row.foo or 0 }}` behaves as originally intended (`None or 0` returns `0`), so no template edits were required. Verified with smoke tests that both `float('nan')` and `numpy.nan` values inside nested `.to_dict('records')` output collapse to `None`, and Jinja emits `0` in the JS array position instead of the fatal `nan`.
  - Existing dashboards regenerate with valid JavaScript, all tabs (Overview, Trends, Performance, Metadata, Compliance, etc.) become clickable again, and sortable table headers / filter buttons — which register in the same script block — start working again as a side effect. No behavioural change for datasets that never produced NaN.

## [1.1.4] - 2026-08-24

### Added
- **New `coverity-delta` CLI: multi-snapshot trend comparison report from a folder of `coverity-export` ZIPs**
  - Consumes every `*.zip` in a folder produced by iterated `coverity-export` runs, orders them chronologically (oldest → newest), and emits a machine-readable `delta.json` (schema v1, trend shape) plus a self-contained `dashboard_delta.html` with inline SVG line charts and per-project sparklines. Runs entirely offline — no database access. Ships as a fourth console script alongside `coverity-dashboard` / `coverity-metrics` / `coverity-export`, and as the `delta` subcommand on `python -m coverity_metrics` and the standalone binary.
  - **Single input mode**: `coverity-delta --archive-dir archive/` where `archive/` contains two or more `coverity-export` ZIPs. `--previous` / `--current` are gone — the folder is the sole input. Minimum 2 ZIPs; no upper bound. Snapshot labels auto-derive to `YYYY-QN` from each ZIP's `export_date`; `--labels a,b,c,...` overrides them positionally in chronological order.
  - **Chronological ordering**: primary key is `export_timestamp` inside each ZIP's `metadata.json` (robust — survives copying / re-archiving); falls back to filename `YYYYMMDD_HHMMSS` when metadata is missing, then to filesystem mtime as a last resort.
  - **Trend metric families**: (1) **projects** — per-snapshot count series + first→last added / dropped / retained set diff (from `total_defects_by_project.json`); (2) **active users** — per-stat time series for `total_licensed_users`, `users_with_login`, `active_users`, and the two percentage columns, plus a first→last set diff on `top_users_by_fixes.json`; (3) **scan activity** — per-snapshot window totals for snapshots / files analyzed / defects introduced / defects eliminated (from `scan_activity_trend.json`); when `--days` differs across the archive a `normalized_per_day` series is emitted alongside raw totals so the chart stays meaningful; (4) **stream activity** — per-snapshot active-stream count series + first→last "newly active" / "went dark" streams (from `snapshot_performance.json` — the underlying metric is a top-N sample so per-stream count deltas remain deliberately out of scope, only presence flips are surfaced); (5) **defects by project** — one row per project (union across the whole window) with a sparkline of `active_defects` values across every snapshot (nulls break the line where the project was absent), first / last active values, first→last Δ + %Δ, rank series + first / last rank + rank movement (▲ climbed, ▼ dropped, `new` / `dropped` for asymmetric appearance). Ranking is recomputed per snapshot via dense-rank on `active_defects`.
  - **Recommended workflow** — see the "Trend Comparison Workflow" section in `README.md` and the appended section in `EXPORT_QUICKSTART.md`: at the end of every quarter run `coverity-export --days 90 --anonymize --mapping-file archive/shared-mapping.json --output archive/`, letting the ZIP land in the shared archive folder. After N quarters, run `coverity-delta --archive-dir archive/` — the trend report picks up every ZIP in the folder in chronological order. The shared `--mapping-file` keeps `project_001` pointing at the same real project across every quarter; `--days` must match across every ZIP for windowed metrics to stay comparable. Both are enforced by the CLI's validation gate across the whole archive.
  - **Guardrails, all hard-fails, all applied across the whole archive** (not just a single pair): (a) instance-list mismatch between any two ZIPs → refuse, showing the offending pair; (b) `--days` mismatch between any two ZIPs → refuse, with `--allow-window-mismatch` escape hatch documented as testing / advanced use only (report is emitted anyway with a `window_mismatch` entry in `delta.json.warnings`, ⚠ markers on affected sections in the HTML, and a `normalized_per_day` series alongside raw totals); (c) mismatched anonymization mappings (different `<zip>.mapping.json` fingerprints across ZIPs) → refuse with no override — fix by rerunning every export with the same `--mapping-file`. Missing mapping on a subset is downgraded to a `mapping_missing_some` warning so users trying delta without anonymization still get a report. Empty folder / single-ZIP folder / missing folder → clear error messages with fix hints, not a Python traceback.
  - **HTML report** is self-contained (inline CSS, no external CDN dependencies, no JS charting libs): header with the full snapshot chain (`2026-Q1 → 2026-Q2 → 2026-Q3 → ...`), warnings ribbon, and per-instance sections rendering hand-rolled inline SVG line charts for every metric family. All three top sections (Projects, Active users, Stream activity) follow the same rhythm: tile-grid summary → line chart → detail lists (matches the muscle-memory of the main `coverity-dashboard`). Per-project defect table uses an inline SVG sparkline column with a `data-sort-value` attribute (the first→last active-defects Δ) so the repo's sortable-header autoloader keeps sorting the column even when the cell is a chart. Every chart marker — line-chart circles *and* sparkline circles — wraps a native SVG `<title>` element so hovering any data point reveals `{label}: {value}` (e.g. `Q3/26: 4`) without a single line of JavaScript. Deliberately zero JS deps beyond the sortable-headers snippet copied from `templates/dashboard.html`.
  - **Timeline detail on added / dropped / newly active / went dark lists**: each entry in these four lists carries `{name, first_seen_index, last_seen_index, snapshot_count}` in `delta.json`, and the HTML renders a colored tag next to each name — `joined Q2/26` (blue, still present), `last seen Q3/26` (blue, was at start), or `Q1/26 → Q3/26 (came & went)` (yellow, appeared and disappeared mid-window). The last case shows the same entry in both Added and Dropped lists — deliberate, matches the compute semantic below.
  - **Set-diff semantic: "ever appeared / ever removed" across the window, not just first-vs-last endpoints**. The four lists on Projects and Stream activity use `union(all snapshots) - first` for added and `union(all snapshots) - last` for dropped. This catches projects (or streams) that were created and then deleted between the endpoints — which a plain `first - last` diff misses even though the count-series line chart makes the intermediate dip visible. Retained is still `first ∩ last`. Verified against the two-endpoints test case (project created and removed inside a single archive) — the count series showed the spike, and the tile now matches.
  - **Endpoint semantics on the Defects by project table**: `rank_first` / `rank_last` / `active_first` / `active_last` come from the *first snapshot slot* and *last snapshot slot* respectively (`None` if the project was absent at that endpoint), not from the first / last *observed* value. A late-arriving project reports `rank_first = None` and drives the HTML "new" indicator; a project removed before the end reports `rank_last = None` and drives "dropped"; a project absent at *both* endpoints (transient) drives a new "came & went" indicator in the ranking column. Without this fix, a project present only in the middle snapshots reported `rank_first = rank_last = <some observed rank>` and rank Δ = 0, hiding the fact that it had been deleted entirely.
  - Ships with 28 unit + end-to-end tests (`test_delta_metrics.py` = 18, `test_delta_cli.py` = 10) covering: `SnapshotLoader.order_key` metadata → filename → mtime fallback chain; `load_archive_dir` chronological ordering when filenames disagree with metadata; empty / single-ZIP archive rejection; each `compute_*_series` function including missing-snapshot handling (`None` slots in `active_series` / `rank_series`); **regression test for the mid-window added-and-deleted case** (`test_compute_projects_series_catches_added_and_dropped_mid_window`); **regression test for the endpoint-semantic fix on Defects by project** (`test_defects_by_project_series_endpoint_semantics_for_late_arrival_and_early_departure`); trend orchestration; and every CLI guardrail (empty dir, single-ZIP dir, mid-archive instance / days / mapping mismatch, `--allow-window-mismatch` escape hatch, `--labels` override).

## [1.1.3] - 2026-08-20

### Changed
- **Linux binary CI now builds pristine OpenSSL 3.5.7 and zlib 1.3.2 from source and bundles them via `LD_LIBRARY_PATH` so PyInstaller ships those instead of the runner's system copies**
  - Ubuntu 26.04's system OpenSSL is `libssl3 3.5.5` (Jan 2026 release, frozen at the string Canonical shipped with the LTS). BDBA against the 1.1.2 Linux binary flagged this as behind upstream — OpenSSL 3.5.7 shipped shortly after and the LTS won't bump the version string, only backport security patches within `3.5.5-*ubuntu*`. The 1.1.2 fix ("pin the runner OS to bump the system OpenSSL") therefore has a fundamental ceiling: it only moves as fast as Ubuntu's package-string cadence.
  - New workflow step builds OpenSSL 3.5.7 from the official `openssl/openssl` release tarball into `$HOME/openssl-new`, then prepends `$HOME/openssl-new/lib64:$HOME/openssl-new/lib` to `LD_LIBRARY_PATH` for the remainder of the job. PyInstaller resolves the CPython `_ssl.so` and `_hashlib.so` shared-library dependencies through `ldd`, which honors `LD_LIBRARY_PATH`, so the bundle picks up the freshly-built `libssl.so.3` / `libcrypto.so.3` instead of the runner's system ones. Stayed within the 3.5.x line so the ABI stays compatible with the `_ssl.so` that CPython 3.14 was compiled against.
  - Same approach applied to zlib: the runner's system `libz.so.1` is Debian's `1:1.3.dfsg+really1.3.1-1ubuntu3` (Debian applies non-upstream patches over 1.3.1 and marks the string `dfsg`), which some scanners flag against pristine upstream. The workflow now downloads `zlib-1.3.2.tar.gz` from `zlib.net`, builds it into `$HOME/zlib-new`, and prepends the lib dir to `LD_LIBRARY_PATH`. Bundle gets pristine upstream `libz.so.1` at ABI-compatible soname.
  - `OPENSSL_VER` / `ZLIB_VER` are declared as top-level `env` on the respective build steps so future bumps are a one-line diff — see the workflow comments for the upstream sources to check.
  - Verification steps in each build phase confirm `python -c "import ssl; print(ssl.OPENSSL_VERSION)"` returns the new string and that `ldd` on `_ssl.so` / `zlib.so` resolves to the new lib dirs before the PyInstaller invocation runs.
  - A new "Diagnostic - identify libcrypto/libz sources" step runs first on Linux to log the pre-override paths, versions, and Ubuntu package strings — kept in-place so future BDBA deltas can be root-caused against the actual bundled artifact without reproducing the runner locally.
- **Windows binary is unaffected** — Windows CPython bundles OpenSSL and zlib inside its own installer (`Python314\DLLs\libcrypto-3.dll`, `Python314\DLLs\libssl-3.dll`, `Python314\DLLs\zlib.dll`), which track CPython's own release cadence. No `LD_LIBRARY_PATH`-equivalent hack is needed on Windows because PyInstaller pulls those DLLs directly from the CPython install, not from a system-wide location.

### Fixed
- **`EXPORT_QUICKSTART.md` and `scripts/coverity-export.ps1` docs now recommend `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` instead of `RemoteSigned`**
  - `RemoteSigned` allows locally-authored scripts to run but still refuses scripts marked with the NTFS `Zone.Identifier` alternate data stream — which every script downloaded from the release page inherits. Users following the previous docs verbatim hit `File ... cannot be loaded. The file ... is not digitally signed.` and had no obvious fix in the quickstart.
  - Both files now explain the two working paths — `Unblock-File .\coverity-export.ps1` to strip the zone marker on the single downloaded script, or use `Bypass` for the whole session — with `Bypass` shown as the default example because it's the one-liner that actually works out of the box for the "download and run" flow the quickstart describes.

## [1.1.2] - 2026-08-19

### Changed
- **Linux binary CI runner pinned to `ubuntu-26.04` so PyInstaller picks up the runner's newer OpenSSL for the bundled `libcrypto.so.3` / `libssl.so.3`**
  - `actions/setup-python@v6`'s Linux CPython 3.14 builds dynamically link to the runner's system OpenSSL. On `ubuntu-latest` → 24.04, that's OpenSSL 3.0.13 (Ubuntu 24.04's LTS-frozen 3.0.x line), which BDBA against the 1.1.1 Linux binary flagged as behind the current upstream 3.0.x / 3.4.x / 3.5.x lines.
  - Ubuntu 26.04 (Resolute Rhino, still in preview on [actions/runner-images](https://github.com/actions/runner-images) at time of release) ships OpenSSL 3.5.x. Pinning `runs-on: ubuntu-26.04` for the Linux binary matrix entry moves the bundled `libcrypto` forward without any source-code change.
  - Only the Linux binary build is pinned; the `publish-pypi` and `release` jobs stay on `ubuntu-latest` because they only run Python-level tooling (build sdist/wheel, upload artifacts, create GitHub Release) and don't care about the system OpenSSL surface.
  - Cleanup path: once GitHub flips `ubuntu-latest` to point at 26.04 (expected once the preview is promoted to GA), revert the pin — the inline comment in `.github/workflows/build-binaries.yml` documents this.
- **Windows binary is unaffected** — Windows CPython bundles its own OpenSSL from `Python314\DLLs\libcrypto-3.dll`, which tracks CPython's own release cadence and doesn't depend on the CI runner OS.

## [1.1.1] - 2026-08-19

### Changed
- **PyInstaller `excludes` extended to drop five more transitively-bundled CPython native extensions we never use**
  - `lzma` + `_lzma` (imported optionally by `pandas.io.common`, `numpy.lib._datasource`, `shutil`, `tarfile`, `zipfile` — all delayed/conditional/optional per PyInstaller's own warn file). We never handle `.xz` payloads.
  - `readline` + `_curses` + `_curses_panel` (imported by `cmd` / `code` / `pdb` / `rlcompleter` for interactive REPL support). We never invoke a REPL from the CLI entry points.
  - `_uuid` (imported by stdlib `uuid.py` inside a `try/except ImportError`). Stdlib `uuid` falls back to pure-Python UUID generation via `os.urandom`; all consumers in our binary (`pg8000.converters`, `pandas.core.reshape.merge`, `pandas.io.formats.style_render`, `_plotly_utils.basevalidators`, `plotly.io._html`) use `uuid.uuid4()` (random) which is unaffected by removing the C accelerator.

### Notes on BDBA scan findings

**Additional findings resolved (Linux binary).** These come from CPython bundling native libraries alongside the affected stdlib C extensions on the manylinux CPython build; the accompanying `.cpython-*-linux-gnu.so` files no longer land in the bundle now that PyInstaller excludes the Python modules that would import them:

| Finding | Route into the 1.1.0 Linux binary | How 1.1.1 resolves it |
|---|---|---|
| `liblzma.so.5` | CPython `_lzma.cpython-*-linux-gnu.so` (via pandas / numpy / tarfile / zipfile) | Added `lzma` + `_lzma` to PyInstaller `excludes` |
| `libtinfo.so.6` | CPython `readline.cpython-*-linux-gnu.so` (via `_pyrepl`) → libreadline → libtinfo | Added `readline` + `_curses` + `_curses_panel` to PyInstaller `excludes` |
| `libncurses.so.6` | Same chain as libtinfo | Same excludes |
| **`libreadline.so.8` (GPL-3.0)** | CPython `readline.cpython-*-linux-gnu.so` | Same excludes — dropping this removes the strong-copyleft dependency |
| `libuuid.so.1` | CPython `_uuid.cpython-*-linux-gnu.so` (via pandas / pg8000 / plotly, all using `uuid.uuid4()`) | Added `_uuid` to PyInstaller `excludes` |

- The `libreadline.so.8` finding is worth calling out separately: `libreadline` is licensed **GPL-3.0**, which is strong copyleft, not the permissive licenses covering the other CPython-bundled natives. Excluding `readline` therefore carries actual licensing value beyond the BDBA cleanup, not just a scanner-metadata fix. `libncurses` / `libtinfo` are permissive (X11-like) but drop out for free as transitives of libreadline.
- **Windows binary**: none of the newly-excluded modules had Windows-side native-lib findings (Windows CPython doesn't ship `libreadline` / `libtinfo` / `libncurses` / `libuuid`, and `_lzma.pyd` didn't carry a separate BDBA entry), so Windows binary size is essentially unchanged (~40 MB). Linux binary drops noticeably — exact delta depends on the CPython manylinux artifact.
- No functional change. All five excluded stdlib modules are optional in every consumer's import path per PyInstaller's own annotation (`delayed`, `conditional`, `optional`).

## [1.1.0] - 2026-08-19

### Changed
- **Swapped the PostgreSQL driver from `psycopg2-binary` to `pg8000` (pure-Python)**
  - `psycopg2-binary`'s Windows and Linux wheels bundle a full stack of native libraries (OpenSSL, libpq, MIT krb5, PCRE1, and their manylinux siblings — openldap / sasl / com_err / keyutils / selinux). Every one of those tracks against whatever the psycopg2 maintainers built their manylinux base image against, so BDBA reports on the standalone binary flagged them as behind upstream repeatedly (1.0.28 Windows report, 1.0.29 Linux report). None of them were fixable at the project level without giving up the "no Python required on the target machine" property of the binary.
  - `pg8000` is a pure-Python Postgres driver — zero C extensions, zero bundled natives — that speaks the same DB-API 2.0 surface and the same `format` paramstyle (`%s`) as psycopg2. Confirmed `connect()` accepts the same `host` / `port` / `database` / `user` / `password` kwargs, so `config.json` schema is unchanged.
  - Trade-off: pure-Python protocol handling is roughly 2–4× slower than libpq for large result sets. This project's workload is aggregation queries returning small result sets (defect counts, top-N lists, weekly trends), so end-to-end dashboard / export / report runs are within a couple seconds of the psycopg2 baseline on the DB used for smoke-testing.
  - Not compatible with GSSAPI / Kerberos authentication — pg8000 supports plaintext, MD5, and SCRAM-SHA-256 only. If your Coverity Connect DB requires GSSAPI, pin `<= 1.0.29` and open an issue.
  - Kills five of the seven BDBA findings against the 1.0.29 Linux binary (see the "BDBA scan findings" section below).
- **Dropped three dependencies that were declared but never imported: `matplotlib`, `seaborn`, `openpyxl`**
  - Grep for `import matplotlib | pyplot | seaborn | openpyxl | to_excel` across `coverity_metrics/**/*.py` returned empty — all three were declared in `requirements.txt` / `pyproject.toml` for years without a single call site. All dashboard rendering happens via `plotly` (JavaScript, in-browser) and the exporter writes ZIPs of JSON, not `.xlsx`.
  - Removing `matplotlib` also removes `Pillow` as a transitive, which kills the `libtiff` finding from the 1.0.29 Windows BDBA report.
- **PyInstaller build now excludes stdlib modules pulled in transitively but never used**
  - `sqlite3` / `_sqlite3` (imported delayed by `pandas.io.sql`): drops `sqlite3.dll` and `_sqlite3.pyd` from the bundle. We never call `pd.read_sql` / `pd.to_sql`.
  - `pyexpat` / `_elementtree` (imported by `pandas.io.xml` and `pandas.io.formats.xml`): drops `pyexpat.pyd` and `_elementtree.pyd`. We never call `pd.read_xml` / `DataFrame.to_xml`.
  - `matplotlib.backends.backend_agg` hidden-import line removed. The full `matplotlib` / `PIL` / `seaborn` / `openpyxl` packages are also added to the `excludes` list as belt-and-suspenders in case the build venv accidentally has them installed.
  - The `pandas.io.sql` / `pandas.io.xml` shim modules themselves stay bundled — `pandas.io.api` hard-imports them and pandas won't load otherwise. They fall through to raising at call time if anything ever tries to actually use them, which nothing does.
- **Standalone binary size dropped from ~57 MB to ~40 MB (Windows, x86_64) — a 28 % reduction** — from the combined effect of the psycopg2 → pg8000 swap, the three deleted deps, and the PyInstaller exclude list. Linux binary tracks similarly.

### Fixed
- **pg8000 compat: 29 `INTERVAL '%s <unit>'` SQL sites rewritten so parameters land outside the string literal**
  - Unlike psycopg2, pg8000's `format` paramstyle does not substitute `%s` inside single-quoted SQL string literals. The 29 date-range queries in `coverity_metrics/metrics.py` that used `CURRENT_DATE - INTERVAL '%s days'` (or `'%s weeks'`) were sending the literal `%s` to Postgres and failing with `invalid input syntax for type interval: "%s days"`. `execute_query_dict` caught the exception and returned `[]`, so the dashboard silently rendered zero for every affected metric on the first pg8000 build.
  - All 29 sites rewritten to `INTERVAL '1 day' * %s` (and two `INTERVAL '1 week' * %s`), which sends the integer as a proper bound parameter and multiplies against a constant interval. Same execution plan, same numeric result, driver-agnostic.
- **pg8000 compat: `db_connection` wrapper now coerces `None` params to `()` before calling `cursor.execute`**
  - psycopg2 tolerated `cursor.execute(query, None)`; pg8000's `Cursor.execute(operation, args=())` calls `len(args)` internally and raises `object of type 'NoneType' has no len()` on `None`. Both `execute_query` and `execute_query_dict` in `coverity_metrics/db_connection.py` now pass `params or ()` so callers can keep the historical `execute_query(query)` no-params style.
- **pg8000 compat: `CoverityDatabase` no longer relies on `psycopg2.connection.closed`**
  - `pg8000.dbapi.Connection` has no `.closed` attribute (psycopg2's is a driver-specific extension, not part of DB-API 2.0). Replaced the `self.connection.closed` sentinel with a `self.connection is None` check plus a `try/finally` that nulls out the handle in `close()`, giving equivalent semantics for this project's single-connection-per-instance usage pattern with no driver-specific coupling.
- **`ZipDataLoader.get_overall_summary()` now accepts the `days=` kwarg for API parity with `CoverityMetrics`**
  - Every other `metrics.get_*(days=days)` call in `dashboard.py` had a matching kwarg-accepting override on `ZipDataLoader`; `get_overall_summary()` was the one missing signature. Loading a dashboard from a `--zip-file` crashed with `TypeError: ZipDataLoader.get_overall_summary() got an unexpected keyword argument 'days'` on the first pg8000 build. The kwarg is now accepted and ignored — zip data is pre-aggregated at export time so a re-filter isn't possible or meaningful at load time.

### Notes on BDBA scan findings

**Resolved by the 1.1.0 refactor.** These were tracked as "no action available" in the 1.0.28 and 1.0.29 notes and are now gone from the binary entirely:

| Finding | Route it took into 1.0.29 binary | How 1.1.0 resolves it |
| --- | --- | --- |
| `openssl` (`libcrypto-3-x64-*.dll`, `libssl-3-x64-*.dll`, `.so` equivalents) | `psycopg2-binary` wheel | Driver swap → `pg8000` (pure Python, no OpenSSL binding) |
| `libpq` (`libpq-*.dll` / `.so`) | `psycopg2-binary` wheel | Driver swap → `pg8000` (speaks Postgres wire protocol directly) |
| `libpcre` PCRE1 (`libpcre-*.so.1.2.0`) | `psycopg2-binary` Linux wheel | Driver swap → `pg8000` |
| `krb5` (`libgssapi_krb5.so.2`, `libkrb5.so.3`, `libk5crypto.so.3`, `libkrb5support.so.0`) | `psycopg2-binary` Linux wheel | Driver swap → `pg8000` |
| `libtiff` (`PIL/_imaging.cp314-win_amd64.pyd`) | `Pillow` wheel, transitively via `matplotlib` in `requirements.txt` | `matplotlib` dropped from deps → `Pillow` no longer transitively pulled in |
| `sqlite3.dll` / `_sqlite3.pyd` | CPython, transitively via `pandas.io.sql` delayed import | Added `sqlite3` + `_sqlite3` to PyInstaller `excludes` |
| `pyexpat.pyd` | CPython, transitively via `pandas.io.xml` | Added `pyexpat` + `_elementtree` to PyInstaller `excludes` |

**Still upstream-only (no action available at project level).** These come from CPython itself and from the numpy/pandas wheels via pandas, which is still a hard runtime dependency:

| Finding | Bundling package | Our version | Newest upstream artifact |
| --- | --- | --- | --- |
| `libscipy_openblas64_-*.dll` (OpenBLAS) | `numpy` wheel (shared with SciPy since NumPy 2.0) | Latest on PyPI | Latest on PyPI |
| `VCRUNTIME140.dll` / `VCRUNTIME140_1.dll` | CPython 3.14.x | Latest patch | Latest patch |
| `msvcp140-*.dll` | `numpy` + `pandas` wheels | Latest on PyPI | Latest on PyPI |

- **On the OpenBLAS finding specifically**: BDBA labels the DLL as "proprietary" — that is a scanner metadata error. OpenBLAS is [BSD-3-Clause licensed](https://github.com/OpenMathLib/OpenBLAS/blob/develop/LICENSE) and freely redistributable; it is the same OpenBLAS binary shipped by every scientific Python distribution and by Anaconda. Since NumPy 2.0 the Windows/Linux wheels reuse SciPy's pre-built OpenBLAS artifact (hence the `libscipy_` prefix on the filename). It backs `numpy.linalg`, `numpy.fft`, and the random-number generators; numpy loads it unconditionally at package init, so it cannot be excluded without breaking `import pandas`.
- **On the Visual C++ runtime findings**: these are the standard Microsoft VC++ redistributable DLLs required by every Python C extension on Windows and by CPython itself. They are covered by Microsoft's [Visual C++ Redistributable license](https://learn.microsoft.com/en-us/cpp/windows/redistributing-the-latest-supported-visual-c-runtime), which explicitly allows free redistribution with your application; they ship with CPython, with every C-extension wheel on PyPI, and with countless Windows applications. They cannot be excluded — the binary won't start without them.
- All three refresh naturally when NumPy, pandas, or CPython publish new artifacts.


## [1.0.29] - 2026-08-19

### Changed
- **Local binary-build instructions bumped from Python 3.12 → 3.14 to match CI**
  - `.github/workflows/build-binaries.yml` has been building the `coverity-metrics` / `coverity-metrics.exe` binaries on Python 3.14 since that runner was upgraded, but `packaging/README.md` still told maintainers to create the local `.binbuild` venv with `py -3.12` / `python3.12`. Anyone following the doc ended up producing a binary against a different CPython than what CI ships to the GitHub Release, and a locally-built exe embedded an older `python3XX.dll` (older bundled sqlite3 / expat / OpenSSL surface) than the released artifact.
  - `packaging/README.md` now instructs `py -3.14 -m venv .binbuild` on Windows and `python3.14 -m venv .binbuild` on Linux so the local reproduction matches the CI matrix exactly.
  - No source-code change — the released binaries produced by CI are unaffected. Only maintainers rebuilding locally are impacted.

### Notes on BDBA scan findings (no action required)
- The 1.0.28 Windows binary produced a BDBA report flagging five bundled native libraries as behind their upstream latest:
  - `openssl` (bundled in `psycopg2_binary.libs/libcrypto-3-x64-*.dll` and `libssl-3-x64-*.dll`) — comes from the `psycopg2-binary` wheel; PyPI already ships the latest `psycopg2-binary==2.9.12`, no newer wheel available.
  - `libpq` / postgresql client (bundled in `psycopg2_binary.libs/libpq-*.dll`) — same wheel, same story.
  - `libtiff` (bundled in `PIL/_imaging.cp314-win_amd64.pyd`) — comes from the `Pillow` wheel; already on the latest `pillow==12.3.0`.
  - `sqlite3.dll` — vendored by CPython itself; already on the latest patch (3.14.7).
  - `pyexpat.pyd` (expat) — vendored by CPython itself; already on the latest patch (3.14.7).
- All five will refresh naturally when the upstream projects (`psycopg2-binary`, `Pillow`, CPython) publish new artifacts. No project-level change can accelerate this without giving up the "no Python required on the target machine" property of the standalone binary; the findings are being treated as suppressed / upstream-tracked in BDBA.

## [1.0.28] - 2026-08-18

### Fixed
- **Fallback path still under-counted Active by ~5% when `last_detected_snapshot` (LDS) was stale, because Coverity leaves `stream_defect.fixed_snapshot_element_id` pointing at the old fix when a defect reappears**
  - 1.0.27's fallback (`Active iff fixed_snapshot_element_id IS NULL`) correctly classified the vast majority of defects on stale-LDS installs but missed every defect that had been fixed and later re-detected in a subsequent snapshot: Coverity's own UI would still show them as Active, but the tool marked them Fixed. Concrete example on the same DB used in the 1.0.27 note: the affected stream on `example-project-b` reported 15 unclassified Active by the 1.0.27 rule; Coverity Connect's UI showed 20. The 5 missing defects had all been fixed at snapshot ~40200 and reappeared at snapshot ~100550, and `fixed_snapshot_element_id` never got cleared on the reappearance.
  - Extended the fallback branch of both `_ACTIVE_COND_SQL` and `_FIXED_COND_SQL` with a second disjunct: `stream_defect.introduced_snapshot_element_id > stream_defect.fixed_snapshot_element_id`. Coverity DOES update `introduced_snapshot_element_id` when it re-detects a previously-fixed defect (unlike `fixed_snapshot_element_id`, which it leaves alone), so comparing the two `snapshot_element` ids — which are monotonic on Coverity's DB — identifies the reappeared cases exactly. New rule:
    - Active iff `fixed_snapshot_element_id IS NULL` OR `introduced_snapshot_element_id > fixed_snapshot_element_id`
    - Fixed iff `fixed_snapshot_element_id IS NOT NULL` AND (`introduced_snapshot_element_id IS NULL` OR `introduced_snapshot_element_id <= fixed_snapshot_element_id`)
  - Preferred (LDS-populated) branch is unchanged — fully-fresh streams stay on strict `lds.detected_snapshot_id = sn_latest.latest_snap_id` from 1.0.25 / 1.0.26 / 1.0.27. Only the fallback path changed; every call site inherits the fix because all 60+ queries embed the same three shared constants.
  - Verified on the affected DB: the stale-LDS stream on `example-project-b` went from 15 unclassified Active → 20 (matching UI); `example-project-b` project total went from 35 → 40 (also matching UI). `example-project-a` (fully-fresh LDS) is unchanged.

## [1.0.27] - 2026-08-18

### Fixed
- **Active / Fixed defect counts silently reported zero on Coverity installs where `last_detected_snapshot` (LDS) had stopped being maintained**
  - Some Coverity Connect installs stop updating the `last_detected_snapshot` table after an upgrade or migration: every snapshot committed after that point gets zero LDS coverage. Because 1.0.25 anchored Active/Fixed strictly on LDS (and treated missing rows as *unknown* rather than active), those installs saw Active = 0 and Fixed = 0 for every affected stream. Concrete example: on a two-project DB where `example-project-a`'s snapshots (up to id 40207) all had LDS rows but `example-project-b`'s snapshots (70379+) had none, the tool reported 0/0 for `example-project-b`'s 5300 stream_defect rows while Coverity Connect's UI kept showing correct outstanding counts.
  - `_ACTIVE_COND_SQL` and `_FIXED_COND_SQL` became CASE expressions with a per-row fallback: when a defect has an LDS row the strict 1.0.25 rule is used (Active iff `lds.detected_snapshot_id = sn_latest.latest_snap_id`), and when it doesn't the CASE falls back to `stream_defect.fixed_snapshot_element_id` (Active iff NULL, Fixed iff NOT NULL). The extremes are unchanged from a healthy Coverity install (fully-fresh streams stay on strict LDS everywhere; fully-stale streams use `fixed_snapshot_element_id` everywhere) and the mixed case — a stream in transition where LDS is only partially populated — no longer drops the un-indexed tail from both buckets. Every existing call site inherits the fix because all 60+ queries embed the same three shared constants.
  - The fallback column carries a documented ~5% caveat: Coverity doesn't clear `fixed_snapshot_element_id` when a previously-fixed defect reappears, so a defect that was fixed then re-detected can look "fixed" via that column even though LDS knows it's active. On a healthy stream the LDS branch fires first per row so the caveat only applies to LDS-missing rows; the tool matches Coverity Connect's UI exactly whenever LDS is populated for the defect. (1.0.28 closes this caveat entirely via `introduced_snapshot_element_id`.)
  - Added `_check_lds_freshness()`: a lightweight probe run once per DB signature `(host, port, database, user)` per process. It populates `self._lds_stale_streams` and logs a single WARNING naming the affected streams so silent under-counting on a stale-LDS install can be diagnosed. The probe result is cached in class-level `_LDS_FRESHNESS_CACHE` / `_LDS_WARNING_EMITTED` so `dashboard`/`export` worker pools that instantiate many `CoverityMetrics` against the same DB pay for it exactly once and don't spam duplicate warnings.

## [1.0.26] - 2026-08-17

### Fixed
- **Overview → Active Defects, Defects by Severity, High Severity, and Defects by Project now agree, and all use per-stream summation**
  - The 1.0.25 fix that added `COUNT(DISTINCT COALESCE(sd.merged_defect_id, sd.id))` to `get_defects_by_severity` inadvertently made it disagree with the Active Defects card (still `COUNT(DISTINCT sd.id)`) whenever a project has multiple streams sharing defects — e.g. an `example-project` with two mirror streams (21 active defects each; merge-deduped project total 21, per-stream total 42).
  - After weighing both approaches, the per-stream sum is the intended one: each stream is analyzed and reported independently, and its active defects count towards the project total once per stream. So a project with two streams that both have 21 active defects reports 42, not 21.
  - Reverted the merge-defect deduplication introduced in 1.0.25 across every Overview count so they all use `COUNT(DISTINCT sd.id)` (each `stream_defect` row counted once): `get_overall_summary`'s `total_defects` and `high_severity_defects` (both project-scoped and global branches), `get_defects_by_severity`, and `get_total_defects_by_project`'s `defect_count` / `active_defects` / `fixed_defects` / `dismissed_defects` (all three project-scope branches).
  - All queries still exclude classifications `False Positive` and `Intentional`, so the identity `sum(defects_by_severity) == total_defects == high_severity + medium + low + unspecified` holds and matches the sum of the per-stream active counts shown in `Defects by Project` (single-project drill-down).
  - Active Defects tooltip updated to state the per-stream semantics explicitly.

- **Code Quality → Code Metrics by Stream reported an inflated `file_count` and diluted `avg_file_loc`**
  - Each `stream_element` accumulates its `stream_file` rows for the entire life of the stream: files that no longer exist in the codebase stay as rows but have all `current_*_line_count` columns zeroed. `COUNT(DISTINCT sf.id)` therefore counted every file that has ever been part of the stream, and `AVG(current_code_line_count)` was diluted by thousands of zero-LOC historical rows. Concrete example on a single stream of an `example-project`: the table showed **11 214 Files** with an avg-file-LOC of **~0.4** while Coverity Connect shows 30 files and 149.5 LOC/file.
  - The SUMs (`total_loc`, `total_comment_lines`, `total_blank_lines`) were already correct because zero rows contribute 0 to a SUM, and `comment_ratio_pct` was also correct because it's a ratio of those SUMs.
  - Added a WHERE filter `GREATEST(current_code, 0) + GREATEST(current_comment, 0) + GREATEST(current_blank, 0) > 0` so aggregates count only the files currently present in the stream. `file_count` and `avg_file_loc` now match Coverity Connect's per-stream figures; nothing else changes.

- **Triage Classification by Stream was hiding False Positive and Intentional buckets**
  - `get_triage_trends` (which powers the *Triage Classification by Stream* chart) explicitly excluded `False Positive` and `Intentional`, so streams with those classifications showed only `Bug` and `Unclassified`. Concrete example on an `example-project`: the project has 2 Intentional-classified defects that never appeared on the chart.
  - Removed the `de.name NOT IN ('False Positive','Intentional')` filter and updated the docstring — the metric now shows every triage bucket Coverity Connect displays (Bug, False Positive, Intentional, Pending, Untriaged, …) plus the `Unclassified` bucket for defects that have no triage row yet. The primary ordering by unclassified-count-per-stream is unchanged, so streams needing triage attention still surface at the top.

- **Dashboard back-navigation went straight to the aggregated view from every level**
  - Project-level and instance-level dashboards both rendered a single *"Back to All Instances"* button that pointed at `../dashboard_aggregated.html`. On a project page this skipped over the instance dashboard entirely, and on single-instance deployments (where no aggregated dashboard is generated) the same button would still render on the project page and 404.
  - The button is now only rendered on the instance-level dashboard (when an aggregated dashboard actually exists) and links to `../dashboard_aggregated.html`. Project pages already surface the *"Show All"* control next to the project filter for returning to the instance dashboard, so no separate back button is needed there. Single-instance runs correctly render no back button on the instance page either.

- **Overview → Total Files / Lines of Code / Functions were reporting cumulative history instead of current codebase size**
  - `get_overall_summary`'s `total_files`, `total_functions`, and `total_loc` queries counted / summed over `stream_file` and `stream_function` joined through `stream_element`. Because `stream_element` rows are created per snapshot and both child tables attach to a specific `stream_element`, the counts summed every historical snapshot's file / function / LOC records in scope. Concrete example on an `example-project` (2 streams × ~30 files each in the latest snapshot): Coverity Connect's UI shows Total Files = 60, the dashboard was showing 11 244; the same inflation applied to `total_loc` and `total_functions`.
  - All three now use the per-snapshot aggregates on the `snapshot` table (`total_file_count`, `function_count`, `code_line_count`) taken from the latest non-deleted snapshot per stream — the exact numbers Coverity Connect displays. Optionally restricted to snapshots committed within the `--days` trend window; streams with no snapshot in the window contribute 0. When `days` is not supplied (e.g. `coverity-metrics` console report) the query falls back to "latest non-deleted snapshot per stream regardless of age", which is also correct. Negative sentinel values in `snapshot.code_line_count` are clamped to 0 the same way as elsewhere in the codebase.
  - `get_overall_summary` now accepts an optional `days` argument. `coverity-dashboard` and `coverity-export` forward the CLI's `--days` value; other callers keep working with the unwindowed fallback.
  - The Overview tab's "Total Files", "Lines of Code", and "Functions" tooltips now describe the new semantics and cite the active trend window via `trend_period_text`.

### Changed
- **Overview → Active Defects tooltip clarified**
  - Previous wording claimed the count excluded "dismissed" defects, but the query only filters classifications `False Positive` and `Intentional` — dismissive triage actions such as `Ignore` are *not* filtered. Tooltip now says so explicitly and describes the underlying "still detected in the latest snapshot of each stream" definition.

## [1.0.25] - 2026-08-14

### Added
- **Active / Fixed defect counts are now anchored on Coverity Connect's own snapshot aggregates**
  - `get_total_defects_by_project` now uses `snapshot.total_defect_count` on the latest non-deleted snapshot per stream (summed across the streams in scope) as the source of truth for Active — the exact same figure Coverity Connect's own UI shows in its "Outstanding" column
  - Fixed is derived as `defect_count - Active - Dismissed` so the row invariant still holds; Active is clamped so it can't exceed `defect_count - dismissed_defects`
  - Works whether `last_detected_snapshot` is populated or not; healthy DBs where the two paths already agree are a no-op
  - Applies to all three variants (multi-project, single-project per-stream drill-down, all-projects)
  - Verified against the example-project case: latest snapshot `total_defect_count = 83522`, newly eliminated `= 12`, stream_defect count `= 83534` → Active = 83522, Fixed = 12 (previously reported 83534 / 0)

### Fixed
- **Active / Fixed / High-severity defect counts didn't match Coverity Connect's UI on multi-stream projects**
  - Two independent bugs compounded: (a) the "active" predicate was flipped around a few times while chasing this, and (b) `COUNT(DISTINCT sd.id)` counted the same defect once per stream instead of once per merged defect. Concrete example on an `example-project` (two mirror streams): Coverity Connect shows 21 active defects (3 High / 2 Medium / 16 Low by Impact), the tool was reporting 12 High.
  - Fix: (1) `_ACTIVE_COND_SQL` is back to the strict `lds.detected_snapshot_id = sn_latest.latest_snap_id`; `_FIXED_COND_SQL` is the strict `IS NOT NULL AND != latest`. Rows where `last_detected_snapshot` has no entry (a small tail on typical DBs) are treated as unknown and fall through both buckets rather than being force-fed into one. (2) Every defect-count query in `get_total_defects_by_project`, `get_defects_by_severity`, and `high_severity_defects` now counts `DISTINCT COALESCE(sd.merged_defect_id, sd.id)`, so a defect present in multiple streams is counted once — matching Coverity Connect's project-level UI.
  - `get_defects_by_severity` continues to bucket by `checker_properties.impact` (which Coverity Connect surfaces as "Severity" in the UI). Verified on the `example-project`: 3 / 2 / 16.
  - Removed the snapshot-aggregate fallback (`_apply_snapshot_active_fallback`, `_snapshot_active_by_project`, `_LATEST_SNAPSHOT_PER_STREAM_SQL`) that was introduced as a workaround — it can't de-duplicate merged defects across streams and is no longer needed once the primary path is correct.

- **Function Complexity Distribution and Most Complex Functions were joining on the wrong ids**
  - Both metrics did `JOIN function_metrics fm ON sf.function_id = fm.id` (or `f.id = fm.id`). Neither `stream_function.function_id` nor `function.id` is a foreign key to `function_metrics.id` — the two id spaces just happen to overlap coincidentally for a small subset of rows. On `example-project` the tool was reporting **185 functions with complexity metrics** when Coverity Connect's latest snapshot shows **21,153**.
  - The correct linkage in Coverity's schema is `stream_function -> function_instance -> function_metrics`, where `function_instance` records per-snapshot-range metric revisions and is FK-linked to both sides. Filtering to `function_instance.snapshot_end_id IS NULL` restricts to instances present in the latest snapshot; deduping to `MAX(complexity)` per `sf.id` collapses the rare case where a stream_function has multiple current instances.
  - Both `get_function_complexity_distribution` and `get_most_complex_functions` now use the corrected joins. Verified on `example-project`: 21,153 functions total, split 19263 Low / 1089 Moderate / 513 High / 246 Very High / 42 Extreme — matching Coverity Connect exactly.

- **Total Lines of Code (and derived KLOC ratios) could render as a negative number**
  - Coverity Connect uses negative sentinel values (typically `-1`) in `stream_file.current_code_line_count` / `current_comment_line_count` / `current_blank_line_count` and `snapshot.code_line_count` for files or snapshots where line counting couldn't be done (binary files, generated code, parse failures, etc.). On projects with enough such files the sentinels dragged the SUM below zero
  - Every aggregation over those columns now uses `SUM(GREATEST(COALESCE(x, 0), 0))` (and the per-file / per-snapshot readouts use `GREATEST(COALESCE(x, 0), 0)`), so sentinels contribute zero instead of a negative delta. Affected metrics: `get_defect_density_by_project`, `get_code_metrics_by_stream`, `get_overall_summary` (both project-scoped and global `total_loc`), `get_file_hotspots`, `get_snapshot_details`
  - Downstream `defects_per_kloc`, `avg_file_loc`, and `comment_ratio_pct` figures inherit the fix automatically since they reuse the same clamped aggregate

## [1.0.24] - 2026-08-13

### Added
- **`--config` / `-Config` passthrough on the quickstart scripts**
  - Both quickstart scripts now accept `--config FILE` (bash) / `-Config FILE` (PowerShell) to run against an existing `config.json` instead of the `COVERITY_DB_*` environment-variable block
  - When `--config` is passed the placeholder-password guard is skipped (since credentials come from the file), and the path is forwarded to the binary as `--config <path>`. Multi-instance configuration is supported this way
  - The pre-run banner now includes a `Config : <path>` (or `Config : <env vars>`) line so the mode is unambiguous

### Documentation
- README now has a "Finding the database credentials in your Coverity Connect installation" section that maps `cim.properties` keys onto `config.json` fields / `COVERITY_DB_*` env vars, with `grep` / `Select-String` recipes for Linux and Windows and a note about the bundled Postgres port being `5433` by default

### Fixed
- **`coverity-dashboard` single-instance auto mode crashed with `_path_exists: path should be string, bytes, os.PathLike or integer, not NoneType`**
  - When `--config` was not passed (default `config.json` auto-fallback or env-var mode) and a single instance was configured, the auto-generated aggregated dashboard step called `MultiInstanceMetrics(args.config)` with `args.config = None`, which crashed inside `os.path.exists`
  - Now uses the resolved config path (same one used by the multi-instance branch). The aggregated cross-instance dashboard is also correctly skipped when `aggregated_view.enabled` is `false` or absent, and always skipped in env-var mode (which has no file to hand to `MultiInstanceMetrics`)
  - The dashboard count line no longer promises `1 aggregated` when none will be generated

- **TLS escape hatches on the quickstart scripts**
  - Fixes `curl: (60) SSL certificate problem: unable to get local issuer certificate` on hosts behind SSL-inspection proxies or with an outdated CA bundle
  - [scripts/coverity-export.sh](scripts/coverity-export.sh): new `--cacert PATH` flag (or `CURL_CA_BUNDLE` / `SSL_CERT_FILE` env var) forwards a trusted CA bundle to every curl call. New `--insecure` flag adds `curl -k` as a last-resort escape hatch, with a warning
  - [scripts/coverity-export.ps1](scripts/coverity-export.ps1): new `-Insecure` switch installs a per-run `ServerCertificateValidationCallback` for the script's `Invoke-RestMethod` / `Invoke-WebRequest` calls, with a warning; nothing outside the script is affected
  - Both TLS options apply only to the GitHub API tag lookup and the binary download — they don't affect the Postgres connection or anything downstream

- **`--workers` / `-Workers` passthrough on the quickstart scripts**
  - [scripts/coverity-export.sh](scripts/coverity-export.sh) gains a `--workers N` flag; [scripts/coverity-export.ps1](scripts/coverity-export.ps1) gains a `-Workers N` parameter
  - Both default to `1` (matching the underlying `coverity-metrics export` default) and are forwarded verbatim as `--workers N` to the binary. The binary still clamps to 1..8; each worker opens its own Postgres connection
  - The banner printed before the run now includes a `Workers : N` line so it's clear what was passed

## [1.0.23] - 2026-08-13

### Added
- **Quiet-by-default output for `coverity-export`**
  - The per-metric `[SKIP] project/metric: No data` lines are no longer printed by default — on large instances they were burying the useful log output under thousands of lines of noise
  - A one-line summary is printed at the end: `[INFO] Skipped N metrics with no data across M project(s). Pass --verbose to see per-metric details.`
  - New `--verbose` / `-v` flag restores the previous per-metric logging when you actually want it
  - `[ERROR]` and `[WARNING]` lines are always shown, so real problems remain visible
  - Quickstart scripts pass through: `--verbose` on `coverity-export.sh`, PowerShell's built-in `-Verbose` common parameter on `coverity-export.ps1`

## [1.0.22] - 2026-08-13

### Added
- **Quickstart scripts for end users (Linux + Windows)**
  - New [scripts/coverity-export.sh](scripts/coverity-export.sh) (bash) and [scripts/coverity-export.ps1](scripts/coverity-export.ps1) (PowerShell) download the coverity-metrics standalone binary for the given release tag from GitHub Releases, set the required `COVERITY_DB_*` environment variables (with placeholder values users edit at the top of each script), and run `coverity-metrics export` — no Python install needed on the host
  - Flags mirror the underlying CLI: `--tag vX.Y.Z` (default: latest, resolved via the GitHub API), `--output`, `--days`, `--project`, `--anonymize`, `--no-snapshots`, `--no-leaderboards`
  - Refuses to run while `COVERITY_DB_PASSWORD` is still the placeholder value so an unedited copy can't accidentally trigger a real export
  - Downloaded binary is cached under `./bin/` next to the script (override with `BIN_DIR` env var / `-BinDir` parameter) so subsequent runs skip the download

- **`coverity-export` and `coverity-dashboard` single-instance configuration via environment variables**
  - When `--config` is not passed (and `--zip-file` is not passed for the dashboard), both tools now look for `COVERITY_DB_HOST`, `COVERITY_DB_NAME`, `COVERITY_DB_USER`, and `COVERITY_DB_PASSWORD` in the environment and run against that instance — no config file needed. Optional: `COVERITY_DB_PORT` (default `5432`), `COVERITY_INSTANCE_NAME` (default `Coverity`)
  - Precedence at startup: (1) explicit `--config <file>`; (2) env vars if all required are set (single-instance, prints an `[INFO]` line); (3) a `config.json` in the current directory (backward-compatible auto-fallback); (4) otherwise exits with an error listing both options
  - Multi-instance configuration is still supported via `--config`; env-var mode is single-instance only
  - For `coverity-dashboard`, ZIP mode (`--zip-file`) is unchanged — it never required DB credentials
  - `coverity-metrics` (the console report CLI) is unchanged and still requires `config.json`

## [1.0.21] - 2026-08-13

### Added
- **PyPI publishing from GitHub Actions on tag push**
  - New `publish-pypi` job in `.github/workflows/build-binaries.yml` builds `sdist` + `wheel` and uploads to PyPI whenever a `v*` tag is pushed, so the PyPI release and the GitHub Release land at the same version at the same time
  - Uses PyPI **Trusted Publishing (OIDC)** by default (no long-lived token in the repo); automatically falls back to a `PYPI_API_TOKEN` repository secret if one is set (job-level `HAS_PYPI_TOKEN` flag decides which publish step runs)
  - Runs under a GitHub `pypi` environment so you can gate the publish behind required reviewers if desired
  - Guardrail step verifies that the pushed tag (`v1.2.3`) matches `coverity_metrics/__version__.py` (`1.2.3`) and fails the workflow if they diverge

- **CHANGELOG-driven GitHub Release body**
  - New "Extract CHANGELOG section for this version" step in the `release` job uses `awk` to slice the section for `${GITHUB_REF_NAME#v}` from `CHANGELOG.md` (from `## [<ver>]` up to the next `## [` heading) into `release-notes.md`
  - The GitHub Release now uses that file as `body_path`, so release notes always mirror the CHANGELOG. Auto-generated "What's Changed" (PR/commit list) is still appended below via `generate_release_notes: true`
  - Falls back to a generic `Release <tag>.` body with a workflow warning if no matching CHANGELOG entry is found

### Changed
- **`release.ps1` simplified to "bump + docs + tag" only**
  - The script no longer builds wheels, uploads to PyPI, verifies installs in a temp venv, or calls the GitHub Releases API — all of that is now done by GitHub Actions on tag push
  - New responsibilities: bump `coverity_metrics/__version__.py`, refresh dates in `CHANGELOG.md` / `RELEASE_NOTES.md`, `git add` those files, commit with `Release v<version>`, push the current branch, then create and push the annotated `v<version>` tag that triggers the CI release workflow
  - Aborts by default if the working tree is dirty (`-AllowDirty` overrides). Tolerates "nothing to commit" so re-runs for the same version don't error out
  - New / renamed flags: `-Remote` (default `origin`), `-Branch` (default = current HEAD), `-CommitMessage`, `-SkipCommit`, `-SkipTag`, `-AllowDirty`. Removed all PyPI / twine / install-verify / GitHub-API / TestPyPI flags
  - `-DryRun` now previews every git command as well, without running any of them

- **`release` job now waits on PyPI publish**
  - The `release` job depends on both `build` and `publish-pypi` (`needs: [build, publish-pypi]`), so the GitHub Release page (with attached Windows/Linux binaries) only appears after PyPI has accepted the upload. Same tag → same version live on PyPI and GitHub simultaneously

## [1.0.20] - 2026-08-11

### Added
- Added `fetch_all` parameter to metrics methods for retrieving all data instead of just top N results
- Enhanced CLI parameter documentation in README

### Changed
- Updated Python library usage examples in README

### Fixed
- Bug fixes and improvements

## [1.0.19] - 2026-08-06

### Added
- **Optional Snapshots (`coverity-export --no-snapshots`)**
  - New `--no-snapshots` opt-out flag on `coverity-export` skips the `snapshot_commands` metric (recorded `cov-build`/`cov-analyze` command lines, invoker, host, platform). Useful when build-machine hostnames, usernames, or filesystem paths embedded in command lines should not leave the environment
  - Project dashboards rendered from the resulting ZIP auto-hide the 📸 Snapshots tab (button + content). No dashboard-side flag needed — the existing template guard on `snapshot_commands` handles it

- **Optional Leaderboards (`coverity-export --no-leaderboards`)**
  - New `--no-leaderboards` opt-out flag on `coverity-export` skips the five leaderboard metrics — `top_projects_by_fix_rate`, `top_projects_by_triage_activity`, `top_users_by_fixes`, `top_triagers`, `most_collaborative_users` — at both instance and project scope. Useful when user identities (usernames, real names, committer info) must not leave the environment, or to shrink export size / runtime
  - `coverity-dashboard` auto-detects the absence of leaderboard data (either because `--no-leaderboards` was used or because the ZIP predates leaderboard export): the 🏆 Leaderboards tab button and its tab content are hidden via a new `has_leaderboards` template flag. No config knob to set on the dashboard side — it just works
  - Individual `--project` dashboards inherit the same behavior; nothing else on the page changes

- **Anonymized exports for safe sharing (`coverity-export --anonymize`)**
  - New `--anonymize` opt-in flag on `coverity-export` replaces every real project name with a sequential `project_NNN` id and every real stream name with `stream_NNN` inside the produced ZIP — directory names, `metadata.json` (`projects` list + `project_specific_exports` keys), and every `project_name`/`stream_name` column in the exported JSON files are all rewritten in one pass
  - The reverse mapping is written to a **sibling** file next to the ZIP: `coverity_export_<instance>_<timestamp>.mapping.json`. The ZIP alone cannot be de-anonymized — keep the mapping file private
  - Optional `--mapping-file <path>` loads an existing mapping so ids stay stable across re-exports (same project always gets the same `project_NNN`). New projects get the next available id and the (extended) mapping is written back to the same path
  - New `coverity_metrics.anonymizer.Anonymizer` module provides the underlying `project_id()` / `stream_id()` / `apply_to_dataframe()` / `save()` / `load()` primitives (unit tests in `test_anonymizer.py`)
  - Instance names, host, database, and user/committer names are **not** anonymized (out of scope for this release)
  - Dashboard side is untouched: an anonymized ZIP is just a ZIP with cryptic names, and `coverity-dashboard` renders `project_001`, `stream_001`, … as-is

- **Sort control on the OWASP Top 10:2025 category cards**
  - New toolbar above the category cards on project dashboards lets you re-order the ten cards in-place: `Category (A01 → A10)` (default) or `Priority Score (highest first)`
  - Sort is entirely client-side via `data-category` / `data-priority` attributes on each card and a small `sortOwaspCards()` function — no re-render, no server round-trip. Ties on priority fall back to A01→A10 for a stable order
  - Priority Score = `defects × Exploit × Impact ÷ 100`, where `Exploit` and `Impact` are the **Avg Weighted Exploit** and **Avg Weighted Impact** columns from each category's Score table on <https://owasp.org/Top10/2025/> (CVSS-derived, 0–10). Attribution is shown to the right of the toolbar
  - Interpretation: A03 (Software Supply Chain Failures) has the highest per-defect multiplier (0.427) because Exploit=8.17, Impact=5.23 — one supply-chain defect ≈ 2.2× the risk of one Broken-Access-Control defect (0.270). This gives teams evidence-based ordering rather than "fix A01 first because it's #1"

- **Exploit / Impact / Priority mini-badges on every FAILED category card**
  - Each FAILED card (A01…A10) now renders three additional inline badges next to the High/Medium/Low severity badges: `Exploit: X.XX`, `Impact: Y.YY`, `Priority: Z.Z`, styled with the existing `severity-badge severity-{high,medium,low}` classes (thresholds — Exploit: ≥7.5 high / 5.0–7.5 medium / else low; Impact: ≥4.5 / 3.0–4.5 / else)
  - PASS cards (0 defects) intentionally omit these badges to keep the "everything green" view uncluttered

### Changed
- **`OWASP_TOP_10_2025` entries now carry a `score_data` sub-dict**
  - Every category now has `"score_data": {"exploit_score": float, "impact_score": float}` alongside the existing `description` and `cwe_ids` fields. Values are copied verbatim from the "Avg Weighted Exploit" and "Avg Weighted Impact" columns of each category's Score table on owasp.org/Top10/2025/
  - `get_owasp_top10_metrics()` in `metrics.py` now emits three new DataFrame columns (`exploit_score`, `impact_score`, `priority_score`); existing columns and the A01→A10 sort order are unchanged
  - Public helpers `get_owasp_category_for_cwe()` and `get_all_owasp_categories()` untouched — no downstream call-sites needed to change

- **Sortable columns on the instance-level "Defects by Project" table**
  - Column headers (Project/Stream Name, Total Defects, Active, Fixed, Dismissed) are now clickable; click toggles ascending/descending order using the existing generic `sortTable()` helper
  - Also applies to the "Defects by Stream" variant of the same table on project dashboards
  - Numeric columns sort numerically (extracting digits from the badge text); the name column sorts as text via `localeCompare`

- **Dismissed defects column on "Defects by Project / by Stream" table**
  - New `Dismissed` badge column (styled `severity-medium`, sortable) added to both project and instance dashboards
  - Backed by `dismissed_defects` in `CoverityMetrics.get_total_defects_by_project()` — counts rows whose classification is `False Positive` or `Intentional`
  - Table tooltip updated to note that Active / Fixed / Dismissed are now mutually exclusive and sum to Total

- **Avg Scans / Week on the "Scan Activity Over Time" section**
  - Project and instance dashboards render two summary cards ("Avg Scans / Week", "Total Scans") above the chart. Computed by new `_compute_avg_scans_per_week(scan_activity_trend, days)` helper in the dashboard CLI as `total_scans / span_weeks`, where `span_weeks` is the distance between the first and last observed scan bucket (floored at one week). Using the active span rather than the full `--days` window keeps sparse legacy projects from rounding to 0 (e.g. 9 scans across a ~9-day span with `--days 3650` now renders 7.0, not 0.0). Falls back to `days / 7` when `period` values are missing or unparseable
  - Multi-instance aggregated dashboard adds a per-instance summary table (Instance / Total Scans / Avg Scans/Week) above `#agg-scan-activity-chart`, with a color swatch matching each instance's line in the chart. Enrichment done in `generate_aggregated_dashboard` (reuses the same helper)

### Changed
- **`fixed_defects` no longer double-counts dismissed defects**
  - `get_total_defects_by_project()` previously counted "False Positive" and "Intentional" as *both* fixed and dismissed, which broke the invariant `active + fixed + dismissed == total`
  - `fixed_defects` is now strictly `defect_state = 'Fixed'` (excluding dismissed); dismissed lives only in the new `dismissed_defects` column

### Fixed
- **`--anonymize` mapping file contained phantom `project_NNN` entries for stream names**
  - `get_total_defects_by_project()` re-uses the alias `SELECT s.name AS project_name` when scoped to a single project — the `project_name` column then holds *stream* names, not project names. The anonymizer was routing those values through `project_id()` and creating a new `project_NNN` entry per stream, inflating the mapping (e.g. 645 real projects grew into 1,652 project entries in a full production export)
  - `Anonymizer.apply_to_dataframe` now accepts a per-metric `_EXTRA_COLUMNS` override: at single-project scope, `total_defects_by_project`'s `project_name` column is treated as a stream, so those names map to `stream_NNN` and the projects map contains only real projects
  - `export_instance_to_json` also switches to single-project semantics when `--project X` selects exactly one project (that mode causes several metrics — `total_defects_by_project`, `top_projects_by_classification` — to emit stream-per-row data under project-column aliases even at instance scope)
  - `pip install -e .` is required to pick this up if you had previously done `pip install .`. Existing `.mapping.json` files carrying phantom entries are unusable as `--mapping-file` inputs — delete them so a fresh mapping is built

- **`owasp_mapping.py` was OWASP Top 10:2021 spec mislabeled as 2025**
  - Category strings claimed `A01:2025`–`A10:2025` but content matched the 2021 ranking — e.g. `A03:2025-Injection`, `A10:2025-Server-Side Request Forgery`, `A09:2025-Security Logging and Monitoring Failures`, none of which are correct for 2025
  - Fully rewrote against https://owasp.org/Top10/2025/. All 10 categories now match the official 2025 ranking and CWE lists exactly (249 unique CWEs total; per-category counts verified against each page's Score table: 40/16/6/32/37/39/36/14/5/24)
  - Key semantic corrections: **CWE-476 (NULL Pointer Dereference)** now correctly maps to `A10:2025-Mishandling of Exceptional Conditions` (new 2025 category) instead of being unmapped; **CWE-918 (SSRF)** now maps to `A01:2025-Broken Access Control` (SSRF folded into A01 for 2025); `A03` is now `Software Supply Chain Failures` (2021 A06 broadened); `A06` is now `Insecure Design` (moved down from 2021 A04); the 2021 categories `Vulnerable and Outdated Components` (was A06) and `SSRF` (was A10) are gone
  - `OWASP_TOP_10_2025` variable name and public helpers `get_owasp_category_for_cwe()` / `get_all_owasp_categories()` preserved — no downstream callers in `metrics.py` had to change

- **`release.ps1` post-install CLI verification failed with "not recognized as an internal or external command"**
  - `Invoke-Step` runs its command via `cmd.exe /c $Command`. When the venv path had spaces or was on the fallback `.pkgtest_<timestamp>` path (used when the primary `.pkgtest` couldn't be deleted), cmd.exe's quote-stripping mangled `"C:\...\coverity-dashboard.exe" --help` and reported the whole quoted path as an unknown command
  - The two CLI verification calls at the end of the script now bypass `Invoke-Step` and invoke the .exe directly with PowerShell's `&` operator, which handles paths with spaces natively. Exit codes are still checked and propagated as before
  - Note: the rest of the release (build, upload, tag, GitHub release) had already completed before the old verify step failed, so 1.0.18 was actually published — this fix simply keeps the verification step from producing a spurious failure on subsequent releases

## [1.0.18] - 2026-08-04

### Fixed
- **Daily Fix Efficiency % always showed 0% when fixes and introductions happened on different days**
  - `get_defect_velocity_trend` computed `fix_efficiency_pct = Fixed / New * 100` with an early `WHEN new_count = 0 THEN 0` branch, so any day that had fixes but no newly-introduced defects collapsed to 0% — which is the common case, since fixes rarely land in the same daily snapshot as the defects they resolve
  - The dashboard tooltip already promised the correct formula: `Fixes / (Fixes + Introductions) × 100%`. The SQL now matches: `Fixed / (New + Fixed) * 100`, with a single divide-by-zero guard when both are 0
  - Real-world example: `example-project` — 5 new defects introduced 2023-05-08, all 5 fixed 2023-05-17. Old behaviour: fix efficiency = 0% on every row of the trend. New behaviour: 2023-05-17 correctly shows 100%, matching the aggregate `fix_rate_metrics.fix_rate_percentage = 100%`

## [1.0.17] - 2026-08-04

### Added
- **Scan Activity Over Time Chart**
  - New Trends & Progress section on every project and instance dashboard showing snapshot/commit counts bucketed over time (daily for per-project, weekly for instance-wide)
  - Secondary y-axis overlays unique committers per bucket so the chart tells both "how often" and "who"
  - Aggregated multi-instance dashboard adds a per-instance overlay chart — one colored line per instance — for cross-instance cadence comparison
  - Backed by new `CoverityMetrics.get_scan_activity_trend(days, granularity)` and `MultiInstanceMetrics.get_aggregated_scan_activity(days, granularity)`
  - ZIP exports now include `scan_activity_trend.json` at both project and instance levels; `ZipDataLoader` exposes `get_scan_activity_trend()` and returns an empty DataFrame gracefully when reading pre-1.0.17 ZIPs

- **Parallel Per-Project Export & Dashboard Generation**
  - New `--workers N` (`-w`) flag on both `coverity-export` and `coverity-dashboard` — default 1, clamped to 1–8
  - In database mode each worker gets its own `CoverityMetrics` instance (and therefore its own Postgres connection); psycopg2 connections aren't thread-safe, so no sharing
  - In ZIP mode each worker gets its own `ZipDataLoader` (ZipFile handles aren't thread-safe)
  - Auto-mode dashboard generation and per-instance export loops both parallelized with `concurrent.futures.ThreadPoolExecutor`
  - Typical wins: 4–6× at `--workers 4` for the database export path, ~2–3× for the ZIP dashboard path
  - Per-project exceptions are logged and the loop continues, matching current behaviour

- **Execution Time Reporting**
  - Both `coverity-export` and `coverity-dashboard` print `Total execution time: …` at the end (via a `finally` block, so it fires even on failure)
  - Export additionally prints per-instance timing, e.g. `Time: 4m 12.3s for 645 projects (~0.39s/project)`
  - Human-readable format: `8.7s`, `2m 5.3s`, or `1h 15m 23s`

- **`--version` Flag on `coverity-dashboard`**
  - Prints `coverity-dashboard version: X.Y.Z` and exits. Brings the dashboard CLI in line with `coverity-export` and `coverity-metrics`, which already supported `--version`. Handler short-circuits before the timing wrapper so no execution-time line is printed.

- **📸 Snapshots Tab on Project Dashboards — Recent Analysis Command Lines**
  - New project-only tab (📸 Snapshots) shows the exact `cov-build` and `cov-analyze` invocations recorded for the most recent 10 snapshots on the project — mirrors the "Command Line" data shown per snapshot in the Coverity Connect UI
  - Each snapshot is a collapsible entry displaying stream, timestamp, invoker (user), host, and platform; expanding reveals a per-element block (`Build / Capture` and `Static Analysis`) with runtime, success/failure counts, and the full command in a preformatted block
  - Backed by new `CoverityMetrics.get_snapshot_commands(limit=20)` which joins `snapshot` → `snapshot_element` and filters by project via `project_stream`/`project`
  - ZIP exports now include `snapshot_commands.json` under `{instance}/{project}/`; `ZipDataLoader.get_snapshot_commands()` reads it and returns an empty DataFrame gracefully when opening pre-1.0.17 ZIPs
  - Tab button and section are hidden automatically when there are no command rows to show (e.g. instance-level dashboards or projects with no committed snapshots)

### Changed
- **Instance-scoped `CoverityMetrics` reuse across projects**
  - Both the export CLI and the dashboard CLI now build one `CoverityMetrics` per instance and rescope via the `.project_name` property between projects
  - Eliminates ~N-1 redundant Postgres connect + auth handshakes per instance (previously one per project)
  - Redundant `get_available_projects()` call at the top of the per-instance export loop removed
- **Jinja `Environment` and inline CSS cached at module scope**
  - `Environment(loader=FileSystemLoader(...))`, template loading, and the inline CSS payload are now built once per process and reused across every project dashboard render, instead of re-created hundreds of times
- **"Scan Activity Over Time" empty-state message**
  - When there are no snapshots in the analysed window, project and instance dashboards now show an inline info alert ("No scan activity in the last N days") instead of silently hiding the section — makes it clear the metric ran and returned nothing, versus the section being disabled
- **Single-source-of-truth for the package version**
  - `pyproject.toml` now uses `dynamic = ["version"]` + `[tool.setuptools.dynamic] version = {attr = "coverity_metrics.__version__.__version__"}` — the wheel metadata is stamped from `__version__.py` at build time, so future releases only need to bump one file

### Fixed
- **Graceful DB errors**
  - `CoverityDatabase.execute_query()` and `execute_query_dict()` now wrap the query with `try/except`, log a warning via the module logger, roll the connection back, and return `[]` on any error. Callers receive an empty DataFrame instead of a traceback; the process no longer aborts if a single query fails
- **Division-by-zero in leaderboard queries**
  - `avg_fixes_per_day` in `get_top_projects_by_fix_rate` wrapped in `NULLIF(EXTRACT(EPOCH FROM ...), 0)` so projects with a single snapshot or same-timestamp snapshots return `NULL` instead of raising `division by zero`
  - Audited every other SQL division in `metrics.py` and `multi_instance_metrics.py` — all remaining sites are either dividing by a constant, guarded by `CASE WHEN ... > 0`, wrapped in `NULLIF`, or guarded by a Python `if x > 0` check
- **Jinja `|round()` on `None` values**
  - Every leaderboard cell that reads from a `NULLIF`-guarded SQL column (`avg_fixes_per_day`, `avg_triage_per_day`, `avg_comments_per_day`, `triage_percentage`) now uses `{{ field|round(2) if field is not none else 'N/A' }}` — fixes crashes when a NULLIF returns `NULL` and the template tries to round it
  - Aggregated dashboard's per-instance `triage_completion` fixed at the source (`multi_instance_metrics.py`) — `dict.get(k, 0)` returns `None` when the key exists with value `None`, so callers now use `.get(k) or 0` to convert `None`/missing to `0`
- **`AttributeError: 'ZipDataLoader' object has no attribute 'get_scan_activity_trend'`** when opening a dashboard from a pre-1.0.17 ZIP export — `ZipDataLoader` gained the method and returns an empty DataFrame if the metric isn't in the ZIP

- **Ctrl+C responsiveness during parallel runs**
  - `ThreadPoolExecutor`'s implicit `shutdown(wait=True)` at the `with` block exit was blocking Ctrl+C until every in-flight worker finished — on a 645-project run that made the CLI look frozen for minutes
  - All three parallel sites (export, dashboard DB-mode, dashboard ZIP-mode) now build the executor explicitly, catch `KeyboardInterrupt` around the `as_completed` loop, cancel every pending future, call `executor.shutdown(wait=False, cancel_futures=True)`, and re-raise
  - Both `coverity-export` and `coverity-dashboard` catch `KeyboardInterrupt` at the top level and exit cleanly with code 130 (`[INTERRUPTED] Aborted by user.`)
  - Effect: first Ctrl+C now drops all queued tasks immediately; only currently-executing DB queries or renders need to finish (typically seconds). A second Ctrl+C hard-kills the process.

- **Individual Contributors leaderboards ignored `--days`**
  - All five leaderboard queries in `dashboard.py` were hardcoded to `days=30`, so a dashboard generated with `--days 3650` still showed "Last 30 Days" cards. Now `top_projects_by_fix_rate`, `top_projects_by_triage`, `top_users_by_fixes`, `top_triagers`, and `most_collaborative_users` all pass the CLI-supplied `days` value
  - Template subtitles and tooltips replaced literal "Last 30 Days" with `{{ trend_period_text }}` so the cards match the dashboard's actual analysis window
  - Removed stale "improvement percentage (last 90 days)" fragment from the Project Performance tooltip — the Most Improved card was removed in 1.0.13
- **`get_top_users_by_fixes` did not filter by the `days` window at all**
  - The SQL for Top Fixers ignored the `days` parameter entirely — it aggregated all history regardless of the requested window
  - Added `AND ts.date_created >= CURRENT_DATE - INTERVAL '%s days'` to the `last_triagers` CTE in both the project and instance branches, and threaded `days` into the parameter tuples
- **Individual Contributors on project ZIP dashboards showed instance-wide rankings**
  - `ZipDataLoader.get_top_users_by_fixes`, `get_top_triagers`, and `get_most_collaborative_users` called `_read_json_from_zip(self._get_metric_file(...))` directly, bypassing `self.project_name`, so project-level dashboards always displayed instance-wide user rankings
  - Switched all three methods to `_read_metric_json(...)`, which checks `{instance}/{project}/{metric}.json` first and falls back to empty when the project file is absent — matching how other project-scoped metrics behave
  - `export_project_specific_metrics` now writes `top_users_by_fixes.json`, `top_triagers.json`, and `most_collaborative_users.json` under `{instance}/{project}/` so the project-scoped files exist in new ZIPs. **Pre-1.0.17 ZIPs won't contain these files**, so project user leaderboards will be hidden until the ZIP is re-exported
  - Instance-level and project-level leaderboard exports now use the CLI `days` value instead of hardcoded 30
- **Cached dashboard path dropped the Individual Contributors cards entirely**
  - `_collect_and_cache_metrics` in `dashboard.py` was setting `top_users_by_fixes`, `top_triagers`, and `most_collaborative_users` to empty lists with an outdated "not available without defect_triage_history table" comment — so every cached dashboard hid the Individual Contributors section
  - Replaced with real calls (`metrics.get_top_users_by_fixes(days=days, limit=10)`, etc.) and updated `top_projects_by_fix_rate` / `top_projects_by_triage_activity` in the same block to use `days=days` instead of hardcoded 30
- **Overview tab "Active Defects" card counted False Positive and Intentional as active**
  - `get_overall_summary` computed `total_defects` and `high_severity_defects` from `stream_defect` with only `fixed_snapshot_element_id IS NULL`, so dismissed defects (classified as `False Positive` or `Intentional`) were included even though the card's tooltip promised they were excluded and the Defects by Stream table's `active_defects` column already excluded them
  - Both the project-scoped and global branches now `LEFT JOIN defect_triage` + `dynamic_enum` (`dtype = 'Cls'`) and add `AND (de_cls.name NOT IN ('False Positive', 'Intentional') OR de_cls.name IS NULL)`, making the Overview card match the rest of the dashboard
  - Example: a project with 162 stream_defects where 162 were classified as False Positive previously showed `Active Defects: 162`; now correctly shows `0`
- **Dismissed defects (False Positive / Intentional) now treated as fixed EVERYWHERE**
  - Extended the same triage-classification exclusion to every remaining query that counted "outstanding" defects, so all Overview / Hotspots / Aging / Triage / OWASP / CWE metrics now agree on what counts as active
  - Updated queries: `get_defects_by_severity`, `get_defects_by_checker_category`, `get_defects_by_checker_name`, `get_defect_density_by_project`, `get_file_hotspots`, `get_triage_trends`, `get_defect_trend_summary` (current_state CTE), `get_defect_aging_distribution`, `get_triage_progress_summary`, `get_top_projects_by_triage_activity`, `get_owasp_top10_metrics`, `get_owasp_category_details`, `get_cwe_top25_metrics`, `get_cwe_top25_details`
  - Intentionally **not** changed: `get_checker_classification_breakdown` and `get_top_projects_by_classification` — these metrics are *about* the classification distribution itself (they surface noisy checkers / projects that dismiss a lot) and would produce empty results if dismissed were filtered out
  - Also intentionally not changed: the triaged-fix CTEs in `get_defect_trends`, `get_fix_rate_metrics`, `get_defect_velocity_trend`, `get_cumulative_defect_trend`, `get_defect_trend_summary` (period totals) — these deliberately *include* dismissed defects on the "fixed" side of the ledger, which is what the fix rate metric is supposed to show
  - Real-world example: `example-project` (97 stream_defects with 96 classified as FP/Intentional) previously showed 97 in every Overview chart; now correctly shows 1 truly-active defect everywhere
  - **Follow-up refinement**: Five of these charts were reverted to still include dismissed because they exist specifically to show *what Coverity found*, not just what remains actionable — see next entry
- **Reverted dismissed-exclusion on five "raw defect" visibility charts**
  - `get_defects_by_severity`, `get_defects_by_checker_category`, `get_defects_by_checker_name`, `get_defect_density_by_project`, and `get_triage_progress_summary` now include dismissed defects again
  - Rationale: these are Overview / Trend & Progress charts that answer "which severities / categories / checkers is Coverity firing on?" and "how much has been classified?" — hiding dismissed makes them incomplete. In particular, `get_triage_progress_summary` was showing `total_defects = 0` for projects where every defect had been triaged as FP/Intentional, making the Current Triage Progress card look like there was nothing to see
  - "Active only" is still enforced on the metrics whose purpose is remediation load: Overview `Active Defects` card, File Hotspots, Defect Aging, Triage Trends (per-stream classification bars of *outstanding* defects), OWASP Top 10, CWE Top 25, and the current-outstanding count in `get_defect_trend_summary`
- **"Outstanding defect" semantic corrected across every active-defect query — `stream_defect.fixed_snapshot_element_id` is unreliable**
  - Discovered `fixed_snapshot_element_id IS NULL` misses defects that were once removed from code but then re-appeared in a later snapshot: Coverity does not clear the field when the defect returns, so counts based purely on this column understate outstanding defects. Coverity Connect's UI uses the `last_detected_snapshot` table instead — a defect is currently outstanding iff its `last_detected_snapshot.detected_snapshot_id` equals the latest non-deleted `snapshot.id` for its stream
  - Introduced three class constants on `CoverityMetrics` that codify the correct pattern: `_ACTIVE_JOIN_SQL` (join `last_detected_snapshot` + per-stream max snapshot), `_ACTIVE_COND_SQL` (`lds.detected_snapshot_id = sn_latest.latest_snap_id`), and `_FIXED_COND_SQL` (its inverse). Every active-defect query now injects these instead of relying on `fixed_snapshot_element_id`
  - Rewrote all ~20 active-defect SQL sites in `metrics.py` to use the new pattern: `get_total_defects_by_project`, `get_defects_by_severity`, `get_defects_by_checker_category`, `get_defects_by_checker_name`, `get_defect_density_by_project`, `get_overall_summary` (project + global branches), `get_file_hotspots`, `get_triage_trends`, `get_checker_classification_breakdown`, `get_top_projects_by_classification`, `get_fix_rate_metrics` (all three CTEs), `get_defect_velocity_trend`, `get_cumulative_defect_trend`, `get_defect_trend_summary` (period_triaged + current_state), `get_defect_aging_distribution`, `get_triage_progress_summary`, `get_technical_debt_summary`, `get_top_projects_by_fix_rate`, `get_top_projects_by_triage`, `get_top_users_by_fixes` (project + global), `get_owasp_top10_metrics`, `get_owasp_category_details`, `get_cwe_top25_metrics`, `get_cwe_top25_details`
  - `get_triage_progress_summary` was additionally reshaped to start `FROM stream_defect sd` (was `FROM defect_triage dt` with a `LEFT JOIN` to `sd`), so orphan triages that never belonged to a currently-outstanding defect no longer inflate the totals
  - Real-world example: `example-project` — Coverity UI shows 2 outstanding defects (CID 38907 Intentional, CID 39378 Unclassified). Old behaviour: `get_triage_progress_summary.total_defects = 1` (CID 39378 hidden because its `fixed_snapshot_element_id` was stale). New behaviour: `total_defects = 2`, matching the UI
- **Function Complexity Distribution leaked instance-wide numbers into project dashboards**
  - `get_function_complexity_distribution` and `get_most_complex_functions` had no project filter at all — every project's ZIP export and DB dashboard showed the *instance-wide* complexity histogram / top-N list, so projects with zero streams still displayed thousands of functions
  - Both queries now join `stream_file` → `stream_element` → `stream` → `project_stream` → `project` when `_project_names` is set and filter with `AND p.name = ANY(%s)`. Projects without streams now correctly return empty
  - Pre-1.0.17 ZIPs still contain the leaky per-project `function_complexity_distribution.json` files — re-export with 1.0.17+ to get correct per-project numbers

## [1.0.16] - 2026-05-05

### Added
- **`python -m coverity_metrics` Module Support**: The package can now be run as a Python module — `python -m coverity_metrics dashboard`, `python -m coverity_metrics export`, `python -m coverity_metrics report`. Added `__main__.py` which dispatches to the appropriate CLI entry point, stripping the subcommand from `sys.argv` so all existing arguments pass through unchanged

### Documentation
- **Multi-Project `--project` Parameter**: Documented that `--project` accepts comma-separated values for filtering multiple projects simultaneously (e.g. `--project "AppA,AppB,AppC"`); updated README parameter table, CLI examples, and USAGE_GUIDE
- Updated README, USAGE_GUIDE with `python -m coverity_metrics` usage examples

## [1.0.15] - 2026-05-05

### Fixed
- **Project-Level Metrics in ZIP Dashboards**
  - Fixed "Top Analysis Versions Used" and other metrics showing instance-level data on project-level reports generated from ZIP files
  - Updated 8 `ZipDataLoader` methods to properly check for project-specific data files: `get_analysis_versions`, `get_function_complexity_distribution`, `get_snapshot_performance`, `get_commit_time_statistics`, `get_commit_activity_patterns`, `get_defect_discovery_rate`, `get_defect_velocity_trend`, `get_cumulative_defect_trend`
  - Added missing project-level metrics to export configuration so they are included in ZIP exports
  - Project dashboards now correctly display project-specific analysis versions, snapshot performance, and commit activity instead of instance-wide aggregates
- **Negative Database Uptime**
  - Fixed database uptime showing negative values (e.g., "-1d 23h 24m") due to timezone handling issues
  - Updated `get_instance_info` to use UTC consistently for both current time and PostgreSQL start time
  - Added timezone-aware conversion using `.astimezone(timezone.utc)` to handle timezone offsets correctly
  - Added guard against negative uptimes with "Invalid (negative)" display for edge cases
  - Database uptime now calculates correctly regardless of database timezone or system local timezone

## [1.0.14] - 2026-03-19

### Added
- Added `fetch_all` parameter to metrics methods for retrieving all data instead of just top N results
- Enhanced CLI parameter documentation in README

### Changed
- Updated Python library usage examples in README

### Fixed
- Bug fixes and improvements

## [1.0.13] - 2026-03-13

### Changed
- **Removed "Most Improved" Leaderboard Card**
  - The "Most Improved" leaderboard card has been removed from the Team Leaderboards section
  - Improvement percentage was unreliable for sparse snapshot data (projects with only one snapshot had no meaningful baseline to compare against)
  - Removed the corresponding `get_most_improved_projects` call from all dashboard generation paths (`dashboard.py`) and from the ZIP export config (`export.py`)
  - Removed the "Improvement" entry from the Leaderboard Metrics Explained legend in the dashboard template
  - The leaderboard section visibility condition (`{% if ... %}`) updated accordingly

### Fixed
- **`most_improved_projects` No Longer Exported to ZIP**
  - Removed from `export.py` metric config so ZIP archives are no longer populated with data that was not being displayed

## [1.0.12] - 2026-03-05

### Fixed
- **Stale `~overity_metrics` dist-info Artefact**
  - An interrupted install left a `~overity_metrics-1.0.8.dist-info` directory in site-packages, causing pip to emit `WARNING: Ignoring invalid distribution ~overity-metrics` on every invocation
  - Removed the corrupted directory; no source code changes

## [1.0.11] - 2026-03-05

### Fixed
- **PostgreSQL `ROUND` Compatibility in `get_top_projects_by_fix_rate`**
  - `EXTRACT(EPOCH FROM ...)` returns `double precision`; dividing `numeric` by it produces `double precision`, for which `ROUND(x, integer)` is undefined in PostgreSQL
  - Added `::numeric` cast to the `EXTRACT` expression in `metrics.py` so `ROUND(defects_fixed::numeric / EXTRACT(...)::numeric * 86400, 2)` resolves correctly
  - Resolves `psycopg2.errors.UndefinedFunction: function round(double precision, integer) does not exist` crash on dashboard generation

## [1.0.10] - 2026-03-04

### Changed
- **Dependency Upgrades**
  - `psycopg2-binary` `>=2.9.0` → `>=2.9.11`
  - `pandas` `>=2.0.0` → `>=3.0.1`
  - `matplotlib` `>=3.7.0` → `>=3.10.8`
  - `seaborn` `>=0.12.0` → `>=0.13.2`
  - `python-dateutil` `>=2.8.0` → `>=2.9.0.post0`
  - `openpyxl` `>=3.1.0` → `>=3.1.5`
  - `jinja2` `>=3.1.0` → `>=3.1.6`
  - `plotly` `>=5.18.0` → `>=6.6.0`
  - `tqdm` `>=4.66.0` → `>=4.67.3`

- **Project Structure Documentation**
  - Refactored project structure for improved organization and clarity
  - Updated README with new file paths and project layout reflecting the current structure

- **Presentation Guide**
  - Updated `PRESENTATION_GUIDE.md` with Python script option for generating presentations
  - Revised slide structure details for improved clarity and usability

## [1.0.9] - 2026-03-03

### Fixed
- **Missing Classification Charts in ZIP-based Dashboards**
  - `checker_classification_breakdown` and `top_projects_by_classification` were never written to ZIP export files
  - Both metrics are now exported at instance level and project level in `export.py`
  - `ZipDataLoader` getter methods already existed and read from the correct JSON paths — only the export side was missing
  - Dashboards generated with `--zip-file` now include the "Checker Classification Breakdown" and "Top Projects/Streams by Triage Classification" sections

- **`--track-progress` and `--resume` Were No-ops**
  - `ProgressTracker` class in `metrics_cache.py` was fully implemented but never wired into dashboard generation
  - `--track-progress` now creates a progress session before generation, prints the session ID, and records each completed dashboard
  - `--resume SESSION_ID` now loads the completed set from the session file and skips already-generated dashboards, printing `[SKIP]` for each
  - All 7 generation paths in `dashboard.py` are covered: single/multi-instance × specific/all projects × aggregated
  - Label scheme: `"Aggregated View"` / `"{instance}"` / `"{instance} - {project}"`

- **Hardcoded "Last 90 Days" in Aggregated Dashboard**
  - Section title, card labels (`Total New (90d)` / `Total Fixed (90d)`), Trends by Instance table headers, and tooltip texts all showed a hardcoded 90 regardless of the `--days` argument
  - All 5 occurrences in `dashboard_aggregated.html` replaced with `{{ trend_period_text }}` / `{{ trend_period_text|lower }}`
  - `generate_aggregated_dashboard()` already passed `trend_period_text=f"Last {days} Days"` — only the template was stale

## [1.0.8] - 2026-03-02

### Fixed
- **OWASP Top 10 Summary / Detail Count Inconsistency**
  - Fixed bug where "Total Defects" in the OWASP category summary did not match the defect table row count and CWE count shown below it
  - Example: A09 showed "Total Defects: 5", "Defects (6 total)", and "1 CWE mapped" when the table actually listed 6 defects across 2 different CWEs
  - Root cause 1: `cwe_to_owasp` was a flat dict — CWEs listed in multiple OWASP categories were silently dropped for all but the last category encountered (last-writer-wins). CWE-918 appears in both A09 and A10; because A10 is iterated last it stole the defects from A09's summary while A09's detail query still correctly included them.
  - Root cause 2: Summary used `COUNT(DISTINCT sd.id)` (physical stream-defect rows) while the detail table used `DISTINCT ON (sd.merged_defect_id)` (logical merged defects), so counts diverged for merged duplicates.
  - Fix: Changed `cwe_to_owasp` to a multi-value mapping (`CWE → [list of categories]`) so every shared CWE contributes to all matching categories
  - Fix: Changed summary SQL to `COUNT(DISTINCT sd.merged_defect_id)` with `AND sd.merged_defect_id IS NOT NULL` to match detail-table deduplication logic

## [1.0.7] - 2026-02-25

### Added
- **Script Execution Time**
  - Script now prints total execution time after dashboard generation

### Fixed
- **Instance-Level Active Users Deduplication**
  - Instance-level "Active Users" now deduplicates by activity (triage, comment, commit) and matches project-level logic
- **Dashboard Bug: Active Users Count**
  - Dashboard now displays correct "Active Users" count at all levels
- **HTML Escaping for Defect Fields**
  - Defect file/function fields are now HTML-escaped to prevent invalid HTML/JS errors in dashboards

## [1.0.6] - 2026-02-24

### Fixed
- **Project-Level Dashboard Data Filtering from ZIP Files**
  - Fixed issue where project-level dashboards generated from ZIP files showed instance-level aggregate data
  - Example: Project dashboard previously showed 90 defects (instance total) instead of 5 defects (project actual)
  - Root cause: Export only created project-level files for OWASP/CWE metrics, not core metrics
  - Solution:
    - Updated `export.py`: Now exports complete project-specific versions of all core metrics
      - overall_summary.json, defects_by_severity.json, defect_trends.json
      - triage_progress_summary.json, fix_rate_metrics.json, defect_aging_distribution.json
      - technical_debt_summary.json, and all other dashboard metrics
    - Updated `zip_data_loader.py`: Added intelligent file path resolution
      - New `_read_metric_json()` method checks for project-specific files first
      - Falls back to instance-level files if project file doesn't exist
      - All metric getter methods now use this smart lookup
  - ZIP structure now includes: `{instance}/{project}/{metric}.json` for all metrics
  - Project dashboards from ZIP files now correctly show filtered data matching database mode

- **Triage Progress Aggregation Discrepancy**
  - Fixed inconsistency between database and ZIP-based aggregated dashboards
  - Database showed: 36 Classified, 234 Unclassified, 13.3% Completion Ã¢Å“â€¦
  - ZIP showed (before fix): 57 Classified, 213 Unclassified, 21.1% Completion Ã¢ÂÅ’
  - Root cause: Aggregation incorrectly summed triage state counts including `action_assigned_count`
    - Problem: `action_assigned_count` includes defects with actions but still marked as "Unclassified"
    - The `classified_count` field correctly counts only actually classified defects
  - Solution: Changed aggregation in `dashboard.py` to use `total_triaged` (sum of `classified_count`) instead of `sum(triage_by_state_agg.values())`
  - ZIP and database sources now produce identical triage statistics

### Changed
- **Export Behavior - Separate ZIP Files per Instance**
  - `coverity-export` now creates a **separate ZIP file for each configured instance** instead of a single combined ZIP
  - Each ZIP file is named: `coverity_export_{InstanceName}_{timestamp}.zip`
  - Benefits:
    - Easier to share individual instance data
    - Smaller file sizes for selective distribution
    - Better organization and identification
    - Supports selective instance transfers
  - Multi-ZIP aggregation still supported: provide multiple ZIPs to `coverity-dashboard --zip-file`
  - Example: Config with 3 instances now creates 3 separate ZIPs:
    - `coverity_export_Production_20260224_113111.zip`
    - `coverity_export_Development_20260224_113111.zip`
    - `coverity_export_Emergency_20260224_113111.zip`

### Added
- **Aggregated Dashboard from ZIP Files**
  - `coverity-dashboard --zip-file` now **always generates an aggregated dashboard** (`dashboard_aggregated.html`)
  - Works with both single and multiple ZIP files
  - Aggregated dashboard shows:
    - Combined metrics across all instances in ZIP file(s)
    - Defects by instance breakdown
    - Aggregated severity distribution
    - Total defect counts and fix rates
  - Single ZIP: Generates 1 aggregated + instance/project dashboards
  - Multiple ZIPs: Generates 1 aggregated + all instance/project dashboards
  - Example: 3 ZIP files Ã¢â€ â€™ 16 dashboards total (1 aggregated + 15 instance/project)
  - **Automatic color assignment**: Each instance gets a distinct color in aggregated view (red, blue, green, orange, etc.)
    - No need for config.json when using ZIP files - colors are auto-assigned
    - 15 distinct colors available, cycles if more instances

## [1.0.5] - 2026-02-20

### Enhanced
- **OWASP Top 10 2025 Report - Complete Security Coverage**
  - Now displays all 10 OWASP categories regardless of whether defects exist
  - Added PASS/FAILED status badges for each category:
    - ÃƒÂ°Ã…Â¸Ã…Â¸Ã‚Â¢ **PASS**: No defects found for this category (green badge, non-clickable)
    - ÃƒÂ°Ã…Â¸Ã¢â‚¬ÂÃ‚Â´ **FAILED**: Has defects mapped to this category (red badge, clickable to expand)
  - Visual differentiation:
    - FAILED rows: Clickable with red-tinted background and pointer cursor
    - PASS rows: Non-clickable with green-tinted faded background
  - Summary cards show pass/fail counts (e.g., "3/10 Failed")
  - Complete security posture visibility at a glance

- **CWE Top 25 2025 Report - Complete Weakness Coverage**
  - Now displays all 25 CWE Top 25 entries with Status column
  - Added PASS/FAILED status badges matching OWASP report format
  - Same visual differentiation and clickable behavior as OWASP
  - Summary cards show failed CWE counts (e.g., "5/25 Failed")
  - Ranks 1-25 based on MITRE's danger scores

- **Enhanced Defect Details for Security Reports**
  - Removed aggregated "CWE Breakdown" sections for cleaner display
  - Removed "Top Checkers" summary from CWE Top 25 report
  - Now shows ALL defects for each failed category/CWE (no 10-per-CWE limit)
  - Detailed defect tables include:
    - **CID**: Actual Coverity ID (merged_defect_id from database)
    - **CWE**: CWE identifier (OWASP report only)
    - **Type**: Checker name (e.g., "Resource leak", "Null pointer dereference")
    - **Severity**: High/Med/Low badges
    - **File**: Full file path with overflow handling
    - **Function**: Function name where defect occurs
  - Scrollable table containers (max 400px height) for large defect lists
  - Fixed table header visibility with proper text colors (#2c3e50 on white background)

- **Database Schema Corrections**
  - Fixed CID mapping: Uses `stream_defect.merged_defect_id` (actual user-visible CID)
  - Corrected checker joins via `checker_type` table
  - Fixed function joins using `stream_defect_occurrence.function_id`
  - Removed invalid `stream_file` table joins

### Fixed
- Table header visibility in OWASP and CWE Top 25 defect tables
- Replaced undefined CSS variables (`var(--text-color)`, `var(--card-bg)`) with actual color values
- UnboundLocalError for commit_activity variable in dashboard generation

### Performance
- Optimized to only load detailed defect breakdowns for FAILED categories/CWEs
- PASS entries don't trigger database queries for details
- Significant performance improvement for large deployments

## [1.0.4] - 2026-02-19

### Added
- **Comprehensive Progress Tracking for Multi-Instance Dashboards**
  - Implemented tqdm-based progress bars for all multi-instance dashboard generation workflows
  - Pre-calculates total work items (1 aggregated + N instances + M projects) before execution
  - Real-time progress updates with completion percentage, elapsed time, and ETA
  - Dynamic descriptions showing current instance and project being processed
  - Processing speed metrics (e.g., "12.0s/dashboard")
  - Three tracking scenarios:
    1. **Specific Instance + All Projects**: Total calculation shows "1 instance + N projects"
       - Progress bar updates for instance overview + each project
       - Description format: "{instance} - {project}"
       - Postfix shows project counter: "X/Y"
    2. **All Instances + Specific Project**: Shows "Instance X/Y: {name}" 
       - One progress update per instance processed
    3. **All Instances + All Projects (Full Auto)**:
       - Displays pre-flight breakdown: "1 aggregated + N instances + M projects"
       - Single overall progress bar tracking all dashboard types
       - Dynamic descriptions for each phase: aggregated ÃƒÂ¢Ã¢â‚¬Â Ã¢â‚¬â„¢ instances ÃƒÂ¢Ã¢â‚¬Â Ã¢â‚¬â„¢ projects
       - Postfix strings: "{project} (X/Y)" showing current item within instance
  - Example output:
    ```
    Total dashboards to generate: 47
    - 1 aggregated dashboard
    - 10 instance dashboards  
    - 36 project dashboards
    
    Overall Progress: 23/47 [=========>...] 48% [04:36<04:48, 12.0s/dashboard]
    Instance 5/10: Staging projects
    project_alpha (3/8)
    ```

- **Commit Activity Patterns Analysis**
  - New `get_commit_activity_patterns()` method in `CoverityMetrics` class (lines 1082-1210)
  - Analyzes temporal patterns in commit behavior by hour and day of week
  - Groups commits into 3-hour time blocks:
    - 00:00-02:00, 03:00-05:00, 06:00-08:00, 09:00-11:00
    - 12:00-14:00, 15:00-17:00, 18:00-20:00, 21:00-23:00
  - Identifies busiest and quietest 3-hour windows with:
    - Commit counts
    - Average commit duration (seconds)
    - Average files changed per commit
    - Average new defects introduced per commit
  - Identifies busiest and quietest days of week (Sunday-Saturday)
  - SQL implementation:
    - Uses `EXTRACT(HOUR FROM sn.date_created)` for hourly grouping
    - Uses `EXTRACT(DOW FROM sn.date_created)` for day-of-week grouping (0=Sunday)
    - Qualified column names (sn.date_created, sn.duration_commit_total) to avoid ambiguity
    - Aggregates with COUNT, AVG, SUM for comprehensive statistics
  - Multi-instance aggregation support:
    - New `get_aggregated_commit_activity()` in `MultiInstanceMetrics` (lines 296-424)
    - Combines commit data across all instances using defaultdict
    - Weighted averages for duration and statistics
    - Same output structure as single-instance for template compatibility
  - Display format: "14:00-16:00 (2 PM - 4 PM)" with 12-hour AM/PM conversion
  - Integrated into dashboards:
    - Single-instance: `dashboard.html` lines 1063-1121
    - Aggregated: `dashboard_aggregated.html` lines 549-607
  - Dashboard displays 4 summary cards:
    - Busiest 3-Hour Window (info color)
    - Quietest 3-Hour Window (default color)
    - Busiest Day (success color)
    - Quietest Day (default color)

### Changed
- **Dashboard Generation User Experience**
  - All multi-instance workflows now show detailed progress instead of blank screen
  - Users receive upfront information about total work before generation starts
  - Progress bars use `tqdm.write()` for clean console output
  - Context manager pattern ensures progress bars close properly
  - `dashboard.py` lines 665-775 refactored for comprehensive progress tracking

- **Console Output Improvements**
  - Replaced `print()` statements with `tqdm.write()` throughout `dashboard.py`
  - Prevents progress bar corruption from concurrent output
  - Professional-looking output for enterprise deployments

### Fixed
- **SQL Ambiguous Column References**
  - Fixed "column reference 'date_created' is ambiguous" error in commit activity queries
  - All columns now properly qualified with table alias (e.g., `sn.date_created`)
  - Affects queries in `get_commit_activity_patterns()` method

### Technical Details
- **Modified files**:
  - `coverity_metrics/cli/dashboard.py` (lines 665-775): Progress tracking implementation
  - `coverity_metrics/metrics.py` (lines 1082-1210): Commit activity patterns method
  - `coverity_metrics/multi_instance_metrics.py` (lines 296-424): Aggregated commit activity
  - `coverity_metrics/templates/dashboard.html` (lines 1063-1121): Commit activity display
  - `coverity_metrics/templates/dashboard_aggregated.html` (lines 549-607): Aggregated display

- **API signatures**:
  - `CoverityMetrics.get_commit_activity_patterns() -> dict`
    - Returns: `{'busiest_hours': {...}, 'quietest_hours': {...}, 'busiest_day': {...}, 'quietest_day': {...}}`
  - `MultiInstanceMetrics.get_aggregated_commit_activity() -> dict`
    - Same structure as single-instance for consistent template rendering

## [1.0.3] - 2026-02-19

### Added
- **Technical Debt Estimation Feature**
  - New `get_technical_debt_summary()` method in `CoverityMetrics` class
  - Analyzes defect impact levels from Coverity's `checker_properties.impact` field
  - Calculates estimated remediation effort using industry-standard formulas:
    - High impact: 4 hours per defect
    - Medium impact: 2 hours per defect
    - Low impact: 1 hour per defect
    - Unspecified impact: 0.5 hours per defect
  - Returns comprehensive breakdown:
    - Total hours, work days (ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â·8), work weeks (ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â·40)
    - Total defect count
    - Breakdown by impact level (count, hours, percentage)
    - Average hours per defect
  - Integrated into "Trends & Progress" dashboard tab
  - Dashboard displays:
    - 4 summary cards: Total Hours, Work Days, Work Weeks, Average per Defect
    - 4 breakdown cards: High/Medium/Low/Unspecified with color-coded severity
    - Info alert explaining estimation methodology

- **CWE Top 25 2025 Support**
  - Updated CWE Top 25 rankings from 2024 to 2025 version (MITRE)
  - Updated `cwe_top25_mapping.py` with all 25 new rankings and scores
  - Major ranking changes:
    - CWE-306 (Missing Authentication): #20 ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ #8 (significant jump)
    - CWE-416 (Use After Free): #4 ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ #18 (dropped)
    - CWE-787 (Out-of-bounds Write): #5 ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ #21 (dropped)
    - CWE-862 (Missing Authorization): #3 ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ #5
    - CWE-269 (Improper Privilege Management): #8 ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ #12
  - New CWE entries in 2025:
    - CWE-120 (Classic Buffer Overflow) at #19
    - CWE-327 (Broken or Risky Crypto Algorithm) at #23
  - Removed from 2025 list:
    - CWE-94 (Improper Control of Code Generation)
    - CWE-276 (Incorrect Default Permissions)
  - Dashboard tab title updated: "CWE Top 25 2024" ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â€šÂ¬Ã‚Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ "CWE Top 25 2025"

### Changed
- **Documentation Enhancements**
  - Updated `README.md` with comprehensive "Latest Enhancements (2025)" section
  - Added quick reference for new features (ÃƒÆ’Ã‚Â°Ãƒâ€¦Ã‚Â¸ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢Ãƒâ€šÃ‚Â° Technical Debt, ÃƒÆ’Ã‚Â°Ãƒâ€¦Ã‚Â¸ÃƒÂ¢Ã¢â€šÂ¬Ã‚ÂÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ OWASP, ÃƒÆ’Ã‚Â°Ãƒâ€¦Ã‚Â¸ÃƒÂ¢Ã¢â€šÂ¬Ã‚ÂºÃƒâ€šÃ‚Â¡ÃƒÆ’Ã‚Â¯Ãƒâ€šÃ‚Â¸Ãƒâ€šÃ‚Â CWE, ÃƒÆ’Ã‚Â°Ãƒâ€¦Ã‚Â¸Ãƒâ€šÃ‚ÂÃƒÂ¢Ã¢â€šÂ¬Ã‚Â  Leaderboards)
  - Expanded Features section with Security Compliance Metrics and Leaderboards
  - Added "For Security Teams" use cases section
  - Updated Available Metric Methods with technical debt and security APIs
  - Updated Database Schema documentation with CWE code information
  - Updated Project Structure showing new mapping files
  - Enhanced Python API examples with technical debt, OWASP, CWE, and leaderboard methods
  - Documented all 7 dashboard tabs with detailed descriptions

- **Dashboard Improvements**
  - "Trends & Progress" tab now includes Technical Debt Summary section
  - CWE Top 25 tab displays 2025 rankings with updated scores
  - Enhanced visual presentation of technical debt metrics with color-coded severity

### Fixed
- Fixed `Decimal` to `float` type conversion in technical debt calculations to avoid TypeError
- Ensured all CWE Top 25 references point to 2025 data

### Technical Details
- **Modified Files**:
  - `coverity_metrics/cwe_top25_mapping.py`: Updated CWE_TOP_25_2025 dictionary
  - `coverity_metrics/metrics.py`: Added `get_technical_debt_summary()` method (lines 1530-1611)
  - `coverity_metrics/cli/dashboard.py`: Integrated technical debt data retrieval
  - `coverity_metrics/templates/dashboard.html`: Added Technical Debt Summary section (lines 593-657)
  - `README.md`: Comprehensive documentation updates

- **Database Schema**:
  - Utilizes existing `checker_properties.impact` field
  - Joins `stream_defect` with `checker_properties` on checker name
  - SQL CASE statement for effort calculation based on impact level

- **API Enhancement**:
  - New method: `CoverityMetrics.get_technical_debt_summary()`
  - Returns: `dict` with keys: `total_hours`, `total_days`, `total_weeks`, `total_defects`, `breakdown`, `avg_hours_per_defect`
  - Breakdown structure: `{impact_level: {'count': int, 'hours': float, 'percentage': float}}`

## [1.0.2] - 2026-02-18

### Added
- Added `fetch_all` parameter to metrics methods

### Changed
- Updated documentation

## [1.0.0] - 2026-02-18

### Added
- **Full Python Package Structure**
  - Created installable package with `pip install -e .`
  - Modern `pyproject.toml` based packaging (PEP 621)
  - Three CLI entry points: `coverity-dashboard`, `coverity-metrics`, `coverity-export`
  - Package can be used as both CLI tool and importable library
  - Proper package structure with `coverity_metrics/` module
  - Version management via `__version__.py`
  - Comprehensive `.gitignore` for Python projects
  - Installation guide in `INSTALL.md`

- **CLI Commands**
  - `coverity-dashboard`: Main dashboard generator (replaces `python generate_dashboard.py`)
  - `coverity-metrics`: Console metrics report (replaces `python main.py`)
  - `coverity-export`: CSV/JSON export utility (replaces `python export_metrics.py`)

- **Python Library API**
  - Can import with: `from coverity_metrics import CoverityMetrics, MultiInstanceMetrics`
  - Programmatic access to all metrics functionality
  - Supports both single and multi-instance configurations

### Changed
- **Configuration Simplification**
  - Removed dependency on `cim.properties` configuration file
  - All configuration now exclusively uses `config.json`
  - Removed `config.py` module (functionality merged into other modules)
  - Database connection parameters now passed as dictionaries

- **CLI Simplification**
  - Removed legacy flags: `--multi-instance`, `--aggregated`, `--all-projects`, `--all-instances`
  - Multi-instance mode now auto-detected from `config.json` (2+ instances)
  - Single-instance mode auto-detected from `config.json` (1 instance)
  - Cleaner, more intuitive command-line interface

- **Project Structure**
  - Moved all Python modules into `coverity_metrics/` package
  - Moved CLI scripts into `coverity_metrics/cli/` subdirectory
  - Moved templates into `coverity_metrics/templates/`
  - Moved static assets into `coverity_metrics/static/`
  - All imports now use package-relative paths (`coverity_metrics.*`)

- **Documentation**
  - Updated `README.md` with new installation and usage instructions
  - Updated `MULTI_INSTANCE_GUIDE.md` to reflect auto-detection behavior
  - Updated `CACHING_GUIDE.md` with current CLI commands
  - Updated `USAGE_GUIDE.md` with new command syntax
  - Added installation guide (`INSTALL.md`) with CLI and library examples

### Removed
- **Development/Testing Scripts** (Workspace Cleanup)
  - Removed 15+ database exploration scripts (`check_*.py`, `explore_*.py`, `find_*.py`, etc.)
  - Removed legacy test scripts that were for development only
  - Cleaner workspace focused on production code

- **Legacy Configuration**
  - Removed `cim.properties` file support
  - Removed `config.py` module
  - Removed dual-configuration system

- **Legacy CLI Flags**
  - Removed `--multi-instance` (auto-detected)
  - Removed `--aggregated` (auto-detected)
  - Removed `--all-projects` (default behavior)
  - Removed `--all-instances` (default behavior)

### Fixed
- Package imports now use absolute paths from package root
- Template paths corrected for package structure
- All references to old script names updated in documentation

### Technical Details
- **Package Name**: `coverity-metrics`
- **Version**: 1.0.0
- **Python Support**: >=3.8
- **Dependencies**: psycopg2-binary, pandas, matplotlib, seaborn, jinja2, plotly, tqdm, python-dateutil, openpyxl
- **Installation**: `pip install -e .` for editable/development mode
- **Entry Points**: 
  - `coverity-dashboard` ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¾ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ `coverity_metrics.cli.dashboard:main`
  - `coverity-metrics` ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¾ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ `coverity_metrics.cli.report:main`
  - `coverity-export` ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Â ÃƒÂ¢Ã¢â€šÂ¬Ã¢â€žÂ¢ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™ÃƒÂ¢Ã¢â€šÂ¬Ã…Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â ÃƒÆ’Ã†â€™Ãƒâ€ Ã¢â‚¬â„¢ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¡ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¬ÃƒÆ’Ã†â€™Ãƒâ€šÃ‚Â¢ÃƒÆ’Ã‚Â¢ÃƒÂ¢Ã¢â‚¬Å¡Ã‚Â¬Ãƒâ€¦Ã‚Â¾ÃƒÆ’Ã¢â‚¬Å¡Ãƒâ€šÃ‚Â¢ `coverity_metrics.cli.export:main`

---

## [0.9.0] - Previous Version

### Features from Previous Development
- Interactive HTML dashboard with tabbed interface
- Multi-instance aggregation support
- Performance metrics and analysis
- Caching system for improved performance
- Progress tracking for large datasets
- CSV/JSON export functionality
- PostgreSQL database integration
- Project filtering and navigation
