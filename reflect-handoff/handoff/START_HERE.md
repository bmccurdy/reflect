# Reflect — Engineer Start Guide

Welcome. This is the manual for starting the handoff of **Reflect** from a clickable prototype to a production build. Read this file first; it takes about ten minutes and tells you what to do in order.

## 1. What you're building

Reflect is a FirstWatch product for post-incident patient surveys in EMS. An agency creates surveys, ties each to a FirstWatch **trigger**, and patients answer through a link sent by SMS. Staff then review scores on an Overview, work **follow-ups** (answers that need a callback), see crew **scorecards**, and forward praise to **Blink**.

The prototype is a single HTML file with mock data. You are rebuilding it as a real application:

| | |
|---|---|
| Frontend | **React + Tailwind + shadcn/ui** (TypeScript unless the product owner says otherwise) |
| Look and feel | **Identical** to the prototype, using the FirstWatch design system |
| Behavior | **Identical** to the prototype, with the business rules enforced on the server |
| Backend | **Unknown whether one exists.** Find out first (see §5) |
| Auth | Out of scope. The user is authenticated elsewhere, mechanism undecided. No login screen |
| Patient data | Names and phone numbers appear. No privacy rules defined yet, so treat as PHI |
| Patient survey page | **In scope.** Prototype only has it as a preview modal |

**The prototype is the spec.** If a document disagrees with what the prototype does, the prototype wins; tell the product owner about the discrepancy.

## 2. What's in the package

```
index.html                      The prototype (CSS + HTML + JS in one file, ~9,800 lines)
vendor/firstwatch/              FirstWatch design system: tokens, fonts, fw-* component CSS
handoff/
  START_HERE.md                 This file
  ENGINEER_PROMPT.md            Working instructions and rules (give to your coding agent too)
  HANDOFF.md                    Routes, data model, business rules, design contract, parity checklist
  OPEN_QUESTIONS.md             Decisions still owed by the product owner
logo.png, favicons              Brand assets
```

Not included on purpose: the feedback widget (`demo-feedback.js`, the page may log one 404 for it), the old password gate (already removed), and marketing material.

## 3. Day-one setup (15 minutes)

1. Unzip, then in that folder run:
   ```bash
   python3 -m http.server 8000
   ```
2. Open **http://localhost:8000/index.html**. Do not double-click the file: opened as `file://` the stylesheet won't load and the page looks unstyled.
3. Click through every screen: Overview, Surveys (open one Draft and one Live), Follow-ups (open a case), Scorecard, Blink. In the survey builder, use **Preview** to see the patient survey. Switch to dark mode (moon icon, top right). Resize the window to phone width.
4. Skim `index.html` using the section banners in the script (search for `=====`): 1 Mock data, 2 Icons, 3 Shell, 4 Overview, 5 Follow-ups, 6 Survey builder, 7 Score cards, 8 Patient survey, 9 Actions, 10 Router.

## 4. Reading order

1. `handoff/HANDOFF.md`: §3 routes, §4 data model, §5 business rules (the most important section), §7 design contract.
2. `handoff/OPEN_QUESTIONS.md`: know what is undecided before you plan.
3. `handoff/ENGINEER_PROMPT.md`: the rules of engagement. If you use a coding agent (Claude Code, Cursor, etc.), paste everything below the divider line into it as its starting prompt, and keep this folder available to it.
4. `vendor/firstwatch/readme.md` and `vendor/firstwatch/tokens/`: the design system.

## 5. Week-one plan

Do these in order. Don't write product code until step 4 is approved.

1. **Find out about the backend.** Ask the product owner who would know whether an API exists. If one exists, get docs and a sandbox. If none, you'll propose a contract in your plan.
2. **Get answers to the blocking questions** in `OPEN_QUESTIONS.md`, at minimum: #2 (backend), #3 (how the app learns the current user and agency), #5 (patient-data rules), #9 and #11 (SMS and patient link behavior), #12 (the legacy alerts concept).
3. **Scaffold and set up the design system in your stack**: Tailwind theme driven by the FirstWatch tokens (`vendor/firstwatch/tokens/`), Lato loaded from the supplied files, shadcn/ui components themed to match, `lucide-react` icons, light/dark via `[data-theme="dark"]`.
4. **Send the product owner a plan** (one to two pages): architecture, prototype-view → component mapping, API surface per resource (surveys, questions, responses, follow-ups, triggers, crew, Blink), data-access layer design, test strategy, and how you'll prove parity. Wait for approval.
5. **Build slice one: shell, navigation and theme**, then check parity (§7) before moving on.

