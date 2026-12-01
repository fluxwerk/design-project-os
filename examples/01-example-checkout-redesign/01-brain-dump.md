# Brain Dump — Checkout Redesign

_Unstructured capture of everything read/heard so far. No structure imposed — dump first, distill later in 02-structured-brief.md._

## Source: PRD one-pager (PM: Jordan)

- 23% drop-off between cart and completed payment, highest of any funnel step.
- Support tickets mention "didn't know where to enter promo code" repeatedly.
- No budget for native app changes this quarter — web only.

## Source: kickoff call with Jordan (PM) and Sam (eng lead)

- Eng flagged that address autocomplete would need a new third-party integration — cost/feasibility unknown, needs a spike.
- Sam pushed back on redesigning saved-payment-methods — says it's "not broken," wants data before touching it.
- Jordan wants guest checkout kept fast — worried about adding friction in the name of account creation.

## Source: screenshots

- Current flow: cart → shipping → payment → review → confirm (4 steps + review).
- Promo code field is currently inside an accordion on the payment step, collapsed by default — likely why support tickets mention it.

## Key documentation links

- Analytics dashboard (funnel drop-off): internal link, fictional
- Current design system checkout components: Figma library "Commerce Kit"

## Source: existing documentation (reviewed March 2026)

- Last redesign was 2 years ago; no decision log exists for why the current flow is 4 steps.

## Open questions (captured from calls/docs)

- Is the drop-off concentrated at a specific sub-step, or spread evenly? Need to ask analytics for a step-level breakdown, not just cart→payment aggregate.
- Does "guest checkout" conversion differ meaningfully from logged-in conversion? No data seen yet.

## Initial observations

- The promo code accordion is a strong, cheap first hypothesis — worth testing in isolation before touching the whole flow.
- Nobody has looked at whether the drop-off is a design problem or a trust problem (e.g. price transparency, hidden fees appearing late).

## Raw quotes worth remembering

- Sam (eng): "The payment step hasn't changed in two years and I don't think anyone remembers why it's built the way it is."
