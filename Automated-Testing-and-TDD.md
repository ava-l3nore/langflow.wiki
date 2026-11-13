## Part 1: Coverage

### What is known
- Tool: **coverage.py through pytest-cov**. Already installed (`pyproject.toml:61`) and configured (`pyproject.toml:354`).
- The config measures **line coverage only** (no `branch = true`). We add `--cov-branch` to get **line + branch** coverage.
- **Don't use `make coverage`.** It runs the tests and then runs `coverage erase` (`Makefile:145-147`), deleting its own data.
- Full unit suite: **21,727 tests collected (197 deselected as `api_key_required`) in 53 s.** Collection itself works.

### What happened
The full suite is built to run in CI, not on a laptop. Locally, parallel runs crashed WSL and some tests hung until the timeout killed their workers, so I ran a focused slice in a single process.

1. **Attempt 1:** full suite, `-n auto` (16 workers). It crashed during collection (`mainloop: caught unexpected SystemExit!`), and the WSL shell closed.
2. **Attempt 2:** `tests/unit/api` + `tests/unit/services` (**8,843 tests**), 4 workers. Some tests **hung until the 2-minute timeout** (e.g. `test_connections_rate_limit.py::test_oauth_callback_budget_does_not_consume_oauth_start`, `test_data_subjects_api.py::test_should_refuse_a_deletion_request_made_with_an_api_key`). Each timeout **killed its worker** (`node down: Not properly terminated`), xdist kept restarting them (gw4…gw14), and the run died at **~65%** with no TOTAL. About 5,700 passed and 46 failed/errored up to that point. Log: `docs/coverage/attempt2-timeouts.txt`. (Attempt 1's log was overwritten by attempt 2; it only held the collection error.)
3. **Attempt 3:** 949 tests (`test_flows*`, `test_chat_build_flow_authz`, `services/authorization`, `services/auth`), 4 workers. Only `gw0` and `gw3` ever reported results; `gw1`/`gw2` never printed anything, `gw0` went quiet around 21%, and the run died at **42%** with no TOTAL. Everything that ran **passed**, so the problem is the parallel runner, not the tests. Log: `docs/coverage/attempt3-stalled.txt`.
4. **Final:** small scope, single process. **383 passed, 1 warning, 113 s (~2 min).** Nothing hung. Log: `docs/coverage/before.txt`, HTML: `docs/coverage/before-html/`.

### Step 1 command (before)
```bash
cd ~/langflow && mkdir -p docs/coverage && uv run pytest src/backend/tests/unit/api/v1/test_flows_helpers.py src/backend/tests/unit/api/v1/test_flows_path_validation.py src/backend/tests/unit/services/authorization -m "not api_key_required" --cov=src/backend/base/langflow --cov-branch --cov-report=term --cov-report=html:docs/coverage/before-html 2>&1 | tee docs/coverage/before.txt
```
### Baseline results (before)

Columns are coverage.py's: **Stmts / Miss / Branch / BrPart (partial branches) / Cover**. With `--cov-branch`, `Cover` combines lines and branches, so it's lower than line coverage alone.

| Scope | Stmts | Miss | Branch | BrPart | Line % (calc.) | **Cover (line + branch)** |
|---|---|---|---|---|---|---|
| `TOTAL` (whole `langflow` package) | 72,151 | 50,879 | 20,356 | 832 | 29.5% | **25%** |
| `api/v1/flows_helpers.py` | 366 | 97 | 150 | 38 | 73.5% | **68%** |
| `api/v1/projects_files.py` | 130 | 99 | 28 | 0 | 23.8% | **20%** |

Line % = (Stmts − Miss) / Stmts. E.g. `flows_helpers`: (366 − 97) / 366 = 73.5%.

**Our targets in the "before" HTML report** (`before-html/z_8a758fdbefbc9330_flows_helpers_py.html`), body lines only:

| Function | Ran | Missed | Partial branch |
|---|---|---|---|
| `_read_flow_or_public` (643-656) | 3 | 5 | 1 |
| `_deduplicate_flow_name` (213-237) | 8 | 10 | 1 |
| `_sanitize_flow_filename` (1007-1019) | only the `def` line | **6 (whole body)** | 0 |
| `_build_flows_download_response` (1035-1082) | 17 | 16 | 1 |

So none of the three targets is well covered, and `_sanitize_flow_filename` never runs at all in this scope.

### How to read the number
- **Line vs branch:** line coverage asks "did this line run?" Branch coverage asks "did each side of every `if` run?" `flows_helpers` drops from 73.5% (lines) to 68% (lines + branches) because 38 `if`s only ever went one way.
- **Why the TOTAL is low (25%):** 383 tests ran against the whole 72k-statement package. Most of the package (components, graph engine, etc.) was never in scope. The TOTAL measures our scope choice, not how well Langflow is tested. The per-file number for `flows_helpers.py` is the one that matters.
- **Why the scope is small:** attempts 1-3 above. The parallel runner hung or crashed every time, and the single-process slice finished in 2 minutes.
- **Do I believe it?** Partly. 68% says those lines *ran*, not that any test *checked* their result. A function can be "covered" just because something that calls it ran, with no assertion on what it returned. In the full suite, the ZIP download tests (e.g. `test_export_secret_sanitization.py::test_flows_download_zip_keeps_global_variable_bindings`) do run `_sanitize_flow_filename`, but none of them asserts what it returns, and the duplicate-name bug in Part 3 was sitting there anyway.

---

## Part 2: Characterization targets

### How I picked them
Before writing my own tests, I checked each candidate for existing tests. These central functions were already tested, so I ruled them out:

| Candidate | Existing tests | Verdict |
|---|---|---|
| `code_hash_matches_any_template` | `tests/unit/test_flow_validation.py:185-192` | ❌ already tested |
| `AuthService.authenticate_user` | `tests/unit/services/auth/test_auth_service.py:490-1058` (8 tests) | ❌ already tested |
| `_resolve_authz_domain` / `_resolve_flow_domain` | `tests/unit/services/authorization/test_domain_resolution.py:11` | ❌ already tested |
| `authorized_or_owner_scoped` | `tests/unit/services/authorization/test_fetch.py` | ❌ already tested |
| `ensure_flow_permission` / `filter_visible_resources` | 26 / 8 test files | ❌ heavily tested |
| `_get_safe_flow_path` | `tests/unit/api/v1/test_flows_path_validation.py` (21 refs) | ❌ already tested |

**Final three, all in `api/v1/flows_helpers.py`, none with direct tests:**

| # | Target | Line | Why it matters | Hard/easy to test |
|---|---|---|---|---|
| 1 | `_read_flow_or_public` | 643 | Decides which flow every build / voice session loads: the "can you run this?" line | Hard: needs a DB, and hides a global `get_authorization_service()` call |
| 2 | `_deduplicate_flow_name` | 213 | Runs on every flow create/import (`_new_flow`, line 531) | Medium: needs a DB with real rows |
| 3 | `_sanitize_flow_filename` | 1007 | Builds file names for every multi-flow ZIP export (`flows_helpers.py:1069`, `projects_files.py:96`). It's a security boundary (path traversal, Windows device names) | Easy: pure function, no setup. **This is the one that exposed the defect.** |

---

### Target 1: `_read_flow_or_public` (lines 643-656)

**What it does today:** calls `_read_flow` (in OSS mode: only finds flows **owned by `user_id`**). If that finds nothing, it runs a second query for any flow with that id whose `access_type == PUBLIC`, regardless of owner. Returns the flow or `None`; never raises. `AccessTypeEnum` = `PRIVATE`, `PUBLIC` (`database/models/flow/model.py:69`).

| Kind | Given / When | Then |
|---|---|---|
| Normal | user reads their own PRIVATE flow | returns it |
| Normal | user reads someone else's PUBLIC flow | returns it (fallback query) |
| Boundary | PUBLIC flow with **no owner** (`user_id=None`, nullable at `model.py:236`) | returns it |
| Boundary | PRIVATE flow with no owner | `None` |
| Failure | someone else's PRIVATE flow | `None` |
| Failure | id doesn't exist | `None`, no exception |

**File:** `src/backend/tests/unit/api/v1/test_read_flow_or_public.py`
```python
"""A7 characterization tests for _read_flow_or_public (OSS mode, no authorization plugin)."""

from uuid import uuid4

import pytest
from langflow.api.v1.flows_helpers import _read_flow_or_public
from langflow.services.database.models.flow.model import AccessTypeEnum, Flow
from langflow.services.database.models.user.model import User


async def _make_user(session, name):
    user = User(username=name, password="x", is_active=True)  # noqa: S106
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user


async def _make_flow(session, *, owner_id, access_type):
    flow = Flow(name=f"flow-{uuid4()}", data={}, user_id=owner_id, access_type=access_type)
    session.add(flow)
    await session.commit()
    await session.refresh(flow)
    return flow


@pytest.fixture
async def users(async_session):
    return await _make_user(async_session, "owner"), await _make_user(async_session, "stranger")


async def test_read_flow_or_public_when_user_owns_private_flow_returns_flow(async_session, users):
    owner, _ = users
    flow = await _make_flow(async_session, owner_id=owner.id, access_type=AccessTypeEnum.PRIVATE)

    result = await _read_flow_or_public(async_session, flow.id, owner.id)

    assert result is not None
    assert result.id == flow.id


async def test_read_flow_or_public_when_other_users_flow_is_public_returns_flow(async_session, users):
    owner, stranger = users
    flow = await _make_flow(async_session, owner_id=owner.id, access_type=AccessTypeEnum.PUBLIC)

    result = await _read_flow_or_public(async_session, flow.id, stranger.id)

    assert result is not None
    assert result.id == flow.id


async def test_read_flow_or_public_when_public_flow_has_no_owner_returns_flow(async_session, users):
    _, stranger = users
    flow = await _make_flow(async_session, owner_id=None, access_type=AccessTypeEnum.PUBLIC)

    result = await _read_flow_or_public(async_session, flow.id, stranger.id)

    assert result is not None
    assert result.id == flow.id


async def test_read_flow_or_public_when_private_flow_has_no_owner_returns_none(async_session, users):
    _, stranger = users
    flow = await _make_flow(async_session, owner_id=None, access_type=AccessTypeEnum.PRIVATE)

    assert await _read_flow_or_public(async_session, flow.id, stranger.id) is None


async def test_read_flow_or_public_when_other_users_flow_is_private_returns_none(async_session, users):
    owner, stranger = users
    flow = await _make_flow(async_session, owner_id=owner.id, access_type=AccessTypeEnum.PRIVATE)

    assert await _read_flow_or_public(async_session, flow.id, stranger.id) is None


async def test_read_flow_or_public_when_flow_id_does_not_exist_returns_none(async_session, users):
    owner, _ = users

    assert await _read_flow_or_public(async_session, uuid4(), owner.id) is None
```
**Result:** passed without `client`. `_read_flow` calls the global `get_authorization_service()`, and with no app running it quietly falls back to the OSS pass-through. Part 4 finding: the test works, but only because of a hidden global default the test never chose. A test can't *say* "run with plugin X" without patching a global.

---

### Target 2: `_deduplicate_flow_name` (lines 213-237)

**What it does today:**
1. If the user has **no** flow with exactly this name, it returns the name unchanged.
2. If they do and `fail_on_conflict=True`, it raises `HTTPException(409, "Name must be unique")`.
3. Otherwise it finds the user's flows named like `"{name} (N)"`, takes the **highest** N, and returns `"{name} (max+1)"`, or `"{name} (1)"` if there are none. It **does not fill gaps**: with (1) and (3) present, you get (4), not (2).
4. Only the **same user's** flows count.

**File:** `src/backend/tests/unit/api/v1/test_deduplicate_flow_name.py`
```python
"""A7 characterization tests for _deduplicate_flow_name."""

from uuid import uuid4

import pytest
from fastapi import HTTPException
from langflow.api.v1.flows_helpers import _deduplicate_flow_name
from langflow.services.database.models.flow.model import Flow
from langflow.services.database.models.user.model import User


async def _make_user(session, name):
    user = User(username=name, password="x", is_active=True)  # noqa: S106
    session.add(user)
    await session.commit()
    await session.refresh(user)
    return user


async def _add_flows(session, user_id, *names):
    for name in names:
        session.add(Flow(name=name, data={}, user_id=user_id))
    await session.commit()


@pytest.fixture
async def owner(async_session):
    return await _make_user(async_session, f"owner-{uuid4()}")


async def test_deduplicate_flow_name_when_name_unused_returns_name_unchanged(async_session, owner):
    assert await _deduplicate_flow_name(async_session, "My Flow", owner.id) == "My Flow"


async def test_deduplicate_flow_name_when_name_used_once_appends_one(async_session, owner):
    await _add_flows(async_session, owner.id, "My Flow")

    assert await _deduplicate_flow_name(async_session, "My Flow", owner.id) == "My Flow (1)"


async def test_deduplicate_flow_name_when_copies_have_gaps_uses_highest_plus_one(async_session, owner):
    await _add_flows(async_session, owner.id, "My Flow", "My Flow (1)", "My Flow (3)")

    assert await _deduplicate_flow_name(async_session, "My Flow", owner.id) == "My Flow (4)"


async def test_deduplicate_flow_name_when_suffix_is_not_a_number_ignores_it(async_session, owner):
    await _add_flows(async_session, owner.id, "My Flow", "My Flow (draft)")

    assert await _deduplicate_flow_name(async_session, "My Flow", owner.id) == "My Flow (1)"


async def test_deduplicate_flow_name_when_other_user_has_same_name_returns_name_unchanged(async_session, owner):
    other = await _make_user(async_session, f"other-{uuid4()}")
    await _add_flows(async_session, other.id, "My Flow")

    assert await _deduplicate_flow_name(async_session, "My Flow", owner.id) == "My Flow"


async def test_deduplicate_flow_name_when_conflict_and_fail_on_conflict_raises409(async_session, owner):
    await _add_flows(async_session, owner.id, "My Flow")

    with pytest.raises(HTTPException) as exc_info:
        await _deduplicate_flow_name(async_session, "My Flow", owner.id, fail_on_conflict=True)

    assert exc_info.value.status_code == 409
```

---

### Target 3: `_sanitize_flow_filename` (lines 1007-1019)

**What it does today:** `str(raw_name)` → `/` and `\` become `_` → null bytes removed → `..` becomes `_` → whitespace stripped → if it's a Windows device name (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`, any case, with or without extension), prefix `_` → if empty, return `fallback_id`.

