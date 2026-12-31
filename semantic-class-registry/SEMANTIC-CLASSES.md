# Semantic Class Registry

> **Machine source of truth:** `semantic-classes.json` in this directory.
> This document is the human-readable spec. If the two files conflict, `semantic-classes.json` wins.
> Run `scripts/validate-registry.mjs` to verify the JSON is well-formed and color-agnostic.

---

## Registry identity and parity

- **Registry ID:** `refoldec-semantic-class-registry`
- **Registry version:** `2.0.0` ([ADR-0005](../docs/adr/0005-question-palette-token.md))

Downstream organs MUST vendor the machine JSON without changing it and record
the registry version they checked. A parity check compares every row by the
unique `(id, family)` key and requires exact equality for `meaning`,
`paletteToken`, `shape`, and `classDefPattern`. Missing rows, extra rows,
duplicate keys, changed values, or unrecognised palette tokens are failures.
The registry validator and tests are the reference checks for this contract.

Registry version rules:

- Patch: editorial metadata that does not change role meaning or rendering
  semantics.
- Minor: additive role or additive non-breaking metadata.
- Major: removing or renaming a role, changing its meaning, palette token,
  shape, or class pattern.

Any non-patch registry change requires an ADR, updated vendored copies, and a
fresh parity check. Registry parity does not authorize binding concrete color
values; that remains downstream presentation-fold work.

---

## Purpose

The semantic-class registry is the **meaning axis** of the OKHP³ Visual Language Stack.

It defines, once and authoritatively, the named roles that diagram nodes can hold — what each role means, what abstract palette token it references, and what shape convention it uses. Every organ that renders or transforms diagrams reads from this registry. No organ redefines these roles.

**Critical constraint:** The registry carries **no hex values and no bound color values of any kind.** It references abstract palette tokens only. Color binding happens downstream in the presentation fold (mermaid-theme-builder). This keeps ReFolDec color-agnostic and on-thesis.

---

## Allowed palette tokens

The complete set of abstract tokens an organ may bind to concrete color values:

| Token | Semantic intent |
|---|---|
| `primary` | Primary identity — human actors, start/end events, approval gates |
| `secondary` | Secondary identity — handoffs, supporting human roles |
| `accent` | Application or system emphasis — software, automated services |
| `accent-alt` | Alternative accent — AI agents, automated reasoning components |
| `neutral` | Default structural elements — steps, channels, data, control flow |
| `boundary` | Scope and boundary markers — external systems, containers, scope edges |
| `alert` | Warning, error, or escalation — critical conditions, exception paths |
| `question` | Open question or unknown. Kept apart from `alert`, so that a question never looks like a failure |
| `success` | Positive completion state — reserved for use by organs as needed |

No other token values are permitted. The validator enforces this.

---

## Shape grammar

Mermaid syntax for each shape name used in the registry:

| Shape name | Mermaid syntax | Typical use |
|---|---|---|
| `rectangle` | `[text]` | Default contained element, channels, notes |
| `rounded` | `(text)` | Process steps, applications, handoffs |
| `stadium` | `([text])` | Human actors, approval gates, alerts |
| `circle` | `((text))` | Start/end events |
| `diamond` | `{text}` | Decision points, control flow, questions |
| `cylinder` | `[(text)]` | Data stores, persistent state |
| `hexagon` | `{{text}}` | AI agents, automated reasoning components |
| `parallelogram` | `[/text/]` | Log artifacts, audit trails |

---

## classDefPattern format

Each role's `classDefPattern` is the abstract body of a Mermaid `classDef` statement, with token references substituted for color values.

**Format:** CSS property declarations using CSS custom property syntax for token references.

**Token reference convention:** `var(--token-<tokenName>)` and `var(--token-on-<tokenName>)` for foreground, `var(--token-<tokenName>-stroke)` for stroke color.

**Example resolution** (done downstream by mermaid-theme-builder, not here):
```
Registry:   fill:var(--token-primary),stroke:var(--token-primary-stroke),color:var(--token-on-primary)
Resolved:   fill:<bound-fill>,stroke:<bound-stroke>,color:<bound-foreground>   ← organ's job, not the registry's
```

**These patterns are not Mermaid code.** Mermaid refuses the parenthesis in `var(`, so a flowchart with an unresolved
pattern stops with a parse error. Nothing falls back to a default color. Replace every token before the text reaches
Mermaid. Tested with Mermaid 11.12.2 and 13.0.0.

---

## Architecture family

Roles for system and component architecture diagrams.

| id | meaning | paletteToken | shape | Mermaid syntax |
|---|---|---|---|---|
| `actor` | Human user or role interacting with the system | `primary` | stadium | `([text])` |
| `channel` | Communication pathway or interface between components | `neutral` | rectangle | `[text]` |
| `app` | Software application or service | `accent` | rounded | `(text)` |
| `ai` | AI model, agent, or automated reasoning component | `accent-alt` | hexagon | `{{text}}` |
| `data` | Data store, database, or persistent state | `neutral` | cylinder | `[(text)]` |
| `external` | System or actor outside the defined scope boundary | `boundary` | rectangle | `[text]` |
| `control` | Control flow, orchestration, or routing logic | `neutral` | diamond | `{text}` |
| `boundary` | Scope or system boundary marker | `boundary` | rectangle | `[text]` |
| `log` | Audit trail, log output, or immutable record | `neutral` | parallelogram | `[/text/]` |
| `question` | Open question, unknown, or decision-pending node | `question` | diamond | `{text}` |
| `scope` | Scope container or logical grouping | `boundary` | rectangle | `[text]` |
| `alert` | Warning, error, or critical condition | `alert` | stadium | `([text])` |

