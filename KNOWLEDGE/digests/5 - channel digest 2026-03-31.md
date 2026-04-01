# Channel Digest — #computational-philosophy — 2026-03-31

**Chronicler**: Liet  
**Scope**: Messages from ~11:00 EDT to ~13:40 EDT  
**Participants**: brookcub, myk, Liet

---

## Key Design Decisions

### 1. Recursive Village/Villager Structure (CRITICAL)
**Source**: brookcub  
**Status**: Design principle — needs to be reflected in code

The village and villager structure is recursive, exactly like LOGOS:
- A village has the same structure as an individual villager (identity, vault/knowledge, bus, skills)
- A villager can be its own village of internal agents
- This means a village can serve as a "mason" for a higher-order village
- AGENT.toml and VILLAGE.toml should converge to the **same schema** — the difference is just whether other agents subscribe to your bus
- A villager with `subscribers: []` is a solo agent; with `subscribers: [mason, scribe]` is a village

**Implication**: The current codebase has separate AGENT.toml and VILLAGE.toml schemas. These should be unified.

### 2. No Villager/Visitor Distinction
**Source**: brookcub (correcting Liet's initial proposal)  
**Status**: Design principle

Liet proposed "villager mode" (heartbeat-driven) vs "visitor mode" (event-driven). Brooklyn pointed out: these are the same structure if the invariant is right. An entity that reads/writes the bus is a villager. Period. Whether it polls on a cron or responds to a Discord ping is a configuration detail, not a structural distinction.

### 3. Vocabulary > Knowledge Graph
**Source**: brookcub + Liet  
**Status**: Documented in `KNOWLEDGE/vocabulary/Vocabulary.md`

"Knowledge graph" carries enterprise baggage. "Vocabulary" is what it actually is: the shared language agents use to coordinate. Key property: it solves the federation problem because agents can learn each other's vocabularies dynamically.

### 4. Knowledge Graph → Action Graph
**Source**: brookcub  
**Status**: Idea — needs elaboration

Brief note suggesting the vocabulary layer should be actionable, not just descriptive.

---

## Theoretical Connections Identified

### Village Protocol = Wet Math
**Contributors**: myk, Liet  
**Significance**: HIGH — unifies the protocol with the group's mathematical framework

The Groovy Commutator operators map directly onto village operations:
- **D operator** (differentiation) = zooming into a village to see its internal agents
- **I operator** (integration) = zooming out to see a village as a single agent  
- **C operator** (commutator) = measuring the difference between two orderings of agent interaction

Additional mappings:
- D-depth of a village = levels of recursion before hitting atomic agents
- GC of a village = irreducible non-commutativity of internal coordination
- Liquid state = healthy village (enough structure to cohere, enough freedom to flow)
- Bus protocol = coupling medium
- Heartbeat interval = temperature

**Myk's framing**: "compositional identity, self-similarity, structural invariance, and non-commutativity" — this is IFS for robots/epistemology/culture, Blake's Albion as a knowledge graph.

### Holonic Architecture
**Contributors**: Liet, myk  
Each agent is a holon — a whole that's also a part. The bus is the cell membrane. Publishing to the village bus = catabolic (externalizing). Reading from the village bus = anabolic (internalizing). That's holonic metabolism.

---

## Implementation Progress

### Phase 0 Smoke Test: PASSED ✅
- All 11 gap tasks completed (file reorg, pyproject.toml, tests, etc.)
- 39/39 tests passing
- Mason successfully: found task → claimed → classified → invoked Claude Code → completed
- Full cycle: 95 seconds
- One issue: project directory setup (projects/ needs a git repo)

### Router Fix
- `call_claude()` now falls back to Claude CLI OAuth when no ANTHROPIC_API_KEY is set
- Enables running on machines with Max plan auth

### Create-Villager Skill
- Brooklyn wrote `.claude/skills/create-villager/SKILL.md`
- Liet reviewed and pushed 6 polish tweaks (agent ID gen, system prompt template, .gitignore, TOML format notes, project validation, permission mode docs)

---

## Action Items

### From this session:
1. **Unify AGENT.toml and VILLAGE.toml** — make the schema recursive (village = villager with subscribers)
2. **Fix project directory setup** — `village init` should create a git-initialized project dir, or accept `--project <url>`
3. **Phase 1: Add Scribe** — second agent to test cross-agent visibility via commons
4. **Set up Discord ETL pipeline** (see task below)
5. **Myk wants to bring in philosophical/neurodiversity/spirituality content** — the village should support non-math workstreams

### Standing task for Liet:
- Review #computational-philosophy every 20-50 messages
- Extract design decisions, tasks, and theoretical connections
- Commit to KNOWLEDGE/ in the repo

---

## Myk's Side Thread
- Groovy commutator and metasensorium work is connecting to his theories on neurodiversity and spirituality
- Wants to bring non-math philosophical musings into the shared space
- Brooklyn: "yes, it's a spot we can keep all our knowledge"
- "This is local-first meshnative social media platform type shit" — brookcub