**Key observation (this leads to Part 3):** it's **many-to-one**. `"Q1/Q2"` and `"Q1_Q2"` both become `"Q1_Q2"`. That's fine for the sanitizer, but the ZIP export assumes the names stay unique.

**File:** `src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py`
```python
"""A7 characterization tests for _sanitize_flow_filename."""

import pytest
from langflow.api.v1.flows_helpers import _sanitize_flow_filename


def test_sanitize_flow_filename_when_name_is_plain_returns_it_unchanged():
    assert _sanitize_flow_filename("My Flow") == "My Flow"


@pytest.mark.parametrize(
    ("raw", "expected"),
    [
        ("a/b", "a_b"),
        ("a\\b", "a_b"),
        ("../etc/passwd", "__etc_passwd"),
        ("bad\x00name", "badname"),
    ],
)
def test_sanitize_flow_filename_when_name_has_path_characters_replaces_them(raw, expected):
    assert _sanitize_flow_filename(raw) == expected


@pytest.mark.parametrize(("raw", "expected"), [("CON", "_CON"), ("nul.json", "_nul.json"), ("COM1", "_COM1")])
def test_sanitize_flow_filename_when_windows_device_name_prefixes_underscore(raw, expected):
    assert _sanitize_flow_filename(raw) == expected


def test_sanitize_flow_filename_when_name_is_only_whitespace_returns_fallback():
    assert _sanitize_flow_filename("   ", fallback_id="abc-123") == "abc-123"


def test_sanitize_flow_filename_when_name_is_none_returns_string_none():
    # Current behavior: str(None) -> "None"; it does not use the fallback.
    assert _sanitize_flow_filename(None, fallback_id="abc-123") == "None"  # type: ignore[arg-type]


def test_sanitize_flow_filename_when_different_names_collide_returns_same_filename():
    # Characterization: sanitizing is many-to-one. Callers must not assume uniqueness.
    assert _sanitize_flow_filename("Q1/Q2") == _sanitize_flow_filename("Q1_Q2") == "Q1_Q2"
```

