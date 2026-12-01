# Exploration Log — Checkout Redesign

_Append a new `## Session: {{Date}} ({{context}})` entry per work session. Never rewrite past sessions — this is a chronological record._

## Session: March 8, 2026 (first exploration pass)

### Key design decisions made

- Going with Direction B first (fix discoverability, keep 4 steps) as the fastest testable change — Direction A is a bigger bet and can follow if B doesn't move the number enough. Not yet logged in 04 — still provisional.

### Interaction flows (text wireframes)

- Happy path, logged-in user: Cart → Shipping (pre-filled from saved address, editable) → Payment (promo code field open by default, order summary beside it, not below) → Confirm.

### Open questions (still to resolve)

- Should the promo code field show a visible "Have a code?" link if empty, or always show an open input? Leaning toward always-open input based on the support ticket pattern, but want to sanity check with 2-3 users first.

### Next steps

- Map guest checkout path separately — don't assume it mirrors the logged-in path.
- Ask Jordan for the growth team's take on guest/account convergence (open question from 02).

## Session: March 12, 2026 (saved payment method flow + guest path)

### Key design decisions made

- Guest checkout stays fully parallel for v1 — Jordan confirmed growth team doesn't want convergence work in scope this quarter. This resolves the open question from the brief and from the hub.
- Not touching saved-payment-method UI this round — Sam's pushback from kickoff stands until there's data suggesting it's part of the drop-off. Logging this as a deferred decision.

### Interaction flows (text wireframes)

- Guest path: Cart → Shipping (manual entry, no saved-address shortcut) → Payment (promo code field same as logged-in) → Confirm. No account-creation prompt inserted anywhere in the flow.

### Open questions (still to resolve)

- Still waiting on eng estimate for address autocomplete (blocker, flagged in hub since March 10).

### Next steps

- Write up Decision 1 (promo code field default-open) and Decision 2 (guest checkout stays parallel) in `04-design-decisions.md` — both are firm enough now to leave "exploration" status.
- Chase eng estimate before next review checkpoint (March 20).
