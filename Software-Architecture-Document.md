**Final Project, Part 2:** the full Software Architecture Document lives in the repository, beside its diagram sources:

| | |
|---|---|
| Document | [`docs/SAD.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/SAD.md) on `feat/watch-load-flows-path` |
| Final commit | [`afe5f6f351`](https://github.com/ava-l3nore/langflow/commit/afe5f6f351) |
| Diagram sources | [`/docs/*.mmd`](https://github.com/ava-l3nore/langflow/tree/feat/watch-load-flows-path/docs), 18 Mermaid files |
| Feature | Hot reload of flows from `LANGFLOW_LOAD_FLOWS_PATH`, issue [#11918](https://github.com/langflow-ai/langflow/issues/11918), PR [#16630](https://github.com/langflow-ai/langflow/pull/16630) |
| Evidence for my resume | [[Evidence]] |

## Contents of the SAD

1. Introduction
2. Use Case View: now with a fourth use case, **Deploy Flows from Files**, and a new actor, the **Operator**
3. Logical View: domain model, design class diagram of the flow watcher, interaction diagrams
4. Architectural View: the A3 architecture diagram with the feature placed in it
5. GRASP Analysis: Langflow's code and my own
6. Design Patterns: Template Method, Factory Method, Adapter; the registry I applied
7. Security Analysis: misuse cases, trust boundaries (new crossing C13), threat model, supply chain, the webhook rate limit
8. Global and Cultural Impact
9. Testing: A7 TDD, the feature's tests and coverage, the PR review findings
10. Activity and State Diagrams (below)
11. Architecture Decision Records: ADR-1 polling vs. file events, ADR-2 trigger lease vs. Postgres advisory lock
12. Conclusion

## Activity and state diagrams (Week 12)

These describe the behavior my feature adds. The sources are on the feature branch.

### Activity diagram: one watch pass

Source: [`docs/activity-watch-pass.mmd`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/activity-watch-pass.mmd)

```mermaid
flowchart TD
    %% Activity diagram (Week 12): one pass of the flow watcher (SAD section 10.1).
    %% Swimlanes: the watcher process, the operator's directory, and the database.
    START(("start"))

    subgraph LANE_W["Watcher process: _watch_flows_pass"]
        GATE{"async_writing gate open?<br/>(no migration running)"}
        LEASE{"lease acquired?"}
        DIFF["compare scan with applied"]
        REMOVED{"recorded file<br/>missing?"}
        WARNRM["warn once, keep flow,<br/>drop record"]
        ANY{"any file with<br/>mtime != applied?"}
        NEXT["take next changed file"]
        PARSE{"valid JSON?"}
        WARNJ["warn, record mtime<br/>(retry when file changes)"]
        EDITED{"row fingerprint ==<br/>applied fingerprint?"}
        WARNUI["warn: UI edits<br/>will be overwritten"]
        OK{"read and upsert<br/>succeeded?"}
        REC["record (mtime, new fingerprint)"]
        KEEP["log exception, record mtime anyway<br/>(known issue: not retried)"]
        MORE{"more changed files?"}
    end

    subgraph LANE_FS["Operator directory"]
        SCAN["list top-level *.json, stat mtimes"]
        READ["read file"]
    end

    subgraph LANE_DB["Database"]
        ACQ["conditional UPDATE on trigger_lease"]
        FIND["find flow row (id, endpoint name, name)"]
        UPSERT["upsert_flow_from_file<br/>(own transaction)"]
    end

    END(("end of pass"))

    START --> GATE
    GATE -- no --> END
    GATE -- yes --> ACQ --> LEASE
    LEASE -- no --> END
    LEASE -- yes --> SCAN --> DIFF --> REMOVED
    REMOVED -- yes --> WARNRM --> ANY
    REMOVED -- no --> ANY
    ANY -- no --> END
    ANY -- yes --> NEXT --> READ --> PARSE
    PARSE -- no --> WARNJ --> MORE
    PARSE -- yes --> FIND --> EDITED
    EDITED -- "no (edited in UI)" --> WARNUI --> UPSERT
    EDITED -- "yes / unknown" --> UPSERT
    UPSERT --> OK
    OK -- yes --> REC --> MORE
    OK -- no --> KEEP --> MORE
    MORE -- yes --> NEXT
    MORE -- no --> END
```

### State diagram: one flow file as the watcher sees it

Source: [`docs/state-flow-file.mmd`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/state-flow-file.mmd)

```mermaid
stateDiagram-v2
    %% State diagram (Week 12): one flow file in LANGFLOW_LOAD_FLOWS_PATH as the watcher sees it
    %% (SAD section 10.2). Each transition fires only on a pass in the process holding the lease.
    [*] --> Applied: watcher starts / priming records every file present
    [*] --> Unseen: file added after the watcher started

    Unseen --> Applied: pass / upsert committed
    Unseen --> Invalid: pass / not valid JSON
    Unseen --> Applied: pass / any other error, recorded anyway (known issue)

    Applied --> Changed: mtime differs (newer or older)
    Changed --> Applied: pass / upsert committed [warn if edited in UI]
    Changed --> Invalid: pass / not valid JSON
    Changed --> Applied: pass / any other error, recorded anyway (known issue)

    Invalid --> Changed: mtime differs (writer finished)

    Applied --> Removed: file deleted
    Changed --> Removed: file deleted
    Invalid --> Removed: file deleted
    Removed --> [*]: warn once, record dropped, flow kept

    note right of Applied
        record = (mtime, fingerprint of the flow row)
    end note
    note right of Removed
        A file that comes back later starts again as Unseen.
    end note
```

## Updates to earlier pages

- **[[Security Analysis]]:** the webhook rate limit (Part 7) is now committed ([`965f184383`](https://github.com/ava-l3nore/langflow/commit/965f184383)), and the SBOM is committed. On the final branch, custom code is admin-only by default (upstream #16288) and pypdf is 6.21.4, so the pypdf advisory no longer applies. SAD section 7 has the current state.
- **[[Requirements and Use Cases]]:** the draw.io use case diagram is replaced by [`docs/use-case-diagram.mmd`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/use-case-diagram.mmd), which adds the Operator and UC4. The Share a Flow extension 4a now says 409 Conflict, matching the code and the `createShare` interaction diagram.
