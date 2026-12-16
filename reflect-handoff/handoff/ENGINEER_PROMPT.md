# Prompt for the engineer (or their coding agent)

Copy everything below the line.

---

You are taking over **Reflect**, a FirstWatch product for post-incident patient surveys in EMS. It exists today as a clickable HTML/CSS/JS prototype (`index.html`, no framework, mock data, in-memory state). Your job is to rebuild it on **React + Tailwind + shadcn/ui** (TypeScript unless the product owner says otherwise; Lucide icons; the FirstWatch token layer drives the Tailwind theme), wired to **a backend/API whose existence is not yet confirmed (see "Known constraints" below: find out first; if none exists, propose the contract)**, so that it **looks and behaves exactly like the prototype**.

## Read first, in this order
1. `handoff/HANDOFF.md` — routes, domain model, business rules, state→backend mapping, parity checklist.
2. `handoff/OPEN_QUESTIONS.md` — decisions still owed by the product owner. Anything marked **[CONFIRM]** in the handoff is unresolved.
3. `vendor/firstwatch/readme.md`, `vendor/firstwatch/tokens/*`, `vendor/firstwatch/components/*.css` — the First Watch design system as shipped with the prototype.
4. `index.html` — the prototype. It is the spec. Section banners in the script mark the areas (1 Mock data → 10 Router). Run it with `python3 -m http.server 8000` and open `localhost:8000` (no login required).

## Non-negotiable rules

**Fidelity**
- Same layout, spacing, copy, states, transitions, keyboard behavior and responsive behavior as the prototype. Do not "improve", simplify, or restyle. If you think something is wrong, say so and ask; don't silently change it.
- Every user-facing string, including every toast and validation message, must match the prototype verbatim.
- Every business rule in HANDOFF §5 must be enforced **on the server** and covered by a test. The prototype enforces them only in the browser.

**First Watch design system**
- Use **semantic tokens only**. No hex values, no raw Tailwind palette colors (`sky-500`, `red-400`), no raw brand-ramp references in product code. Light and dark themes both come from the same semantic names; no hardcoded `dark:` overrides.
- **Lato** for all UI text (Menlo only for code/machine values). Tabular figures for counts, scores, timestamps. No Inter. Don't synthesize font weights.
- **4px spacing grid.** Radii by component class: controls 6px, containers 8px, badges full. Depth from 1px borders; shadows are soft and secondary; no gradients, glass, or glow.
- **Lucide icons only** (use the `lucide-react` package; the readme's references to `assets/icons/icon-data.js` / `Icon.jsx` are not in this repo copy). Sentence case. No emoji.
- Focus ring: 2px, `ring` token, 2px offset. Disabled: same surface at 50% opacity. Touch targets ≥ 44px. Honor `prefers-reduced-motion`.
- **Status is never color-only** (color + icon + text label). Red/`destructive` only for critical or irreversible states.
- Prefer the FirstWatch/shadcn-pattern component set in `vendor/firstwatch/readme.md` over hand-rolled markup. If your stack can't consume it directly, port the `fw-*` CSS and tokens unchanged.
- The prototype defines local status tokens (`--status-critical/elevated/resolved/normal/inactive`). They are not yet canonical design-system tokens. Port them as-is behind a clearly named layer and flag them; do not invent new values.

**Remove prototype scaffolding** (HANDOFF §2): Figma capture script, `demo-feedback.js`, mock-data constants (keep as test fixtures), the frozen `NOW` clock, and client-side survey expiry (`expireDueSurveys` becomes a server job).

## How to work
1. **Before writing code**, post a short plan: target architecture, component mapping (prototype view → your component), API surface you propose for each domain resource, and how you'll verify parity. Wait for approval of the plan.
2. **Ask, don't assume.** If a rule, string, interaction, data field, or edge case isn't answerable from the prototype or the handoff docs, stop and ask the product owner. Batch questions; for each, state what you'd do by default so they can answer "yes" or correct you. Specifically ask about: anything marked **[CONFIRM]**; authentication, tenancy and roles; PHI handling (the prototype shows patient names and phone numbers; the data is synthetic but the real feed is not); the ePCR, FirstWatch trigger catalog, SMS and Blink integrations; any behavior you find that contradicts the handoff.
**Known constraints from the product owner (as of handoff)**
- **Backend/API: unknown whether one exists.** Do not assume. Find out first, and if none exists, propose the API contract as part of your plan. Isolate all data access behind a typed client/repository layer so the mock fixtures can back it until the real API is ready.
- **Authentication is out of scope for the app.** The prototype's password gate was test-only and has been removed. The user will be authenticated by some other mechanism (undecided). Don't build a login screen; expect to receive the user and agency from the host environment, and ask which mechanism it is before wiring anything.
- **Patient names and phone numbers: no privacy rules have been defined yet.** Treat them as PHI by default: no logging, no analytics payloads, no URL/query-string exposure, no client storage, mask-capable UI components, and a single place to apply role-based redaction later. Raise this with the product owner before shipping.
- **The patient-facing survey page is in scope.** The prototype only has it as a preview modal.

3. **Build in vertical slices**, in this order, each shippable and parity-checked before the next: app shell + nav + theme → Surveys list and lifecycle (publish/stop/start/archive/restore/duplicate) → Survey builder (setup, questions, library, preview, test SMS) → Responses → Follow-ups (grouping, notes, close) → Overview (scoring, periods, filters, demographics suppression) → Scorecard → Blink → real patient-facing survey page.
4. **Verify each slice** against HANDOFF §9: side-by-side screenshots with the prototype at 1440 / 1024 / 768 / 375 in light and dark, keyboard-only pass, token audit (zero hex/raw palette in product code), and tests for each business rule. Report discrepancies explicitly rather than closing them silently.
5. **Keep a running `DECISIONS.md`** of every ambiguity you resolved and who resolved it.

## Definition of done
A reviewer can open the prototype and the new app side by side, perform the same actions on any screen, and see the same result, in light and dark, on desktop and phone, by mouse and by keyboard, with real data behind it and the §5 rules enforced server-side. Any intentional difference is listed in `DECISIONS.md` and was approved by the product owner.