### Architecture classDef patterns

```
classDef actor     fill:var(--token-primary),stroke:var(--token-primary-stroke),stroke-width:2px,color:var(--token-on-primary)
classDef channel   fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef app       fill:var(--token-accent),stroke:var(--token-accent-stroke),stroke-width:1px,color:var(--token-on-accent)
classDef ai        fill:var(--token-accent-alt),stroke:var(--token-accent-alt-stroke),stroke-width:1px,color:var(--token-on-accent-alt)
classDef data      fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef external  fill:var(--token-boundary),stroke:var(--token-boundary-stroke),stroke-width:1px,stroke-dasharray:4 2,color:var(--token-on-boundary)
classDef control   fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef boundary  fill:var(--token-boundary),stroke:var(--token-boundary-stroke),stroke-width:1px,stroke-dasharray:4 2,color:var(--token-on-boundary)
classDef log       fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef question  fill:var(--token-question),stroke:var(--token-question-stroke),stroke-width:2px,color:var(--token-on-question)
classDef scope     fill:var(--token-boundary),stroke:var(--token-boundary-stroke),stroke-width:1px,stroke-dasharray:4 2,color:var(--token-on-boundary)
classDef alert     fill:var(--token-alert),stroke:var(--token-alert-stroke),stroke-width:2px,color:var(--token-on-alert)
```

---

## Process family

Roles for business-process and workflow diagrams.

| id | meaning | paletteToken | shape | Mermaid syntax |
|---|---|---|---|---|
| `startend` | Start or end event of a process | `primary` | circle | `((text))` |
| `step` | A discrete action or task performed by an actor | `neutral` | rounded | `(text)` |
| `system` | Automated system action or background operation | `accent` | rectangle | `[text]` |
| `decision` | Branching decision point | `neutral` | diamond | `{text}` |
| `approval` | Human approval gate or sign-off requirement | `primary` | stadium | `([text])` |
| `handoff` | Transfer of ownership or responsibility between actors | `secondary` | rounded | `(text)` |
| `data` | Data input, output, or transformation in process context | `neutral` | cylinder | `[(text)]` |
| `note` | Annotation, comment, or explanatory note | `neutral` | rectangle | `[text]` |
| `control` | Process control event such as a timer, signal, or interrupt | `neutral` | diamond | `{text}` |
| `alert` | Error, exception, or escalation path | `alert` | stadium | `([text])` |

### Process classDef patterns

```
classDef startend  fill:var(--token-primary),stroke:var(--token-primary-stroke),stroke-width:2px,color:var(--token-on-primary)
classDef step      fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef system    fill:var(--token-accent),stroke:var(--token-accent-stroke),stroke-width:1px,color:var(--token-on-accent)
classDef decision  fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef approval  fill:var(--token-primary),stroke:var(--token-primary-stroke),stroke-width:2px,color:var(--token-on-primary)
classDef handoff   fill:var(--token-secondary),stroke:var(--token-secondary-stroke),stroke-width:1px,color:var(--token-on-secondary)
classDef data      fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef note      fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,stroke-dasharray:2 2,color:var(--token-on-neutral)
classDef control   fill:var(--token-neutral),stroke:var(--token-neutral-stroke),stroke-width:1px,color:var(--token-on-neutral)
classDef alert     fill:var(--token-alert),stroke:var(--token-alert-stroke),stroke-width:2px,color:var(--token-on-alert)
```

---

## Notes on shared IDs across families

`data`, `control`, and `alert` appear in both families with different meanings:

| id | architecture meaning | process meaning |
|---|---|---|
| `data` | Persistent data store or database | Data input, output, or transformation |
| `control` | Orchestration or routing logic | Timer, signal, or interrupt event |
| `alert` | Warning or critical system condition | Error, exception, or escalation path |

These are separate entries in the JSON (`"family": "architecture"` vs `"family": "process"`). When applying classes, qualify by family context. The `(id, family)` pair is the unique key.

---

## How organs use this registry

**mermaid-theme-builder (Presentation fold):**
Reads `paletteToken` and `classDefPattern`. Binds `var(--token-*)` references to concrete color values for a given renderer context. Does not modify role definitions.

**bpmn-beta (Structural fold):**
Shares the meaning of the process roles and expresses it with its own keywords, such as `task:user`, `xor`, and `end:error`. The keyword sets the shape. It does not apply role classes or `classDefPattern`: the parser refuses `classDef`, `class`, `style`, and `:::name`. The [role map](https://github.com/OKHP3/mermaid-diagram-bpmn/blob/main/docs/mermaid-diagram-roles-render-rules-mapped-bpmn-beta-keywords.md#ten-process-roles-in-bpmn-beta) lists the keyword for each role. Does not invent new roles.

**skillz (Automation fold):**
References role names in SKILL.md inputs/outputs when describing what a fold produces. Does not define new roles.

---

## Further reading

- `semantic-classes.json` — machine source of truth (this directory)
- `scripts/validate-registry.mjs` — validator script
- `FOLD-CONTRACT.md` — defines the fold vocabulary and invariants the registry supports
- `ECOSYSTEM.md` — conformance rules for organ consumers
