# Phase 0 — Local Testing & Deployment Plan

A precise step-by-step plan for you (Brooklyn) and an instance of Claude Code to
test and run the Village Protocol locally using Docker Compose.

---

## Prerequisites

You need these installed on your Windows 11 machine:

- **Docker Desktop for Windows** (includes Docker Compose v2)
- **Git** (you already have this)
- **A text editor** (VS Code, Obsidian for viewing vaults, etc.)
- **An Anthropic API key** with access to Haiku and Sonnet

---

## Known Gaps to Fix Before Running

The v2 codebase as-written has these incomplete or missing pieces that Claude Code
needs to complete before anything will run:

### 1. Missing: Docker deployment files (v2 doesn't have them)

The v1 blueprint had `deploy/Dockerfile` and `deploy/docker-compose.yml` but v2
was restructured without porting them. Need to write new ones adapted to the flat
`~/.agents/` + `~/.villages/` topology.

### 2. Missing: Mason's system prompt

`heartbeat.py` line 261 looks for `vault/skills/system-prompt.md` inside the
agent directory. The CLI creates the directory structure but doesn't write any
system prompt. Each agent needs a `system-prompt.md` in its vault that tells
Claude Code what it is and how to behave. The prompts from v1 (`prompts/mason.md`,
etc.) need to be adapted and placed into the agent vault during `village agent create`.

### 3. Missing: `discord.py` module

`heartbeat.py` v1 imported `discord.py` for Herald. The v2 orchestrator has no
`discord.py`. Needs to be ported from v1, or Herald will crash.

### 4. Missing: `git_ops.py` module

v2 doesn't have the git operations helper. The agents need git identity setup in
their project worktrees. The CLI does `git config` during `agent create`, but there's
no helper for commit-and-push operations that the heartbeat's `execute_work` relies on
(Claude Code handles git directly via bash, so this is lower priority, but the commons
refresh logic needs it).

### 5. Missing: Commons refresh mechanism

v1 had `update-commons.sh`. v2 has no equivalent. The commons worktrees need periodic
`git fetch && git reset --hard origin/main` to stay current.

### 6. Bug: `seqlock.py` uses `time` but doesn't import it

Line 371 in `claim_task()` calls `time.time()` but `time` is imported at the top —
actually this is fine, `time` IS imported. But double-check all imports.

### 7. Bug: `cmd_join` hardcodes `roles = ["coder"]`

When joining a village, the CLI always sets `roles = ["coder"]`. Needs a `--roles`
flag so you can join as reviewer, observer, or dispatcher.

### 8. Bug: `village_cli.py` `cmd_run` runs `python3 -m orchestrator.heartbeat`

This assumes the `orchestrator` package is on `PYTHONPATH`. In Docker, the working
directory and Python path need to be set correctly.

### 9. Missing: Test task + dry-run mode

No way to test the heartbeat loop without calling the real Anthropic API. Need either
a `--dry-run` flag or a mock mode for Phase 0 smoke testing.

### 10. Missing: `setup.py` / `pyproject.toml`

The `village` CLI isn't installable. Need a minimal package config so `pip install -e .`
makes the `village` command available.

---

## Step-by-Step Plan

### Step 1: Set Up the Project Repository

```bash
# Create a new repo for the village protocol
mkdir village-protocol
cd village-protocol
git init

# Copy the v2 codebase into it
# (You'll get this from the files I output earlier)
```

The final repo structure after Claude Code finishes should be:

```
village-protocol/
├── README.md
├── pyproject.toml               # NEW — makes `village` CLI installable
├── .env.example
├── .gitignore
├── village_cli.py               # Entry point
├── orchestrator/
│   ├── __init__.py
│   ├── __main__.py
│   ├── agent_config.py
│   ├── bus.py
│   ├── discord.py               # NEW — ported from v1
│   ├── heartbeat.py
│   ├── router.py
│   └── seqlock.py
├── prompts/                     # Agent system prompts (installed into vaults)
│   ├── mason.md
│   ├── architect.md
│   ├── scribe.md
│   └── herald.md
├── templates/
│   ├── AGENT.toml
│   ├── VILLAGE.toml
│   └── villages.toml
├── scripts/
│   ├── refresh-commons.sh       # NEW — cron-able commons updater
│   └── seed-test-task.sh        # NEW — seeds a test task for Phase 0
├── deploy/
│   ├── Dockerfile               # NEW — adapted for flat topology
│   └── docker-compose.yml       # NEW — adapted for flat topology
└── tests/
    └── test_seqlock.py          # NEW — smoke test for seqlock
    └── test_bus.py              # NEW — smoke test for bus operations
```

### Step 2: Claude Code Fixes the Gaps

Hand Claude Code this task list. Each is a concrete, completable unit of work:

