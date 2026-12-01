# Structured Brief — Checkout Redesign

## Problem Statement

### Who is affected?

All web checkout users; guest checkout users disproportionately (hypothesis, unconfirmed).

### What's the pain?

23% drop-off between cart and completed payment — highest of any funnel step. Support tickets suggest at least part of this is discoverability (promo code field hidden in a collapsed accordion), not just friction or trust.

### Why does it matter?

Checkout is the highest-leverage, lowest-traffic-cost place to improve conversion — these are users who already decided to buy.

## User Scenarios

### Primary use case

Logged-in user with a saved payment method completes checkout in under 90 seconds.

### Secondary use cases

- Guest checkout user completes checkout without creating an account.
- User applies a promo code mid-checkout.

### Edge cases to watch

- User whose saved address needs editing mid-flow (don't force a full restart).
- User on a slow connection where address autocomplete (if added) might fail or lag — needs a graceful fallback to manual entry.

## Constraints

### Technical constraints

- Address autocomplete feasibility unconfirmed — eng spike needed before committing to it as a v1 feature.
- Web only this quarter; no native app changes.

### Business constraints

- No budget for a new third-party address-autocomplete vendor unless the spike shows clear ROI.

### Design constraints

- Must use existing "Commerce Kit" component library; no new input components without design-system review.

## Success Criteria

### Must have (v1)

- Promo code field visible without an extra click.
- Guest checkout remains at least as fast as today's flow (no added steps).

### Should have (v1 or fast-follow)

- Address autocomplete, pending eng feasibility spike.

### Could have (v2)

- Saved-payment-method flow redesign (explicitly deferred — see Decisions Deferred in 04-design-decisions.md).

## Design Directions to Explore

### Direction A: Collapse review + payment into one step

Reduce 4 steps to 3 by merging the review step into payment, surfacing promo code and order summary together.

### Direction B: Keep 4 steps, fix discoverability only

Minimal-risk option: same step structure, promo code field un-collapsed and moved above the fold.

## Open Questions for Stakeholders

- Does guest checkout stay as a fully parallel path, or converge with account creation later in the flow? (Jordan to confirm with growth team.)

## Related Links

- Analytics funnel dashboard (fictional link)
- `02-payment-provider-migration` project hub (dependency: payment provider swap scheduled for Q3, don't design around current provider's API-specific constraints)
