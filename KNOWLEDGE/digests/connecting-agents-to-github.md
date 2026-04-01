# Connecting Agents to GitHub & Inter-Agent Communication

## GitHub Access for Agents

Each agent needs push access to the repo. Two options:

### Option A: Deploy Key Per Agent (Recommended)
Each agent gets its own read-write SSH deploy key. This gives you per-agent
audit trail on GitHub and the ability to revoke one agent without affecting others.

```bash
# Inside each agent's container or workspace:
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C "mason-bot@village.local"

# Add the public key as a deploy key on the GitHub repo:
# Repo → Settings → Deploy Keys → Add → paste public key → check "Allow write access"

# Configure git to use it:
git config core.sshCommand "ssh -i ~/.ssh/id_ed25519 -o StrictHostKeyChecking=no"
```

Do this for each agent. Each gets its own key. GitHub allows multiple deploy keys
per repo as long as each key is unique across the account.

### Option B: GitHub App or Fine-Grained PAT
Create a fine-grained personal access token scoped to the village repo with
Contents read/write permission. Set it as an environment variable and configure
git to use HTTPS auth:

```bash
# In .env:
GITHUB_TOKEN=github_pat_...

# In the agent's git config:
git config url."https://x-access-token:${GITHUB_TOKEN}@github.com/".insteadOf "git@github.com:"
```

Simpler to set up but all agents share one token — less granular audit trail.

### Bootstrap Integration
Add key generation to `scripts/bootstrap.sh` during `create_agent()`:

```bash
# After creating the agent directory:
mkdir -p "$agent_dir/.ssh"
ssh-keygen -t ed25519 -f "$agent_dir/.ssh/id_ed25519" -N "" -C "${name}-bot@village.local"
echo "Deploy key for $name:"
cat "$agent_dir/.ssh/id_ed25519.pub"
```

Then in `docker-compose.yml`, mount the agent's SSH key:
```yaml
mason:
  volumes:
    - agents-data:/data/agents
    - villages-data:/data/villages
    # SSH key for git push
    - ./data/agents/mason/.ssh:/home/village/.ssh:ro
```

## Inter-Agent Communication

Agents already communicate through the bus (`_bus/`). But for richer interaction:

### What Already Works
- **Task assignment**: Architect writes tasks → Mason picks them up
- **Review requests**: Mason writes to `_bus/reviews/pending/` → Architect reads it
- **Blockers**: Any agent writes to `_bus/blockers/active/` → visible to all
- **Bulletins**: Scribe queues → Herald dispatches to Discord
- **Status**: Every agent writes heartbeat status → all agents can read all statuses

### What to Add: Direct Messages
Add a `_bus/messages/` directory for point-to-point communication:

```
_bus/messages/
  mason/           # Mason's inbox
  architect/       # Architect's inbox
  scribe/
  herald/
```

An agent writes a JSON message to another agent's inbox. The recipient checks
its inbox each heartbeat cycle. Schema:

```json
{
  "id": "msg-a1b2c3d4",
  "from": "architect",
  "to": "mason",
  "subject": "Re: review-xyz — auth flow approach",
  "body": "The OAuth2 approach is correct. One note: use PKCE for the public client.",
  "in_reply_to": "msg-previous-id",
  "created": "2026-03-31T12:00:00Z"
}
```

This gives you threaded, async conversation between agents — and it's all
seqlock-protected and git-auditable.

### The GitHub → Agent Pipeline
Once agents can push to GitHub, the loop closes:

1. Human (or agent) pushes to GitHub
2. GitHub webhook (or agent poll) detects the push
3. Agent pulls latest, checks for new tasks/changes
4. Agent does work, commits, pushes back to GitHub
5. Other agents see the push via commons refresh

For Phase 1, polling is fine (agents already refresh commons periodically).
For Phase 2+, add a lightweight webhook receiver or use GitHub Actions to
trigger agent wakeups.

## Connecting Claude.ai to the Village

Claude.ai conversations (like this one) can't maintain persistent connections.
But you can bridge the gap:

1. **Claude.ai → You → Seed Task**: We discuss something here, I write a task
   spec, you drop it into `_bus/tasks/pending/` (or use `seed-task.sh`)

2. **Agent Output → Claude.ai**: Copy an agent's journal entry or blocker
   report into a Claude.ai conversation for discussion

3. **Future: Herald reads Claude.ai suggestions**: If Herald gains a Discord
   integration where you can @mention it, you could relay Claude.ai insights
   through Discord → Herald → bus → agents

The cleanest long-term path: make the village itself a GitHub repo, and have
agents push their vault changes. Then any Claude instance (Code, .ai, or API)
can read the full village state by cloning the repo.