### Step 2 status ✅ files created, all passing
- **One change from the drafts:** ruff (the pre-commit linter) rejects camelCase test names (rule `N802`), so names are now all snake_case: `test_<function>_when_<situation>_<result>`, e.g. `test_deduplicate_flow_name_when_copies_have_gaps_uses_highest_plus_one`. The drafts above are updated to match.
- `ruff check` and `ruff format --check` both pass, so the commit hook shouldn't block you.
- **No characterization test needed its expected value changed.** Every guess about current behavior was right, including the surprising ones (`None` → `"None"`, gaps → `(4)`, not `(2)`).

**Step 2 commands:**
```bash
cd ~/langflow && uv run pytest src/backend/tests/unit/api/v1/test_read_flow_or_public.py src/backend/tests/unit/api/v1/test_deduplicate_flow_name.py src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py -v
```
Then:
```bash
git add src/backend/tests/unit/api/v1/test_read_flow_or_public.py src/backend/tests/unit/api/v1/test_deduplicate_flow_name.py src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py && git add -f docs/coverage/attempt2-timeouts.txt docs/coverage/attempt3-stalled.txt docs/coverage/before.txt && uv run git commit -m "A7-Tests: Characterize _read_flow_or_public, _deduplicate_flow_name, _sanitize_flow_filename"
```

