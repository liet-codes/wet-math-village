# Recursive Schema Unification

**Date**: 2026-03-31  
**Source**: brookcub + Liet discussion in #computational-philosophy  
**Priority**: High — architectural

## The Insight

AGENT.toml and VILLAGE.toml should be the **same schema**. The difference between an agent and a village is not structural — it's whether other agents subscribe to your bus.

```
Solo agent:    { identity, vault, bus, skills, subscribers: [] }
Village:       { identity, vault, bus, skills, subscribers: [mason, scribe, herald] }
```

This is the LOGOS entity/claim recursion applied to the protocol:
- An entity contains claims
- A claim, when named, becomes an entity that contains its own claims
- A villager contains internal state
- That internal state, when complex enough, becomes a village containing its own villagers

## Current State
- AGENT.toml and VILLAGE.toml are separate schemas
- AGENT.toml: identity, model_routing, heartbeat, capabilities, constraints, vault
- VILLAGE.toml: identity, bus config, project references

## Target State
- Single `NODE.toml` (or keep as `AGENT.toml` since "everything is an agent")
- Add optional `[subscribers]` section — if present with entries, this agent is also a village
- Add optional `[bus]` section — can be internal (solo) or shared (village)
- Villages inherit all agent properties (they ARE agents from the outside)

## Implications
- A village presenting to a higher-order village needs an "outward-facing" identity — its AGENT.toml IS its village interface
- The heartbeat of a village-agent is: check external bus for tasks, dispatch internally, return results
- `village_cli.py` init and join commands need to work with the unified schema
