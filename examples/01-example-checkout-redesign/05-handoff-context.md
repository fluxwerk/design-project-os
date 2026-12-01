# Handoff Context — Checkout Redesign

## Design Intent

### What problem are we solving?

23% drop-off between cart and completed payment, partly attributable to a hidden promo code field. Fixing discoverability first as the lowest-risk, fastest-testable change.

### What's the core interaction?

Payment step: promo code field always visible (not collapsed), order summary adjacent rather than below. Guest and logged-in checkout remain two parallel, independently complete flows — no shared account-creation step.

### What's flexible vs. fixed?

- Fixed: promo code field must be open by default, not behind an accordion or link (Decision 1).
- Fixed: guest checkout has no account-creation prompt inserted into the flow (Decision 2).
- Flexible: exact visual treatment of the promo code field (styling, not placement/visibility) — design system team can adjust within Commerce Kit constraints.
- Flexible: whether address autocomplete ships in v1 depends on the eng feasibility spike — if infeasible, manual entry remains as-is, not a blocker to shipping the rest.

## Design File Links

- Figma — "Checkout Redesign v2," frames: Logged-in flow, Guest flow

## Handoff Status

Not yet handed off — targeting April 3, pending address-autocomplete feasibility answer and March 20 review checkpoint.

## Open Questions for Engineering

- Is address autocomplete feasible this quarter without a new vendor integration? (Blocking since March 10, no answer yet.)

## Known Technical Constraints

- Payment provider is scheduled for migration in Q3 (see `02-payment-provider-migration`) — avoid designing anything that assumes current provider's specific API behavior.

## Out of Scope for v1

- Saved-payment-method flow redesign (deferred, see Decision Log).
- Post-purchase account-creation prompt for guest users (deferred, see Decision Log).
- Native app checkout changes (separate project, no budget this quarter).