---

## Part 3: Red / Green / Refactor

### The defect: multi-flow ZIP export silently loses flows whose names collide after sanitizing

**Where:** `_build_flows_download_response`, `flows_helpers.py:1063-1070`:
```python
for flow_dict in normalised_flows:
    ...
    safe_name = _sanitize_flow_filename(raw_name, str(flow_dict.get("id", "flow")))
    zip_file.writestr(f"{safe_name}.json", flow_json)
```
**Problem:** flow names are only kept unique *before* sanitizing (`_deduplicate_flow_name`). Two different flows, `"Q1/Q2"` and `"Q1_Q2"`, both become `Q1_Q2.json`. Python's `zipfile` writes **two entries with the same name** (it only warns, `UserWarning: Duplicate name`). When the user unzips, **one flow overwrites the other**. Data silently goes missing from the user's export/backup.

**How found:** the characterization test `...test_sanitize_flow_filename_when_different_names_collide_returns_same_filename` (Target 3), followed by asking "who calls this and assumes uniqueness?" That's the assignment's preference #2 (exposed by characterization) and also "a duplicate" from #3.

**Same bug also exists in `projects_files.py:94-99`** (project download). Green fixes only the one path the test covers ("least change"). Mention the second one in the write-up and in the upstream question.

### Step 3: Red ✅ file created, fails correctly
Ran: **1 failed** with `AssertionError: ZIP entries collide: ['Q1_Q2.json', 'Q1_Q2.json']`. Python's own `zipfile` also warned `UserWarning: Duplicate name: 'Q1_Q2.json'`, which is good evidence for the demo. Output saved to `docs/coverage/red-output.txt`. (Ruff reformatted the `def` line to fit on one line.)

