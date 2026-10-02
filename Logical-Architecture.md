Logical Architecture

Diagram sources are committed in /docs: architecture-layers.mmd, seq-run-a-flow.mmd, seq-share-a-flow.mmd.

1. Architectural Style
                                                                                           Langflow is a layered, client-server xecution pipeline and a pluginmechanism for authorization. The frontend (src/frontend/, React and Zustand) is a separate talks to the FastAPI backend over RES/base/langflow/ is layered: api/(routers such as api/v1/chat.py and api/v1/authz_shares.py) imports from services/ (auth/, authorization/, job_queue/, chat/) anls/ (Flow, User, AuthzShare), forexample from langflow.services.chat.service import ChatService in chat.py. The graph engine and          component framework live in a separatgraph/graph/base.py,graph/vertex/base.py, custom/custom_component/component.py), and AGENTS.md documents the intended direction langflow → langflow-core → langflow-base → lfx. Running a flow is event-driven: POST           /build/{flow_id}/flow returns a job_iuild in the background, and anEventManager feeds a queue that the client polls at GET /build/{job_id}/events. Authorization is a plugin point: BaseAuthorizationService is defined in lfx, and the OSS pass-through LangflowAuthorizationService is registered by default. It is not a clean textbook layering, because some services import upward from langflow.flow (see section 4).

2. Logical Architecture Diagram


    subgraph PRES["Presentation (client)"]
        FE["src/frontend/src<br/>components/ · stores/ (Zustand)"]
    end


- the architectural concern
- the three GRASP findings

Next steps                                                                                           
1. Check the diagrams render. I couldn't test them. Paste each .mmd into https://mermaid.live. The re   dashed arrows in the layer diagramtting the right edges, and I onlycounted those by hand.                                                                            2. Copy the page into the wiki. Eithee" in the GitHub wiki editor andpaste, or clone https://github.com/ava33333/langflow.wiki.git and save the file as Logical-Architecture.md.                                                                          3. Commit the /docs files with uv runal architecture and interactiondiagrams". I did not run any git commands. From Windows, git also refused the WSL path with a "dubious ownership" error, so run it from your WSL terminal.                                      4. Submit the wiki page link on OAKS our usual format.

The line numbers in the page come from your current main. Re-check them if you pull upstream changes first.

Want me to quiz you on the page before you present?                                                  
✻ Cooked for 50s · done 8:34 PM
                                                                                                       im confused that link you put for the. can you just give me the info in md format?
                                                                                                       The link in the page points at docs/ t does nothing until you commit andpush the .mmd files, and the file path I gave you is only a local Windows path. Here is the whole page as markdown, with the broken link removed. Paste it straight into the wiki editor.

---                                                                                                  
Logical Architecture                                                                                 
Diagram sources are committed in /docs: architecture-layers.mmd, seq-run-a-flow.mmd, seq-share-a-flow.mmd.                                                                                
1. Architectural Style
                                                                                                     Langflow is a layered, client-server xecution pipeline and a pluginmechanism for authorization. The frontend (src/frontend/, React and Zustand) is a separate client that talks to the FastAPI backend over REST. The backend in src/backend/base/langflow/ is layered: api/   (routers such as api/v1/chat.py and as from services/ (auth/,authorization/, job_queue/, chat/) and from services/database/models/ (Flow, User, AuthzShare), for example from langflow.services.chat.service import ChatService in chat.py. The graph engine and      component framework live in a separatgraph/graph/base.py,graph/vertex/base.py, custom/custom_component/component.py), and AGENTS.md documents the intended direction langflow → langflow-core → langflow-base → lfx. Running a flow is event-driven: POST       /build/{flow_id}/flow returns a job_iuild in the background, and anEventManager feeds a queue that the client polls at GET /build/{job_id}/events. Authorization is a plugin point: BaseAuthorizationService is defined in lfx, and the OSS pass-through                   LangflowAuthorizationService is regis clean textbook layering, because some services import upward from langflow.api and lfx imports from langflow (see section 4).              
2. Logical Architecture Diagram
                                                                                                     Source: docs/architecture-layers.mmd.encies that point the wrong way.

