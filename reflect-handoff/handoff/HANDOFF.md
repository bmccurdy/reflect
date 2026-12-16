# Reflect — Engineering Handoff

**Status:** DRAFT. Generated from a read of the prototype code. Items marked **[CONFIRM]** are open questions for the product owner (see `OPEN_QUESTIONS.md`). Do not guess on those.

Reflect is a FirstWatch product for post-incident patient surveys in EMS. An agency defines surveys, ties each to a FirstWatch **trigger** (a watch from the FirstWatch catalog), and patients answer by SMS-linked web survey. Agency staff review scores on an Overview, work **follow-ups** (flagged answers that need a callback), see crew **scorecards**, and forward praise to **Blink**.

## 1. What the prototype is

- One file, `index.html` (~9,800 lines): CSS (lines 13–2767), then five `<script>` blocks. No build step, no framework, no network calls.
- UI is built by string-templating HTML (`render()` rewrites `#root.innerHTML` on every state change) with inline `onclick="fn()"` handlers calling globals.
- All data is **synthetic and hardcoded** at the top of the script (sections 1–2). Mutations happen in an in-memory `state` object and are lost on reload.
- The prototype clock is frozen: `NOW = 2026-01-31`. `surveyAt()` shifts seeded response timestamps relative to it. **Everything time-based must use real server time in production.**
- Design system lives in `vendor/firstwatch/` (tokens, Lato fonts, Lucide icon data, `fw-*` component CSS). The prototype's own CSS consumes tokens via `var(--…)` (about 630 uses); there are essentially no raw hex values outside the two language flags.

**The prototype is the spec.** Where this doc and the running prototype disagree, the prototype wins, and the discrepancy should be raised.

## 2. Remove before shipping (prototype-only)

| Item | Where | Notes |
|---|---|---|
| Password gate | **Already removed from `index.html`** (leftover `.gate*` / `body.is-locked` CSS near line 2495 is now dead) | It was a test-only client-side check. Authentication will be supplied by the host environment in some way not yet decided. Build the app so it receives the current user/agency from outside rather than owning a login screen. **[CONFIRM mechanism]** |
| Figma capture script | `<script src="https://mcp.figma.com/…capture.js">` in `<head>` | Remove. |
| Demo feedback widget | `demo-feedback.js` + `<script data-key=…>` at end of body | Third-party feedback tool with a key. Remove. |
| `stale-banner` demo | `staleBanner()`, `state.hideStale=true` | Hidden by default. The pattern is wanted (see §7) but must be driven by real connection state. |
| `demo-switch` in topbar | `shell()` | Just shows the agency name. Wire to the real tenant. |
| Mock data constants | `ALERTS`, `SURVEYS`, `QUESTIONS*`, `RESPONSES`, `PATIENT_BY_RESPONSE`, `SCORECARD_CREW`, `COMMENDATIONS`, `OVERVIEW_DEMOGRAPHICS` | Replace with API. Keep as test fixtures. |
| Likely dead code | `EQUITY`, `ZONES`, `TRIGGERS`, `TRIGGER_STATUS`, `INCLUSION_RULES`/`EXCLUSION_RULES` (used only in a trigger drawer), `SHOW_BENCHMARK_SECTION=false`, routes `#/triggers`, `#/settings` (redirect to Overview) | **[CONFIRM]** each is dead vs. planned. |

## 3. Routes and screens

Hash router today (`render()` at the bottom of the script). Map to real routes in the new stack.

| Route | View fn | What it is |
|---|---|---|
| `#/` | `viewOverview` | Landing. Survey switcher, period control, filters (scope, question tag), KPI cards, per-question distribution tables with deltas vs. prior period and targets, follow-up summary, participation by demographic. |
| `#/surveys` | `viewSurveysIndex` | Survey list. Row menu (rename, duplicate & edit, stop, start again, archive, restore, delete draft). Collapsible Archived section. |
| `#/surveys/:id` | `viewSurveys` → `bvBuilder` | Builder for a Draft; read-only view for non-drafts. Tabs: Setup (name, description, trigger, schedule, intro) and Questions (list, drag reorder, add from library or blank, edit dialog, preview, test SMS). |
| `#/surveys/:id/responses` | `viewSurveyResponses` | Response list with paging ("show older"), row select, bulk "Send to Blink", response drawer with prev/next. |
| `#/follow-ups` | `viewAlerts` | Follow-up queue grouped per response, filter open/resolved, survey filter, sortable headers. Case drawer: context, answers, callback, notes log, "Log" and "Log & close". `#/alerts` redirects here. |
| `#/scorecard` | `viewScorecard` | Crew scorecard: crew picker, hero metrics, survey metrics, ops metrics vs. system, protocol compliance. **Ops/protocol data is dummy and from a different source than surveys. [CONFIRM source]** |
| `#/blink` | `viewBlink` | Commendations feed; "Send to Blink feed". |
| `#/s/...` | redirects to `#/surveys` | Patient survey is **not routable in the prototype**. It exists only as the in-builder **Preview** modal (`surveyPreview`, `viewPatient`, `p*` functions). **The real patient-facing survey page is in scope and must be built** (public, tokenized link from the SMS, no staff login, English/Spanish, mobile-first). Its design is the Preview modal; its link/token/expiry/submission behavior is undefined. **[CONFIRM]** |