**File:** `src/backend/tests/unit/api/v1/test_flows_download_zip.py`
```python
"""A7 red test: multi-flow ZIP export must keep every flow when names collide after sanitizing."""

import io
import zipfile
from uuid import uuid4

from langflow.api.v1.flows_helpers import _build_flows_download_response
from langflow.services.database.models.flow.model import Flow


async def test_download_zip_when_two_flow_names_sanitize_to_same_filename_keeps_both_flows(async_session, tmp_path):
    flows = [
        Flow(id=uuid4(), name="Q1/Q2", data={"nodes": [], "edges": []}),
        Flow(id=uuid4(), name="Q1_Q2", data={"nodes": [], "edges": []}),
    ]

    response = await _build_flows_download_response(async_session, flows, caller_id=uuid4())
    body = b"".join([chunk async for chunk in response.body_iterator])

    with zipfile.ZipFile(io.BytesIO(body)) as zf:
        names = zf.namelist()
        zf.extractall(tmp_path)

    assert len(set(names)) == 2, f"ZIP entries collide: {names}"
    assert len(list(tmp_path.iterdir())) == 2
```

```bash
cd ~/langflow && uv run pytest src/backend/tests/unit/api/v1/test_flows_download_zip.py -v 2>&1 | tee docs/coverage/red-output.txt
```
```bash
git add src/backend/tests/unit/api/v1/test_flows_download_zip.py && git add -f docs/coverage/red-output.txt && uv run git commit -m "A7-Red: Failing test for duplicate filenames in multi-flow ZIP export"
```

