# Changelog

All notable changes to ReFolDec are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

### Planned
- Process Skills v1 schema
- BPMN-for-Mermaid component specification
- OverKill Hill public project page

### Changed
- Registry 2.0.0: the `question` role has a palette token of its own, `question`. It used to share `alert`, so an open question looked like a failure. Projects that copy the registry need the new copy and a color for the token. Role names did not change. See ADR-0005.

### Fixed
- ADR-0002 said that a missing color token renders with a fallback color. Mermaid refuses the unresolved pattern, and the diagram does not draw.
- `SEMANTIC-CLASSES.md` and `ECOSYSTEM.md` said that `bpmn-beta` applies role classes to nodes. It uses keywords instead and refuses role classes.

---

## [0.3.0] - 2026-12-28

### Added
- Version 2.0 of `docs/maturation-and-inversion.md`, about twice as long as 1.0. It adds the research project the method came from, what memory and the dated records each say about when it began, the research on the eye, the brain, and neutron stars, what real protein folding teaches, a fourth reason to invert, a third worked example, a prompt that checks a round trip, what the method means for writers, process owners, and people using AI, and five tests that could count against it.
- The family map in `ECOSYSTEM.md`: one map with both families, writing and plot management beside diagramming and process capture, and a note on how ReFolDec grew out of *Biases as Constants*. Other repositories link to it.

### Changed
- README, `ARCHITECTURE.md`, and `docs/okhp3-visual-language-stack.md` point to that map and no longer draw their own.
- BPMN for Mermaid is described as a project of its own. The old wording called it "not an independent product". No contract changed.

---

## [0.2.0] - 2026-12-27

### Added
- `docs/maturation-and-inversion.md`, the framework paper: where the idea came from, the particle model, the steps for maturing and inverting one level, two worked examples, two prompts, and related work.
- `LICENSE` (Creative Commons Attribution 4.0) for the framework and its documents, `LICENSE-CODE` (MIT) for scripts and tests, and `CITATION.cff`.
- Consistent LF checkout policy, portable generated-evidence paths, Windows-compatible skill test imports, and a Windows CI lane for the full validation gate.
- Source-backed technology audit separating installed runtimes, declared versions, formats, optional host tools and unused application frameworks.
- Exact Node LTS/Python stable pins, a weekly tested update-PR workflow, and dependency-free freshness regression tests.
- CI validation on both exact target versions and the configured Replit runtime lines, using the full post-merge checks.
- Controlled synthetic four-form fold/unfold proof package with manual invariant comparison.
- Consolidated controlled-readiness decision separating specification evidence from runtime, organ, and skill outcome claims.

### Changed
- The repository is no longer all rights reserved. The README's License section says what each license covers and what stays outside it.
- Contributions come in under the license of the part they change.
- README introduces ReFolDec as the line through all of the OKHP³ projects, traces it to the concept and prose engines (cME/cIE, pME/pIE) behind xME/xIE, names Telling Forward as its sibling, and separates what the repository holds today from where it is headed. No contract changed.

### Evidence baseline — 2026-08-22
- Added a claim ledger, fold conformance matrix, neutral fixture, and fixture-level four-form proof.
- Recorded controlled public readiness as approved with limits; runtime, organ conformance, and live skill uplift remain deferred.

### Evidence review — 2026-08-31
- Reconciled the current 40-package skill-library inventory with the controlled public-readiness decision.
- Kept task-quality, portability, whole-tree publication safety, external organ conformance, and runtime evidence explicitly not-run or deferred.

---

## [0.1.0] — 2026-06-13

### Added
- Repository created: `OKHP3/refoldec`
- `README.md` — full framework overview, stack, architecture summary, status tracker
- `ARCHITECTURE.md` — full design: planes, layers, mechanics, component roles, source-of-truth rules
- `CONTRIBUTING.md` — contribution guide and architecture principles
- `CHANGELOG.md` — this file
- `.github/ISSUE_TEMPLATE/` — issue templates for bug reports and feature requests

### Context
- Name locked: **ReFolDec** supersedes `Capture FoundRy` as the public framework name
- Notion hub page live under xMIE Operating System registry
- Repo slug confirmed: `refoldec` / `OKHP3/refoldec`
