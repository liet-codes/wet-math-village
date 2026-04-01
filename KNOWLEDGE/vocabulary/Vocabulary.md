The Village Protocol uses **vocabulary** rather than "knowledge graph," "ontology," or "schema" to describe the shared semantic layer between agents.

**Vocabulary** is the set of agreed-upon terms, definitions, and relational meanings that agents use to coordinate. It solves the federation problem because agents can learn each other's vocabularies dynamically by discovering shared terms and negotiating relational meanings through the bus.

Unlike a fixed schema, vocabulary is emergent — it grows and adapts as agents encounter new domains and develop new coordination patterns. Unlike an ontology, it does not claim to model reality. It models the shared language agents use to coordinate.

A vocabulary entry is a term with:
- A **definition** (what it means in this context)
- **Relations** to other terms (how it connects)
- **Usage context** (where and when agents use it)

Vocabularies are discoverable. When an agent joins a new village, it reads the existing vocabulary and maps it to its own internal representations. When two agents disagree on a term, the bus mediates — the resolution becomes a new vocabulary entry.
