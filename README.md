# Meltonia

**Exact-item San Antonio Spurs sports cards & deterministic collector-data engineering — built in San Antonio, TX.**

[Storefront](https://www.meltonia.com) · [**SPURS Checklist**](https://www.meltonia.com/pages/checklist) · [**The Ghost Index**](https://www.meltonia.com/pages/ghost-index) · [**The Ladder Room**](https://www.meltonia.com/pages/ladder-room) · [**Hobby Atlas**](https://www.meltonia.com/pages/hobby-atlas) · [`llms.txt`](https://www.meltonia.com/llms.txt) · [Blog Feed (`Atom`)](https://www.meltonia.com/blogs/blog.atom) · [X `@xmeltonia`](https://x.com/xmeltonia) · [Instagram `@meltoniaig`](https://www.instagram.com/meltoniaig)

---

We treat trading cards like high-integrity data: every listing uses exact-item front and back photography, every graded slab carries its verifiable grader and cert number, and the software powering our catalog, collector tools, and AI agent workflows is built around deterministic contracts and fail-closed verification.

## Public Open Source & Open Data

| Repository | CI | Release | License | What It Provides |
| --- | --- | --- | --- | --- |
| [**`meltoniallc/echo-dag`**](https://github.com/meltoniallc/echo-dag) | [![CI](https://github.com/meltoniallc/echo-dag/actions/workflows/ci.yml/badge.svg)](https://github.com/meltoniallc/echo-dag/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/meltoniallc/echo-dag)](https://github.com/meltoniallc/echo-dag/releases/latest) | MIT | Zero-dependency Python 3.10+ 4-layer content-addressed Merkle DAG (`L0`→`L3`), static prompt-injection quarantine, and submodular 4–5× skill fusion for AI coding agents. |
| [**`meltoniallc/pre-merge-gate`**](https://github.com/meltoniallc/pre-merge-gate) | [![CI](https://github.com/meltoniallc/pre-merge-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/meltoniallc/pre-merge-gate/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/meltoniallc/pre-merge-gate)](https://github.com/meltoniallc/pre-merge-gate/releases/latest) | MIT | Zero-dependency Python 3.10+ read-only pre-merge gate: commit/tree-SHA verified local CI receipts, real runner/step checks, and branch-protection verification via `gh api`. |
| [**`meltoniallc/spurs-open-data`**](https://github.com/meltoniallc/spurs-open-data) | [![CI](https://github.com/meltoniallc/spurs-open-data/actions/workflows/ci.yml/badge.svg)](https://github.com/meltoniallc/spurs-open-data/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/meltoniallc/spurs-open-data)](https://github.com/meltoniallc/spurs-open-data/releases/latest) | CC-BY-4.0 | Open San Antonio Spurs basketball card dataset: 7,090 printings across 211 releases, Ghost Index dossiers (9 published cases + 1 candidate), 476-term Hobby Atlas glossary, OpenAPI 3.1 spec, and RSS/JSON feeds. |

### Highlights

- **[`echo-dag`](https://github.com/meltoniallc/echo-dag):** Domain-separated SHA-256 hashing over NFKC-normalized text and canonical JSON, Kahn's topological sort acyclicity verification, Unicode-hardened static quarantine, lossless atomic invariant recall (`R_inv = 1.0`), typed morphism seams, and fail-closed capability non-interference (`Cap(Skill) ∩ Cap_Acquire = ∅`).
- **[`pre-merge-gate`](https://github.com/meltoniallc/pre-merge-gate):** Strictly read-only merge gate that verifies exact reviewed head commit SHAs, optional Git `tree_sha` bindings, real Actions runner/step execution (never treating runner-less or 0-step jobs as green), commit statuses, base-branch health, and clean-worktree local CI receipts.
- **[`spurs-open-data`](https://github.com/meltoniallc/spurs-open-data):** Evidence-led CC-BY-4.0 public dataset following a strict Null-Means-Unknown doctrine — unsourced print runs, serial limits, populations, and sightings remain `null`, never fabricated — complete with [`data/v1/openapi.json`](https://github.com/meltoniallc/spurs-open-data/blob/main/data/v1/openapi.json), RSS 2.0, JSON Feed 1.1, and automated integrity tests.

## Public Collector & Machine-Readable Tools

| Tool | URL | What It Does |
| --- | --- | --- |
| **SPURS Checklist** | [meltonia.com/pages/checklist](https://www.meltonia.com/pages/checklist) | Free Spurs Players Unified Rookie Sets tracker (`Own` / `Need` / `Watching` / `Not Chasing`) across Victor Wembanyama, Stephon Castle, Dylan Harper, and Carter Bryant printings. |
| **The Ghost Index** | [meltonia.com/pages/ghost-index](https://www.meltonia.com/pages/ghost-index) | Hard-to-find basketball card research index that keeps verified public sightings, official checklist records, and unresolved questions strictly distinct. |
| **The Ladder Room** | [meltonia.com/pages/ladder-room](https://www.meltonia.com/pages/ladder-room) | Groups live inventory by card design and orders every parallel ladder scarcest-first, paired with the [Ladder Glossary](https://www.meltonia.com/pages/ladder-glossary). |
| **Meltonia Hobby Atlas** | [meltonia.com/pages/hobby-atlas](https://www.meltonia.com/pages/hobby-atlas) | Plain-English reference definitions and collector guides for parallels, serial-numbered print runs, rookie cards, and grading standards. |
| **AI & Agent Discovery (`llms.txt`)** | [meltonia.com/llms.txt](https://www.meltonia.com/llms.txt) | Machine-readable store briefing, [`llms-full.txt`](https://www.meltonia.com/llms-full.txt), [`agents.md`](https://www.meltonia.com/agents.md), and [`.well-known/ucp`](https://www.meltonia.com/.well-known/ucp) merchant profile for read-only agent discovery with mandatory buyer approval at checkout. |
| **Storefront Blog Feed (Atom)** | [meltonia.com/blogs/blog.atom](https://www.meltonia.com/blogs/blog.atom) | Live Atom feed of Meltonia collecting research, checklist updates, and hobby field notes. |

## How We Engineer Reliable Commerce & Collector Data

1. **Fail-Closed Agentic Commerce ("No Model May Authorize")**
   Language models can research, classify, draft, and verify — they never hold unchecked authority to move funds, finalize purchases, mutate live store listings, or bypass policy guards. Every consequential action crosses a deterministic validation boundary and requires explicit human approval bound to cryptographic hashes or exact receipts.

2. **Echo Merkle DAG Skill Fusion**
   Agent methodologies are ingested into an append-only 4-layer Merkle DAG ([`echo-dag`](https://github.com/meltoniallc/echo-dag)), vetted statically in quarantine, distilled with 100% atomic invariant recall, composed across typed morphism seams, and sealed against skill-acquisition non-interference rules before promotion.

3. **Deterministic Trading-Card Identity Parsing**
   Sports-card titles are notoriously ambiguous across parallel colors, refractor finishes, serial denominators, and grading labels. We rely on deterministic, rule-tested parsers that normalize year, set, player, card number, parallel tier, print run, grader, grade, and cert number so exact-item inventory and checklist records stay unambiguous.

4. **Local-First Dual-Store Market Tape (10× Latency Drop)**
   Pairing append-only JSONL audit logs with indexed local read stores delivered a 10× reduction in local market-tape query latency while keeping historical snapshots reproducible, inspectable, and resilient to external network hiccups.

5. **Zero-SaaS Local CI & Cross-Agent Continuity**
   Verification pipelines run on pure Python standard library tooling ([`pre-merge-gate`](https://github.com/meltoniallc/pre-merge-gate)), commit-SHA-pinned GitHub Actions, and explicit cross-agent continuity ledgers — enabling multiple coding agents to hand off verified work cleanly without brittle third-party orchestration layers.

---

*Meltonia LLC is an independent sports-card dealer in San Antonio, TX — not affiliated with or endorsed by the NBA or the San Antonio Spurs.*
