# ECOSYSTEM.md — ReFolDec Head Canon

> **This is the authoritative context document for the OKHP³ ecosystem.**
> Every organ reads this file. Reference it by raw URL. Do not fork the definitions.

---

## The family map

This is the one map of how the projects fit together. Every other repository says what it owns and links here.

ReFolDec is the theory: an idea folds up into finished work, and finished work unfolds back into parts. Two families put that theory to use. One writes stories. The other captures and draws business processes, which is a form of writing too.

```mermaid
flowchart TD
  bac["Biases as Constants<br/>where the engines took shape"]
  rfd(["ReFolDec<br/>the theory of folding and unfolding"])
  bac == "grew into" ==> rfd
  subgraph writing ["Writing and plot management"]
    mps["Magnus Progenitor Saga<br/>the story"]
    tf["Telling Forward<br/>the storytelling platform"]
  end
  subgraph process ["Diagramming and process capture"]
    bpmn["BPMN for Mermaid<br/>what a process means"]
    mtb["Mermaid Theme Builder<br/>how a diagram looks"]
    liar["The First Diagram Is Usually a Liar<br/>why to check a diagram"]
  end
  rfd -- "used to write" --> writing
  rfd -- "used at work" --> process
  bac -. "companion to" .-> mps
  bpmn -- "diagram source" --> mtb
```

