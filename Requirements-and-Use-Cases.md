# Requirements and Use Cases

**Course:** CSCI 360: Software Architecture, Security, and Testing — Fall 2026
**Assignment:** Requirements and Use Cases (A1b)
**Student:** Ava McDonald
**Project:** Langflow

> Diagram source: [`use-case-diagram.drawio`](./use-case-diagram.drawio) in this same `/docs` folder. Open it in draw.io / diagrams.net and export a PNG for the wiki page.

---

## Part 1: Requirements (FURPS+)

### Functional
The system must let a flow be executed programmatically over a REST API, with per-node results streamed back rather than returned only after the whole flow finishes.

*Evidence:* `src/backend/base/langflow/api/v1/chat.py` — `POST /build/{flow_id}/flow` starts a build job and `GET /build/{job_id}/events` streams results via `StreamingResponse(media_type="text/event-stream")`.

### Usability
Interactive UI controls must be operable via keyboard and exposed to screen readers, and are held to that standard by dedicated accessibility tests.

*Evidence:* `src/frontend/src/components/ui/__tests__/radio-group.a11y.test.tsx` and `popover.a11y.test.tsx`; 145 `.tsx` files under `src/frontend/src/components` use `aria-label`.

*(Note: separately, `src/frontend/src/i18n.ts` shows the app UI itself has an i18n framework wired up — verify how many languages are actually live in the running app, as opposed to `docs/i18n/*.json`, which are Docusaurus **documentation-site** translations, a different thing.)*

### Reliability
Database connections must automatically retry on transient startup failure rather than crashing the process.

*Evidence:* `src/backend/base/langflow/services/database/service.py` — `_create_engine_with_retry()` decorated with `@retry(wait=wait_fixed(2), stop=stop_after_attempt(10))`, gated by the `database_connection_retry` setting (~lines 281–282, 339–340, 410–412, 829).

### Performance
The system must support a pluggable cache backend (in-process vs. Redis) so caching can scale across multiple worker processes.

*Evidence:* `src/backend/base/langflow/services/cache/factory.py` (~lines 24–38) — `CacheFactory` selects `RedisCache`, `ThreadingInMemoryCache`, or `AsyncInMemoryCache` based on `settings.cache_type`.

### Supportability
Nearly all operational behavior (cache backend, rate limiting, DB retry, job-queue type) must be configurable via `LANGFLOW_*` environment variables, with no code changes.

*Evidence:* `src/backend/base/langflow/services/settings/base.py` (pydantic settings class with dozens of `LANGFLOW_*`-prefixed fields).

### Plus (constraints / interfaces / licensing)
The system is MIT-licensed, constrained to Python ≥3.10,<3.15, and ships LLM provider integrations (OpenAI, Anthropic, etc.) as separately-versioned optional packages rather than bundled dependencies.

*Evidence:* `LICENSE` (MIT); `pyproject.toml` (`requires-python = ">=3.10,<3.15"`); `src/lfx/src/lfx/components/openai/__init__.py` — a ~20-line shim that lazily `importlib.import_module("lfx_openai.components.openai")` and raises a `ModuleNotFoundError` telling you to `pip install lfx-openai` if it's absent.

---

## Part 2: Actors

- **Primary actor — Flow Builder.** The end user who designs and runs AI workflows on Langflow's visual canvas (the `FlowPage`).
- **Supporting actor — External LLM Provider API** (e.g., OpenAI, Anthropic). A third-party API that a flow's component nodes call out to at execution time to obtain model completions.
- **Offstage actor — Administrator/Auditor.** A superuser who never touches a flow directly but later reviews the `authz_audit_log` (via `GET /api/v1/authz/audit`) to confirm that access grants and changes were legitimate.

---

## Part 3: Brief Use Cases

**Build a Flow.** A Flow Builder opens a flow and assembles an AI pipeline by dragging components from the sidebar onto the canvas and wiring their inputs and outputs together; the system validates that connected handles are type-compatible and persists the resulting node/edge graph so it can be reopened later exactly as arranged.

