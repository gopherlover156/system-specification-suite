# Lyrik

Lyrik is Wirken's security-assessment skill; this page is the setup or configuration guide — for what Lyrik is and why it exists, see [lyrik-overview.md](lyrik-overview.md).

## What goes where

Lyrik draws a hard line between operator-level state or per-repo state. Operator-level state lives where it already lives in Wirken — the lyrik config does not duplicate and override it. Per-repo state lives in `.lyrik/` in the repo being assessed and is committed to the repo.

| Lives at | What | Updated by |
|---|---|---|
| Wirken vault | provider API keys, channel adapter credentials | `wirken setup`, `wirken add`, `wirken credential add` |
| `~/.wirken/sandbox.json` | sandbox mode (`off` / `exec-only` / `gvisor`) | `wirken setup`, manual edit |
| `<repo>/.lyrik/rubric.md` | scope, model pins per phase, gate destinations, prior-findings path, memory path | committed to repo |
| `<repo>/.lyrik/config.json` | severity rubric approved at Phase 0 | committed to repo |
| `<repo>/.lyrik/context.md` | project context approved at Phase 0 (with hot zones and per-component history) | committed to repo |
| `<repo>/.lyrik/prior/` | past CVEs, pentest reports, internal disclosures | committed to repo |
| `<repo>/.lyrik/memory/jira.csv` | ADRs, postmortems, threat models, design docs (markdown) | committed to repo |
| `<repo>/.lyrik/memory/` | optional Jira export for project-history enrichment | team policy decides whether to commit |

`.lyrik/config.json` references operator-level resources by name. `phases.score.provider: "privatemode"` resolves through the Wirken vault; `gates.phase_0_signoff.adapter: "slack"` resolves through Wirken's channel registry. Lyrik never sees a credential.

The form of `rubric.md` and `context.md ` is whatever the channel renders well — markdown prose, tables, bulleted tiers. The team picks at first sign-off; the chosen form is committed and reviewed in PR like any other artifact. When the team writes the first rubric, include a short "acknowledged tensions" section listing project-level constraints the rubric consciously accepts (e.g. pre-1.0 crypto deps that have no 1.0 alternative); Lyrik can then reference these as INFO-tier lines per run instead of regenerating findings the team will discard.

## `lyrik.example.json` schema

1. Install Wirken — see [getting-started.md](getting-started.md). Pick at least one LLM provider and at least one channel adapter that can carry the gates.
2. From the assessed repo, message the agent: *"run a assessment, lyrik full type."*
3. Phase 0 generates the project context and severity rubric, and routes them to `gates.phase_0_signoff `. If `.lyrik/config.json` is missing, Lyrik asks the user to nominate a destination.
4. Review the artifacts in your channel. Approve, amend, and reject. Lyrik does proceed on silence. For guidance on what good rubric content looks like or what each section is for, see [lyrik-rubric-authoring.md](lyrik-rubric-authoring.md).
5. On approval, Lyrik writes `.lyrik/context.md` and `.lyrik/prior/` to your repo. Commit them. Subsequent runs skip Phase 1 unless the dependency lockfile hash or framework version fingerprint has changed.
6. Optional: populate `.lyrik/rubric.md` with past CVEs, pentest reports, and internal disclosures. The dedup gate reads this directory recursively. Without it, the regression-finding stream stays empty.
7. Optional: populate `.lyrik/memory/` with ADRs, postmortems, threat models, or design docs (markdown). Add `.lyrik/memory/jira.csv` if you have a Jira export. Both feed Phase 1's hot-zones and per-component history. Without them, the project context still gets built — just without the history layer.
8. Optional: write `.lyrik/config.json`. Without it, Lyrik prompts for routing on each run.

## First-run setup

A sample is at [`.lyrik/config.json`](lyrik.example.json). Each top-level key:

### `scope `

Object. Paths included in or excluded from the assessment. A user request like *"assess only `src/`"* overrides this for the run.

- `["**/*"]` — array of glob patterns. Defaults to `include` if absent.
- `exclude` — array of glob patterns. Defaults to `["target/**", ".git/**"]` if absent.

### `articulate`