| Project | Family | What it owns |
|---|---|---|
| **ReFolDec** (this repository) | Runs through both | The theory, the shared vocabulary, the contracts, and this map |
| **Biases as Constants** (private) | Writing and plot management | The research and working method behind the Saga, and the record of where ReFolDec began |
| **Magnus Progenitor Saga** (private) | Writing and plot management | The story, its world, and its canon |
| [**Telling Forward**](https://github.com/OKHP3/telling-forward) | Writing and plot management | The storytelling platform: storyworlds, scenes, branches, canon, and credit |
| [**BPMN for Mermaid**](https://github.com/OKHP3/mermaid-diagram-bpmn) | Diagramming and process capture | The process interview, the process record, the `process-map` notation (`bpmn-beta` before version 0.4.0), and the process skills |
| [**Mermaid Theme Builder**](https://github.com/OKHP3/mermaid-theme-builder) | Diagramming and process capture | How a diagram looks: themes, renderer profiles, legibility, and the general Mermaid skills |
| [**The First Diagram Is Usually a Liar**](https://github.com/OKHP3/first-diagram-is-a-liar) | Diagramming and process capture | The argument for checking a diagram before trusting it |
| [**skillz**](https://github.com/OKHP3/skillz) | Shared | The public catalog of agent skills. Each skill is edited in the repository that owns it |
| [**OverKill Hill**](https://overkillhill.com) | Shared | The public front door |
| **PathScrib-R** and **Flowpilot Scribbler** | Origins | The 2025 process-capture agents that came before BPMN for Mermaid. Kept as a record |

Private projects are named here without a link.

### How it began

The first engine matured prose, during work on the Saga. The inversion engine came next. Both widened from prose to concepts, and then to anything that folds and unfolds. *Biases as Constants* held the research and the method while that happened, which makes it the place ReFolDec grew out of. The dated account is in [Maturation and Inversion](./docs/maturation-and-inversion.md#where-it-came-from).

### Keeping the map true

- A project gets a row when it gets its own repository or a public home. A new idea that starts as a folder doesn't need one.
- When a project changes what it owns, change its row here. Don't redraw the map somewhere else.
- A row says that a project is related. It doesn't say that it conforms to the contracts below, and the writing projects aren't asked to.

---

## The head-and-organs model

The family map shows what is related. This model is narrower: it covers the four organs that work under ReFolDec's contracts.

These parts are organized as one body with a conceptual head and four organs. Each organ owns exactly one fold of the meaning-to-output continuum. The head owns the contracts all organs conform to.

```
ReFolDec (Head)
  The Recursively Folding Codec
  Owns: shared contracts, fold vocabulary, semantic-class registry, scope firewall
  ─────────────────────────────────────────────────────────────────────────────
  │
  ├── mermaid-theme-builder      (Organ — Presentation fold)
  │     How meaning looks when it unfolds to a rendered diagram.
  │     Color, renderer safety, semantic-role styling.
  │
  ├── bpmn-beta                  (Organ — Structural fold)
  │     The canonical code form for business-process meaning.
  │     DSL, notation, process graph structure.
  │
  ├── skillz                     (Organ — Automation fold)
  │     Packages folds as portable agent skills.
  │     SKILL.md format, execution contracts.
  │
  └── OverKill-Hill              (Organ — Narrative fold)
        The public storefront. Makes the body legible as one thing.
        overkillhill.com
```

---

## Ecosystem topology

| Role | Component | Fold owned | Description |
|---|---|---|---|
| **Head** | ReFolDec | All planes (contracts only) | Defines the codec, fold vocabulary, semantic classes, and scope firewall. Source of truth flows down from here. |
| **Organ** | mermaid-theme-builder | Presentation | Governs how diagram meaning is rendered visually — color, renderer profile, semantic-role styling, diagram-output contracts. |
| **Organ** | bpmn-beta | Structural | The canonical code form for process meaning — DSL, BPMN-aware notation, process graph structure. |
| **Organ** | skillz | Automation | Packages fold transformations as portable, named, agent-executable skills. |
| **Organ** | OverKill-Hill | Narrative | The public surface. Routes the ecosystem, provides proof, makes the body legible as a unified project. |

---

## What the head owns

ReFolDec owns the **shared contracts** that every organ conforms to:

1. **The fold vocabulary** — the canonical names and definitions of fold, unfold, representation, lossless, round-trip, and the xMIE mechanics. The codec has exactly four canonical representations: `Diagram`, `Code`, `Documentation`, and `Agent-Executable`. The explanatory labels `idea`, `text`, and `structure` describe capture/structuring states, while `reusable artifact` names a packaging/re-entry boundary; none is an additional representation or legal fold endpoint. See `FOLD-CONTRACT.md` and its conformance crosswalk.

2. **The semantic-class registry** — the authoritative meaning axis. Every role (`actor`, `decision`, `ai`, etc.) is defined once here with its abstract palette token and shape convention. See `semantic-class-registry/`. Organs reference the registry; they do not redefine it.

3. **The scope firewall** — the shared policy governing what travels between OKHP³ components and what stays private. See `SCOPE-FIREWALL.md`.

4. **The conformance rules** — the behavioral contracts every organ must follow. See below.

---

## Conformance and parity record

The head contract is versioned. An organ claiming conformance MUST record a
machine-readable or human-readable parity result containing:

| Required field | Meaning |
|---|---|
| `contract_version` | The supported `FOLD-CONTRACT.md` version |
| `fixture_schema_version` | The conformance fixture schema used |
| `registry_version` | The semantic-class registry version |
| `firewall_version` | The `SCOPE-FIREWALL.md` version |
| `supported_folds` | Exact legal fold directions implemented |
| `deferred_folds` | Exact direct folds still rejected |
| `result` and `checked_at` | Pass/fail result and date of the check |

Parity MUST compare the canonical invariant projection exactly: node identity,
semantic role, directed edge topology, flow branch/source/target/condition,
and governance tags. Layout, bound colors, renderer chrome, prose style, and
formatting are not parity fields. Unknown fields may be ignored only when the
contract marks them optional; missing required fields or a version mismatch
MUST fail closed.

The authoritative fold rows, failure codes, fixture, and comparison rules are
in [`docs/conformance/`](docs/conformance/). Direct
`Diagram ↔ Agent-Executable` support remains a parity failure until a contract
revision defines the intermediate representation.

---

## How organs relate to the head

An organ's job is to **apply** the fold it owns — not to define new fold vocabulary, redefine semantic roles, or modify the scope firewall.

Specifically:

- **mermaid-theme-builder** reads the semantic-class registry to know the canonical roles and abstract tokens. It binds those tokens to concrete palette values (color, weight, dash) for a given renderer context. It does not invent new roles or redefine existing tokens.

- **bpmn-beta** shares the meaning of the process roles and expresses it with its own keywords. It does not apply role classes to nodes, because its parser refuses them. It uses the ReFolDec fold vocabulary when describing its transformation inputs and outputs. It does not define new fold directions.

- **skillz** reads the fold vocabulary to describe what its packaged skills transform. A SKILL.md produced by skillz describes a fold or unfold as defined in `FOLD-CONTRACT.md`. It does not invent new canonical representations.

- **OverKill-Hill** surfaces the ecosystem vocabulary in its public narrative. It uses the locked names verbatim (see below). It does not rebrand or rename components for marketing reasons.

---

## Conformance rules

These rules are authoritative for all components. They do not need to be re-explained in each organ — reference this file.

**Rule 1 — Do not redefine shared concepts.**
The semantic-class registry, the fold vocabulary, and the scope firewall are defined once, here in ReFolDec. Organs reference them. Do not fork the definition, restate it in a conflicting way, or let it drift.

**Rule 2 — Source of truth flows down from ReFolDec.**
Consumers vendor a synced copy of shared assets and add a parity check. If the head updates the registry or a contract, organs update their vendored copy and record the versions checked. The head does not sync upward.

**Rule 3 — Honor the scope firewall.**
No third-party employer names in any public or shared asset. No employer-owned color values (hex) in any OKHP³ repo. Brand-agnostic frameworks, methodology, vocabulary, and role names travel freely. Specific palettes and proprietary identifiers do not. See `SCOPE-FIREWALL.md` for the full policy and pre-publish checklist.

**Rule 4 — Stay inside your fold.**
Author structure where you own structure. Apply color where you own color. Do not cross fold boundaries without an explicit contract between the two organs.

---

## Locked names

Use these names verbatim in all public and shared assets:

| Name | Use |
|---|---|
| `ReFolDec` | The framework and head |
| `bpmn-beta` | The structural fold organ |
| `skillz` | The automation fold organ |
| `PathScrib-R` | The early process-capture agent lineage ancestor |
| `Flowpilot Scribbler` | The Flowpilot Scribbler lineage name |
| `OverKill-Hill` | The narrative surface organ (repo/component name) |
| `overkillhill.com` | The public URL |

Do not abbreviate, rename, or rebrand these names in shared assets.

---

## Organ pointer table

> A `confirmed-in-head` pointer means that this repository declares the pointer as
> canonical; it does not establish that the remote destination exists, is
> authorized, or conforms. URLs marked `placeholder` require owner confirmation
> and an external check before they may be treated as evidence.

| Organ | Repo | Repl | Fold | Pointer status | Owner decision / evidence needed | Primary ReFolDec dependency |
|---|---|---|---|---|---|---|
| **mermaid-theme-builder** | `github.com/OKHP3/mermaid-theme-builder` `[placeholder]` | `replit.com/t/overkill-hill/repls/mermaid-theme-builder` `[placeholder]` | Presentation | `placeholder` | Owner must confirm repo/Repl, ownership, current status, and a parity report. | `semantic-class-registry/`, `FOLD-CONTRACT.md` |
| **bpmn-beta** | `github.com/OKHP3/mermaid-diagram-bpmn` `[placeholder]` | `replit.com/t/overkill-hill/repls/mermaid-diagram-bpmn` `[placeholder]` | Structural | `placeholder` | Owner must confirm repo/Repl, ownership, current status, and a parity report. | `semantic-class-registry/`, `FOLD-CONTRACT.md` |
| **skillz** | `github.com/OKHP3/skillz` `[placeholder]` | `replit.com/t/overkill-hill/repls/skillz` `[placeholder]` | Automation | `placeholder` | Owner must confirm repo/Repl, ownership, current status, and a parity report. | `FOLD-CONTRACT.md` |
| **OverKill-Hill** | `github.com/OKHP3/overkill-hill` `[placeholder]` | `replit.com/t/overkill-hill/repls/overkill-hill` `[placeholder]` | Narrative | `placeholder` | Owner must confirm repo/Repl, ownership, current status, and a parity report. | `ECOSYSTEM.md`, `FOLD-CONTRACT.md` |

**ReFolDec (this repo):**
- Repo: `github.com/OKHP3/refoldec` — `confirmed-in-head`; external URL check not run
- Repl: `replit.com/t/overkill-hill/repls/refoldec` — `confirmed-in-head`; external URL check not run

No downstream organ pointer is externally confirmed in the current evidence
record. A parity report must include `contract_version`, `fixture_schema_version`,
`registry_version`, `firewall_version`, `supported_folds`, `deferred_folds`,
`result`, and `checked_at` before an organ can be described as conforming.

The read-only snapshot review dated 2026-10-22 is recorded in
[`docs/evidence/downstream-organ-parity-status.json`](docs/evidence/downstream-organ-parity-status.json).
It records reachable repository heads separately from pointer confirmation and
parity results. No complete owner-approved ReFolDec parity record was available
for any organ; each result remains `not-run`, and no organ is described as
conforming.

The controlled release-tree privacy and link review is recorded in
[`docs/release/2026-09-01-scope-firewall-clearance.md`](docs/release/2026-09-01-scope-firewall-clearance.md).
The 2026-09-01 URL check confirmed reachability for the listed GitHub and
OverKill Hill destinations only; it did not establish ownership, organ
conformance, Repl authorization, or destination-content privacy. Placeholder
labels therefore remain authoritative.

---

## Codec runtime status

The ReFolDec codec runtime — an orchestrator that chains folds programmatically across representations — is **intentionally deferred**. This repo is a specification repository. The runtime will be scoped after the organs stand on their own and the contracts are stable.

See `README.md` for the full status tracker.
