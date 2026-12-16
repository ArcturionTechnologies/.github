<p align="center"><a href="https://arcturiongroup.com/technologies"><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/banner.svg" alt="Arcturion Technologies · Field manuals, builder’s kits and open-source tools for people who work with AI agents." width="100%"></a></p>

<p>
<a href="https://arcturiontech.gumroad.com"><img src="https://img.shields.io/badge/Shop-arcturiontech.gumroad.com-A8C0CC?style=flat-square&labelColor=1B1F23" alt="Shop on Gumroad"></a>
<a href="https://github.com/Robert-ArcturionTech"><img src="https://img.shields.io/badge/Founder-Robert%20Lingoes-3E4850?style=flat-square&labelColor=1B1F23" alt="Founder: Robert Lingoes"></a>
</p>

Everything here comes out of a working multi-agent system that is in daily use: a knowledge graph that gives agents source-linked context, a file-first architecture for organizing many agents, a shared work-ticket queue, and tools that check agent behavior and keep instructions consistent. Requirements, architecture and review are human-directed; implementation is AI-assisted.

See how it all fits together on [arcturiongroup.com](https://arcturiongroup.com/technologies), including a [live picture of the Brain](https://arcturiongroup.com/brain).

<p align="center"><a href="https://arcturiongroup.com/brain"><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/brain-graph.webp" alt="The Brain’s knowledge graph: silver points joined by fine lines on graphite, names and contents hidden" width="100%"></a></p>

<h3><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/h-store.svg" alt="In the store" width="100%"></h3>

| Product | What it is | Price |
| :-- | :-- | :-- |
| [Agent Readiness Sampler](https://arcturiontech.gumroad.com/l/agent-readiness-sampler) | Compare two answers to one brief and catch the weak one. Start here. | Free / pay what you want |
| [The Arcturion Agentic Ecosystem](https://arcturiontech.gumroad.com/l/the-arcturion-agentic-ecosystem) | Field manual: follow one assignment from the owner's brief to the finished work. | $11 |
| [Structure of an Agentic Folder](https://arcturiontech.gumroad.com/l/structure-of-an-agentic-folder) | Field manual: build a department folder another session can pick up. | $11 |
| [AI Agent Evaluation Starter Kit](https://arcturiontech.gumroad.com/l/ai-agent-evaluation-starter-kit) | Find the check an answer failed and record it. | $39 |

<h3><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/h-soon.svg" alt="Coming to the store" width="100%"></h3>

Built and tested; store listings are being finished. Each link goes to the product's showcase page.

| Product | What it is |
| :-- | :-- |
| [The Arcturion Brain](https://github.com/ArcturionTechnologies/the-arcturion-brain) | A governed memory for AI agents: typed knowledge graph, write validator and risk check over CLI, MCP and HTTP. |
| [Agent Work Tickets](https://github.com/ArcturionTechnologies/agent-work-tickets) | File-backed work tickets for teams of AI agents: leases, review tiers, approvals that stay with a person. |
| [ArcturionMuse](https://github.com/ArcturionTechnologies/arcturion-muse) | Dream mode for AI agents: far-but-related note pairings and hunches from your own notes. |
| [Agent Creative Practice](https://github.com/ArcturionTechnologies/agent-creative-practice) | A local evidence registry and review gallery for agent-made creative work. |

<h3><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/h-open.svg" alt="Free and open source" width="100%"></h3>

The repositories below are public and MIT-licensed, and each ships with a CI workflow.

### Knowledge and memory engineering

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Brain](https://github.com/ArcturionTechnologies/arcturion-brain) | Agents lose the decisions, dependencies and evidence around the work they are doing. | Ingests selected files through Markdown, code, config and property-list extractors; builds nodes and directed, typed relationships in SQLite (with full-text search); ranks candidates and expands connected context into a budgeted context pack with a pointer back to each source. A machine-readable ontology defines the relationship vocabulary (82 predicates, 43 node types, 12 families), with inverses and test-enforced parity. Python, HTTP and MCP interfaces. [Interactive demo](https://arcturiontechnologies.github.io/arcturion-brain/). | Python, SQLite/FTS, YAML ontology, MCP |
| [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture) | A person should be able to see what each agent owns, and an agent should boot from a defined order rather than guess. | A file-first design with four working areas (agent workspaces, shared HQ, the ATLAS document workspace, the runtime) connected by the Brain as a retrieval layer. Includes a synthetic sample agent workspace, a boot manifest and an [interactive architecture tour](https://arcturiontechnologies.github.io/constellation-architecture/). | Markdown, HTML site, Python checks |
| [Arcturion Memory](https://github.com/ArcturionTechnologies/arcturion-memory) | Markdown agent memory drifts: undated notes, duplicates, index hubs pointing at renamed files. | Five command-line tools to audit metadata, find duplicate notes, health-check, rebuild indexes and search past notes. | Python (standard library; optional embeddings for dedupe) |
| [Wikilink Tools](https://github.com/ArcturionTechnologies/arcturion-wikilink-tools) | References inside a note vault are not navigable, and folder indexes go stale. | Converts backtick-wrapped Markdown paths into wikilinks when the target exists, and maintains managed folder and section indexes. Preview by default; writes only with `--apply`. | Python |

### AI and agent systems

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

### Native apps

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Images](https://github.com/ArcturionTechnologies/arcturion-images) | Local media libraries are hard to catalog and organize programmatically. | A Swift library (`ImagesCore`) for catalog storage, imports, metadata, search and organization, a JSON-lines CLI with explicit business/personal capacity and write authorization, and SwiftUI app source. Source release; not a signed or notarized app. | Swift 6, SwiftUI, SQLite, Apple frameworks |

### Tooling and automation

| Build | Problem | Architecture / approach | Stack |
| --- | --- | --- | --- |
| [Arcturion Research](https://github.com/ArcturionTechnologies/arcturion-research) | One research question often needs several sources, and results overlap. | Classifies the query's intent, runs that intent's sources cheapest-first, stops when results are sufficient, deduplicates and returns one ranked list with a per-source status report. 25 source adapters. | Python, requests |
| [Arcturion Workflows](https://github.com/ArcturionTechnologies/arcturion-workflows) | n8n workflows built by clicking cannot be reviewed or reproduced. | Describes a workflow in JSON, builds it locally, and creates or updates it in n8n by name so repeated runs do not duplicate it. `deploy` plans unless `--apply` is passed. | Python, n8n API |
| [Arcturion Gate](https://github.com/ArcturionTechnologies/arcturion-gate) | Agents need to use credentials without holding the stored values. | A local encrypted store whose brokered tools let an agent request credential use by reference. **Early project; not independently security audited.** | Python, macOS |

**Folder architecture, second brains, workflows and surfaces:** see the [architecture showcase](https://github.com/ArcturionTechnologies/constellation-architecture/blob/main/docs/folder-architecture.md) and the public [Constellation Architecture](https://github.com/ArcturionTechnologies/constellation-architecture) tour.

<h3><img src="https://raw.githubusercontent.com/ArcturionTechnologies/.github/main/assets/h-related.svg" alt="Related work" width="100%"></h3>

Claude Code hooks and plugins and native MCP servers are published on the Founder's personal profile: [github.com/Robert-ArcturionTech](https://github.com/Robert-ArcturionTech).

Engineering notes on the design behind these projects: [engineering field notes](https://github.com/ArcturionTechnologies/.github/tree/main/docs/engineering) · [how the parts connect](https://github.com/ArcturionTechnologies/.github/blob/main/docs/architecture.md) · [evidence and its limits](https://github.com/ArcturionTechnologies/.github/blob/main/docs/evidence.md).

[Shop](https://arcturiontech.gumroad.com) · [Founder: Robert Lingoes](https://github.com/Robert-ArcturionTech) · [Contribution guide](https://github.com/ArcturionTechnologies/.github/blob/main/docs/contributing.md)