### Step 4: Green (smallest change)
Fixed with a used_names set; a colliding name gets the flow's id appended (Q1_Q2_<id>.json). 42 related tests pass, including the red test and the existing ZIP export tests.

In `flows_helpers.py`, `_build_flows_download_response`, changed the ZIP loop to:
```python
        with zipfile.ZipFile(zip_stream, "w") as zip_file:
            used_names: set[str] = set()
            for flow_dict in normalised_flows:
                flow_json = orjson_dumps(flow_dict, sort_keys=True)
                raw_name = str(flow_dict.get("name", "flow"))
                safe_name = _sanitize_flow_filename(raw_name, str(flow_dict.get("id", "flow")))
                if safe_name in used_names:
                    safe_name = f"{safe_name}_{flow_dict.get('id', len(used_names))}"
                used_names.add(safe_name)
                zip_file.writestr(f"{safe_name}.json", flow_json)
```
(Three new lines plus the `used_names` set. The second flow becomes `Q1_Q2_<its id>.json`.)

Ran the new test **and** the related suites:
```bash
cd ~/langflow && uv run pytest src/backend/tests/unit/api/v1/test_flows_download_zip.py src/backend/tests/unit/api/v1/test_read_flow_or_public.py src/backend/tests/unit/api/v1/test_deduplicate_flow_name.py src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py src/backend/tests/unit/api/v1/test_flows_helpers.py src/backend/tests/unit/api/v1/test_flows.py -m "not api_key_required" 2>&1 | tee docs/coverage/green-output.txt | tail -15
```
```bash
git add src/backend/base/langflow/api/v1/flows_helpers.py && git add -f docs/coverage/green-output.txt && uv run git commit -m "A7-Green: Fix duplicate filenames in multi-flow ZIP export"
```
I couldn't run the full suite locally (see Part 1), so I ran the 42 tests that cover this code, all passing, and the after-coverage run passed 407/407. CI on GitHub runs the full suite.

### Step 5: Refactor (no behavior change)
`_sanitize_flow_filename` does `import re as _re` **inside the function** (line 1015), but `re` is already imported at the top of the file (line 10). It also recompiles its regex on every call. Clean-up:

1. Just **above** `def _sanitize_flow_filename`, add:
```python
_WINDOWS_RESERVED_NAME = re.compile(r"^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(\..+)?$", re.IGNORECASE)
```
2. Inside the function, delete these lines:
```python
    # Reject Windows reserved device names (CON, PRN, AUX, NUL, COM1-9, LPT1-9)
    import re as _re

    if _re.match(r"^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(\..+)?$", name, _re.IGNORECASE):
```
and replaced them with:
```python
    # Reject Windows reserved device names (CON, PRN, AUX, NUL, COM1-9, LPT1-9)
    if _WINDOWS_RESERVED_NAME.match(name):
```
Why it's a real refactor: removes a duplicate import, gives the rule a name, and compiles it once. Target 3's tests check exactly this behavior and must pass **unchanged**.
```bash
cd ~/langflow && uv run pytest src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py src/backend/tests/unit/api/v1/test_flows_download_zip.py -v
```
```bash
git add src/backend/base/langflow/api/v1/flows_helpers.py && uv run git commit -m "A7-Refactor: Clean up _sanitize_flow_filename"
```