*Implemented in:* `src/frontend/src/pages/FlowPage/index.tsx` (`FlowPage`), `src/frontend/src/pages/FlowPage/components/PageComponent/index.tsx` (canvas, `@xyflow/react`).

**Run a Flow.** A Flow Builder executes a saved flow to see its output for a given input; the system orders the flow's vertices by dependency, executes each one (calling out to an external LLM provider where a node requires it), and streams results back incrementally until the final output is available.

*Implemented in:* `src/backend/base/langflow/api/v1/chat.py` (`build_flow`, `get_build_events`), `src/lfx/src/lfx/graph/graph/base.py` (`Graph`).

**Share a Flow.** A Flow Builder who owns a flow grants another user access to it by creating a share record; the system checks that the requester is the owner (or a superuser), records the grant, and logs the action so it can be reviewed later.

*Implemented in:* `src/backend/base/langflow/api/v1/authz_shares.py` (`create_share`), `src/backend/base/langflow/services/authorization/guards.py` (`ensure_share_permission`).

---

## Part 4: Fully-Dressed Use Cases

### Use Case: Build a Flow

**Primary Actor:** Flow Builder

**Stakeholders and Interests:**
- Flow Builder — wants to assemble a working pipeline without writing code.
- Langflow (the system) — needs the flow persisted reliably so no work is lost.

**Preconditions:** Flow Builder is logged in and has a flow (new or existing) open in the editor.

**Success Guarantee:** The flow's current node/edge graph is persisted and reloads identically.

**Main Success Scenario:**
1. Flow Builder opens the Flow Page for a flow.
2. System renders the canvas with any existing nodes and connections.
3. Flow Builder drags a component from the sidebar onto the canvas.
4. System adds a node representing that component, showing its configurable inputs.
5. Flow Builder drags a connection from an output handle on one node to an input handle on another.
6. System renders an edge linking the two nodes.
7. Flow Builder repeats steps 3–6 until the pipeline is complete.
8. Flow Builder saves the flow.
9. System persists the updated flow to the database and confirms the save.

**Extensions:**
- 5a. The two handles have incompatible types:
  1. System refuses the connection and no edge is drawn.
- 3a. The dragged component is a custom component containing user-editable code:
  1. System parses the code to determine its inputs/outputs before rendering the node.
- 8a. Flow Builder navigates away without saving:
  1. System auto-saves the flow's current state before allowing navigation to proceed.
- 9a. The save request fails (e.g., database unavailable):
  1. System shows an error and keeps the unsaved canvas state so the Flow Builder can retry.

**Implemented in:** `src/frontend/src/pages/FlowPage/index.tsx`, `.../PageComponent/index.tsx`, `src/frontend/src/CustomNodes/GenericNode/index.tsx`, `src/frontend/src/hooks/flows/use-save-flow.ts`, `src/lfx/src/lfx/custom/code_parser/code_parser.py`.

---

### Use Case: Run a Flow

**Primary Actor:** Flow Builder

**Stakeholders and Interests:**
- Flow Builder — wants correct output for given inputs, visible as it's produced.
- External LLM Provider — supplies inference for any node that calls it.
- Langflow — needs per-node execution to be observable for debugging.

**Preconditions:** The flow is saved and all required inputs (e.g., API keys) are configured.

**Success Guarantee:** Every vertex executes in dependency order and the final output reaches the Flow Builder.

**Main Success Scenario:**
1. Flow Builder triggers a run from the UI.
2. Frontend starts a build job for the flow via the backend API.
3. System topologically orders the flow's vertices from its edges.
4. System opens a streaming connection to report build progress.
5. System executes each vertex in order, invoking its component logic.
6. A vertex wrapping an external LLM Provider calls that provider's API and receives a completion.
7. System streams each vertex's result to the frontend as it completes.
8. Flow Builder views the final output once the last vertex completes.

