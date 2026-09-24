
## Part 1: Noun Phrase Analysis

Assumed main success scenarios (step numbers used in the "Found in" column):

- **Build a Flow:** 1. Flow Builder asks for a new flow, giving a name and a project. 2. System creates the flow in that project. 3. Flow Builder adds components, configures them, and connects one component's output port to another's input port. 4. System saves the components and connections and updates the last-modified time.
- **Run a Flow:** 1. Flow Builder selects a flow and enters an input value. 2. System checks the builder may execute the flow. 3. System runs the components in order, calling a model provider with its credential where a component needs one. 4. System records the input and output messages for the run. 5. System returns the outputs. 6. Flow Builder may send more input in the same session.
- **Share a Flow:** 1. Flow Builder selects a flow to share. 2. Flow Builder chooses a scope (user, team, or public) and a permission level. 3. System checks the builder owns the flow. 4. System creates the share. 5. System records the action in the audit trail.

| Noun phrase | Found in | Decision | Why |
|---|---|---|---|
| Flow Builder | All, actor | Conceptual class (Author) | A real person with an identity; the model calls this role Author |
| flow | All | Conceptual class | Central thing that is built, run, and shared |
| name | Build, step 1 | Attribute of Flow | Just text |
| description | Build (Flow attribute) | Attribute of Flow | Just text |
| project | Build, step 1 | Conceptual class | A named container with an owner and many flows |
| component | Build, step 3 | Conceptual class | Has its own identity, category, and configuration |
| configuration | Build, step 3 | Attribute of Component | Settings stored on a component |
| connection | Build, step 3 | Conceptual class | Links two components and has ports of its own |
| output port / input port | Build, step 3 | Attribute of Connection (sourcePort, targetPort) | Just names identifying a port |
| last-modified time | Build, step 4 | Attribute of Flow | Just a timestamp |
| canvas | Build, step 3 | Neither | User interface, not a domain concept |
| input value | Run, step 1 | Attribute of Run | Just text |
| run | Run, steps 3-4 | Conceptual class | One execution of a flow with a start time and status |
| session | Run, step 6 | Attribute of Run (sessionId) | Just an identifier that groups turns |
| model provider | Run, step 3 | Conceptual class | External organization the system calls out to |
| credential | Run, step 3 | Attribute of ModelProvider (credentialName) | Only the name of the stored credential is modeled |
| message | Run, step 4 | Conceptual class | A record with sender, text, and time that outlives the request |
| sender | Run, step 4 | Attribute of Message | Just a label ("User" or "Machine") |
| output(s) | Run, step 5 | Neither | Value returned to the actor; the durable form is Message |
| API key / authentication | Run, step 2 | Neither | Security mechanism, not part of this domain |
| share | Share, step 4 | Conceptual class | A grant with its own creator, target, and lifetime |
| scope | Share, step 2 | Attribute of Share | One of private / team / user / public |
| permission level | Share, step 2 | Attribute of Share | One of read / write / execute / admin |
| user (recipient) | Share, step 2 | Author (target of Share) | Same concept as Flow Builder, different role |
| team | Share, step 2 | Conceptual class | A group of people with a name and members |
| audit trail / audit entry | Share, step 5 | Conceptual class (AuditEntry) | A record that something happened, with an actor and a time |
| action, result | Share, step 5 | Attributes of AuditEntry | Just text |
| owner | Share, step 3 | Neither | A role of Author (the `owns` association), not a new class |
| Manager / Service / Controller / DTO | none | Neither | Software, not domain |

### What changed from the previous model

The old model (Flow, Component, Connection, Project, Run, Message, ModelProvider, Author) covered Build and Run but nothing for Share, so I added `Share`, `Team`, and `AuditEntry` with the associations `isGrantedBy`, `createdBy`, `targetUser`, `targetTeam`, `hasMember`, `performedBy`, and `concerns`. I added `Author owns Flow` and `Author starts Run`, because the contracts need to say who owns a new flow and who started a run. I changed `Flow contains Component` from `1..*` to `0..*`, because `createFlow` produces a flow before any component exists. I added `Run.sessionId` for chat turns. I removed `Flow.createdDate` because it does not exist in the code; the code only tracks the last-modified time.

### Updated domain model