## 6. Build order (after the plan is approved)

1. App shell, nav (collapses under 1200px), theme toggle, toasts, drawers/dialog primitives
2. Surveys list and lifecycle: publish, stop, start again, archive, restore, duplicate & edit, delete draft
3. Survey builder: setup (name, description, trigger, schedule, intro), questions (add, edit, drag to reorder, library, benchmark locking), preview, test SMS
4. Responses list and response drawer
5. Follow-ups: grouping, notes, "Log", "Log & close"
6. Overview: scoring, periods, filters, deltas, demographic suppression under 10
7. Scorecard
8. Blink
9. **Public patient survey page** (separate from the staff app: no staff login, tokenized link, English/Spanish, mobile first)

Each slice is done only when it passes §7.

## 7. How "done" is checked (every slice)

- [ ] Visual match at **1440, 1024, 768 and 375 px**, light and dark, against the running prototype
- [ ] Every user-facing string matches verbatim, including toasts and validation messages
- [ ] Every rule in HANDOFF §5 touched by the slice has a test that fails if the rule changes, and is enforced **server-side**
- [ ] Keyboard-only walkthrough works (custom selects, drawers, dialogs, Escape order, ←/→ in the response drawer)
- [ ] Token audit: zero hex values or raw Tailwind palette colors in product code; no Inter; spacing on the 4px grid
- [ ] Status is never color alone (color + icon + label); `prefers-reduced-motion` respected
- [ ] Patient names/phones never logged, never in URLs, never in client storage or analytics

## 8. Ground rules

- **Don't redesign.** If something looks wrong, ask. Don't silently change it.
- **Ask, don't assume.** Batch your questions, and for each state the default you'd choose so the product owner can answer yes/no. Anything marked **[CONFIRM]** in `HANDOFF.md` must be answered before you build it.
- **Keep `DECISIONS.md`** in your repo: every ambiguity, the decision, who made it, and when.
- **Isolate data access** behind a typed client layer so mock fixtures can back the UI until the real API exists. The prototype's mock data is a ready-made fixture set.
- **Replace, don't port, the prototype's scaffolding:** it re-renders by rewriting `innerHTML`, uses global functions and inline `onclick`, and evaluates expiry in the browser. None of that should carry over.

## 9. Things in the prototype that look odd (known, so you don't waste time)

- The prototype's clock is frozen at **Jan 31, 2026**; seeded dates shift relative to it. Use real server time.
- Some constants appear unused (`EQUITY`, `ZONES`, `TRIGGERS`, the trigger-drawer rules, `SHOW_BENCHMARK_SECTION`, routes `#/triggers`, `#/settings`). They are listed for confirmation; don't port them until the product owner says to.
- Scorecard operations and protocol numbers and Overview demographic shares are dummy data.
- Negative-answer detection uses regexes on question text. The real model should store this explicitly (open question #13).
- Local status tokens (`--status-critical/elevated/resolved/normal/inactive`) are not yet official design-system tokens.
- Two spots use 13px text, which is off the type scale (open question #20).
- The design-system readme refers to icon files not in this package. Use `lucide-react`.

## 10. Glossary

| Term | Meaning |
|---|---|
| Trigger | A FirstWatch watch (e.g. "All Incidents") that causes a survey to be sent. One live survey per trigger. |
| Survey states | Draft (editable) → Live → Stopped / Completed → Archived. Only Draft is editable. |
| Family / version | "Duplicate & edit" creates a new Draft in the same family with version + 1. |
| Follow-up | An answer flagged on a question that needs staff to call the patient. Grouped per response. |
| Benchmark question | Locked question with wording shared across agencies. |
| Blink | FirstWatch feed where commendations are sent. |
| Band | Patient age group on a response. |
| ePCR | The electronic patient care record that supplies patient and crew data. |

## 11. Who to ask

Product owner: **Debbie Gilligan**
Design-system questions: **Brian McCurdy**