mermaid                                                                                              flowchart TB
    subgraph PRES["Presentation (client)"]
        FE["src/frontend/src<br/>components/ · stores/ (Zustand)"]                                       end

    subgraph API["API layer: src/backend/base/langflow/api"]                                                 V1["v1/<br/>chat.py · flows.py"]
        V2["v2/"]                                                                                            APIU["api/build.py · api/util
    end                                                                                              
    subgraph SVC["Service layer: langflow/services"]                                                         AUTH["auth/ · authorization/"
        JQ["job_queue/ · chat/ · cache/ · variable/"]
        MB["memory_base/ · flow/ · storage/ · tracing/"]                                                     DEPS["deps.py (service lookup
    end

    subgraph DATA["Persistence: services/database"]                                                          MODELS["models/ (flow, user, age)<br/>crud.py · session.py"]
        ALEMBIC["alembic/ migrations"]                                                                   end
                                                                                                         subgraph CORE["Execution core: sr
        GRAPH["graph/ (Graph, Vertex, Edge)"]
        COMP["custom/ (Component) · components/"]                                                            LFXSVC["services/ (Base*Servi
    end

    FE -- "HTTP / REST" --> V1
    FE -- "HTTP / REST" --> V2                                                                           V1 --> APIU
    V1 --> DEPS                                                                                          APIU --> DEPS
    DEPS --> AUTH                                                                                        DEPS --> JQ
    DEPS --> MB                                                                                          V1 --> MODELS
    AUTH --> MODELS
    JQ --> MODELS                                                                                        MB --> MODELS
    APIU --> GRAPH
    GRAPH --> COMP                                                                                       AUTH -. implements .-> LFXSVC
    MODELS --> ALEMBIC
                                                                                                         MB -. "VIOLATION: services import
    COMP -. "VIOLATION: lfx imports langflow" .-> MODELS

    linkStyle 16,17 stroke:#d33,stroke-dasharray:4
                                                                                                     3. Interaction Diagrams
                                                                                                     3a. runFlow (expands SSD 2, Use Case:
                                                                                                     Source: docs/seq-run-a-flow.mmd. This inputValue, sessionId) event from the "Run a Flow" SSD. The SSD shows outputs returned directly, while the implementation returns a job_id immediately and streams results as ev

mermaid
sequenceDiagram
    participant C as Frontend / API client
    participant B as chat.py::build_flow
    participant Z as authorization.guonService)
    participant Q as JobQueueService
    participant E as EventManager
    participant G as Graph (lfx)
    participant V as Vertex (lfx)
    participant K as Component (lfx)
    participant CS as ChatService

    C->>B: POST /build/{flow_id}/flow
    B->>B: _read_flow(session, flow_i
    B->>Z: ensure_flow_permission(user, EXECUTE, ...)
    Z-->>B: allow (OSS) or 403/404 (p
    B->>Q: start_flow_build(): create_queue(job_id)
    Q-->>B: (queue, EventManager)
    B->>Q: start_job(job_id, generate
    B-->>C: {job_id}

    Note over Q,CS: background task, decoupled from the HTTP request
    Q->>G: create_graph() / build_gra
    Q->>CS: set_cache(flow_id, graph)
    Q->>G: sort_vertices()
    loop each runnable vertex
        Q->>G: build_vertex(vertex_id
        G->>V: build(...)
        V->>K: instantiate_class(...), run outputs
        K-->>V: results / artifacts
        V-->>G: VertexBuildResult
        G-->>Q: next runnable vertices
        Q->>E: end_vertex event
    end
    Q->>E: on_end()
    C->>B: GET /build/{job_id}/events (polling)
    B-->>C: events from queue

Code: api/v1/chat.py:304-476 (build_ftart_flow_build),lfx/graph/graph/base.py:2277 (build_vertex).

3b. createShare (SSD 3, Use Case: Share a Flow)

Source: docs/seq-share-a-flow.mmd. Thd, scope, targetId, permissionLevel).AuthzShare is the Share from the domain model, and audit_decision writes the AuditEntry.

mermaid
sequenceDiagram
    participant C as Frontend
    participant R as authz_shares.py::create_share
    participant S as AsyncSession (DbSession)
    participant Z as LangflowAuthorizzationService)
    participant M as AuthzShare (model)
    participant AU as authorization.u

    C->>R: POST /api/v1/authz/shares
    R->>R: _resolve_resource_owner(session, resource_type, resource_id)
    R->>S: select owner of Flow/Deployment/...
    S-->>R: owner_id (None -> 404)
    R->>R: _ensure_can_administer_share(user, owner_id)
    R->>Z: supports_cross_user_fetch() / is_enabled()
    Z-->>R: bool
    alt not owner, not superuser, no plugin
        R-->>C: 403 (masked to 404 by deny_to_404)
    end
    R->>Z: ensure_share_permission(user, ShareAction.CREATE)
    Z-->>R: allow (OSS) or HTTPExcept
    R->>R: _ensure_supported_share_permission() (PUBLIC needs execute)
    R->>M: AuthzShare(resource_id, scvel, created_by)
    R->>S: add(row), flush(), commit()
    alt insert conflict
        R-->>C: 409
    end
    R->>Z: sync_share(id) / sync_sharvalidate_all()
    R->>AU: audit_decision(action="share:create", result="allow")
    R-->>C: 201 ShareRead

Code: api/v1/authz_shares.py:304-384 (create_share), :265 (_ensure_can_administer_share), :229 (_refresh_policy_for_share).

4. Architectural Concern: services/ and api/ depend on each other

Services should sit below the API layer, but several import upward from langflow.api:

┌─────────────────────────────────────────────────┬──────────────────────────────────────────────────┐
│                      File                 Import                      │
├─────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│                                                 │ from langflow.api.utils.kb_helpers import        │
│ services/memory_base/service.py:33 ejection_reason,                   │
│                                                 │ resolve_embedding_selection                      │
├─────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ services/memory_base/kb_path_helperapi.utils.kb_helpers import        │
│                                                 │ KBStorageHelper, ...                             │
├─────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ services/flow/flow_runner.py:13    api.utils import                   │
│                                                 │ cascade_delete_flow                              │
├─────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ services/authorization/flow_data_ovapi.utils.execution_errors import  │
│                                                 │ caller_owns_flow                                 │
├─────────────────────────────────────────────────┼──────────────────────────────────────────────────┤
│ services/background_execution/service.py:764    │ from langflow.api.v2.hitl import                 │
│                                                 │ mark_card_superseded                             │
└───────────────────────────────────────────────────────────────────────┘

The bottom package also imports the tow.py:6 has from langflow.helpers.flow import get_flow_by_id_or_name, ..., which contradicts the documented langflow → ... → lfx direction.

Cost: a service cannot be tested or changed without loading API-layer code, and the "lightweight standalone executor" (lfx) cannot run standalone for components that need langflow. Several of these
imports sit inside functions to avoidggests the cycle is real and hard toreason about.

5. GRASP in Langflow

Applied well: Protected Variations (with Polymorphism)

BaseAuthorizationService (lfx/services/authorization/base.py) with its default LangflowAuthorizationService (services/authorization/service.py).

class LangflowAuthorizationService(BaseAuthorizationService):
    """OSS pass-through authorization service (always allows)."""
def get_authorization_service() -> Baervices/deps.py

Authorization is a likely change point, since enterprise RBAC may replace it. Routes like create_share
and build_flow only call ensure_*_perhich implementation sits behind it.The abstract base is the stable interface, and different subclasses answer the same enforce() call.

Applied well: Information Expert

AuthService.authenticate_user and create_user_tokens (services/auth/service.py).

if not self.verify_password(password,
    ...
    return None
access_token_expires = timedelta(secotings.ACCESS_TOKEN_EXPIRE_SECONDS)

The class that holds the password-verification logic and the token-expiry settings is the one that
validates credentials and mints tokeno knowledge of how.

Violated: Controller / High Cohesion

api/v1/chat.py::build_flow, lines 349-356. The same pattern repeats at lines 218, 575 and 930.

async with session_scope() as session:
    flow = await _read_flow(session,
    if flow is None:
        public_stmt = select(Flow).wh
            Flow.id == flow_id,
            Flow.access_type == Acces
        )
        flow = (await session.exec(public_stmt)).first()

A Controller should receive the request and delegate. This handler builds SQL, decides public-vs-private visibility, checks permissions, sanitizes data and starts the job, in about 170 lines of a 1,299-line file. It is hard to test without a database, and the visibility rule is copied into four handlers, so one policy change must be made four t