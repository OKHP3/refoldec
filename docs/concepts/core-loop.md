# The ReFolDec Core Loop

## The recursive transformation grammar

**A rough idea can grow into finished work. A piece of that work can become the starting point for another idea.** That is the ReFolDec loop.

A writer develops a loose idea into a premise (**cME**) and works a rough draft into a finished scene (**pME**). Later, the writer takes the scene apart (**pIE**) and spots an assumption. What if the witness who seemed reliable was mistaken? Reversing that assumption gives the writer a new premise (**cIE**). The loop starts again.

ReFolDec calls these two moves [maturation and inversion](../maturation-and-inversion.md). In the general case, **xME** folds the work and **xIE** unfolds it. Together they form **xMIE**. The stages below illustrate the same pattern in process capture, diagramming, and agent skills. The [fold contract](../../FOLD-CONTRACT.md) defines the legal folds and the meaning each must preserve.

---

## The eight-stage loop

```
idea
  ⇄ text
    ⇄ structure
      ⇄ diagram
        ⇄ code
          ⇄ documentation
            ⇄ agent instruction
              ⇄ reusable artifact
                ⇄ idea  (the package can seed another cycle)
```

The loop shows where work can enter, leave, or begin again. Read ⇄ as a
choice of paths. To tell a fold from an unfold, look up the source and
destination in the [fold table](../../FOLD-CONTRACT.md#fold-table).

For example, a reviewer starts with a diagram that shows separate approval
and rejection paths. Reconstructing the source from the drawing is an unfold
(`Diagram → Code`, F04). Explaining that source in prose is another unfold
(`Code → Documentation`, F02). If the explanation leaves out the rejection
path, the reader can no longer reconstruct the original decision.

---

## The two directions

### Folding (xME — Maturation)

In writing and process capture, maturation can develop parts into a complete
work. For canonical forms, the [fold table](../../FOLD-CONTRACT.md#fold-table)
marks xME directions with ↓. The examples cover all five directions.

| From | To | What happens |
|---|---|---|
| `Documentation` | `Code` | Explicit process steps and relationships become nodes and edges in source notation. |
| `Code` | `Diagram` | Source notation renders as a visual that exposes the same process structure. |
| `Code` | `Agent-Executable` | A source process with explicit triggers, inputs, outputs, branches, and failure paths becomes executable instructions. |
| `Documentation` | `Agent-Executable` | A process narrative's explicit steps, triggers, and failure paths become executable instructions. |
| `Documentation` | `Diagram` | A process narrative with explicit elements and relationships becomes a traceable visual. |

### Unfolding (xIE — Inversion)

In writing and process capture, inversion can recover parts and patterns from a
finished work. The fold table marks xIE directions with ↑. Each example
reverses a fold above.

| From | To | What happens |
|---|---|---|
| `Code` | `Documentation` | The source's nodes, relationships, and branches are explained in prose. |
| `Diagram` | `Code` | Readable visual elements and relationships are reconstructed as equivalent source. |
| `Agent-Executable` | `Code` | The instructions' sequence, triggers, inputs, outputs, branches, and failure paths are reconstructed in source notation. |
| `Agent-Executable` | `Documentation` | The instructions are explained in prose that preserves their executable commitments. |
| `Diagram` | `Documentation` | The visual's traceable relationships and decisions are narrated in prose. |

---

## Mapping the loop to the canonical forms

The loop labels describe a process of capture and reuse; they are not a
second representation vocabulary. The codec contract has exactly four
canonical forms: `Diagram`, `Code`, `Documentation`, and `Agent-Executable`.
The remaining loop labels are explanatory states or packaging boundaries.

### Stage mapping

| Loop stage | Contract status | Canonical form | Interpretation |
|---|---|---|---|
| `idea` | Explanatory state | — | Raw material entering capture; not a representation in the codec contract |
| `text` | Explanatory state | — | Captured prose before it has the explicit context and invariants required of `Documentation` |
| `structure` | Explanatory state | — | An intermediate structuring activity; it becomes `Documentation` only when its process narrative is contract-shaped |
| `diagram` | Canonical | `Diagram` | The rendered, human-visible visual form |
| `code` | Canonical | `Code` | The machine-readable source/notation, including Mermaid DSL |
| `documentation` | Canonical | `Documentation` | The human-readable narrative with intent, context, and preserved invariants |
| `agent instruction` | Canonical | `Agent-Executable` | Directly executable instructions with triggers, inputs/outputs, branches, and failure behavior |
| `reusable artifact` | Explanatory boundary | — | A package containing one or more canonical forms and their metadata; it is not a fifth form |

The loop's `diagram` label means the rendered visual. A diagram *notation*
or source block belongs to `Code` until rendered. Likewise, a reusable
artifact may package an `Agent-Executable`, but packaging does not create a
new canonical representation.

### Transition mapping

The IDs below refer to the [conformance matrix](../conformance/fold-conformance-matrix.md).

| Loop transition | Mapping |
|---|---|
| `idea ⇄ text` | Explanatory capture/refinement; no contract fold |
| `text ⇄ structure` | Explanatory structuring; no contract fold |
| `structure ⇄ diagram` | Once a structured narrative meets the requirements for `Documentation`, `Documentation → Diagram` is a fold (F09) and `Diagram → Documentation` is an unfold (F10). |
| `diagram ⇄ code` | `Diagram → Code` is an unfold (F04) and `Code → Diagram` is a fold (F03). |
| `code ⇄ documentation` | `Code → Documentation` is an unfold (F02) and `Documentation → Code` is a fold (F01). |
| `documentation ⇄ agent instruction` | `Documentation → Agent-Executable` is a fold (F07) and `Agent-Executable → Documentation` is an unfold (F08). |
| `agent instruction ⇄ reusable artifact` | Explanatory packaging/versioning boundary; the packaged content remains `Agent-Executable` |
| `reusable artifact ⇄ idea` | Explanatory loop re-entry. A package can supply material for a new idea. |

The loop therefore does not authorize a direct `Diagram ⇄
Agent-Executable` shortcut. Those directions remain deferred and must use the
contracted `Code` intermediate, with `DEFERRED_FOLD` on an attempted shortcut.

---

## Why the loop is recursive, not linear

The starting point depends on what is available and what the work needs next.

- An analyst can start from a process drawing or recover steps for a skill from an existing codebase.
- Work can stop at any stage. A structured note can become `Documentation`, fold into a `Diagram`, and stop there.
- A reusable artifact can provide raw material for another cycle when a process changes or a new use case emerges.

---

## What "semantic continuity" means

A lossless fold preserves semantic roles, node identity, directed edge
topology, flow relationships, and governance tags. Layout and prose style may
vary. A round trip succeeds when the inverse reconstructs a form with the same
invariants as the source. Missing or ambiguous invariant data can prevent
the reconstruction.

---

## Entry points

Different work starts at different stages of the loop. Here are the most common entry points:

| Entry point | Trigger | Direction |
|---|---|---|
| **Raw idea** | A conversation, observation, or mental model needs to be captured | Capture as text |
| **Existing document** | A process narrative needs to become executable | Fold from `Documentation` to `Agent-Executable` (F07) |
| **Diagram** | A visual process needs to become a skill or runbook | Unfold to `Code` (F04), then fold to `Agent-Executable` (F05) |
| **Agent instruction** | A skill needs to be explained for human readers | Unfold from `Agent-Executable` to `Documentation` (F08) |
| **Reusable artifact** | A packaged skill needs to be updated or revised | Open the package to recover its agent instruction |
| **Broken structure** | An artifact needs to be rebuilt from its underlying parts | Recover the parts, then develop them again |

---

## The loop in the OKHP³ stack

Each project in the OKHP³ Visual Language Stack operates at one or more specific stages of this loop:

| Project | Stages governed |
|---|---|
| **BPMN-for-Mermaid** | Structure ⇄ Diagram |
| **Mermaid Theme Builder** | Diagram (visual governance — renderer profiles, style contracts) |
| **skillz** | Agent instruction ⇄ Reusable artifact |
| **Process Skills (ReFolDec)** | Documentation ⇄ Agent instruction |
| **OverKill Hill** | Reusable artifact → public surface |

---

## Contract boundary and evidence status

The stage and transition mapping above is an editorial clarification of the
existing contract boundary, not a contract revision. In particular, `idea`,
`text`, `structure`, and `reusable artifact` remain descriptive entry/exit
states until a future contract revision gives them canonical schemas and legal
folds.

The legal four-form directions, invariant projection, fixture, and failure
cases are specified in
[`docs/conformance/fold-conformance-matrix.md`](../conformance/fold-conformance-matrix.md).
That fixture-level evidence tests the contract shape; it is not evidence that
a general runtime has executed the entire eight-stage loop. The evidence
baseline therefore keeps operational losslessness, general round trips, and
the direct `Diagram ↔ Agent-Executable` shortcut deferred.

---

## Further reading

- [`ARCHITECTURE.md`](../../ARCHITECTURE.md) — Planes, mechanics, and component roles
- [`docs/okhp3-visual-language-stack.md`](../okhp3-visual-language-stack.md): the diagramming tools, plane by plane
- [`docs/case-studies/mermaid-visual-language-stack.md`](../case-studies/mermaid-visual-language-stack.md) — Concrete walkthrough of the loop in action
