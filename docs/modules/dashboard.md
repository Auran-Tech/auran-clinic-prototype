# Dashboard — Implementation Contract

## Goal
Permission-safe operational overview, not a shortcut around module authorization.

## Widgets
V1 may show today's patient/check-in count, active queue count/by status, visits today, completed vs pending documentation, follow-ups due/recommended and doctor workload. Each metric is clinic-scoped and computed using clinic-local business day converted to UTC.

## Permission behavior
Dashboard route requires an approved dashboard/read permission if catalog adds one; otherwise only show widgets whose underlying data permission the user has. Never expose patient/clinical counts/details to a user lacking the corresponding read permission. Super User sees all clinic widgets.

## API target
`GET /api/dashboard` returns a purpose-built DTO, not raw entities. Avoid N+1; aggregate in SQL. No mutation/quick action should bypass the destination module's permission.

The incremental implementation uses `GET /api/reporting/dashboard` with `period=Week|Month|Year` and optional `fromDate`/`toDate` (both required together, at most 365 days apart). It requires `Reports_View` and returns daily or monthly visit and completed-documentation series. The current service streams tenant-filtered visits in the selected window and groups them by clinic-local date in application memory; validate its query cost and clinic-scale load before treating the SQL aggregation target as complete.

## UI
Cards + small charts, clear loading/empty/error state, links only when target permission exists. Clinic branding applies but semantic chart labels remain accessible.

The dashboard follows the prototype's four circular cards, visit trend chart, live activity, queue distribution, doctor workload, attention list, and quick actions. The trend control offers the last 7 clinic-local days (daily points), last 30 clinic-local days (daily points), and last 12 clinic-local months (monthly points). Counts use real visits and the clinic timezone. The chart, activity entries, queue stages, and doctor workload rows open the relevant permitted destination. Live activity uses current queue entries and must not present them as completed historical events. Queue duration is the measured time since check-in; a Queue SLA percentage requires an approved target and must not be fabricated from prototype sample values. Historical prototype names, percentages, and trend indicators are visual examples only. Widget links follow the destination module's read permission.

Visit completion uses visits that started on the clinic-local current day as its denominator, and only completed visits from that same group as its numerator. Visits completed today from earlier days remain available as a separate reporting count and do not enter this percentage.

The application keeps the prototype's inset dashboard frame, compact header, four metric cards, and taller trend/activity row. The trend header shows the selected period's real visit total in place of the prototype's illustrative percentage. Known workflow status names are localized in the dashboard; custom names remain as configured by the clinic.

The clinic frontend now displays two date-controlled charts: visit volume and completed documentation by visit entry date. Both use the same clinic-local From/To range (up to 365 days), with daily buckets for shorter ranges and monthly buckets for longer ranges. Their links carry the applied date range and documentation status to the Visits page. Queue stage and doctor workload links carry stage/doctor filters to the Live Queue page.

The default chart period is the latest 30 clinic-local days. A Filters button in the page header opens a dialog with only From date and To date; both fields show the currently applied period when opened. Clear restores the 30-day default and closes the dialog. Keep the date controls out of a separate page section.

## Tests
Clinic-local day boundary, tenant isolation, permission-based omission, empty clinic, aggregate correctness and query efficiency.
