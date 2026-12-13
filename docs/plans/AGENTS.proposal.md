# Proposed additions to the root AGENTS.md

For designer review, 14 December 2026. Retain sections 1–4 of the [existing root file](../../AGENTS.md) in full. The text below would follow them. This proposal has no effect on active instructions.

## 5. Decision handling

- The human designer has final authority. Read the handover, decision register, v1.1 addendum and relevant asset catalog entries before changing their subject. Identify applicable H, G, A and D-AB references in your plan.
- Apply later explicit designer corrections within their scope. Written locks take precedence over illustrations. Surface unresolved conflicts before encoding a rule. Continue independent work where possible.
- Preserve CONFIRMED and LOCKED decisions. Use a BASELINE as a reversible starting point. Give an EXPERIMENT a comparison, pass criterion and fallback. Treat REFERENCE material as evidence only for its stated purpose. Offer options for OPEN questions. Leave DEFERRED work out of scope and follow the replacement for SUPERSEDED material.
- Keep fixture values separate from approved content. Never infer canonical lore, balance, a launch roster or a control scheme from an example or a screenshot.
- For each approved change, append a dated entry with ID, scope, rationale and superseded IDs to `docs/DECISIONS.md`. Update the affected design, art, catalog or technical notes in the same change. Record unapproved proposals and benchmark results separately.

## 6. Invariants for implementation

- Run the same simulation in the client, headless tests and sandboxes. Validate commands before mutation. Preserve reproducible command ordering, seeded RNG state, stable IDs, atomic spending and exclusive station access. Release locks on invalidation. Keep offline play independent of services.
- Keep collision authoritative on the material grid. Derive graphics and navigation separately. Invalidate affected routes across chunk seams and reject stale paths. A blocked unit must recover or report the obstruction.
- Use one fortress layout across travel, construction, cutaway and combat. Preserve IDs, damage, crew and resources through transitions. Distinguish station ownership from the sole physical Command Dock.
- Keep expedition equipment, permanent research and archived designs separate. Test migrations, interrupted writes, duplicate claims and replay after load. A design never grants inventory.
- Keep runtime exports separate from reference paintings and editable source. Record asset rights, source, scale, pivots and approval. Test actual gameplay zooms and both facings before expanding an asset family.

## 7. Evidence before handoff

- Inspect the worktree and preserve existing changes. Keep each task small, state its acceptance criteria and add a failing regression test before implementing behavior.
- Validate prospective dependencies in a focused trial. Record exact versions, compatibility, licensing, performance and fallback before requesting a production pin. Package availability alone is insufficient.
- For code changes, run `pnpm run typecheck`, `pnpm run test`, the headless dependency check and relevant replay, integration, sandbox or benchmark checks. Verify the expected packages and tests actually ran. Report missing scripts, empty suites and blocked checks explicitly.
- For simulation changes, compare repeat runs with the same seed, commands, build and tick rate. For rendering changes, compare the headless result and inspect supported zooms. For performance claims, include the workload, machine, versions, percentiles and failures.
- Report files changed, assumptions, commands, test counts, observed results and outstanding designer choices. Distinguish a proposal, an implemented feature and a verified result.
