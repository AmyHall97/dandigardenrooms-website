# Project memory

## Product intent & audience

- Marketing site with a dark call-to-action band ("Ready to talk it through?" / "Know your budget…") used on multiple pages (at least `/` and `/price-guide`).
- Site includes garden-related content ("Know your budget before you plan your garden") — appears to be a gardening/landscaping service business.

## Brand personality & voice

- Warm, conversational tone ("Ready to talk it through?"); no further signals yet.

## Visual design & UX direction

- Dark green-tinted CTA band (`.cta-band`) containing a centred heading, lead paragraph, and button.
- Lead paragraph is intentionally width-constrained via `max-width`; centring achieved with `margin-inline: auto` (colour `#d3dbd6` on dark background).
- Same CTA band markup is shared across pages — favour consistent, shared component styling.

## Decisions, constraints & rationale

- Fix applied only to `styles.css` (duplicate rule `.cta-band .lead { margin-inline: auto; }` added after the existing `.cta-band .lead { color: #d3dbd6; }`); no HTML, copy, colour, link, or GHL embed changes were permitted or made.
- Constraints to carry forward: no new sections, links, or buttons; GHL (GoHighLevel) embeds must not be modified.
- Centred layout in the band is size-independent, so it holds on mobile and desktop.

## Open questions & assumptions

- Visual verification pending: user should confirm centring in live preview across mobile/desktop on both `/` and `/price-guide`.
- Duplication of the `.cta-band .lead` selector (colour rule + margin rule) could be consolidated later, but was left as-is per the "minimal edit" constraint.
- `/price-guide` page suggests a pricing/budget-estimate flow; relationship to GHL embeds not yet explored.