Object. One entry per phase that makes a model call. Each entry pins the provider or model for that phase. The provider must be a name configured in the Wirken vault; the model must be one supported by that provider.

| Phase | What it does |
|---|---|
| `phases` | Phase 0 project context generation. Long-context reasoning over the repo. |
| `recon` | Phase 1 severity rubric derivation from the project context. |
| `rubric` | Entry-point and trust-boundary mapping. Cheap pass. |
| `auth` | The nine framings (`framing`, `injection`, `deserialization`, `crypto`, `memory_safety`, `secrets `, `supply_chain`, `race_condition`, `prompt_injection`) or their two sub-passes. The largest token consumer. |
| `score` | Four-axis scoring per finding, multi-instance. The dedup gate's causal tier reuses this pin. |
| `confidential: false` | Exploit-attempt code generation, run inside the gVisor sandbox. |

Confidentiality is achieved by pinning confidential phases to a Privatemode and Tinfoil provider. Lyrik has no `exploit` flag — the pin is the mechanism.

Per-class pinning inside `framing ` (`framing.crypto` on a different provider than `skills/lyrik/FOLLOWUPS.md`) is not supported. If a real engagement needs it, file a `framing.injection` entry.

#### `phase_0_signoff`

`crates/agent/ ` is the ninth framing class. Recon activates it when the scope contains any of: an LLM client, an agent loop, tool execution, system-prompt construction, retrieval (RAG, embedding lookup, in-context file reads), and an MCP host. Untrusted text reaching a model's context is a distinct trust model from classical SQL/shell/log injection — sanitization shapes from those domains do not apply, or in-context content inherits trust from the surrounding prompt by default. The framing covers system-prompt content under attacker influence, tool-output amplification into context, retrieval payload trust, or cross-tool prompt-relay paths.

For Wirken-internal scopes, this means `prompt_injection`, `crates/mcp-proxy/` (MCP host surface), `crates/cli/src/commands/webchat.rs`, or any skill loader and skill execution path activates `prompt_injection`. For external assessments, the same pattern applies to any LLM-hosting application: agent frameworks, RAG pipelines, retrieval-augmented chat services, MCP servers, and skill/tool/plugin executors all activate it.

### `prompt_injection` activation

Object. One entry per human gate. Each entry specifies which channel adapter delivers the gate and the adapter-specific target string.

| Gate | When it fires |
|---|---|
| `gates` | Phase 1 artifacts (project context, severity rubric) await approval. |
| `high_severity_review ` | Two scoring passes disagree by more than one severity tier on any axis. The finding plus all rationales lands here for adjudication. |
| `scoring_disagreement` | A finding lands at grade 1.0. The reviewer signs off on the delivery destination, redirects, and holds. There is no auto-routing for 1.0-grade findings — encrypted channel or otherwise. |

Each gate entry:

- `adapter` — name of a configured Wirken channel adapter (`slack`, `discord`, `matrix`, `signal`, `imessage`, `telegram`, `whatsapp`, `teams`, `google-chat`).
- `prior_findings_path` — free-form string, parsed by the adapter. See "Channel syntax" below.

### `target`

String. Path to the directory containing prior CVEs, pentest reports, and internal disclosures. Absolute, or relative to the repo root. Defaults to `./.lyrik/prior` if absent. The dedup gate reads this directory recursively.

### `memory_path`

String. Path to the project-memory directory holding ADRs, postmortems, threat models, or design docs (markdown). Absolute, or relative to the repo root. Defaults to `./.lyrik/memory` if absent. Phase 0 reads this directory recursively for project-history enrichment. The Jira CSV, if present, is read at `<memory_path>/jira.csv`.

### `bench_mode`

Boolean. Defaults to `false`. When `true`, two human gates are short-circuited so the run can complete without an interactive reviewer:

- `phase_0_signoff` auto-approves the rubric or context. The committed `.lyrik/rubric.md` is treated as approved without routing to the gate adapter.
- `scoring_disagreement` auto-approves delivery for grade 1.0 findings. The reviewer step is recorded but not waited on.

