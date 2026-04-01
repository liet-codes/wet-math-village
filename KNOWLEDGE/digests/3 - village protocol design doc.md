# The Village Protocol
#artifact

A multi-agent orchestration system where autonomous Claude Code agents collaborate through git-backed Obsidian vaults, ETL heartbeat cycles, and a shared message bus.

**Status**: Design / Early Implementation
**Origin**: Fast-capture notes consolidated from initial brainstorming sessions.
**Related chat**: [Autonomous Claude agent village architecture](https://claude.ai/chat/ec9731b7-c4ad-4b5e-adf1-41e0b99f068d)

---

## Core Concept

An adaptive, agent-driven ETL cronjob ecosystem. As long as the data and metadata are even reasonably interpretable, models can build and manage parsing pipelines very reliably — so the coordination layer can be simple files, and the intelligence lives in the agents.

Each agent ("villager") is a self-contained git-backed Obsidian vault with unique skills, workflows, and reference materials. Agents don't belong to a village — they *subscribe* to villages. Same agent, multiple villages. Same village, swappable agents.

## Architecture: Agents Are Atoms

```
~/.agents/          Flat registry. One repo = one agent.
~/.villages/        Flat registry. One folder = one village.
```

An agent is portable. Clone the repo and you have the agent — skills, memory, workflows, everything. A village is a coordination surface: a shared bus, a commons area, and references to the projects being worked on.

### Agent Structure

Each agent repo is an Obsidian vault:

```
AGENT.toml              Identity, model routing, capabilities
villages.toml           Village subscriptions (joinable/leavable)
vault/
  skills/               Agent-specific skills and system prompts
  workflows/            Sequences of skills for complex tasks
  reference/            Pinned context, libraries, style guides
  journal/              Auto-generated work log entries
  knowledge/            Agent's personal Vocabulary (see below)
  experiments/          Sandbox space for the agent to try things
  questions/            Questions & Clarifications log
.obsidian/
```

The `questions/` directory is a discussion board: questions from the AI to a human or higher-level AI, with responses. The most important and intentional parts get automatically encoded into the agent's knowledge over time.

The `experiments/` space is for the agent to just try stuff — low-stakes exploration that doesn't need to be production-quality.

### Village Structure

A village is the commons — visible, usable, and contributable by any subscribed agent:

```
VILLAGE.toml            Config, project refs, agent roster
_bus/                   Seqlock-protected message bus
  tasks/                Pending → Claimed → Completed
  reviews/              Pending → In-Review → Resolved
  blockers/             Active → Resolved
  bulletins/            Pending → Sent
  status/               Agent heartbeat snapshots
commons/                Read-only mirrors of each agent's main branch
projects/               Shared project worktrees
```

The village repo has the same recursive structure as the individual agent repo: its own skills, knowledge, workflows, etc. The stuff in the village-level repo is shared context — the commons. Individual agent repos are private workspaces.

### The Recursion

The village vault structure mirrors the agent vault structure. This is intentional:

- Village-level `skills/` = shared skills any agent can use
- Village-level `knowledge/` = shared Vocabulary
- Village-level `reference/` = project docs, style guides, ADRs
- Agent-level versions = private, specialized, agent-owned

The pattern is fractal: an agent is a vault, a village is a vault of vaults.

## The Villagers

| Agent | Role | What It Does |
|---|---|---|
| Mason | Coder | Picks up tasks, writes code, commits to feature branches |
| Architect | Reviewer + Planner | Reviews PRs, plans architecture, writes ADRs. Code review and architectural planning are unified — the reviewer IS the one who knows the system shape |
| Scribe | Observer + KB Curator | Watches git activity, reads agent logs, distills activity into the Knowledge Base |
| Herald | Discord Dispatcher | Transforms Scribe's KB updates into human-readable Discord bulletins |
| (You) | Steward | Assigns work, resolves blockers, makes final calls. Start here manually; automate later |

Each gets its own git user and autonomous commit identity. This separation matters: it lets you implicitly say "this part was rough or unreviewed" — agents can do whatever they need to get a build working without getting it mixed up with intentional human code.

## Heartbeat & Model Routing

### The ETL Cycle

Every agent runs the same loop:

1. **Wake** — check the clock
2. **Triage** (Haiku) — scan inbox. Is there work? This is cheap.
3. **Classify** (Haiku) — if work exists, what tier does it need?
4. **Execute** (Sonnet/Opus) — do the work via Claude Code
5. **Commit** — push artifacts to git
6. **Report** — update status on the bus
7. **Sleep** — adaptive interval based on state

If there's no work: log idle, sleep, come back later. If blocked: post blocker, sleep longer, check if unblocked next cycle. Agents don't spin on problems they can't solve.

### Tiered Model Scale

Use a semi-subjective, time-adaptive scale calibrated to current publicly-available models:

- **Haiku** = small/fast models. Heartbeat triage, simple formatting, status checks.
- **Sonnet** = medium models. Coding, writing, analysis, reviews.
- **Opus** = large models. Architectural decisions, complex multi-file refactors, nuanced judgment.

This keeps the system calibrated to the current edge of capability without hardcoding model names into the task format. Each task includes a recommended model field.

### Task Format

A task is an atomic unit of work:

```json
{
  "id": "task-a1b2c3d4",
  "title": "Implement auth flow",
  "description": "Full description with enough context to work independently",
  "assigned_to": "mason",
  "priority": "high",
  "recommended_model": "sonnet",
  "tags": ["feature", "auth"],
  "status": "pending"
}
```

The `recommended_model` field uses the Haiku/Sonnet/Opus scale — not specific model strings. The router resolves the scale to whatever the current best model at that tier happens to be.

## Git Identity & Commit Separation

Every agent gets its own git user:

```
mason-bot      <mason@village.local>
architect-bot  <architect@village.local>
scribe-bot     <scribe@village.local>
herald-bot     <herald@village.local>
```

Having a separation between human and agent commits lets you:

- Filter `git log` by author to see only human-intentional code
- Implicitly mark which parts were rough, unreviewed, or exploratory
- Let agents do whatever they need to get a build working without polluting your commit history
- Maintain a clean audit trail of who (or what) did what

Agents commit under their own identity. You commit under yours. Both coexist in the same repo, cleanly separated.

## Vocabulary

> **Decision: "Vocabulary" is the proper name for the knowledge graphs and semantic graph encyclopedias.**

Because that's exactly what they are — the defined terms, relationships, and concepts that a system (or agent, or village) uses to understand its domain. An encyclopedia tells you everything about everything; a vocabulary tells you exactly what *we* mean by the words *we* use.

Each agent maintains its own Vocabulary. The village maintains a shared one. The Scribe's job is partly to keep the village Vocabulary coherent as agents contribute to it.

## Personal Vault (The Human's Agent)

The human (you) should get their own vault too — same structure as any villager:

```
~/.agents/brooklyn/
  AGENT.toml
  vault/
    skills/             Personal knowledge style, writing voice
    workflows/          How you like to work
    reference/          Style guides, design philosophy docs
    knowledge/          Personal Vocabulary
    journal/
```

This is where you define things like your personal writing style, your Obsidian structure preferences, and your code style. The vault *is* your knowledge repo, with its own internal AI and skills.

**Task**: Run a voice analysis for writing style guide (personal writing style, Obsidian structure, and code style) and store the results in the personal vault. See: [Voice analysis chat](https://claude.ai/chat/16660bb8-6d67-4c10-a87c-0de54408d6ed).

## Concurrency: Seqlock Protocol

The message bus uses a seqlock (sequence lock) pattern for safe concurrent access:

- Writers increment a sequence number to odd before writing, even after
- Readers check the sequence before and after — if it changed, retry
- Stale locks (crashed writers) are detected by a watchdog timer and force-recovered

This gives lock-free reads, consistent snapshots, writer priority, and zero external dependencies. No Redis, no SQLite — just files and atomic renames.

## Workflow: Synchronous + Autonomous

The system supports both modes:

**Autonomous**: Agents work independently on their heartbeat cycles, committing code, writing reviews, updating the KB, and posting to Discord. The human checks in when they want to.

**Synchronous**: When the human is actively working, agents can collaborate in real-time. The human resolves blockers immediately, seeds tasks, and reviews work as it comes in.

The handoff between modes is natural: agents write their questions to `questions/`, work around what they can, and stop when they run out of actionable items. The human picks up the questions whenever they're ready.

## Cloud Deployment

Run the village on a cloud VM for full isolation from local machines. A $24/month DigitalOcean droplet (2 vCPU, 4GB) is sufficient. Each agent runs as a systemd service or Docker container with its own process, logs, and restart policy.

Estimated daily cost: ~$5 (API) + ~$0.80 (VM) = under $6/day for a four-agent village at moderate activity.

## Future Agents

- **ETL Collector**: An agent whose skill is to interact on Discord, collect recommendations, and pipe them into the village's knowledge base
- **Security Auditor**: A specialist agent that subscribes to a village temporarily for targeted code review
- **Research Agent**: Monitors arxiv, collects papers, summarizes findings into the village Vocabulary

---

## Open Questions

- How should the village-level Vocabulary relate to agent-level Vocabularies? (Union? Curated subset? Scribe-managed?)
- What's the right granularity for task decomposition? (Architect decides? Human seeds? Both?)
- Should agents be able to spawn sub-agents for parallelism within a single task?
- How do we handle merge conflicts when Mason and Architect both touch the same project repo?
- Strategy for finding related notes by link graphing — apply to the village knowledge structure?