Source: [`domain-model-a2b.mmd`](https://github.com/ava33333/langflow/blob/main/docs/domain-model-a2b.mmd)

```mermaid
classDiagram
    class Flow {
        name
        description
        lastModified
    }
    class Component {
        displayName
        category
        configuration
    }
    class Connection {
        sourcePort
        targetPort
    }
    class Project {
        name
    }
    class Run {
        startedAt
        status
        inputValue
        sessionId
    }
    class Message {
        text
        sender
        timestamp
    }
    class ModelProvider {
        name
        credentialName
    }
    class Author {
        username
    }
    class Share {
        scope
        permissionLevel
        createdAt
    }
    class Team {
        name
    }
    class AuditEntry {
        action
        result
        timestamp
    }

    Author "1" -- "0..*" Project : owns
    Author "1" -- "0..*" Flow : owns
    Project "1" -- "0..*" Flow : organizes
    Flow "1" -- "0..*" Component : contains
    Flow "1" -- "0..*" Connection : wires
    Connection "1" -- "1" Component : from >
    Connection "1" -- "1" Component : to >
    Flow "1" -- "0..*" Run : isExecutedAs
    Author "1" -- "0..*" Run : starts
    Run "1" -- "0..*" Message : produces
    Component "0..*" -- "0..1" ModelProvider : callsOut
    Flow "1" -- "0..*" Share : isGrantedBy
    Share "0..*" -- "1" Author : createdBy
    Share "0..*" -- "0..1" Author : targetUser
    Share "0..*" -- "0..1" Team : targetTeam
    Team "0..*" -- "0..*" Author : hasMember
    AuditEntry "0..*" -- "1" Author : performedBy
    AuditEntry "0..*" -- "0..1" Flow : concerns
```

## Part 2: System Sequence Diagrams

The External LLM Provider (supporting actor) and the Administrator/Auditor (offstage actor) are left out of the SSDs, since an SSD shows only the primary actor and the system.

### SSD 1: Build a Flow (source: [`ssd-build-a-flow.mmd`](https://github.com/ava33333/langflow/blob/main/docs/ssd-build-a-flow.mmd))

```mermaid
sequenceDiagram
    actor B as Flow Builder
    participant S as :Langflow
    B->>S: createFlow(name, projectId)
    S-->>B: flowId, name
    loop until the flow is complete
        B->>S: saveFlow(flowId, components, connections)
        S-->>B: lastModified
    end
```

### SSD 2: Run a Flow (source: [`ssd-run-a-flow.mmd`](https://github.com/ava33333/langflow/blob/main/docs/ssd-run-a-flow.mmd))

```mermaid
sequenceDiagram
    actor B as Flow Builder
    participant S as :Langflow
    loop more chat turns
        B->>S: runFlow(flowId, inputValue, sessionId)
        S-->>B: outputs, sessionId
    end
```

### SSD 3: Share a Flow (source: [`ssd-share-a-flow.mmd`](https://github.com/ava33333/langflow/blob/main/docs/ssd-share-a-flow.mmd))

```mermaid
sequenceDiagram
    actor B as Flow Builder
    participant S as :Langflow
    loop more recipients
        B->>S: createShare(flowId, scope, targetId, permissionLevel)
        S-->>B: shareId, targetName
    end
```

## Part 3: Operation Contracts

### Contract 1

**Operation:** `createFlow(name: String, projectId: ProjectID)`

**Cross-references:** Use case Build a Flow

**Preconditions:**
- The Author is logged in
- The Author owns a Project with projectId

**Postconditions:**
- A Flow instance was created
- Flow.name was set to name, or to name followed by a number in parentheses if the Author already owns a Flow with that name
- Flow.lastModified was set to the current time
- The Flow was associated with the Project
- The Flow was associated with the Author (owns)

### Contract 2

**Operation:** `runFlow(flowId: FlowID, inputValue: String, sessionId: String)`

**Cross-references:** Use case Run a Flow

**Preconditions:**
- A Flow with flowId exists and contains at least one Component
- The Author owns the Flow, or a Share grants the Author execute permission on it

**Postconditions:**
- A Run instance was created
- Run.startedAt was set to the current time
- Run.inputValue was set to inputValue
- Run.sessionId was set to sessionId
- Run.status was set to completed
- The Run was associated with the Flow
- The Run was associated with the Author (starts)
- A Message instance (the input message) was created
- The input Message.sender was set to "User"
- The input Message.text was set to inputValue
- The input Message.timestamp was set to the current time
- A Message instance (the output message) was created
- The output Message.sender was set to "Machine"
- The output Message.text was set to the text of the flow's output
- The output Message.timestamp was set to the current time
- Both Messages were associated with the Run

### Contract 3

**Operation:** `createShare(flowId: FlowID, scope: String, targetId: ID, permissionLevel: String)`

**Cross-references:** Use case Share a Flow

**Preconditions:**
- A Flow with flowId exists and the Author owns it
- No Share already exists for this Flow with the same scope and target
- If scope is user, an Author with targetId exists; if scope is team, a Team with targetId exists
- If scope is public, permissionLevel is execute
- Audit logging is enabled (it is off by default)

**Postconditions:**
- A Share instance was created
- Share.scope was set to scope
- Share.permissionLevel was set to permissionLevel
- Share.createdAt was set to the current time
- The Share was associated with the Flow
- The Share was associated with the Author (createdBy)
- If scope is user, the Share was associated with the target Author (targetUser)
- If scope is team, the Share was associated with the Team (targetTeam)
- An AuditEntry instance was created
- AuditEntry.action was set to "share:create"
- AuditEntry.result was set to "allow"
- AuditEntry.timestamp was set to the current time
- The AuditEntry was associated with the Author (performedBy)
- The AuditEntry was associated with the Flow (concerns)
