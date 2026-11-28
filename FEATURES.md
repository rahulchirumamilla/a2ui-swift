
# Required features — Kriya card program (owner request 2026-11-28)

Fork-only backlog. **Never upstream to the original a2ui-swift repo** — these
serve the Kriya voice assistant's card polish program (consumer:
`rahulchirumamilla/poc0-audio-echo`, styling entry point `App/KriyaStyle.swift`).
Doctrine for everything below: the model may only choose a component + variant;
every color, size and shape is host-side — styling can never carry a data claim.

## 1. Icon chips (glyph in tinted rounded container) — FEATURE parity gap
Basic-catalog `Icon` renders a bare glyph: no background, padding, or tint.
Needed: 28–32 pt glyph in a ~44 pt tinted rounded-square (accent-tint bg,
accent glyph) for card headers and inline alert rows (reference: ChatGPT
weather cards, 2026-11-28).
Proposal: `A2UIStyle.iconChipStyles: [String: ChipStyle]` keyed by an optional
`chip` prop on `Icon` (fallback: the `iconOverrides` semantic name). ChipStyle:
background, cornerRadius, size, padding, glyph pointSize, tint.

## 2. Nested per-field row lists (hourly grid / 10-day list)
Reference cards embed an hourly forecast grid (equal columns: time | condition
icon | temp | precip %) and a day list (day | icon | hi/lo) in one card.
Blocking pieces:
- Row data dicts with more fields than the flat `{time,name,sub}` pill shape,
  every field individually span-verified by the consumer (its
  `ReadoutLedger.collectSurfaceRows` already polices nested `days[]` for
  calendars — same machinery must extend to richer rows).
- Per-cell condition icons require a deterministic page-table parser on the
  consumer side; icon bytes must never come from the model.
- Possibly an equal-width `distribute: fill` mode for `Row`
  (`justify: spaceBetween` covers the first cut).
Cost acknowledged: 6–10 rows × 3–4 verbatim fields per card increases guard
retry surface and latency; ship behind a clause variant.

## 3. Chart component (line/area) with guard-verifiable data arrays
No chart primitive exists in the basic catalog; the reference card plots an
hourly temperature polyline with point value labels and sparse axis ticks.
Needs: a host `Chart` component (SwiftUI Charts under the hood), data bound as
raw number arrays from `updateDataModel` (the consumer's anti-fabrication law
must be able to check every plotted number against the source page — a
pre-rendered image is unverifiable), and stroke/fill/grid styling via
`A2UIStyle`.

## Shipped in the meantime (no fork change needed — recorded for symmetry)
Per-condition weather glyphs, host-authoritative icon injection, warns shape
repair, currency decoration, lossless pill splitting, and hero headers all live
consumer-side via existing style/component surface (see poc0 repo, guard
`decorateFenceIcon`/`splitPill`).
