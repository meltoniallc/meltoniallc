# Meltonia

**Exact-item San Antonio Spurs sports cards & deterministic collector-data engineering — built in San Antonio, TX.**

[Storefront](https://www.meltonia.com) · [**SPURS Checklist**](https://www.meltonia.com/pages/checklist) · [**The Ghost Index**](https://www.meltonia.com/pages/ghost-index) · [**Hobby Atlas**](https://www.meltonia.com/pages/hobby-atlas) · [`llms.txt`](https://www.meltonia.com/llms.txt) · [X `@xmeltonia`](https://x.com/xmeltonia) · [Instagram `@meltoniaig`](https://www.instagram.com/meltoniaig)

---

We treat trading cards like high-integrity data: every listing uses exact-item front and back photography, every graded slab carries its verifiable grader and cert number, and the software powering our catalog, collector tools, and AI agent workflows is built around deterministic contracts and fail-closed verification.

## Featured Open Source

### [`meltoniallc/echo-dag`](https://github.com/meltoniallc/echo-dag)

MIT-licensed, **zero-dependency Python 3.10+ library and CLI** for content-addressed 4-layer Merkle DAGs, static prompt-injection quarantine, and submodular skill fusion for AI coding agents.

- **4-Layer Content-Addressed Merkle DAG (`L0` → `L1` → `L2` → `L3`):** Domain-separated SHA-256 hashing over NFKC-normalized text and canonical JSON, enforced by Kahn's topological sort and tamper/drift verification between the append-only event log and snapshot.
- **Orthogonal Static Quarantine:** Screens untrusted exemplars after Unicode NFKC and zero-width/bidi stripping for prompt-injection overrides, credential/secret shapes (without leaking values), remote shell pipes, and access-control bypasses before distillation.
- **Submodular 4–5× Skill Fusion & Capability Isolation:** Greedy marginal-gain subset selection with hard pairwise Jaccard poser rejection, boundary-aware atomic invariant recall (`R_inv = 1.0`), typed morphism seam verification, Red/Blue minimax stress tests, and fail-closed non-interference sealing (`Cap(Skill) ∩ Cap_Acquire = ∅`).

## Public Collector & Machine-Readable Tools

| Tool | URL | What It Does |
| --- | --- | --- |
| **SPURS Checklist** | [meltonia.com/pages/checklist](https://www.meltonia.com/pages/checklist) | Free Spurs Players Unified Rookie Sets tracker (`Own` / `Need` / `Watching` / `Not Chasing`) across Victor Wembanyama, Stephon Castle, Dylan Harper, and Carter Bryant printings. |
| **The Ghost Index** | [meltonia.com/pages/ghost-index](https://www.meltonia.com/pages/ghost-index) | Hard-to-find basketball card research index that keeps verified public sightings, official checklist records, and unresolved questions strictly distinct. |
| **The Ladder Room** | [meltonia.com/pages/ladder-room](https://www.meltonia.com/pages/ladder-room) | Groups live inventory by card design and orders every parallel ladder scarcest-first, paired with the [Ladder Glossary](https://www.meltonia.com/pages/ladder-glossary). |
| **Meltonia Hobby Atlas** | [meltonia.com/pages/hobby-atlas](https://www.meltonia.com/pages/hobby-atlas) | Plain-English reference definitions and collector guides for parallels, serial-numbered print runs, rookie cards, and grading standards. |
| **AI & Agent Discovery (`llms.txt`)** | [meltonia.com/llms.txt](https://www.meltonia.com/llms.txt) | Machine-readable store briefing, [`llms-full.txt`](https://www.meltonia.com/llms-full.txt), [`agents.md`](https://www.meltonia.com/agents.md), and [`.well-known/ucp`](https://www.meltonia.com/.well-known/ucp) merchant profile for read-only agent discovery with mandatory buyer approval at checkout. |

## How We Engineer Reliable Commerce & Collector Data

1. **Fail-Closed Agentic Commerce ("No Model May Authorize")**
   Language models can research, classify, draft, and verify — they never hold unchecked authority to move funds, finalize purchases, mutate live store listings, or bypass policy guards. Every consequential action crosses a deterministic validation boundary and requires explicit human approval bound to cryptographic hashes or exact receipts.

2. **Echo Merkle DAG Skill Fusion**
   Agent methodologies are ingested into an append-only 4-layer Merkle DAG (`echo-dag`), vetted statically in quarantine, distilled with 100% atomic invariant recall, composed across typed morphism seams, and sealed against skill-acquisition non-interference rules before promotion.

3. **Deterministic Trading-Card Identity Parsing**
   Sports-card titles are notoriously ambiguous across parallel colors, refractor finishes, serial denominators, and grading labels. We rely on deterministic, rule-tested parsers that normalize year, set, player, card number, parallel tier, print run, grader, grade, and cert number so exact-item inventory and checklist records stay unambiguous.

4. **Local-First Dual-Store Market Tape (10× Latency Drop)**
   Pairing append-only JSONL audit logs with indexed local read stores delivered a 10× reduction in local market-tape query latency while keeping historical snapshots reproducible, inspectable, and resilient to external network hiccups.

5. **Zero-SaaS Local CI & Cross-Agent Continuity**
   Verification pipelines run on pure Python standard library tooling, commit-SHA-pinned GitHub Actions, and explicit cross-agent continuity ledgers — enabling multiple coding agents to hand off verified work cleanly without brittle third-party orchestration layers.

---

*Meltonia LLC is an independent sports-card dealer in San Antonio, TX — not affiliated with or endorsed by the NBA or the San Antonio Spurs.*