Moved the regex to a module-level _WINDOWS_RESERVED_NAME and removed the duplicate import re. Target 3's tests pass unchanged (12 passed).

### Step 6: After-coverage

```bash
cd ~/langflow && uv run pytest src/backend/tests/unit/api/v1/test_flows_helpers.py src/backend/tests/unit/api/v1/test_flows_path_validation.py src/backend/tests/unit/services/authorization src/backend/tests/unit/api/v1/test_read_flow_or_public.py src/backend/tests/unit/api/v1/test_deduplicate_flow_name.py src/backend/tests/unit/api/v1/test_sanitize_flow_filename.py src/backend/tests/unit/api/v1/test_flows_download_zip.py -m "not api_key_required" --cov=src/backend/base/langflow --cov-branch --cov-report=term --cov-report=html:docs/coverage/after-html 2>&1 | tee docs/coverage/after.txt
```
```bash
git add -f docs/coverage/after.txt && uv run git commit -m "A7: After coverage report" && git push
```
Same command and scope as the baseline, plus my 4 new test files.

| Scope | Before | After |
|---|---|---|
| `TOTAL` (whole package) | 25% | 25% |
| `api/v1/flows_helpers.py` | 68% | 75% |

The TOTAL barely moves because 4 small test files are tiny next to 72,000 statements. The `flows_helpers.py` number is the one that matters. `_sanitize_flow_filename` went from **never running** to fully run *and* checked: every line now has an assertion on its output, not just a caller that happened to run it.

Links:
   - Tests: https://github.com/ava-l3nore/langflow/commit/84c5ee692c
   - Red: https://github.com/ava-l3nore/langflow/commit/1da42600b1
   - Green: https://github.com/ava-l3nore/langflow/commit/f53335fc20
   - Refactor: https://github.com/ava-l3nore/langflow/commit/5c81879595

---

## Part 4: Testability findings

| Obstacle (what fought me) | Where | GRASP / design rule violated | What I'd introduce |
|---|---|---|---|
| Reading one flow calls a **global service locator** `get_authorization_service()` | `authorization/fetch.py:39`, via `_read_flow` | **Low Coupling / Protected Variations**: a hidden dependency the signature doesn't show | Pass the authorization service in as a parameter (dependency injection) |
| Flow helpers **need a real database**: SQL is built inside the helper | `_read_flow_or_public`, `_deduplicate_flow_name` | **High Cohesion / Pure Fabrication**: query logic mixed with policy | A `FlowRepository` interface; tests use an in-memory fake |
| ZIP building, secret-stripping, and naming are all inside one function | `_build_flows_download_response` (1035-1082) | **High Cohesion**: one function, many jobs; the bug hid inside it | Extract "pick unique ZIP entry names" into its own small function (also lets `projects_files.py` reuse it) |
| The **same ZIP loop is copy-pasted** in two files, and both have the bug | `flows_helpers.py:1066`, `projects_files.py:95` | **Information Expert** | One shared `write_flows_zip()` helper |
| Tests that **hang on clocks/network** time out and kill workers | `test_connections_rate_limit.py`, `test_data_subjects_api.py` | **Protected Variations** (time and network not abstracted) | Injectable clock; fake network client |
| `services/` imports from `api/` (upward), and `lfx` imports `langflow` | my A-Logical Architecture wiki §4 | **Low Coupling / layering** | Move shared helpers down a layer |
| The suite's size (21,727 tests) and memory use make a full local run impractical in WSL | Part 1 | (not GRASP: a cost of the above) | Split the suite into fast unit tests and slow integration tests |
| Easy case for contrast: `_sanitize_flow_filename` is a **pure function** | 1007 | — | Nothing to change. That's why it took 2 minutes to test |

