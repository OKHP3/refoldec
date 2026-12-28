# 🧬 ReFolDec — The Recursively Folding Codec

> **ReFolDec**, the **Re**cursively **Fol**ding Co**dec**, is the line that runs through all of my ideas. Whatever I'm working on, a story, a business process, a diagram, or an agent skill, the work moves in two directions: a raw idea matures into something finished, and the finished thing opens back up into parts you can use again.

> **Disclaimer:** Personal project of Jamie Hill / OverKill Hill P³, not affiliated with any employer, the mermaid-js maintainers, Mermaid Chart, or Mermaid.ai.

---

## What it is

ReFolDec is a unifier. My projects look unrelated from the outside, a science fiction saga next to a BPMN notation next to a library of agent skills, and they all turn on the same problem: how to get from the first rough thought to a finished piece without losing what you meant, and how to get back again when the piece has to change.

I met that problem in writing first. While I was drafting the Magnus Progenitor Saga and its nonfiction companion, *Biases as Constants*, I built engines in pairs, one to mature the material and one to invert it. The same two moves work well outside fiction, which is how the general pair got its name:

| What it works on | Maturation Engine | Inversion Engine |
|---|---|---|
| **Concept** | **cME** matures a loose idea into a structured concept | **cIE** turns an accepted concept inside out to make a new one |
| **Prose** | **pME** matures rough prose, one rung at a time, into finished text | **pIE** breaks finished prose open to get raw material again |
| **Anything** | **xME** is the general case, which ReFolDec calls the fold | **xIE** is the general case, which ReFolDec calls the unfold |

Put any kind of work where the *x* is and the two directions still hold. That's what ReFolDec names, and the [origin chain](./ARCHITECTURE.md#recursive-origin-chain) shows the steps in between. Older documents write the first two pairs as CME/CIE and PME/PIE.

The method itself, with steps, examples, and prompts you can paste, is in [Maturation and Inversion](./docs/maturation-and-inversion.md).

Business process documentation is a form of writing too. It has people, an order of events, decisions, and an ending, and it develops content and context the way a story does. That's why the same two directions carry over to BPMN for Mermaid and the process skills.

It is not a single tool. It is a **framework of planes, layers, and mechanics** for capturing an idea, maturing it, inverting it, drawing it, and making it executable by people, machines, or both.

### What is here today

This repository holds the rules, not a writing app: the fold contract, the semantic class registry, two worked fold loops, and a library of agent skills. The worked loops are small synthetic examples, not stories. Plot management is where ReFolDec is headed, and there are no plot tools in it yet.

---

## Where it sits

ReFolDec runs through both groups below. I work on it alongside the writing projects because that's where it came from.

