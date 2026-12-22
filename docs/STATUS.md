# Status

Last updated 22 December 2026. What the tool does: [README](../README.md). Architecture, domain rules and build sequence: [PLAN](PLAN.md). Open questions and known gaps: [BACKLOG](BACKLOG.md).

## Current state
- **0.5.0 is released** (28 September 2026): on the
  [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=bero-labs.bootstrap-grid-editor)
  and as a GitHub Release with the standalone HTML. The repository is public.
- Sessions 1–3 of the plan are done: the shared core library, the parser on `@angular/compiler`,
  and the VS Code extension with CI/CD. `@if`/`@else`/`@else if` and `*ngIf` are toggleable regions.
- Since then: safer canvas editing, class conventions for new rows and columns, class edits that
  change only the affected class (§10.1), and the "Instrument" restyle.

## Next steps
1. Check the theme colours in a real VS Code with Light Modern, Dark Modern and one high-contrast
   theme (§13.1 in the backlog).
2. Session 4 (not started): show real translated labels, component tags and `formControlName`
   from the user's project. See [PLAN](PLAN.md).

## Open decisions
- Marked **[decide]** in the [backlog](BACKLOG.md).

## Gotchas
- `npm test` passing doesn't mean the types are right; run `npm run typecheck` too.
- If `packages/core/dist` is deleted by hand, `tsc -b` may claim it is up to date and build
  nothing (§3.6).
- The backlog was called `FOLLOW-UPS.md` until 22 December 2026. Code comments that say
  "FOLLOW-UPS §x" mean the same section of `BACKLOG.md`.
