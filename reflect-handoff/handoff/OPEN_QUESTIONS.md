# Open questions for the product owner

Answer inline under each item. The engineer should not start the affected slice until its questions are answered.

## Stack and delivery
1. ~~Target frontend stack~~ **Answered: React + Tailwind + shadcn/ui.** Still open: TypeScript vs. plain JS, and the routing/data-fetching library (e.g. Next.js, Vite + React Router, TanStack Query).
2. Backend/API: **Currently unknown whether one exists.** Needs an owner to find out. If none, who owns designing the contract, and REST or GraphQL?
3. Auth: **Answered: out of scope, the test password gate is removed; the user is authenticated some other way (undecided).** Still open: what mechanism hands the app the current user and agency, multi-agency per user, and roles (viewer, editor, follow-up handler)? The prototype has a single user ("You" in notes, "K. Doyle" in seed data).
4. Who is the design reviewer for parity sign-off, and who answers engineer questions day to day?

## Data and compliance
5. PHI (**no rules defined yet; the engineer is told to treat it as PHI by default**): real patient names and phone numbers will appear in follow-ups and responses. HIPAA/BAA requirements, audit logging, retention, who may see names vs. initials?
6. Where does patient demographic data (age band, language, zone) come from: ePCR feed? The Overview demographic shares are dummy until that feed exists.
7. Crew scorecard ops and protocol metrics (chute time, transfer of care, offload, protocol compliance) are dummy. Source system and refresh cadence?

## Integrations
8. Trigger catalog: read from FirstWatch live? Is "one survey per trigger at a time" a real FirstWatch constraint or a prototype simplification?
9. SMS: provider, sender number, consent/opt-out handling, quiet hours, what "Send test SMS" really does, and how the patient link is issued/expired.
10. Blink: does an API exist for "Send to Blink feed"? What is sent?
11. Patient-facing survey: **Answered: in scope.** Still open: how the SMS link/token is issued and expires, whether the page is hosted on a separate public domain, behavior after submit/expired/already-answered, and languages beyond English/Spanish.

## Behavior to confirm
12. Follow-ups are currently derived from `question.followUps` answers; the older hand-made "alerts" data (`ALERTS`, critical/elevated) is still seeded. Is the legacy alert concept gone? Should "critical" vs. "elevated" exist in production, and what decides it?
13. Negative-answer detection uses regexes on question text. Replace with explicit polarity per question/option? (Recommended.)
14. Overview metric definitions (`OVERVIEW_METRICS`) and targets (mean 4.0 / top-2 65% / yes 80%): configurable per agency/survey, or fixed?
15. Minimum group size of 10 for demographic reporting: confirmed as policy?
16. Timestamps and time zones: agency time zone or viewer's?
17. Dead/hidden code: confirm which to drop — `EQUITY`, `ZONES`, `TRIGGERS` encounter feed and trigger drawer rules (inclusion/exclusion), `SHOW_BENCHMARK_SECTION`, `#/triggers`, `#/settings`.
18. Benchmark questions: who owns the shared wording across agencies, and is "locked" enforced centrally?

## Design system
19. Elevated / normal / inactive status tokens are prototype-local, not yet in the FirstWatch spec. Will the design-system team canonize them, or ship as-is?
20. Two 13px font sizes in the prototype are off the type scale. Fix to 12 or 14, or keep for parity?
21. Is a Figma file of the final screens available to use alongside the prototype? (If so, share the link; the prototype is still the behavioral source of truth.)

## Non-functional
22. Browsers/devices to support; any requirement for command-center wall displays, offline/stale-data behavior, real-time updates (websocket/polling) for the follow-up count and Overview?
23. Analytics/telemetry expectations (the prototype has none besides the demo feedback widget).