**Extensions:**
- 6a. The external LLM Provider times out or returns an error:
  1. System records the failure for that vertex and streams an error event for it.
- 5a. A vertex is missing a required credential (e.g., API key):
  1. System reports an error for that vertex without crashing the overall build job.
- 2a. The flow is a public flow being run by an unauthenticated visitor:
  1. System routes the request through the public build endpoint instead of the authenticated one.

**Implemented in:** `src/backend/base/langflow/api/v1/chat.py` (`build_flow`, `get_build_events`, `build_public_tmp`), `src/lfx/src/lfx/graph/graph/base.py` (`Graph`).

---

### Use Case: Share a Flow

**Primary Actor:** Flow Builder (flow owner)

**Stakeholders and Interests:**
- Flow Builder — wants to grant a collaborator access without transferring ownership.
- Administrator/Auditor — needs every grant recorded so it can be reviewed after the fact.

**Preconditions:** Flow Builder owns the flow (or is a superuser) and is authenticated.

**Success Guarantee:** A share record exists linking the recipient to the flow, and the grant is captured in the audit log.

**Main Success Scenario:**
1. Flow Builder opens the flow's sharing settings and specifies a recipient and access level.
2. System checks that the requester owns the resource or is a superuser.
3. System evaluates the request against the authorization guard.
4. System creates a share record linking the recipient to the flow.
5. System writes an audit log entry for the grant.
6. System invalidates any cached authorization policy for the affected users.
7. System confirms the share succeeded; the recipient can now access the flow.

**Extensions:**
- 2a. The requester is neither the owner nor a superuser:
  1. System rejects the request and no share record is created.
- 4a. A share for that recipient/resource already exists:
  1. System updates the existing record instead of creating a duplicate.
- 7a. Flow Builder later revokes the share:
  1. System deletes the share record, logs a revocation entry, and invalidates cached policy for the recipient.

**Special Requirements:** Every share write is recorded in the audit log, even in OSS mode with no authorization plugin registered.

**Implemented in:** `src/backend/base/langflow/api/v1/authz_shares.py` (`create_share`, `update_share`, `delete_share`), `src/backend/base/langflow/services/authorization/guards.py` (`ensure_share_permission`), `src/backend/base/langflow/services/database/models/auth/authz.py` (`AuthzShare`), `src/backend/base/langflow/api/v1/authz_audit.py` (`list_audit_log`).

---

## Part 5: Use Case Diagram

See [`use-case-diagram.drawio`](./use-case-diagram.drawio) — open in draw.io / diagrams.net, then export a PNG to embed in the wiki page.

Notation note: the dashed line from "Share a Flow" to the offstage Administrator/Auditor isn't strict UML (offstage actors technically never touch the system), but it's a common convention for showing "has an interest in" rather than a direct interaction. Flag this for your instructor's preference if they're strict about notation.

---

## Open items to verify before submitting

1. **"Playground" label** — confirm the exact screen name/label this fork's frontend uses for the chat/run panel.
2. **Public build endpoint semantics** (`build_public_tmp`, extension 2a in "Run a Flow") — confirm whether it truly skips auth entirely or differs some other way. Verify in `chat.py`.
3. **Error-handling semantics in the graph engine** (extensions 5a/6a in "Run a Flow") — verify against `src/lfx/src/lfx/graph/graph/base.py`'s actual exception handling.
4. **Exact route paths in `authz_shares.py`** (e.g., `""` vs `/{share_id}` per verb) — spot-check the decorators directly.
5. **i18n evidence** — check how many languages are actually functional in the running app UI (not just the Docusaurus docs site) before citing this as strong usability evidence.
6. **Custom component node type** — confirm custom components render through the same generic node component, gated by `customComponentGuards.ts`, rather than a dedicated node type.

Remember: this document was drafted with AI assistance from live codebase exploration — log this session in your course's AI Use Log format, noting that you verified the citations above against the running app/code before submitting.
