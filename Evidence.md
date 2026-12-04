Each course-related line on my resume, and the public artifact that backs it. Nothing here contains personal information.

Fork: <https://github.com/ava-l3nore/langflow> · Upstream: <https://github.com/langflow-ai/langflow>

## Project entry

**Langflow, open-source visual builder for AI agents and workflows (Python, FastAPI, React).** Contributor in a fork during CSCI 360, Fall 2026.

| Claim | Evidence |
|---|---|
| Langflow is an open-source visual framework for building AI agents | Upstream [README](https://github.com/langflow-ai/langflow), MIT license |
| Work done in a public fork | <https://github.com/ava-l3nore/langflow> |

## Bullets

| # | Bullet (as on the resume) | Evidence |
|---|---|---|
| 1 | Documented the architecture of Langflow, an open-source visual framework for building AI agents: requirements and use cases, system sequence diagrams with operation contracts, and logical architecture diagrams. | Wiki: [[Requirements and Use Cases]], [[SSDs and Operation Contracts]], [[Logical Architecture]]. Diagram sources: commit [`96114f09e8`](https://github.com/ava-l3nore/langflow/commit/96114f09e8) (A3). Final document: [`docs/SAD.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/SAD.md), 18 Mermaid diagrams in `/docs` |
| 2 | Analyzed design patterns in the codebase and applied refactorings: Factory Method for StorageServiceFactory and the GRASP Controller principle for build_flow, tracing behavior across a large, unfamiliar codebase. | Wiki: [[Design Patterns]]. Commits [`8c963c8579`](https://github.com/ava-l3nore/langflow/commit/8c963c8579) (Factory Method registry) and [`e34345b42d`](https://github.com/ava-l3nore/langflow/commit/e34345b42d) (Controller refactor). Diagrams: [`8866ffa5bf`](https://github.com/ava-l3nore/langflow/commit/8866ffa5bf) |

## Bullets to add if I keep them

| # | Bullet | Evidence |
|---|---|---|
| 3 | Implemented opt-in hot reload of deployed flows in Langflow (`LANGFLOW_WATCH_FLOWS_PATH`, issue #11918), using polling and a database lease so exactly one of several workers applies each change; covered by 16 unit and 3 system tests; opened upstream pull request #16630 (open, not merged). | Issue [#11918](https://github.com/langflow-ai/langflow/issues/11918). PR [#16630](https://github.com/langflow-ai/langflow/pull/16630). Commits [`bd48cac153`](https://github.com/ava-l3nore/langflow/commit/bd48cac153) (feature), [`910cc2d772`](https://github.com/ava-l3nore/langflow/commit/910cc2d772) (rollback fix). Design: [`docs/DESIGN.md`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/DESIGN.md). Test counts: SAD §9.4. Page: [[Final Project: Code Complete]] |
| 4 | Performed STRIDE threat modeling and an OWASP Top 10 review of Langflow, documenting 4 threats, 4 misuse cases and 13 trust-boundary crossings, and implemented a per-flow webhook rate limit in the FastAPI API layer with a test that fails without it. | Wiki: [[Security Analysis]]. SAD §7. Commit [`965f184383`](https://github.com/ava-l3nore/langflow/commit/965f184383). Test `test_webhook_is_rate_limited_per_flow` fails with `assert 202 == 429` when the handler change is removed |
| 5 | Raised test coverage of a Langflow API helper module from 68% to 75% with 23 characterization tests, and found and fixed a silent data-loss bug in multi-flow ZIP export using Red/Green/Refactor. | Wiki: [[Automated Testing and TDD]]. Commits [`84c5ee692c`](https://github.com/ava-l3nore/langflow/commit/84c5ee692c) (tests), [`1da42600b1`](https://github.com/ava-l3nore/langflow/commit/1da42600b1) (Red), [`f53335fc20`](https://github.com/ava-l3nore/langflow/commit/f53335fc20) (Green), [`5c81879595`](https://github.com/ava-l3nore/langflow/commit/5c81879595) (Refactor), [`03d91b1668`](https://github.com/ava-l3nore/langflow/commit/03d91b1668) (coverage before/after) |
| 6 | Generated a CycloneDX SBOM of 3,210 components for Langflow and triaged its Python dependencies against OSV (28 packages with advisories), tracing a pypdf denial-of-service advisory from file upload to the vulnerable parser. | [`docs/sbom.json`](https://github.com/ava-l3nore/langflow/blob/feat/watch-load-flows-path/docs/sbom.json). Wiki: [[Security Analysis]] Part 6. SAD §7.6 |

## Skills (course-backed)

| Skill | Evidence |
|---|---|
| Python, FastAPI, SQLModel, pytest | Feature and tests above |
| UML modeling (use case, domain, class, sequence, activity, state), Mermaid | SAD §2, §3, §10; `/docs/*.mmd` |
| GRASP, GoF design patterns, architecture decision records | SAD §5, §6, §11 |
| STRIDE, OWASP Top 10, trust boundary analysis | SAD §7 |
| SBOM (Syft, CycloneDX), OSV triage | SAD §7.6 |
| TDD, characterization tests, coverage.py | SAD §9 |
| Git, semantic commits, upstream pull requests | Commit history on the fork; PR #16630 |