Global UI: top nav (collapses to a drawer under 1199px), theme toggle (light/dark, `html[data-theme]`), toast, Escape-key stack (see the keydown handler at the end of the script for the exact precedence of what closes first).

## 4. Domain model (inferred from the mock data)

```
Agency { id, name }
Trigger (catalog, read-only from FirstWatch) { id:string, name, type, patientSurvey?:boolean }
Survey { id, familyId, version, clonedFromId, name, description(≤180), status,
         triggerId|null, priorTriggerId|null, schedule, publishedAt, endsAt, stoppedAt,
         archivedAt, prevStatus, introTitle, introBody, counts: questions/responses/sent/rate, updated }
  status ∈ Draft | Live | Stopped | Completed | Archived
  schedule { mode: ongoing|duration|range, durationDays, startAt, endAt }
Question { id, text, type: choice|yesno|scale|text, required, locked(benchmark), lockNote,
           options[], followUps[]  // answer values that open a follow-up
         }
LibraryQuestion { id, category, text, type, options, benchmark }
Response { id, surveyId, at, answers{qid→value}, band(age), lang, zone, unit, crew, call, phone, patient, alert? }
Follow-up (derived, not stored as a row in the prototype): one per (response, question whose answer ∈ question.followUps)
  { status: elevated|resolved, log[{who,at,text}] ; grouped by response }
Crew / CrewMember, Commendation (Blink queue item)
```

## 5. Business rules (all verified in code; write tests for each)

**Survey lifecycle**
- Only **Draft** is editable. Live, Stopped, Completed, Archived are read-only (`isSurveyLocked`). To change a locked survey: **Duplicate & edit** → new Draft, same `familyId`, `version+1`, name `Base (vN)`, questions copied with new IDs, schedule/intro/description copied, zero responses.
- **Publish** (Draft→Live) is blocked, with a specific toast each time, if: no questions; no trigger (also opens the trigger picker); trigger already held by another survey; duration mode with days ≤ 0; range mode without end date or with end ≤ start. On success sets `publishedAt`, computes `endsAt` from the schedule.
- **Trigger exclusivity:** a trigger can be held by at most one survey at a time. `triggerOwner()` enforces it. Triggers with `patientSurvey:false` are not offered.
- **Stop** (Live→Stopped): releases the trigger (kept as `priorTriggerId` for display). Option "Stop & duplicate" creates a new Draft that claims the freed trigger.
- **Start again** (Stopped→Live): blocked if the prior trigger is now held by another survey, or if range mode and the end date has passed. Duration mode restarts a full window from today. Responses stay on the same version.
- **Auto-complete:** Live surveys whose `endsAt` ≤ now become Completed and release their trigger (`expireDueSurveys`, called on every render). **In production this must be a server-side job, not client-evaluated.**
- **Archive:** not allowed for Live. A Draft's trigger is released and remembered for restore. Toast offers Undo. **Restore:** back to previous status, except a previously Live survey returns as **Stopped**. A restored Draft re-claims its trigger only if still free.
- **Delete:** Drafts only (discard). Everything else is archived, responses are kept.
- Drafts need a trigger before questions can be added (`surveyQuestionsOpen`).
- Test SMS available when not Live, trigger set, and the draft has content (`canSendTestSms`).
- Benchmark questions are `locked` (wording shared across agencies, not editable/removable).

**Follow-ups**
- A follow-up exists per response × question where the answer ∈ `question.followUps`. It is **derived**, not user-created. Status default `elevated`; `resolved` after "Log & close".
- Follow-ups are **grouped by response**; closing a group resolves every item in it and writes one log entry. "Log" adds a note without closing. A note is required for both.
- Unread/open count badge on the nav = number of open **groups**, not items.
- Sorting: by received time or survey name (`sortFollowUpGroups`).