| Project | Group | What it owns |
|---|---|---|
| **ReFolDec** | Runs through both, kept with writing and plot management | How an idea keeps its meaning as it moves between draft, structure, diagram, and instructions |
| [**Telling Forward**](https://github.com/OKHP3/telling-forward), its sibling | Writing and plot management | The storytelling platform: storyworlds, scenes, branches, canon, and credit |
| [**BPMN for Mermaid**](https://github.com/OKHP3/mermaid-diagram-bpmn) and its process skills | Diagramming and process capture | The interview, the process record, and the diagram |

Telling Forward's Concept Board design draws on ReFolDec's two directions. The link is in the design documents today, not in shared code.

---

## The two directions

| Direction | Name | What happens |
|---|---|---|
| ↓ Fold | **xME** (Maturation) | Raw thought → structured artifact → durable canon |
| ↑ Unfold | **xIE** (Inversion) | Mature artifact → source primitives → reusable instructions |

These two mechanics together form **xMIE** — the underlying operating physics of ReFolDec.

In the stack below, *upward* and *downward* describe levels of detail. You work upward when you combine tasks into a process and downward when you break a process into tasks.

The ↓ and ↑ arrows in the table mark the direction between canonical forms in the [fold contract](./FOLD-CONTRACT.md#fold-table). For example, rendering `Code` as a `Diagram` is a fold (↓). Reconstructing equivalent `Code` from that `Diagram` is an unfold (↑).

### The representation boundary

The codec has exactly four canonical forms: `Diagram`, `Code`,
`Documentation`, and `Agent-Executable`. The explanatory loop may also use
`idea`, `text`, and `structure` for capture/structuring states, plus
`reusable artifact` for a packaging and loop-re-entry boundary. Those labels
help explain the journey but are not additional canonical forms or legal fold
endpoints. See [`FOLD-CONTRACT.md`](./FOLD-CONTRACT.md) for the authoritative
contract and [`docs/conformance/fold-conformance-matrix.md`](./docs/conformance/fold-conformance-matrix.md)
for the crosswalk.

---

## The stack

```
ReFolDec                   ← public framework name
  Recursively Folding Codec  ← expanded meaning
  xMIE                       ← underlying maturation/inversion theory
    xME                        ← upward maturation mechanic
    xIE                        ← downward inversion/decomposition mechanic
  Process Skills             ← executable capture workflows
  BPMN-for-Mermaid           ← visual notation component
  Notion                     ← capture plane
  GitHub                     ← versioned canon and implementation plane
```

---

## The architecture

```
Ephemeral thought / human action / conversation
  ↓
Capture plane: Notion, transcript, Markdown, meeting notes
  ↓
Structuring layer: schema, page properties, frontmatter, ledgers
  ↓
Maturation layer: xME — expansion, synthesis, editorial passes
  ↓
Inversion layer: xIE — decomposition, primitive extraction, reusable pieces
  ↓
Executable layer: Agent Skills, prompts, runbooks, SOPs
  ↓
Visual layer: Mermaid, BPMN-for-Mermaid, linked diagrams
  ↓
Version/publish layer: GitHub, OverKill Hill, static sites
```

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the full design.

---

## Components

| Component | Role |
|---|---|
| **xMIE / xME / xIE** | Operating physics — maturation and inversion mechanics |
| **Process Skills** | Executable capture contracts for agents |
| **BPMN-for-Mermaid** | Visual notation layer for linked process documentation |
| **Mermaid Theme Builder** | Visual governance — renderer profiles, palettes, semantic styling contracts |
| **skillz** | Executable agent-skill substrate for packaging reusable transformations |
| **Notion** | Living capture plane and process object store |
| **GitHub** | Canon, schema, artifact, and publishing plane |
| **OverKill Hill** | Public explanation and publishing surface |

---

## The OKHP³ Visual Language Stack

ReFolDec is the **keystone theory** above a set of related OKHP³ projects. Each project is a concrete expression of a ReFolDec plane — not a peer or replacement.

```
ReFolDec                         ← meta-theory and recursive transformation grammar
  ├── skillz                     ← executable agent-skill substrate (Executable plane)
  ├── Mermaid Theme Builder      ← visual governance, renderer profiles, style contracts (Visual plane)
  ├── BPMN-for-Mermaid           ← process-structure and notation (Visual plane)
  └── PathScrib-R / Flowpilot    ← lineage: early process-capture ancestors (retired)
```

| Project | Plane | Governing concern |
|---|---|---|
| **ReFolDec** | All planes | Meta-theory: the recursive fold/unfold transformation grammar |
| **skillz** | Executable | Packaging reusable xIE outputs as executable agent instructions |
| **Mermaid Theme Builder** | Visual | Visual governance: renderer profiles, palette management, semantic class contracts |
| **BPMN-for-Mermaid** | Visual | Process-structure and Markdown-native notation |
| **PathScrib-R / Flowpilot Scribbler** | Capture (lineage) | Early process-capture agent ancestors — not current active layers |
| **OverKill Hill** | Version/Publish | Public narrative, portfolio, and proof surface |

See [`docs/okhp3-visual-language-stack.md`](./docs/okhp3-visual-language-stack.md) for the full ecosystem map.

---

## Short positioning

> ReFolDec folds raw thought into durable artifacts and unfolds mature artifacts back into reusable primitives.

**Public-safe subtitle:** A framework for turning thoughts, stories, workflows, and agent instructions into structured, reusable artifacts.

---

## Naming lineage

`ReFolDec` supersedes `Capture FoundRy` as the public framework name. `Capture FoundRy` remains a useful descriptive implementation metaphor but ReFolDec is stickier, more distinctive, and more faithful to the bidirectional model.

---

## Status

| Item | Status |
|---|---|
| Name lock | ✅ Locked — 2026-06-13 |
| Repo | ✅ Canonical pointer declared — external URL check not run |
| Architecture doc | ✅ In repo |
| Notion hub | ⚠️ Declared in project docs — external status not verified in this review |
| Process Skills v1 | 🔄 In progress |
| BPMN-for-Mermaid component | 🔄 In progress |
| OverKill Hill project page | 📋 Planned |
| Public proof-of-concept | ✅ Two controlled synthetic fold loops, manually demonstrated — [`docs/proof/minimal-fold-loop.md`](./docs/proof/minimal-fold-loop.md) |
| Fixture-level fold proof | ✅ Analytical, repeated on a distinct graph shape — [`docs/proof/minimal-fold-loop.md`](./docs/proof/minimal-fold-loop.md) |
| Skill-library evidence | ⚠️ Analytical structural integrity only — task-quality evidence not-run |
| Organ conformance | ⏸ Deferred — no owner-authorized parity reports |
| Controlled release-tree clearance | ✅ Cleared with exclusions — dated scan and checklist in [`docs/release/2026-09-01-scope-firewall-clearance.md`](./docs/release/2026-09-01-scope-firewall-clearance.md) |
| Controlled public readiness | ✅ Approved with limits — [`docs/release/2026-08-31-controlled-readiness.md`](./docs/release/2026-08-31-controlled-readiness.md) |
| Ecosystem contracts (`ECOSYSTEM.md`, `FOLD-CONTRACT.md`) | ✅ In repo |
| Semantic class registry | ✅ In repo |
| Codec runtime / fold orchestrator | ⏸ Intentionally deferred — organs must stabilize first |

---

## Related

**Contracts**

- [`ECOSYSTEM.md`](./ECOSYSTEM.md) — Head-and-organs model, conformance rules, organ pointer table
- [`FOLD-CONTRACT.md`](./FOLD-CONTRACT.md) — Canonical representations, legal folds, lossless criteria, round-trip guarantee
- [`SCOPE-FIREWALL.md`](./SCOPE-FIREWALL.md) — Shared firewall policy and pre-publish checklist
- [`semantic-class-registry/SEMANTIC-CLASSES.md`](./semantic-class-registry/SEMANTIC-CLASSES.md) — Semantic role definitions, palette tokens, shape grammar

**Docs**

- [`docs/maturation-and-inversion.md`](./docs/maturation-and-inversion.md): the framework paper, with the method, examples, and related work
- [`docs/okhp3-visual-language-stack.md`](./docs/okhp3-visual-language-stack.md) — Full OKHP³ ecosystem map
- [`docs/concepts/core-loop.md`](./docs/concepts/core-loop.md) — The recursive transformation grammar explained
- [`docs/case-studies/mermaid-visual-language-stack.md`](./docs/case-studies/mermaid-visual-language-stack.md) — Concrete case study: idea → artifact through the full stack
- [`docs/proof/minimal-fold-loop.md`](./docs/proof/minimal-fold-loop.md) — Bounded manual proof of one public-safe four-form fold/unfold loop
- [`docs/evidence/2026-08-22-refoldec-baseline.md`](./docs/evidence/2026-08-22-refoldec-baseline.md) — dated claim and evidence baseline
- [`docs/conformance/fold-conformance-matrix.md`](./docs/conformance/fold-conformance-matrix.md) — implementation-neutral fold tests
- [`docs/evidence/skill-library-maturity.md`](./docs/evidence/skill-library-maturity.md) — 40-package maturity and evidence posture
- [`docs/reviews/2026-08-31-controlled-readiness.json`](./docs/reviews/2026-08-31-controlled-readiness.json) — machine-readable controlled-readiness record
- [`docs/reviews/2026-08-31-controlled-readiness.md`](./docs/reviews/2026-08-31-controlled-readiness.md) — consolidated evidence review and release boundary
- [`docs/release/2026-09-01-scope-firewall-clearance.md`](./docs/release/2026-09-01-scope-firewall-clearance.md) — controlled release-tree privacy, provenance, and link clearance
- [`docs/glossary.md`](./docs/glossary.md) — Canonical term definitions
- [`docs/technology-stack.md`](./docs/technology-stack.md) — Maintained technology and runtime inventory
- [`docs/adr/`](./docs/adr/) — Architecture Decision Records

**External**

- [Telling Forward](https://github.com/OKHP3/telling-forward): the sibling storytelling platform
- [BPMN for Mermaid](https://github.com/OKHP3/mermaid-diagram-bpmn): process capture and process diagrams
- [OverKill Hill](https://overkillhill.com)

---

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md).

---

## Disclaimer

This is a personal project of Jamie Hill / OverKill Hill P³. It is not affiliated with any employer, the mermaid-js maintainers, Mermaid Chart, or Mermaid.ai. Any reference to enterprise-scale diagram governance or production rendering contexts describes generic patterns only. No employer-specific names, palettes, or proprietary artifacts appear in this repository.

---

## License

© 2026 Jamie Hill / OverKill Hill P³. Use it, change it, and build on it.

| What | License |
|---|---|
| The framework: the paper, contracts, registry, docs, and examples | [Creative Commons Attribution 4.0](./LICENSE) |
| Code in `scripts/` and `tests/` | [MIT](./LICENSE-CODE) |
| Agent skills | The license named in each skill's `SKILL.md` |

Four skill packages, `architecture-decision-records`, `frontend-design`, `vercel-react-best-practices`, and `web-design-guidelines`, are outside this grant and stay under their own terms. See the [licensing review](./docs/release/2026-10-22-host-skill-licensing-review.md).

To cite the framework, use [`CITATION.cff`](./CITATION.cff).