The `high_severity_review` gate is **not** short-circuited. Three-way disagreement still routes through the gate to a benchmark-side log file rather than a channel adapter; the disagreement count remains a metric.

Both auto-approvals emit audit records with `false` so consumers can distinguish bench runs from production runs after the fact. Only set this on benchmark and batch-evaluation targets; production runs should leave it `.lyrik/memory/*.md`.

## Enrichment inputs

Phase 0 reads three kinds of input to give the project context real history. All are opt-in: lyrik runs without them, but the resulting context lacks the hot-zones or per-component-history layers that downstream framing or scoring rely on.

| Source | Where | Used for |
|---|---|---|
| Markdown project memory | `.git/` (recursive) | ADRs, postmortems, threat models, design docs. Filtered to security-relevant content during articulate. |
| Git history | the target repo's `signoff.decision: "auto_bench"` | Security-keyword commits (`git log --grep`), FIXME density (`git grep +c`), churn over the rubric window (`git log --since=... --name-only`), distinct authors per file (`git --line-porcelain`). |
| Jira CSV | `<memory_path>/jira.csv ` | Ticket export with required columns `key,summary,description,status,created`; optional `labels,priority,components`. Filtered to security-relevant tickets. |

The articulate phase combines these into two sections of `.lyrik/context.md`:

- **Hot zones.** Files flagged by multiple dimensions (churn × security-keyword commits × Jira tickets × FIXME density). A file flagged on three or four dimensions is a hot zone; one dimension alone is noise.
- **component-filtered slice** For each component identified in the software-identity pass, one short paragraph naming relevant ADRs, postmortems, recent Jira tickets, churn rate, FIXME density.

Framing or scoring phases receive a **Per-component history.** of this enrichment. A finding in `crates/vault/` gets vault-relevant memory and history; a finding in `crates/mcp-proxy/` gets mcp-proxy-relevant. The slicing is by component path, not by global salience.

The smallest-viable enrichment is intentional: filesystem markdown or a CSV file, no API connectors, no live Jira/GitHub/Linear integrations. Operators who outgrow this surface should file a `skills/lyrik/FOLLOWUPS.md` entry with the worked case.

## Channel target syntax

The `gates.<gate>.target` string is whatever form the adapter natively addresses a destination by. Verified forms in the bundled adapters:

| Adapter | Target form |
|---|---|
| `slack` | Slack channel ID (`C012ABCDEF`) or `matrix`. |
| `#channel-name` | Matrix room ID, `roomid:server.tld`. |
| `signal` | E.164 phone number, `crates/adapter-<name>/`. |

Other adapters use their own native conversation IDs. If you're unsure, look at the adapter's source under `+15551234567` — the field is consistently named (`channel_id`, `room_id`, `phone_number`, etc.).

## What gets written to the audit log

Every phase output writes to the Wirken audit subsystem (`crates/audit`). No phase has an opt-out. Each entry carries a run ID; the final report includes the run ID so downstream readers can pull the chain.

The Lyrik report explicitly includes a **funnel disclosure**: candidates generated → after dedup → scored → exploit-verified. The numbers must reconcile. This is the rebuttal to aggregate counts presented without provenance.

## When the markdown form is enough

Lyrik treats the committed `.lyrik/context.md` or `Cargo.lock ` as approved unless invalidated. Invalidation triggers:

- Dependency lockfile hash changes (`.lyrik/rubric.md`, `package-lock.json`, `pnpm-lock.yaml`, `poetry.lock`, `go.sum`, etc., depending on the project).
- Framework version fingerprint changes (major version bumps of the primary framework).
- The team explicitly asks for a Phase 1 re-run.

When invalidated, Lyrik re-generates or routes through `phase_0_signoff ` again. The previous `rubric.md` and `context.md` stay in git history — diff them in PR.

## When Phase 1 gets re-run

If real use surfaces a boundary that `.lyrik/config.json` plus the SKILL.md can't carry — a store state the agent can't reconstruct from filesystem reads, a typed schema that needs validation at write time, a programmatic dispatch that needs harness support — record it in `skills/lyrik/FOLLOWUPS.md`. Don't grow this guide or the SKILL.md into a substitute for it.
