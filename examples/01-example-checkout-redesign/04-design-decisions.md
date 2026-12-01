# Design Decisions — Checkout Redesign

_Canonical decision log, extracted from 03-exploration-log.md as decisions firm up. Each decision is numbered and permanent — don't renumber or delete past entries, mark superseded ones instead._

## Decision Log

### Decision 1: Promo code field is open by default, not inside a collapsed accordion

Support tickets consistently show users not finding the promo code field under the current collapsed accordion. Alternative considered: a visible "Have a code?" link that expands the field — rejected because it still hides the field behind an interaction, which is the exact pattern generating the support tickets. Decided: always show the field open, positioned above the fold on the payment step.

### Decision 2: Guest checkout stays a fully parallel path for v1

Growth team (via Jordan) confirmed no appetite this quarter for merging guest checkout into account creation. Alternative considered: prompting account creation after a successful guest purchase — explicitly out of scope for this round, not rejected on merits, just deferred (see Decisions Deferred).

## Decisions Deferred

- Post-purchase account-creation prompt for guest checkout — deferred by growth team to a later quarter, not a design rejection.
- Saved-payment-method flow redesign — deferred per eng lead's request for usage data before redesigning something not confirmed broken.

## Assumptions Made

- Assuming the step-level drop-off breakdown (requested from analytics, not yet received as of March 12) will confirm payment step as the single largest contributor — if it instead points to shipping, Decision 1's priority should be revisited.

## Design Review Checkpoints

### Pre-handoff to engineering

Scheduled March 20. Must have: resolved address-autocomplete feasibility, both flows (guest + logged-in) fully mapped in Figma.

### Pre-launch

Not yet scheduled — depends on handoff date landing April 3 as targeted.
