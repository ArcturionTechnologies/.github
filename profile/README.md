# Arcturion Technologies

**Open-source software and AI engineering: knowledge-graph memory, multi-agent architecture, model routing, evaluation and native macOS tooling.**

Arcturion Technologies publishes the engineering behind a multi-agent working system: a local knowledge graph that gives agents source-linked context, a file-first architecture for organizing many agents, and a set of tools for evaluating agent behavior, governing decisions and keeping shared instructions consistent. The project repositories below are public and MIT-licensed, and each ships with a CI workflow. Requirements, architecture and review are human-directed; implementation is AI-assisted.

## Knowledge and memory engineering

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Brain](https://github.com/ArcturionTechnologies/arcturion-brain) | Agents lose the decisions, dependencies and evidence around the work they are doing. | Ingests selected files through Markdown, code, config and property-list extractors; builds nodes and directed, typed relationships in SQLite (with full-text search); ranks candidates and expands connected context into a budgeted context pack with a pointer back to each source. A machine-readable ontology defines the relationship vocabulary (82 predicates, 43 node types, 12 families), with inverses and test-enforced parity. Python, HTTP and MCP interfaces. [Interactive demo](https://arcturiontechnologies.github.io/arcturion-brain/). | Python, SQLite/FTS, YAML ontology, MCP |
| [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture) | A person should be able to see what each agent owns, and an agent should boot from a defined order rather than guess. | A file-first design with four working areas (agent workspaces, shared HQ, the ATLAS document workspace, the runtime) connected by the Brain as a retrieval layer. Includes a synthetic sample agent workspace, a boot manifest and an [interactive architecture tour](https://arcturiontechnologies.github.io/constellation-architecture/). | Markdown, HTML site, Python checks |
| [Arcturion Memory](https://github.com/ArcturionTechnologies/arcturion-memory) | Markdown agent memory drifts: undated notes, duplicates, index hubs pointing at renamed files. | Five command-line tools to audit metadata, find duplicate notes, health-check, rebuild indexes and search past notes. | Python (standard library; optional embeddings for dedupe) |
| [Wikilink Tools](https://github.com/ArcturionTechnologies/arcturion-wikilink-tools) | References inside a note vault are not navigable, and folder indexes go stale. | Converts backtick-wrapped Markdown paths into wikilinks when the target exists, and maintains managed folder and section indexes. Preview by default; writes only with `--apply`. | Python |

## AI and agent systems

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Evals](https://github.com/ArcturionTechnologies/arcturion-evals) | Agent behavior changes quietly after a prompt, model or tool update. | Runs fixed task suites against any agent, scores answers with deterministic checks, stores history and draws the trend. Offline replay demo. | Python (standard library) |
| [Arcturion Flywheel](https://github.com/ArcturionTechnologies/arcturion-flywheel) | Corrections, approvals and decisions from agent sessions are rarely reused. | Reads feedback material, deduplicates it, screens it for secrets, and writes a record set, eval cases and a chat-format fine-tuning corpus for review. | Python |
| [Arcturion Decision Router](https://github.com/ArcturionTechnologies/arcturion-decision-router) | Small bounded decisions are either handed entirely to a model or left entirely to a person. | Rules settle what rules can settle; optional model judges are consulted within cost and call limits; every answer gets a receipt, and thin or conflicting evidence is handed back rather than guessed. | Python (standard library) |
| [Arcturion Grounding Gates](https://github.com/ArcturionTechnologies/arcturion-grounding-gates) | Tool-using agents claim completion without checking, ask answered questions, or repeat menus. | Configurable hooks that run when a prompt arrives, around agent questions, and before a turn ends, to surface context and flag unsupported claims or repetition. | Python |
| [Arcturion Governance](https://github.com/ArcturionTechnologies/arcturion-governance) | Shared agent workspaces accumulate drift, and it is hard to tell whether agents are improving. | Five tools: an auto-fixer limited to undoable changes, a drift sentinel, a weekly agent scorecard, a decision journal with review dates, and an advisory second-opinion model. | Python (standard library) |
| [Harness Neutrality](https://github.com/ArcturionTechnologies/harness-neutrality) | Each AI coding tool reads its own instruction file, and hand-maintained copies drift apart. | Generates instruction files from one JSON configuration and checks the files on disk against the expected output. | Python (no runtime dependencies) |
| [Arcturion Skill Sync](https://github.com/ArcturionTechnologies/arcturion-skill-sync) | The same skill folder has to exist in several agent tools. | Links skill folders into Claude Code, Codex and Hermes from one JSON manifest, validates each `SKILL.md` first, and tracks the links it manages. | Python, PyYAML |
| [Arcturion Reach](https://github.com/ArcturionTechnologies/arcturion-reach) | Passing a message into a running agent session mid-turn. | A local file-based mailbox: a command queues a record, and a cooperating hook can pick it up and return it as context to its host. | Python (standard library) |

## Native apps

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Images](https://github.com/ArcturionTechnologies/arcturion-images) | Local media libraries are hard to catalog and organize programmatically. | A Swift library (`ImagesCore`) for catalog storage, imports, metadata, search and organization, a JSON-lines CLI with explicit business/personal capacity and write authorization, and SwiftUI app source. Source release; not a signed or notarized app. | Swift 6, SwiftUI, SQLite, Apple frameworks |

## Tooling and automation

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Research](https://github.com/ArcturionTechnologies/arcturion-research) | One research question often needs several sources, and results overlap. | Classifies the query's intent, runs that intent's sources cheapest-first, stops when results are sufficient, deduplicates and returns one ranked list with a per-source status report. 25 source adapters. | Python, requests |
| [Arcturion Workflows](https://github.com/ArcturionTechnologies/arcturion-workflows) | n8n workflows built by clicking cannot be reviewed or reproduced. | Describes a workflow in JSON, builds it locally, and creates or updates it in n8n by name so repeated runs do not duplicate it. `deploy` plans unless `--apply` is passed. | Python, n8n API |
| [Arcturion Web Monitor](https://github.com/ArcturionTechnologies/arcturion-web-monitor) | Uptime checks are noisy when they report every run. | Checks pages listed in one JSON file, compares with the last run, and reports only state changes, plus an optional daily digest and accepted-problem suppression. | Python (standard library) |
| [Arcturion Document Integrity](https://github.com/ArcturionTechnologies/arcturion-document-integrity) | A filled PDF can be valid and still contain the wrong values. | Reads the saved AcroForm, compares it with an explicit field map and fill plan, and reports differences; an optional stop hook can run the check before an agent session ends. | Python, PDF forms |
| [Arcturion Gate](https://github.com/ArcturionTechnologies/arcturion-gate) | Agents need to use credentials without holding the stored values. | A local encrypted store whose brokered tools let an agent request credential use by reference. **Early project; not independently security audited.** | Python, macOS |

**Folder architecture, second brains, workflows and surfaces:** see the [architecture showcase](https://github.com/ArcturionTechnologies/constellation-architecture/blob/main/docs/folder-architecture.md) and the public [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture) tour.

## Related work

Model routing with thermal gating, Claude Code hooks and plugins, and native MCP servers are published on the Founder's personal profile: [github.com/Robert-ArcturionTech](https://github.com/Robert-ArcturionTech).

Engineering notes on the design behind these projects: [engineering field notes](https://github.com/ArcturionTechnologies/.github/tree/main/docs/engineering) · [how the parts connect](https://github.com/ArcturionTechnologies/.github/blob/main/docs/architecture.md) · [evidence and its limits](https://github.com/ArcturionTechnologies/.github/blob/main/docs/evidence.md).

[Website](https://arcturiongroup.com) · [Founder: Robert Lingoes](https://github.com/Robert-ArcturionTech) · [Contribution guide](https://github.com/ArcturionTechnologies/.github/blob/main/docs/contributing.md)
