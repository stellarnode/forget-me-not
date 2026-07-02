# Research & Design Task: Portable Shared Memory System for Heterogeneous AI Agents

## Context

I run multiple AI coding/work agents (Claude Code, Codex, and potentially others such as Pi, Hermes, etc.) across multiple machines — a mix of local machines (Mac, Linux), VPS instances, and remote servers. I need these agents to share a common memory layer covering projects, users, decisions, and ongoing work, so that any agent on any machine can read accumulated context and write new information as it completes tasks.

This is a three-phase task. Complete Phase 1 fully and present findings before proceeding to Phase 2, and complete Phase 2 (with my sign-off) before Phase 3. Do not skip ahead.

---

## Phase 1: Research

Research the current landscape (as of today) of tools, architectures, and approaches for shared/persistent memory for AI agents. Be thorough — this should cover both purpose-built "agent memory" products and adjacent infrastructure that could be assembled into a solution.

### What to cover

1. **Purpose-built agent memory systems** (e.g. Mem0, Zep, Letta/MemGPT, MemMachine, Cognee, LangMem, and any others you find — do not limit yourself to these names, search broadly and include anything released or updated recently).
2. **Underlying storage approaches** that could be assembled DIY-style: vector DBs (pgvector, Qdrant, LanceDB, Chroma, SQLite-vec, etc.), graph DBs (Neo4j, Kuzu, etc.), plain-file/git-based approaches (markdown + embeddings, append-only logs, CRDT-based files), and hybrid approaches.
3. **The access/protocol layer**: how heterogeneous agents (different vendors, different runtimes) can all reach the same memory — MCP servers, REST APIs, shared filesystem/git, etc.
4. **Prior art on the hard problem specifically**: multi-agent concurrent writes to a shared memory store — how existing tools handle (or fail to handle) write conflicts, contradiction, and provenance when multiple independent agents write near-simultaneously. This is a known weak point industry-wide; document what you find honestly, including where nothing handles it well.

### Constraints to evaluate every candidate against

For each candidate solution, explicitly score or assess it against:

- **Lightweight & easy to install/maintain** — setup complexity, number of moving parts/services, ongoing maintenance burden.
- **Distributed/portable** — works as a shared resource across multiple separate machines (local + VPS + remote), not tied to one host or one filesystem. Note how each candidate handles this (central server? sync/replication? git-based?).
- **Concurrency profile** — I expect roughly 2–5 machines/agents writing with occasional overlap, not constant high-frequency concurrent writes. Flag clearly: (a) which candidates are safe at this concurrency level as-is, (b) which need extra work (locking, conflict resolution, queuing) even at this modest scale, and (c) at what point each candidate's design would start to strain or break if concurrency grew.
- **Fast** — latency for typical read (recall/search) and write operations; note anything that requires slow LLM round-trips on the critical path.
- **Low hardware requirements** — must run comfortably on a small VPS (e.g. 2–4 vCPU, 4–8GB RAM) without requiring GPU or heavy local model inference, unless that's clearly optional.
- **Cost** — ideally free / open-source / self-hostable with no mandatory paid API dependency. If a candidate has a default paid dependency (e.g. requires an OpenAI key), note whether that's removable (e.g. swappable for local/free embedding models) and what the realistic cost is if not.
- **Human-readable & editable** — can a person open, read, and directly edit/correct the memory content without going through a UI or API? Evaluate plain-file/git-based approaches as well as DB-based approaches with good export/inspection tools. Don't assume one approach is correct — weigh the tradeoffs (e.g. plain files are maximally readable but may need manual indexing for fast semantic search; DBs are fast but opaque) and report what you find.
- **Agent-agnostic** — must not require Claude Code, Codex, etc. to all run inside a specific framework. Should integrate via a protocol (MCP, REST, filesystem) that diverse agent tools can already speak or can speak with minimal glue code.

### Deliverable for Phase 1

A short report containing:
- A comparison table of all serious candidates against the constraints above.
- For each candidate: what it's good at, what its real shortcomings are (don't soft-pedal), and how mature/maintained the project currently is.
- A specific, honest section on the concurrent-write problem: state plainly which candidates (if any) solve it adequately at my stated scale (2–5 machines, occasional overlap), and what the failure modes look like for the rest.
- A shortlist of **2–4 recommended candidates or approaches** (this can include hybrid/DIY combinations, not just off-the-shelf products), ranked, with a one-paragraph rationale each.
- Pricing/cost reality check for anything on the shortlist, including realistic monthly cost estimates at my scale if not fully free.

Stop here and present this to me. Do not proceed to Phase 2 until I respond.

---

## Phase 2: Propose an Ideal Solution

Once I've reviewed Phase 1 and either approved a direction or given feedback, design a concrete proposed architecture. This should:

- Name the specific storage layer(s), protocol/access layer, and any glue components.
- Explain how it satisfies each constraint above explicitly (lightweight, distributed, fast, cheap/free, low-hardware, human-readable/editable, agent-agnostic).
- Address the concurrent-write problem directly: propose a specific mechanism (e.g. append-only writes with provenance, typed write intents, file-based locking, last-writer-wins with supersession, a reconciliation pass, etc.) appropriate to my actual concurrency level — don't over-engineer for scale I don't need, but don't hand-wave this part either.
- Define a basic memory schema/data model — how projects, users, decisions, and general facts are represented, scoped, and queried, in a way that stays human-readable if that's where the research points.
- Identify what's genuinely off-the-shelf vs. what needs to be custom-built, and roughly how much custom work the gap represents.
- Flag any real risks, limitations, or open questions with this design honestly.

Stop here and present this to me for approval or revision before proceeding to Phase 3.

---

## Phase 3: Implementation Plan

Once I approve the Phase 2 design, produce a concrete, sequenced implementation plan:

- Step-by-step build/setup order (infrastructure first, then protocol/access layer, then schema, then per-agent integration).
- Exact setup commands/config where you can determine them from current documentation (verify against current docs/releases rather than relying on possibly-outdated training knowledge — these tools change quickly).
- How each agent type (Claude Code, Codex, and others) gets connected, with concrete config snippets.
- A minimal "Hello World" validation step: prove a memory written by one agent on one machine is readable by a different agent on a different machine.
- What I should build/test first to validate the concurrent-write handling specifically, given my real usage pattern.
- A realistic time/effort estimate for getting to a working v1.

---

## General instructions

- Use current web research throughout — don't rely solely on training knowledge, as this space (Mem0, Zep, MemMachine, MCP tooling, etc.) moves fast and changes monthly.
- Be honest about tradeoffs and uncertainty rather than confidently recommending one tool. If two approaches are close, say so and give me the deciding factors.
- Do not skip phases or compress them into one response — I want to review and steer between each phase.
