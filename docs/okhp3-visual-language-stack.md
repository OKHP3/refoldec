# The OKHP³ Visual Language Stack

This document covers the diagramming and process capture family in detail: which plane each tool works in, and where one tool's job stops and the next one's starts. For every project, the writing family included, see the [family map](../ECOSYSTEM.md#the-family-map).

---

## What it is

The **OKHP³ Visual Language Stack** applies ReFolDec to diagramming and process capture. Its projects cover process notation, visual design, agent skills, and publishing.

An analyst can turn a process description into a diagram, then read the diagram to recover the decisions and their outcomes. Writers work in both directions too. A writer can develop a premise into a scene, then revisit the scene to find the choices that shaped it.

---

## Representation boundary

Every project in the stack uses the same four canonical forms from
`FOLD-CONTRACT.md`: `Diagram`, `Code`, `Documentation`, and
`Agent-Executable`. The explanatory loop's `idea`, `text`, and `structure`
labels describe capture/structuring states; `reusable artifact` describes a
package or loop-re-entry boundary. They are not additional forms and do not
authorize direct folds that the contract defers.

---

## The stack

The family map draws these projects once, in [`ECOSYSTEM.md`](../ECOSYSTEM.md#the-family-map). The planes are:

| Plane | Project |
|---|---|
| All planes | ReFolDec |
| Executable | skillz |
| Visual | Mermaid Theme Builder, BPMN-for-Mermaid |
| Version/Publish | OverKill Hill |
| Capture and Structuring | The process interview, process record, and process skills in BPMN-for-Mermaid |
| Capture (lineage) | PathScrib-R / Flowpilot Scribbler |

---

## Project roles

### ReFolDec

**Plane:** All planes  
**Role:** Meta-theory and governing transformation grammar

ReFolDec names the two directions of work across projects. The maturation and inversion engines apply to concepts (**cME** and **cIE**) and prose (**pME** and **pIE**). The general engines **xME** and **xIE** together form **xMIE**.

The projects below each have a role in one or more of ReFolDec's planes (Capture → Structuring → Maturation → Inversion → Executable → Visual → Version/Publish).

In this stack, the [fold contract](../FOLD-CONTRACT.md) specifies what must survive a change of form. For example, if a reviewer can either approve a request or send it back, both paths must remain visible when the process moves from documentation to a diagram.

---

### skillz

**Plane:** Executable  
**Role:** Executable agent-skill substrate

skillz packages ReFolDec-like transformations as named, reusable, agent-executable instruction sets. Where ReFolDec describes *how* an artifact moves from one representation to another, skillz *operationalizes* that movement as a skill a human or AI agent can invoke by name.

skillz is the external substrate for distributing Process Skills beyond the ReFolDec repo. A `SKILL.md` file inside ReFolDec defines the spec; a skillz package makes it runnable at scale.

**Relationship to ReFolDec:** skillz implements the Executable plane. It is the delivery layer for xIE outputs.

---

### Mermaid Theme Builder

**Plane:** Visual  
**Role:** Visual governance — renderer profiles, palette management, semantic styling contracts, diagram-output contracts

Mermaid Theme Builder governs the visual output layer of Mermaid diagrams. It defines renderer profiles (how a diagram is styled and rendered for a given context), palette management (color systems applied to diagram elements), semantic class libraries (named style classes with consistent meaning across diagrams), and style-preserving update contracts (rules for keeping visual output stable across changes).

The governance-profile pattern that Mermaid Theme Builder implements was proven in enterprise-scale diagram governance contexts — managing consistent visual output across large, version-controlled diagram libraries. That provenance informs the design without being exposed here.

**Relationship to ReFolDec:** Mermaid Theme Builder operates at the Visual plane. It is the style-governance component, not the notation component. It does not define process structure — it governs how process structures *look*.

---

### BPMN-for-Mermaid

**Plane:** Visual, with Capture and Structuring through its process skills  
**Role:** Process capture, process structure, and Markdown-native notation

BPMN-for-Mermaid extends Mermaid's native diagram types with BPMN-aware notation, making it possible to represent linked process flows in plain Markdown documents. It handles the *structure* of process diagrams — swim lanes, events, gateways, task nodes, flows — not the visual styling of them. A diagram starts with the word `process-map`.

Its repository also owns what happens before there is anything to draw: the interview, the process record, and the process skills.

**Relationship to ReFolDec:** BPMN-for-Mermaid is a component of ReFolDec's Visual plane. It provides the notation, and a `process-map` diagram takes its colors from the Mermaid theme of the page it's on. Mermaid Theme Builder recognizes such a diagram and leaves its text alone. Neither replaces the other, because they handle different concerns within the same plane.

---

### OverKill Hill

**Plane:** Version/Publish  
**Role:** Public narrative, portfolio, and proof surface

OverKill Hill ([overkillhill.com](https://overkillhill.com)) is the public-facing surface for the OKHP³ stack. It routes visitors to the projects, explains the stack in narrative form, and provides proof-of-concept demonstrations.

**Relationship to ReFolDec:** OverKill Hill operates at the Version/Publish plane. It is where folded, matured artifacts are made navigable and human-accessible as a public portfolio.

---

### PathScrib-R / Flowpilot Scribbler

**Plane:** Capture (lineage)  
**Role:** Early process-capture agent ancestors

PathScrib-R and its Flowpilot Scribbler lineage were earlier approaches to process-capture agent design — the same capture-first concern that now lives more precisely in the Capture plane of ReFolDec. They are acknowledged as provenance, not as current active tools.

**Relationship to ReFolDec:** PathScrib-R is lineage. The patterns it explored — conversational capture, process narrative extraction, agent-assisted structuring — are formalized in ReFolDec's Capture and Structuring planes, and the working tools for them are BPMN-for-Mermaid and its process skills. The lineage is preserved as design history, not as a parallel system.

---

## What this stack is not

- It is not a product suite in the commercial SaaS sense.
- It is not a single application with plug-in components.
- It is not finished. Each project is at a different maturity level.
- Mermaid Theme Builder is not the apex of the stack. It governs one concern within one plane.
- BPMN-for-Mermaid is not only a component of ReFolDec. It fills the notation role here, and it is also a published npm package with its own releases.
- skillz is not a replacement for ReFolDec. It is the executable delivery layer for one of ReFolDec's planes.

---

## Further reading

- [`ECOSYSTEM.md`](../ECOSYSTEM.md#the-family-map): the family map
- [`ARCHITECTURE.md`](../ARCHITECTURE.md) — Full ReFolDec planes, mechanics, and source-of-truth rules
- [`docs/concepts/core-loop.md`](./concepts/core-loop.md) — The recursive transformation grammar
- [`docs/case-studies/mermaid-visual-language-stack.md`](./case-studies/mermaid-visual-language-stack.md) — Concrete walkthrough: idea → artifact through the full stack
- [`docs/glossary.md`](./glossary.md) — Canonical term definitions