**Task 2a: Write `pyproject.toml`**
- Minimal Python package so `pip install -e .` works
- Entry point: `village = village_cli:main`
- No external dependencies (stdlib only)

**Task 2b: Write `deploy/Dockerfile`**
- Base: `ubuntu:24.04`
- Install: git, python3, nodejs (for Claude Code CLI), curl, jq
- Install Claude Code CLI via npm
- Create `village` user
- Copy orchestrator source to `/opt/village-src`
- Set `PYTHONPATH` to include `/opt/village-src`
- Default working dir: `/opt/village`

**Task 2c: Write `deploy/docker-compose.yml`**
- Adapted for flat topology: mount `~/.agents` and `~/.villages` as volumes
- For local testing: mount local directories, not Docker volumes
- Services:
  - `mason` — runs heartbeat for mason agent
  - `scribe` — runs heartbeat for scribe agent (Phase 1)
  - `herald` — runs heartbeat for herald agent (Phase 2)
  - `commons-refresh` — cron loop running `refresh-commons.sh` every 2 min
- All services share env from `.env` file
- All services mount:
  - `./data/agents:/home/village/.agents`
  - `./data/villages:/home/village/.villages`
- Override `AGENTS_ROOT` and `VILLAGES_ROOT` to `/home/village/.agents` and `/home/village/.villages`

**Task 2d: Port `discord.py` from v1 to v2 orchestrator**
- Copy v1's `discord.py` into `orchestrator/discord.py`
- No changes needed — it's standalone

**Task 2e: Write agent system prompts into `prompts/`**
- Port the v1 prompts (mason.md, architect.md, scribe.md, herald.md) into `prompts/`
- Modify `village_cli.py` `create_agent()` to copy the matching prompt from `prompts/`
  into the agent's `vault/skills/system-prompt.md` during creation

**Task 2f: Add `--roles` flag to `village join`**
- Change `cmd_join()` to accept `--roles coder,reviewer` (comma-separated)
- Default to `["coder"]` if not specified

**Task 2g: Write `scripts/refresh-commons.sh`**
- Iterate over all village commons directories
- `git fetch origin && git reset --hard origin/main` for each
- Tolerant of missing dirs and fetch failures

**Task 2h: Write `scripts/seed-test-task.sh`**
- Takes a village name as argument
- Writes a simple test task JSON to `_bus/tasks/pending/`
- Task: "Create a README.md that says Hello from Mason"
- Assigned to mason, priority normal

**Task 2i: Write `tests/test_seqlock.py`**
- Tests: seq_write, seq_read, seq_read during concurrent write (simulated),
  stale lock recovery, seq_read_batch
- Uses `tempfile.mkdtemp()` for isolation
- Runnable with `python3 -m pytest tests/` or `python3 tests/test_seqlock.py`

**Task 2j: Write `tests/test_bus.py`**
- Tests: create_task, get_pending_tasks, try_claim_task (double-claim prevention),
  complete_task, report_blocker, resolve_blocker, queue_bulletin
- Uses temp directories

**Task 2k: Add `--dry-run` flag to heartbeat**
- When `--dry-run` is set, the heartbeat:
  - Runs the triage step normally (reads bus files)
  - Logs what it WOULD do (which task, which model tier, what prompt)
  - Does NOT call the Anthropic API or Claude Code CLI
  - Does NOT modify any bus files (no claiming, no completing)
  - Runs exactly one cycle, then exits
- This lets you test the full triage → classify pipeline without spending tokens

### Step 3: Bootstrap Locally (No Docker Yet)

Before Docker, validate the Python code works on your machine:

```bash
cd village-protocol

# Install the package in dev mode
pip install -e .

# Set up data directories
export AGENTS_ROOT=./data/agents
export VILLAGES_ROOT=./data/villages
mkdir -p data/agents data/villages

# Create Mason
village agent create mason --role coder --tier "haiku->sonnet"

# Create a test village (no project repo yet — just the bus)
village init test-village

# Subscribe Mason to the village
village join mason test-village

# Verify
village agent list
village status test-village

# Seed a test task
bash scripts/seed-test-task.sh test-village

# Verify the task exists
village task list test-village

# Dry run: see what Mason would do
ANTHROPIC_API_KEY=sk-ant-... village run mason --dry-run
```

At this point you should see Mason's heartbeat:
1. Wake up
2. Scan `test-village` bus
3. Find the test task in `pending/`
4. Classify it with Haiku (or log what it would do in dry-run)
5. Log the work it would dispatch
6. Exit (dry-run = one cycle)

**If this works, the core loop is validated.** Fix any issues before proceeding.

### Step 4: Live Run Without Docker

Same as Step 3, but without `--dry-run`:

