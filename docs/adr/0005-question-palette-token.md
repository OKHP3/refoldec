# ADR-0005: A palette token of its own for `question`

## Status

Accepted

## Date

2026-12-31

## Context

The registry gave the architecture role `question` the palette token `alert`, with the same fill, border, and text as the
two `alert` roles. A theme that follows the registry then draws an open question exactly like a failure.

The prompt kit that the roles came from kept its warning color for risk alone. A reader should be able to trust that the
alert color means something went wrong.

Options considered:

1. **Leave it.** The diamond shape still separates a question from an alert, but color is what a reader sees first.
2. **Reuse `neutral` or `accent-alt`.** No new token, but a question then looks like an ordinary step or like an AI part.
3. **Add a token named `question`.** One more color for a theme to choose, and the only option that keeps both meanings.

## Decision

Add `question` to the allowed palette tokens and use it for the `question` role. Only the two `alert` roles use `alert`.

This changes a role's palette token and class pattern, so the registry version goes from 1.0.0 to 2.0.0 under the rules in
`SEMANTIC-CLASSES.md`. No role is added, removed, or renamed.

## Consequences

### Positive

- `alert` means a warning, an error, or an escalation, and nothing else.
- A test fails if another role takes the `alert` token.

### Negative

- Every project that copies the registry needs the new copy.
- A theme that binds colors by token needs one for `question`. Mermaid Theme Builder binds colors by role name and
  already gives `question` a look of its own, so its colors do not change.

## References

- `semantic-class-registry/SEMANTIC-CLASSES.md`: tokens, patterns, and version rules.
- `docs/adr/0002-semantic-class-registry-design.md`: the registry design.
