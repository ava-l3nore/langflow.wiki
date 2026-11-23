# Final Project: Code Complete

**Feature:** Hot reload of flows from `LANGFLOW_LOAD_FLOWS_PATH`, issue [langflow-ai/langflow#11918](https://github.com/langflow-ai/langflow/issues/11918)

| | |
|---|---|
| Class branch | [`feat/watch-load-flows-path`](https://github.com/ava-l3nore/langflow/tree/feat/watch-load-flows-path) |
| Design note | [`docs/DESIGN.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/DESIGN.md) |
| PR description | [`docs/PR.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/PR.md) |
| Feature note | [`docs/features/watch-load-flows-path.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/features/watch-load-flows-path.md) |
| Fork PR | TODO: link |
| Upstream PR | TODO: link |
| AI Use Log | [AI Use Log](AI-Use-Log) TODO: check that the page name matches |

## The problem

Teams deploy Langflow flows from git: CI writes flow JSON files into a directory, and `LANGFLOW_LOAD_FLOWS_PATH` points Langflow at it. Langflow reads that directory only once, at startup (`load_flows_from_directory()` in `initial_setup/setup.py`, called once from the lifespan in `main.py`). Changed, added, or removed files have no effect until a restart. The reporter of #11918 runs Langflow on Kubernetes with a GitOps-synced volume, so every flow change means `kubectl rollout restart`.

The issue had been open since February 2026 with no PR. A Langflow team member who triages issues logged an internal ticket and wrote that the team was unlikely to prioritize it soon, and suggested opening a PR.

## What I built

A new opt-in setting, `LANGFLOW_WATCH_FLOWS_PATH` (default `false`). When it's on, a background task polls the directory every `LANGFLOW_FS_FLOWS_POLLING_INTERVAL` ms (an existing setting, default 10 s) and applies new and changed `*.json` files through the same `upsert_flow_from_file()` that startup uses.

| Situation | Behavior | Why |
|---|---|---|
| File changed or added | Flow updated or created within one interval | The point of the feature |
| File unchanged | Skipped, no DB write | Polling has to be cheap |
| File deleted | Flow kept, one warning | Deleting can't be undone; a bad CI run could wipe flows |
| Invalid JSON | Skipped with a warning, retried when the file changes | A half-written file gets a new mtime when the writer finishes |
| Flow edited in the UI, then file changes | File wins, warning logged first | Files are the source of truth, but nobody should lose work silently |
| Several workers or replicas | One process applies each pass | Prevents races on the unique (user, name) constraint |
| Setting on but path missing | Warning, watch doesn't start | Misconfiguration shouldn't crash the server |

## Acceptance criteria

| # | Criterion | Verified by |
|---|---|---|
| 1 | Off by default: with the setting unset, behavior is unchanged and no task starts | `test_watch_flows_path_defaults_to_off`, `test_without_watch_a_changed_file_waits_for_restart` |
| 2 | Editing a file updates its flow within one polling interval, no restart | `test_changed_file_updates_flow`, `test_with_watch_changed_and_new_files_apply_without_restart` |
| 3 | Adding a file creates the flow | `test_new_file_creates_flow`, `test_with_watch_changed_and_new_files_apply_without_restart` |
| 4 | Removing a file keeps the flow and warns once | `test_removed_file_keeps_flow_and_warns_once`, `test_with_watch_a_removed_file_keeps_its_flow` |
| 5 | Invalid JSON is skipped, other files still apply, and the file is retried when it changes | `test_invalid_json_is_skipped_and_other_files_still_apply`, `test_invalid_json_is_retried_once_the_file_changes` |
| 6 | Overwriting a UI-edited flow logs a warning, including for flows loaded at startup | `test_overwriting_a_ui_edited_flow_warns`, `test_overwriting_an_unedited_flow_does_not_warn`, `test_ui_edit_to_a_startup_loaded_flow_warns` |
| 7 | With several workers, one process applies each pass | `test_pass_does_nothing_without_the_lease` |
| 8 | Missing or invalid `LANGFLOW_LOAD_FLOWS_PATH` warns and doesn't crash | `test_watch_without_load_flows_path_warns_and_returns`, `test_watch_with_missing_directory_warns_and_returns` |

Also covered: `test_restored_file_with_older_mtime_is_applied`, `test_scan_lists_top_level_json_files_only`, `test_unchanged_file_is_not_reapplied`, `test_priming_does_not_reapply_startup_files`.

The three system tests start the real app (the real lifespan, so the real background task), change files on disk, and read the flow back with `GET /api/v1/flows/{id}`, the way an operator would see it.

## Key design decisions

The full reasoning, with rejected alternatives, is in [DESIGN.md](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/DESIGN.md).

- **Polling, not a file watcher (watchdog/inotify).** File events are unreliable on network volumes and Kubernetes ConfigMaps (which swap symlinks), and those are exactly the setups the issue is about. Checking `stat` on a few files every 10 s costs almost nothing.
- **Not reusing the existing `fs_path` sync.** It's a two-way, per-user mirror locked to `data_dir/flows/{user_id}`. Pointing it at the operator's directory would make UI saves of those flows fail with a 400.
- **Lease, not a Postgres advisory lock.** Langflow already has a `trigger_lease` table that works on SQLite and Postgres, and `main.py` already uses it to elect one trigger dispatcher. An advisory lock would only work on Postgres.
- **Fingerprint, not `updated_at`, to detect UI edits.** While building I found that `updated_at` has no timezone and is written in local time by the upsert but UTC by the model default. On any server east of UTC, comparing timestamps would report edits that never happened. A SHA-256 hash of name, description, and data can't drift like that.
- **Off by default.** The goal would be on by default eventually, but flipping it now would change behavior for existing deployments.

## Project rules followed

- **Branch base:** branched from and targeted `release-1.14.0`, not `main`. CONTRIBUTING.md says PRs go to the active release branch.
- **Semantic commits and PR title:** `feat:`, `docs:`, `chore:` (`.github/semantic.yml` checks the PR title).
- **Issue link:** `Fixes #11918` in the PR body.
- **Docs placement (AGENTS.md):** feature note in `docs/features/`, user docs in `docs/docs/Develop/environment-variables.mdx`, `docs/static/llms*` left untouched.
- **Pre-commit:** committed with `uv run git commit` so ruff and detect-secrets ran. The secrets hook flagged the test login password. I marked it `# pragma: allowlist secret` because it's the fake fixture password that `conftest.py` already uses for every test.
- **Settings convention:** the new setting lives in lfx settings next to the other `load_flows_*` settings, so it gets the `LANGFLOW_` env prefix.
- **Testing best practices (AGENTS.md):** tests use the real test database and, for the system tests, the real app over HTTP, not mocks.
- **Reuse over new code:** `upsert_flow_from_file`, `_get_flow_import_superuser`, the lease, and the `async_writing` migration gate are all existing project code.
- **Coursework kept separate:** `DESIGN.md` and `PR.md` are in their own `chore:` commit. The upstream PR uses `feat/watch-load-flows-path-upstream`, which doesn't contain it.
- **No maintainer pings,** following the course rule.

## Test output

```
$ uv run pytest src/backend/tests/unit/initial_setup/test_watch_flows_from_directory.py -q -x -o log_cli=false
 ...sts/unit/initial_setup/test_watch_flows_from_directory.py ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓ 100%
Results (15.04s):
      15 passed

$ uv run pytest src/backend/tests/unit/initial_setup/test_watch_flows_system.py -q -x -o log_cli=false
 ...ckend/tests/unit/initial_setup/test_watch_flows_system.py ✓✓✓  100%
Results (81.59s (0:01:21)):
       3 passed

$ uv run pytest src/backend/tests/unit/initial_setup/test_flow_loader_owner.py \
    src/backend/tests/unit/initial_setup/test_upsert_flow_from_file.py \
    src/backend/tests/unit/test_initial_setup.py -q -o log_cli=false
Results (480.66s (0:08:00)):
      71 passed

$ uv run ruff check $FILES
All checks passed!
```

The only warning in each run is a third-party `StarletteDeprecationWarning` from FastAPI's test client, unrelated to this change.

## Self-review

Diff reviewed: `git diff upstream/release-1.14.0...feat/watch-load-flows-path` (9 files, +1060 lines, no deletions). The base is `release-1.14.0` because that's the branch the feature was built on and the branch upstream PRs target. My fork's `main` also has my earlier assignment commits, so diffing against it would mix in unrelated changes. No existing line of code was deleted. The only edits to existing files are the setting, the lifespan wiring, and one docs table row.

### Three things I changed after reading the diff

1. **Unused test arguments (17 lint errors).** `ruff check` flagged 17 `ARG001` errors in the unit tests. Many tests requested the `superuser` or `async_session` fixtures only so they would run, never using the value. I changed those to `@pytest.mark.usefixtures("superuser")` and renamed unused arguments in fake functions to `_args` / `_kwargs`. The tests' intent is clearer: a fixture in the signature now means the test actually uses it.
2. **A test password flagged as a secret.** The pre-commit `detect-secrets` hook blocked the commit because the system test logs in with `"password": "test-superuser-password"`. I checked that it's the fake password `conftest.py` sets for every test and that older tests use the same literal. I split the line and added `# pragma: allowlist secret`, the fix the hook itself recommends. I didn't skip the hook, because it's there to catch real secrets.
3. **Restored files with older timestamps were ignored.** Reading `_watch_flows_pass`, I noticed a file only counted as changed when its mtime moved *forward* (`mtime > applied[name].mtime`). Restoring an older version with a tool that keeps timestamps (`rsync -a`, `cp -p`, unpacking a backup) gives the file an *older* mtime, so a rollback, which is exactly when an operator needs the reload, would be silently ignored. I changed the comparison to `!=` and added `test_restored_file_with_older_mtime_is_applied`, which writes v2, restores v1 with a timestamp an hour earlier, and checks the flow is back to v1.