# Build Demo and Applied Analysis

## Build Notes

### Pre-requisites & Versions

[https://github.com/langflow-ai/langflow/blob/main/DEVELOPMENT.md](https://github.com/langflow-ai/langflow/blob/main/DEVELOPMENT.md)

- **Operating System:** Windows 11 running WSL 2, Ubuntu 26.04
- **IDE:** Visual Studio Code v1.92+
- **Version Control:** Git v2.43.0 / Git for Windows v2.53.0
- **Python:** v3.14.4
- **Package & Project Manager:** `uv` v0.12.13
    - Installed via Windows PowerShell: `powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"`
- **Frontend Runtime:** Node.js v22.12.0 LTS & `npm` v10.9.0
- **Build System:** GNU Make 4.4.1

### Commands

** this is the repeatable version. I had to do some extra commands to uninstall some things so that sort of stuff I did not include.

```bash
# 1. Fork + clone (already done before this session)
git clone https://github.com/<your-username>/langflow.git
cd langflow
git remote add upstream https://github.com/langflow-ai/langflow.git
git remote set-url --push upstream no_push

# 2. Install nvm, then correct Node version
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
# close/reopen terminal
nvm install 22.12
nvm use 22.12
nvm alias default 22.12

# 3. Install unzip (needed for a frontend dependency's browser download)
sudo apt update
sudo apt install unzip -y

# 4. Skip an optional Chrome download that failed in WSL (only needed for browser-based tests)
echo 'export PUPPETEER_SKIP_DOWNLOAD=true' >> ~/.bashrc
export PUPPETEER_SKIP_DOWNLOAD=true

# 5. Install everything
make init

# 6. Run it (two terminals)
make backend      # terminal 1, http://localhost:7860
make frontend     # terminal 2, http://localhost:3000
```

### How Long It Took

- I already had Git and Python installed so I did not need to wait for those to download
- So this actually took me a couple days to do because I kept running into issues and then putting it down and picking it up again later. I also was having issues because I missed that I was supposed to install WSL.
- **WSL Installation & Environment Initialization:** ~3–5 minutes
- **Dependency Installation** (`make init`): ~10 minutes
- **`uv` Linux Installation & Virtual Environment Re-creation:** ~1–2 minutes
- **First Application Launch (`make frontend` / `make backend`):** ~3-5 minutes; ran in separate terminals & double checked by looking at corresponding URLS

### Troubleshooting & Technical Issues

*Phase 1 — Native Windows attempt (before WSL):*

- **OS incompatibility:** The project's tooling and paths assume Unix. Running setup commands in native Windows PowerShell caused pathing errors and syntax failures (e.g. `source`). *Fix:* Installed WSL (`wsl --install`) to run all build steps in native Ubuntu instead.

*Phase 2 — Early WSL attempts (Gemini-assisted):*

- **Cross-OS `.venv` conflict:** A `.venv` originally created under Windows PowerShell contained Windows binaries (`.venv/Scripts`), which don't work when activated from bash. *Fix:* Recreated `.venv` from inside WSL to get correct Linux binary paths (`.venv/bin`).
- **Rust/Maturin compile failure:** Running `uv` from PowerShell forced some dependencies to compile from source, failing due to missing C++ build tools. *Fix:* Running the same install from inside WSL let `uv` pull pre-compiled Linux wheels instead of compiling locally.
- **OneDrive file-locking:** Running `uv`/builds inside a repo cloned to a OneDrive-synced path caused permission errors, since OneDrive's sync engine locks files mid-operation. *Fix:* Re-cloned into WSL's native Linux filesystem (`~/`), outside any Windows-synced folder.

*Phase 3 — Reset and rebuild (current session):*

- **npm version mismatch:** System npm (9.2.0 via `apt`) didn't match the project's required version (10.9.0). *Fix:* Installed `nvm`, used it to install and default to Node v22.12.0 / npm 10.9.0.
- **Duplicate/conflicting clones:** Ended up with multiple clones of the repo in different locations (including one still inside OneDrive), causing confusion about which copy VS Code and the terminal were actually using. *Fix:* Identified all clones via `git remote -v` / `pwd`, kept only the one in WSL's native filesystem, deleted the others.
- **Stray build artifacts:** Leftover `.venv`, `node_modules`, and `__pycache__` folders from earlier attempts risked conflicting with a fresh install. *Fix:* Used `git clean -xdf` to remove all untracked/ignored build files before reinstalling.
- **Puppeteer/Chrome download failure:** `npm install` failed because a bundled dependency (puppeteer) couldn't download and extract a Chrome binary inside WSL — first due to a missing `unzip` binary, then due to a corrupted partial download even after installing `unzip`. *Fix:* Installed `unzip`, then set `PUPPETEER_SKIP_DOWNLOAD=true` to skip that optional browser download entirely, since it's only needed for a test suite not required to run the app.

### Project Accuracy and Documentation

Langflow's `DEVELOPMENT.md` is well organized and easy to read, and it is accurate for the paths it actually supports. The gaps I hit were real but clustered, and none of them were in the sections the project clearly maintains most carefully.

**Accurate and genuinely useful**

- Version pins for Node and npm are correct and specific — `v22.12 LTS` and `v10.9`, not a vague "recent version."
- The Option 1 prerequisites include a WSL-specific warning to confirm `which npm` resolves to a Linux location rather than a Windows one, which anticipates a real and confusing failure mode.
- The git remote setup is complete and correct, including `git remote set-url --push upstream no_push` — a safeguard many projects omit.
- Expected console output is shown for both services, so success can be confirmed by comparison rather than guesswork.
- The `/health` endpoint check gives positive confirmation that the backend is actually up, not just that a process started.
- Ports are stated explicitly (7860 backend, 3000 frontend) and matched what I saw.
- The "Some Quirks" section is unusually honest: it documents a flaky test, files that modify themselves, and links an open issue for inconsistent component-refresh behavior.

**Missing, wrong, or contradictory**

- No Python version is stated anywhere, despite this being a Python project. `uv` resolves it from `pyproject.toml`, so the build works, but a contributor cannot check compatibility before starting.
- `unzip` is not listed as a prerequisite, although a frontend dependency requires it to extract a downloaded browser binary.
- Puppeteer is never mentioned — not in the prerequisites and not in "Troubleshooting frontend build issues." This was the failure that cost me the most time, and a single line about `PUPPETEER_SKIP_DOWNLOAD` would have resolved it immediately.
- There is no warning against cloning into a Windows-synced path such as OneDrive. The document shows Windows/WSL awareness elsewhere, which makes this omission inconsistent rather than simply absent.
- `make run_clic` appears twice in the frontend troubleshooting section and is a typo for `make run_cli`. No such target exists in the Makefile, so the one section written to rescue a broken frontend build gives a command that fails.
- `make init` is documented as running `uvx pre-commit install`, but a later section titled "Optional pre-commit hooks" instructs you to install them with `uv sync` followed by `uv run pre-commit install`. Either the hooks are already installed and that section is redundant, or they are not and `make init`'s description is wrong.

**One clarification about my own build:** the npm version mismatch I hit is not a documentation failure. The document specifies npm v10.9 correctly; I ran into 9.2.0 because that is what `apt` installs by default.

## Analysis & Design Discussion

For my Langflow project, doing analysis means investigating the problem it is built to solve without committing to how any of it is implemented. A concrete thing I would investigate during analysis is what a Langflow workflow actually means to a Langflow user. A user treats a workflow as a document they save and reopen, as a template they copy from the starter projects, and as something that runs and produces output. By using the application and watching what users expect a flow to do, I can understand more about the product and its potential shortcomings.

Doing design on Langflow means deciding how the system meets user expectations, especially when several workable options exist and the job is to pick among them. A concrete decision is where execution state lives while a flow is running — specifically, whether the React canvas holds the authoritative state of a run and reports it to the FastAPI backend, or whether the backend owns it and the canvas is only a view that subscribes to updates. Both are buildable. The choice determines whether a run survives a browser refresh, whether two people can watch the same execution, and how much has to be re-sent on every interaction. That is a tradeoff argument rather than a discovery, which is what separates it from the analysis question above.

## Domain Model

Diagram source committed at https://github.com/ava33333/langflow/blob/main/docs/domain-model.mmd

```mermaid
classDiagram
    class Flow {
        name
        description
        createdDate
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

    Author "1" -- "0..*" Project : owns
    Project "1" -- "0..*" Flow : organizes
    Flow "1" -- "1..*" Component : contains
    Flow "1" -- "0..*" Connection : wires
    Connection "1" -- "1" Component : from >
    Connection "1" -- "1" Component : to >
    Flow "1" -- "0..*" Run : isExecutedAs
    Run "1" -- "0..*" Message : produces
    Component "0..*" -- "0..1" ModelProvider : callsOut
```

## Representational Gap Findings

| Domain concept | Where it lives in the code | How close is the match? |
| --- | --- | --- |
| Flow | `src/backend/base/langflow/services/database/models/flow/model.py`, class `Flow` | Close. A single persisted entity holding name, description, and icon — the same thing a user saves and reopens. Split for transport into `FlowCreate`, `FlowRead`, `FlowUpdate`, and `FlowHeader`, but those are API request and response shapes rather than separate domain ideas. |
| Project | `src/backend/base/langflow/services/database/models/folder/model.py`, class `Folder` | Partial — a naming gap rather than a structural one. The UI and Langflow's own documentation call this a Project; the code calls it a Folder and defines a `DEFAULT_FOLDER_NAME` constant. The structure matches what users expect, but the vocabulary does not. |
| Run | No persisted entity. Execution exists at runtime as `Graph` in `src/backend/base/langflow/graph/graph/base.py`, reached through the `/build` endpoints, which return a job ID for streaming events. Conversational output lands in `MessageTable` in `services/database/models/message/model.py`. | Poor. There is no `Run` model alongside `Flow`, `Folder`, `Message`, and `User`. A run exists as a transient in-memory `Graph`, a job ID, a stream of events, and rows scattered across other tables. |

**What the Run gap costs the project:** the concept a user cares about most — "I ran this flow and here is what happened" — has no single place in the system that owns it. Anything that needs a whole execution, such as replaying a run, comparing two runs, or reporting where one failed, has to reassemble it from several sources that were not designed to be joined. That makes execution history hard to query, and it means features about runs are more expensive to build than features about flows.

## Iteration in A Live Project

Langflow's current development most resembles Construction, with some parts of it fitting into Elaboration. The architectural risks that define Elaboration have been settled for years: the Python/FastAPI backend, the TypeScript/React canvas, the SQLModel persistence layer, and the component-index startup path are all stable, and commits change behavior inside that structure rather than rearranging it. Over the last three months the repository shows roughly 900 commits. The qualification is that Langflow's domain keeps expanding underneath it: every new model provider or integration arrives as a small subsystem with its own unresolved questions, which looks like Elaboration scoped to one component. The system as a whole is in Construction; individual integrations enter at Elaboration.

A single iteration here is short and continuous rather than a scheduled block. Over the last three months upstream `main` took 892 commits, of which only 43 are merge commits, meaning most pull requests are squash-merged into a single commit and the release notes list one line per PR. Of those commits, 595 are prefixed `fix` and 94 `feat` — roughly six fixes for every feature, which is what building out and hardening known functionality looks like rather than resolving architectural unknowns. Tags show three overlapping rhythms: a daily development build (`v1.13.0.dev0` through `dev14`, one per day through early September), stable patch releases every week or two (`v1.12.1` on September 8, `v1.12.2` on September 15), and minor versions roughly every one to two months (`v1.12.0` on September 1). The daily dev tags are automated build artifacts rather than iterations in any planning sense. The real unit of iteration is the individual pull request: scoped, reviewed, squashed, and absorbed continuously, with version boundaries applied after the fact rather than planned toward.