# ReFolDec — Architecture

This document describes the full design of the ReFolDec framework: its planes, layers, mechanics, and component roles.

---

## Core thesis

ReFolDec connects writing, process capture, diagramming, and agent skills across OKHP³. The challenge in each project is to develop a rough idea into finished work without losing what you meant.

> Maturation turns an idea into something you can use. Inversion opens the finished work back up so you can reuse its parts.

The first two engine pairs came from writing. **cME** develops a loose idea into a concept, and **cIE** turns an accepted concept around to suggest another. **pME** develops rough prose into finished text, and **pIE** breaks that text into material for a new draft.

**xME** and **xIE** generalize those two moves to any material. Together they form **xMIE**. In process capture, for example, an analyst can develop interview notes into a process description, then take that description apart to identify decisions worth reusing in a guide.

---

## The two mechanics

The words *upward* and *downward* describe how you move between levels of detail. The arrows in the headings show how meaning moves between canonical forms under the [fold contract](./FOLD-CONTRACT.md#fold-table). For example, ↓ marks the fold from `Code` to `Diagram`, and ↑ marks the unfold from `Diagram` back to `Code`.

### xME — Maturation (Fold ↓)

Maturation works upward from parts to a whole. A writer can combine individual scenes into a chapter, preserving the events and how they connect.

**Input:** conversation, meeting notes, rough draft, mental model, transcript
**Output:** structured Notion page, Markdown doc, schema, ledger, versioned file

**Operations:**
- Expansion — add context, definitions, examples
- Synthesis — merge multiple threads into one coherent artifact
- Structuring — apply schema, frontmatter, properties
- Editorial pass — clean, sharpen, canonize

### xIE — Inversion (Unfold ↑)

Inversion works downward from a whole to its parts. The writer can take the chapter apart to recover the scenes, the decisions that shaped them, and patterns worth reusing.

**Input:** mature doc, runbook, narrative, process diagram
**Output:** Agent Skill, SOP fragment, prompt template, diagram node, schema primitive

**Operations:**
- Decomposition — break artifact into atomic steps
- Primitive extraction — identify repeatable patterns
- Abstraction — lift specific instances to general rules
- Packaging — wrap as Agent Skill, template, or schema

### xMIE — The Combined System

xMIE is the operating physics. Any artifact in the system is always somewhere on the fold/unfold continuum. ReFolDec governs movement in both directions.

### Representation boundary

The fold/unfold continuum does not expand the codec's representation vocabulary.
The four canonical forms are `Diagram`, `Code`, `Documentation`, and
`Agent-Executable`. In the explanatory capture loop, `idea`, `text`, and
`structure` are pre-canonical capture/structuring states, while `reusable
artifact` is a packaging and loop-re-entry boundary. These labels are not
additional forms and do not create legal folds; the legal and deferred
directions remain defined by `FOLD-CONTRACT.md`.

---

## The planes

| Plane | System | Role |
|---|---|---|
| **Capture** | Notion, transcripts, Markdown, meeting notes | Where living process objects enter the system |
| **Structuring** | Schema, page properties, frontmatter, ledgers | Where raw input becomes addressable |
| **Maturation** | xME — expansion, synthesis, editorial | Where structured input becomes durable artifact |
| **Inversion** | xIE — decomposition, primitive extraction | Where mature artifacts become reusable primitives |
| **Executable** | Agent Skills, prompts, runbooks, SOPs | Where primitives become actionable by agents or humans |
| **Visual** | Mermaid, BPMN-for-Mermaid, linked diagrams | Where process relationships become navigable |
| **Version/Publish** | GitHub, OverKill Hill, static sites | Where canon is stored, versioned, and made public |

---

## The components

### Process Skills (Agent Skills)

**Role:** Executable process-capture contracts for agents.

Process Skills are the bridge between the Inversion plane and the Executable plane. When a mature artifact is inverted, its patterns and steps are packaged as Process Skills — structured instruction sets that agents (AI or human) can execute repeatably.

Each skill has:
- A `SKILL.md` spec file
- Optional supporting assets and scripts
- Trigger conditions
- Compatible agent surfaces

### BPMN-for-Mermaid

**Role:** Visual notation layer for linked process documentation.

BPMN-for-Mermaid extends Mermaid's native diagram types with BPMN-aware notation, making it possible to represent linked process flows in Markdown-native documentation. It is a component of ReFolDec, not an independent product.

### Notion (Capture Plane)

**Role:** Living capture plane and process object store.

Notion holds the ephemeral-to-structured transition. Pages are the primary unit. Properties and schemas govern addressability. Linked databases and backlinks govern relationships.

### GitHub (Canon Plane)

**Role:** Versioned canon, schema, artifact, and publishing plane.

GitHub holds the durable form of all artifacts. Markdown is the repository's
canonical documentation/storage format, not an additional codec
representation. Repos are organized by system component. The `main` branch of
each repo is source of truth.

---

## The source-of-truth rule

| System | Governing role |
|---|---|
| **xMIE** | Governing abstraction |
| **ReFolDec** | Public framework name and operating framework |
| **Capture FoundRy** | Parent system / product framing metaphor |
| **MPS** | Narrative testbed and fictional proof |
| **BAC** | Nonfiction doctrine and editorial operating manual |
| **Process Skills** | Executable capture workflows |
| **BPMN-for-Mermaid** | Visual notation component |
| **Notion** | Capture plane |
| **GitHub** | Versioned canon and implementation plane |
| **OverKill Hill** | Public explanation and publishing surface |

---

## What each artifact is NOT collapsed into

The convergence is architectural, not organizational. Each artifact keeps its own job:

- **MPS** carries the wound and narrative bloodstream
- **BAC** carries the doctrine and method
- **xMIE** carries the abstraction
- **Process Skills** carry repeatable execution
- **BPMN-for-Mermaid** carries visual notation
- **Notion** carries living capture
- **GitHub** carries durable canon

Do not collapse all of this into one mega-project.

---

## Recursive origin chain

```
Unrelated curiosity threads
  ↓
through-lines emerge
  ↓
MPS becomes the narrative world
  ↓
BAC becomes the method/documentation layer
  ↓
PME/PIE and CME/CIE become xME/xIE
  ↓
xMIE becomes the general abstraction
  ↓
Agent Skills become executable process contracts
  ↓
BPMN-for-Mermaid becomes the visual index layer
  ↓
Notion + GitHub become the capture/version planes
  ↓
ReFolDec emerges as the named public framework
```

---

## The OKHP³ ecosystem

ReFolDec is not one of the OKHP³ projects — it is the **governing theory above them**. Each related project is a concrete, plane-specific expression of ReFolDec mechanics. None of them replaces or subsumes the others.

```
ReFolDec                         ← meta-theory and transformation grammar (all planes)
  ├── skillz                     ← Executable plane: reusable agent-skill substrate
  ├── Mermaid Theme Builder      ← Visual plane: visual governance, renderer profiles, style contracts
  ├── BPMN-for-Mermaid           ← Visual plane: process-structure and Markdown-native notation
  ├── OverKill Hill              ← Version/Publish plane: public narrative and proof surface
  └── PathScrib-R / Flowpilot   ← Capture plane (lineage): early process-capture ancestors
```

| Project | Plane | Governing concern | Status |
|---|---|---|---|
| **ReFolDec** | All planes | Meta-theory: the recursive fold/unfold transformation grammar | Active — keystone |
| **skillz** | Executable | Packaging xIE outputs as executable, repeatable agent instructions | Active |
| **Mermaid Theme Builder** | Visual | Visual governance: renderer profiles, palette management, semantic class contracts, diagram-output contracts | Active |
| **BPMN-for-Mermaid** | Visual | Process-structure and notation — Markdown-native BPMN-aware diagram types | Active |
| **OverKill Hill** | Version/Publish | Public narrative, portfolio, and proof surface for the OKHP³ stack | Active |
| **PathScrib-R / Flowpilot Scribbler** | Capture | Early process-capture agent lineage — provenance, not current active layer | Lineage |

### What each project is NOT

- **Mermaid Theme Builder** is not the apex. It governs visual output contracts for one plane.
- **BPMN-for-Mermaid** is not an independent product. It is a notation component of the Visual plane.
- **skillz** is not a replacement for Process Skills inside ReFolDec. It is the external substrate that packages and distributes them.
- **PathScrib-R / Flowpilot Scribbler** are not current active tools. They are acknowledged lineage artifacts that informed the Capture plane design.

See [`docs/okhp3-visual-language-stack.md`](./docs/okhp3-visual-language-stack.md) for the full ecosystem map.

---

## Keeper sentence

BPMN-for-Mermaid began as a missing diagram type; MPS began as a narrative through-line; BAC began as an authoring method; xMIE began as a maturation metaphor. All four are now recognizable as expressions of the same system: the capture, maturation, inversion, visualization, and reuse of process.