**Scoring (Overview / Scorecard)**
- Choice options score linearly 5→1 by position (`overviewOptionScore`): `5 − idx·4/(n−1)`. Yes=5, No=1.
- Metric kinds: `mean` (avg of option scores, shown "x.x / 5"), `top2` (% in first two options), `yes` (% Yes). Per-survey metric definitions are hardcoded in `OVERVIEW_METRICS` with a generic fallback. **[CONFIRM: should these be configurable per question?]**
- Targets: mean 4.0, top2 65%, yes 80%; below target → warn styling (`OVX_TARGETS`). **[CONFIRM: per-agency configurable?]**
- Demographic groups with fewer than **10** responses are suppressed (`OVERVIEW_MIN_GROUP`). Privacy rule; keep it and make it server-enforced.
- Age bands collapse into four groups; language is English vs. Spanish preferred (`OVERVIEW_BAND_GROUP`).
- Periods: preset rolling windows and custom range; prior-period deltas computed over an equal-length window.
- Negative-answer detection and "primary follow-up" selection use **regex on question text** (`/call you/`, `/barrier|unsafe/`, `/poor|unacceptable/`…). This is fragile; the real model should store polarity explicitly on the question/option. **[CONFIRM]**

**Patient survey (Preview)**
- Locales: English, Spanish (`P_LOCALES`, strings in `P_UI`). Intro screen with token substitution; question-by-question flow with progress, back, skip (optional questions), finish.

## 6. State → backend mapping (suggested)

| Prototype state | Becomes |
|---|---|
| `state.surveys`, `surveyQuestions`, `responses` | Server resources; survey writes validated server-side (all §5 rules). |
| `state.followUpStatus/Log`, `alerts[].log` | Follow-up resource with append-only notes (who, when, text). |
| `state.blinkSent`, `COMMENDATIONS` | Blink queue/integration. **[CONFIRM: Blink API]** |
| `state.overview*`, `queueFilter`, `followUpSort`, `libraryFilter`, `scorecardCrew` | URL query params or client UI state. |
| `state.open*`, `deleteSurvey`, `stopSurvey`, menus, `toast`, `navOpen` | Local UI state only. |
| `state.theme` | User preference (persist; default per OS). |

## 7. Design system contract (non-negotiable)

Source of truth is **`vendor/firstwatch/`** (Figma-derived tokens) and the First Watch design-system skill. In the new stack, **re-implement with the same tokens, do not re-theme.**

- **Tokens only.** No raw hex or Tailwind color primitives in product UI. Light/dark come from semantic tokens (`[data-theme="dark"]`); no per-component `dark:` hardcodes.
- **Lato** everywhere, Menlo for machine values, tabular figures for counts/timestamps/scores (body already sets `font-variant-numeric: tabular-nums`). No Inter. No synthesized weights.
- **4px spacing grid**; radii by class: controls 6px, containers 8px, badges full; borders carry depth; no gradients/glass/glow.
- **Lucide** icons only, inherit `currentColor`, 16px in controls / 20px standalone. Sentence case, no emoji.
- **Focus:** 2px `--ring` outline, 2px offset, never brand blue. **Disabled:** 50% opacity. Touch targets ≥ 44px. `prefers-reduced-motion` respected (prototype already branches on it: route transitions, row-resolve animation, drawers).
- **Status is never color-only:** color + icon + label. Critical = destructive token, used only for critical. Prototype status tokens (`--status-critical/elevated/resolved/normal/inactive`, defined at the top of the CSS) are *local extensions*; elevated/normal/inactive are not yet canonical in the design system. **[CONFIRM with design-system owners before porting]**
- Known deviations to resolve rather than copy: a few 13px font sizes (`font-size:13px`, e.g. lines ~893, ~1171) are off the type scale; the two flag SVGs contain hex colors (acceptable as brand flags, but note it).
- If the target stack is React + Tailwind + shadcn, use the FirstWatch kit's components (`vendor/firstwatch/readme.md` lists them) rather than hand-rolled markup. If not, port the `fw-*` CSS as-is.

## 8. Accessibility behaviors to preserve

Dialogs use `role="dialog" aria-modal` with labelled titles; nav drawer uses `inert` when closed; custom selects (trigger picker, period, scope, tag, crew, duration, language) are keyboard-operable (arrow keys, Enter, Escape) — see `*Key` functions; response drawer supports ←/→ to move between responses; Escape closes the topmost layer in a defined order; toasts use `role="status"`; alert banners `role="alert"/"status"`; counts have `aria-label`. Responsive breakpoints: nav collapses < 1200px; scorecard crew picker changes < 1081px.

## 9. Parity checklist (acceptance)

1. Record the prototype walk-through as the baseline: every route above, light + dark, desktop + ≤ 375px, every dialog/drawer, every empty state. The screenshot script was removed from the repo; capture these by hand or with your own tooling.
2. For each business rule in §5, a test that fails if the rule changes.
3. Visual diff of each screen vs. baseline at 1440, 1024, 768, 375 wide. Differences must be explained, not waved through.
4. Keyboard-only pass of every flow; screen-reader spot check of dialogs and custom selects.
5. Token audit: grep for hex/`rgb(`/raw palette names in product code = zero.
6. Copy audit: all user-facing strings match the prototype verbatim (toast messages are specified in §5 behaviors and in code).