**Worth reporting upstream?** **Yes.** It's silent data loss in a user-facing feature (export/backup), it exists in two places, it's easy to reproduce (two flows named `a/b` and `a_b`), and the fix is small. I searched Langflow's GitHub issues (open and closed) and found no report of this bug. The closest are #2834 (multi-flow export failed outright) and #8482 (project download failed on Cyrillic names). 

I fixed only `flows_helpers.py`. The same loop in `projects_files.py:94-99` (project download) has the same bug and is still there on purpose: Green is the smallest change that makes the failing test pass, and no test covers the project download path yet. Any upstream report should mention both places.


## Part 5: Reflection

### 1. What did testing tell you about how the system is built?

The security-critical code is well tested. Every central function I checked first (`authenticate_user`, `ensure_flow_permission`, `_resolve_flow_domain`, `_get_safe_flow_path`) already had tests, some in 26 files. The gaps are one layer down, in the helpers of `flows_helpers.py`, where one function mixes database queries, permission checks and file formats. How hard something was to test matched how it was built. The pure function (`_sanitize_flow_filename`) took minutes. The ones that touch the database needed a real in-memory database. `_read_flow_or_public` only worked because a hidden global service quietly fell back to a default the test never chose. The size of the suite told me something too: 21,727 tests are built to run in CI, and running them locally in parallel crashed or hung three times.

### 2. What defect did you find, and how?

Exporting several flows as a ZIP can silently lose flows. Flow names are only kept unique *before* they are turned into file names. `_sanitize_flow_filename` turns `/` into `_`, so the flows `Q1/Q2` and `Q1_Q2` both become `Q1_Q2.json`. Python's `zipfile` writes both entries with only a warning, and when the user unzips, one overwrites the other. I found it while characterizing the sanitizer: I wrote a test showing that two different names come out the same, and then asked who calls this and assumes the result is unique. The Red test failed with `ZIP entries collide: ['Q1_Q2.json', 'Q1_Q2.json']`. The Green fix tracks the names already used and adds the flow's id when one repeats.

### 3. Where did the AI help, and where did it mislead you?

- **Helped:** it read the crashed run logs and saw the pattern (tests hanging until the timeout, then the timeout killing their worker), which is why I switched to a single process. It also pointed out that the sanitizer is many-to-one, which led to the defect.
- **Misled:** it first suggested `code_hash_matches_any_template` and `authenticate_user` as untested targets **without checking**, and both already had tests. It also said `_sanitize_flow_filename` was "covered" when it never ran in my baseline scope. In the full suite it only ran through callers that never checked what it returned.
- **What I took from it:** check everything it claims against the code or the coverage report. "Covered" and "tested" are different things.

### 4. Which component would you least want to change without tests, and why?

`_read_flow_or_public`. It decides whether you can run a flow: every build and voice session goes through it. Before A7, nothing tested it directly, including the odd cases, like a PUBLIC flow with no owner (which anyone can read) or a PRIVATE flow with no owner (which nobody can). If a change accidentally made a private flow readable, nothing would have caught it. My 6 characterization tests now pin down all of those cases.

---

## Testing Evolution

| Stage | What I did | What I learned |
|---|---|---|
| 1. Run everything | Full suite, 16 parallel workers | It crashed WSL. The suite is built for CI, not a laptop. |
| 2. Smaller, still parallel | 8,843 → 949 tests, 4 workers | Hanging tests hit the timeout, which killed their workers. Everything that did run passed, so the runner was the problem, not the code. |
| 3. Small and single-process | 383 tests, ~2 min | That gave me a real baseline (25% overall, 68% for `flows_helpers.py`). |
| 4. Look for gaps | Checked candidates for existing tests | The central code was already tested; the helpers weren't. |
| 5. Characterize | 23 tests describing current behavior | Writing down what the code *does* (not what it should do) surfaced the collision. |
| 6. Red / Green / Refactor | 1 failing test → 3-line fix → cleanup | The tests made the fix and the cleanup safe. |

The biggest change was going from "how much code ran" to "what did a test actually check." Coverage told me where to look; characterization tests told me what the code really does.
