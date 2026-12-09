# 90-day marked calendar experiment

A renderer comparison built from the pinned ukraine@war v1.0.3 review snapshot.

- Source release: https://github.com/abdymok/40/releases/tag/v1.0.3-review-2026-12-09
- Source asset: `fatality-reconciliation/derived-public-inclusion-v1.0.3-2026-12-09.json`
- Derived daily data: `data/calendar-92-days.json`
- OCHA-ready CSV: `data/calendar-92-days.csv`

## Accounting

The calendar maps the per-incident `derived_public_minimum.scope_adjusted_public_minimum_contribution` by `incident_date`. It does not map the operational accepted incident contribution.

The 46 unallocated arithmetic residual, 7 historical indeterminate component and 5 historical unreconciled component are shown separately. None is assigned to a calendar date.

The 92-day window includes every date from 1 October through 31 December 2026. A blank cell means no incident record in this register for that date. An outlined amber cell means an incident record exists but its corrected dated contribution is zero.

## Renderers

1. Vega-Lite — layered, faceted calendar.
2. D3 — custom SVG calendar.
3. Apache ECharts — native calendar coordinate system.

All three consume the same `data/calendar-92-days.json`. The CSV is prepared for a separate OCHA DataViz Tool comparison.

This is a derived visualization experiment, not a change to the source register or the existing Roll page.
