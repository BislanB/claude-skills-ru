# Creative Techniques Reference

Quick-reference for specific techniques. The main SKILL.md handles most cases — use this when you need a named methodology.

## TRIZ: Resolving Contradictions

When two requirements directly conflict (improving one worsens the other).

### Key Inventive Principles for Software

| # | Principle | Application |
|---|-----------|-------------|
| 1 | **Segmentation** | Split monolith into services; decompose functions |
| 2 | **Extraction** | Separate interface from implementation; extract config |
| 3 | **Local Quality** | Different strategies per context (cache policies, validation rules) |
| 4 | **Asymmetry** | CQRS; different read/write paths; asymmetric scaling |
| 5 | **Merging** | Combine related services; batch operations |
| 7 | **Nesting** | Middleware chains; decorator pattern; composition |
| 10 | **Preliminary Action** | Precomputation; build-time optimization; pre-warming |
| 13 | **The Other Way Round** | Inversion of control; push vs pull; events vs polling |
| 15 | **Dynamization** | Runtime config; feature flags; hot-reload |
| 22 | **Blessing in Disguise** | Errors as signals; circuit breakers; graceful degradation |
| 25 | **Self-Service** | Self-documenting APIs; auto-generated clients; self-healing |
| 27 | **Cheap Short-Lived** | Ephemeral containers; serverless; disposable environments |
| 28 | **Mechanics Substitution** | Replace polling with events; sync with async |
| 34 | **Discarding/Recovering** | GC; immutable data; event sourcing |

### Process
1. Formulate: "IF [action] THEN [benefit] BUT [harm]"
2. Try separation first (Time / Space / Scale / Condition)
3. Apply 2-3 relevant principles from the table
4. Verify the contradiction is truly resolved, not hidden

---

## Morphological Analysis (Zwicky Box)

When you need to systematically explore ALL combinations of solution elements.

1. Decompose the problem into 4-6 independent dimensions
2. List 3-5 options for each dimension
3. Multiply: total combinations = product of all options
4. Eliminate incompatible pairs
5. The non-obvious surviving combinations are your creative options

Example — API Design:

| Protocol | Auth | Versioning | Rate Limiting |
|---|---|---|---|
| REST | API key | URL path | Token bucket |
| GraphQL | OAuth2 | Header | Sliding window |
| gRPC | JWT | Additive (no versioning) | Adaptive |
| tRPC | mTLS | | |

4x4x3x3 = 144 combinations. After eliminating incompatible pairs, perhaps 30-40 viable. The weird surviving ones (gRPC + mTLS + additive + adaptive) might be exactly right.

---

## Provocation (PO) — Edward de Bono

State something deliberately impossible, then extract real value:

**Escape**: Drop something taken for granted
- "PO: Users never make errors" → design for the happy path first, handle errors in a separate layer

**Reversal**: Reverse the normal relationship
- "PO: The database queries the application" → push-based subscriptions, reactive streams

**Exaggeration**: Take to extreme
- "PO: Response time is negative" → predictive prefetching

**After stating PO, extract value:**
1. What principle underlies this?
2. What would be GOOD about it if possible?
3. Under what circumstances WOULD this work?

---

## Metaphor-Driven Design

Choose the metaphor FIRST, derive the interface FROM it.

| Problem | Try Metaphor | It Suggests |
|---|---|---|
| Data flow | Pipeline, River | Stages, backpressure, branching, flow |
| State management | Ledger, Journal | Append-only, snapshots, history |
| Concurrency | Orchestra, Kitchen brigade | Coordination, roles, timing |
| Access control | Bouncer, Key ring | Identity, permissions, delegation |
| Caching | Pantry, Library | Freshness, catalog, shelf life |
| Error handling | Safety net, Firebreak | Containment, isolation, recovery |

Example — Task Queue as Post Office:
- Enqueue → `queue.send(message)`
- Worker → `carrier.deliver()`
- Dead letter → `queue.returnToSender()`
- Priority → `queue.send(message, { priority: 'express' })`

The metaphor guides naming, behavior, and error semantics naturally.

---

## Reverse Brainstorming

1. "How to GUARANTEE [opposite of goal]?"
2. Generate anti-solutions enthusiastically (5-8)
3. Reverse each into a positive design principle

Example — "Design a maintainable codebase":
- Anti: "Use single-letter variables everywhere" → **Use intention-revealing names**
- Anti: "Put all logic in one 10,000-line file" → **Decompose into focused modules**
- Anti: "Use global mutable state" → **Minimize shared state; prefer immutability**
- Anti: "Never document WHY decisions were made" → **Record decisions with context (ADRs)**

---

## Creative Patterns That Changed Software

| Innovation | The Insight | Reusable Principle |
|---|---|---|
| Unix Pipes | Power from relationships between simple programs | Composability over completeness |
| Git | VCS as content-addressable filesystem | Choose the right primitive; complexity dissolves |
| React Virtual DOM | Re-render everything, diff for minimum changes | Move complexity from developer to runtime |
| Erlang "Let It Crash" | Don't prevent crashes; recover fast | Design for resilience, not perfection |
| Redis | Single-threaded = no concurrency bugs | Constraint as advantage |
| Event Sourcing | Store events, not state | Append-only = time travel + audit trail free |

When stuck, ask:
1. "What's the right primitive that makes this trivial?" (Git, MapReduce)
2. "What if I embraced the constraint instead of fighting it?" (Redis, Erlang)
3. "Can I move complexity from the developer to the system?" (React)
4. "What emerges for free if I choose a different fundamental model?" (Event Sourcing)
