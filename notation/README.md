# BPMN for Mermaid

[BPMN for Mermaid](https://github.com/OKHP3/mermaid-diagram-bpmn) is the notation that ReFolDec's Visual plane uses for business processes. It is a project of its own, with its own repository and a published npm package. This folder explains where it fits and holds no notation of its own.

A diagram is plain text that starts with `process-map`. Until version 0.4.0 the first word was `bpmn-beta`, which the plugin still reads with a warning. The [language specification](https://github.com/OKHP3/mermaid-diagram-bpmn/blob/main/app/docs/dsl-spec.md) covers the elements and the syntax.

---

## Role in ReFolDec

```
Executable layer: Agent Skills, prompts, runbooks, SOPs
  ↓
Visual layer: Mermaid, BPMN for Mermaid, linked diagrams  ← here
  ↓
Version/publish layer: GitHub, OverKill Hill, static sites
```

In the [fold contract](../FOLD-CONTRACT.md), the text is `Code` and the drawing is `Diagram`. The [family map](../ECOSYSTEM.md#the-family-map) shows the rest of the projects, including the writing ones.

The contracts call this organ `bpmn-beta`. That is a locked component name, not the word that a diagram starts with.