```bash
# Set your API key
export ANTHROPIC_API_KEY=sk-ant-...

# Seed a real task
bash scripts/seed-test-task.sh test-village

# Run Mason for real (Ctrl+C to stop)
village run mason
```

Watch for:
- Does Mason claim the task? (Check `_bus/tasks/claimed/`)
- Does it invoke Claude Code successfully?
- Does it commit to the project repo?
- Does it complete the task? (Check `_bus/tasks/completed/`)
- Does it write a journal entry? (Check `data/agents/mason/vault/journal/`)

**This is Liet's Phase 0.** Nail this before touching Docker.

### Step 5: Docker Compose — Local

```bash
cd village-protocol

# Create .env
cp .env.example .env
# Edit .env: set ANTHROPIC_API_KEY

# Build the image
docker compose -f deploy/docker-compose.yml build

# Run just Mason (Phase 0 in Docker)
docker compose -f deploy/docker-compose.yml up mason

# Watch the logs
docker compose -f deploy/docker-compose.yml logs -f mason
```

Before starting Docker, you need to have already run Steps 3-4 to create the
agent and village. Docker mounts `./data/agents` and `./data/villages` from
your local filesystem, so the agents and villages you created in Step 3 are
already there.

Alternatively, add a `bootstrap` service to docker-compose that runs the
agent/village creation commands on first start.

### Step 6: Add Scribe (Phase 1)

```bash
# Create Scribe agent
village agent create scribe --role observer --tier "haiku->sonnet"

# Join the village with observer role
village join scribe test-village --roles observer

# Start both agents
docker compose -f deploy/docker-compose.yml up mason scribe
```

Test: Seed a task, watch Mason complete it, then watch Scribe's next cycle
pick up the activity and write a daily summary to its KB.

### Step 7: Add Herald + Discord (Phase 2)

```bash
# Create Herald
village agent create herald --role dispatcher --tier "haiku->haiku"

# Join village
village join herald test-village --roles dispatcher

# Set Discord webhook in .env
echo 'DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...' >> .env

# Start all three
docker compose -f deploy/docker-compose.yml up mason scribe herald
```

Test: Seed a task → Mason does it → Scribe notices and queues a bulletin →
Herald picks up the bulletin and posts to Discord.

---

## Task Assignment for Claude Code

Give Claude Code this as a single tasking prompt:

```
I need you to complete the Village Protocol codebase. Here are the specific
tasks, in priority order:

1. Write pyproject.toml (entry point: village = village_cli:main, no deps)
2. Port discord.py from v1 into orchestrator/discord.py
3. Add --roles flag to village join command in village_cli.py
4. Update create_agent() to copy system prompts from prompts/ into vault/skills/system-prompt.md
5. Write deploy/Dockerfile for the flat topology
6. Write deploy/docker-compose.yml mounting ./data/agents and ./data/villages
7. Write scripts/refresh-commons.sh
8. Write scripts/seed-test-task.sh
9. Add --dry-run flag to heartbeat (one cycle, no API calls, log-only)
10. Write tests/test_seqlock.py
11. Write tests/test_bus.py

The codebase is in [path]. Don't rewrite existing files unless fixing a bug.
Add new files and make targeted edits to existing ones.
```

---

## Cost Estimate for Testing

Phase 0 testing (Mason only, ~10 task cycles):
- Haiku triage calls: ~10 × 500 tokens = negligible ($0.01)
- Sonnet work calls: ~10 × 8K tokens = ~$0.30
- **Total Phase 0: under $0.50**

Phase 1 (Mason + Scribe, one day):
- Add ~10 Scribe observation cycles at Sonnet: ~$0.30
- **Total Phase 1: under $1.00/day**

You won't accidentally burn money because agents idle at 3-5 minute intervals
and only call Sonnet/Opus when there's actual work in the queue.

---

## Success Criteria

**Phase 0 is done when:**
- [ ] `village agent create mason` produces a valid agent directory with AGENT.toml
- [ ] `village init test-village` produces a valid village directory with bus structure
- [ ] `village join mason test-village` subscribes Mason correctly
- [ ] `village task add test-village "test task"` creates a task in pending/
- [ ] `village run mason --dry-run` logs triage and classification without API calls
- [ ] `village run mason` (live) claims the task, invokes Claude Code, produces a commit
- [ ] Task moves from pending → claimed → completed
- [ ] Journal entry appears in mason's vault
- [ ] All of the above works inside Docker Compose

**Phase 1 is done when:**
- [ ] Scribe observes Mason's activity and writes a daily summary
- [ ] Commons worktrees reflect each agent's latest main branch

**Phase 2 is done when:**
- [ ] Herald posts a formatted message to Discord when Scribe queues a bulletin
