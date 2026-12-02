# Daw el-Leil (ضو الليل) — Optimized Lovable Prompts

A cleaned-up, re-sequenced version of the three prompts from the project log, rewritten so they run well **in Lovable** (incremental React/Tailwind/Supabase builder). The originals tried to do too much per prompt, in the wrong order, without acceptance criteria or brand grounding. This file fixes that.

> **How to use:** Paste **§0 (Context block)** once at the start of a session (or keep it pinned). Then run the numbered prompts **in order**, one at a time, letting each finish and verifying its "Done when" checklist before moving on. Heavy/risky features (payments, AI dubbing) are split into *UI-first* then *wire-up* prompts on purpose.

---

## Why the originals were re-worked

| Problem in the original prompts | Fix applied here |
|---|---|
| 8 features crammed into one prompt | Split into small, single-goal prompts Lovable can actually land |
| No ordering — AI dubbing / Stripe as early as approval workflow | Sequenced by dependency & risk; heaviest lifts last, UI-first |
| No acceptance criteria | Every prompt ends with a **"Done when"** checklist |
| Brand identity described elsewhere, not in the prompts | Brand tokens (palette, fonts, tagline) embedded in the context block |
| Localization treated as an afterthought "fix" | Bilingual `_ar`/`_en` data model + i18n baked in from the start |
| "Fix mock data" with no schema rule | Explicit data-model convention (paired language columns, approved-only) |
| Vague "add analytics" | Concrete KPI/chart/table lists with empty/loading states |

---

## §0 — Context block (paste once, keep pinned)

```
PRODUCT: Daw el-Leil (ضو الليل / "sparklers") — a premium streaming catalogue for
Syrian TV drama & film. Three roles: Viewers (browse, filter, watch, rate, subscribe
to studios, save profile & history), Studio owners (branded studio, add/edit titles &
episodes, view analytics), Admins (manage studios/users, moderate content, settings).

BRAND (apply everywhere, replace any generic streaming styling):
- Voice: warm, proud, celebratory, colloquial Levantine — speak to a gathering, not a "user".
- Tagline: "كل حكاية… ضوّ" ("every story… a spark").
- Palette (CSS variables):
  --layl #0B0E20 (night bg), --sham #241238 (twilight/gradients),
  --sparkler #F5B841 (signature gold accent, use sparingly like light),
  --spark-tip #FFE9A8 (glow/highlight), --yasmin #F7F2E7 (light text/paper),
  --brass #A9814E (hairlines/dividers), --halab #C05B3E (alerts/rare accent),
  --fostoq #8FA05E (success/secondary). Night is indigo-plum, NEVER flat black or red.
- Fonts: Aref Ruqaa (display/logo, large & rare), Reem Kufi (headings/labels),
  IBM Plex Sans Arabic (Arabic body/UI), Sora (Latin). Arabic always leads.
- Logo: an 8-point Damascene tile-star fused with a sparkler burst, gold on night.
- Poster treatment: night base + a single gold glow in a corner, Reem Kufi title (RTL).

GLOBAL TECH RULES (obey in every prompt):
- Arabic-first, fully bilingual. Default locale = ar (RTL); also en (LTR).
- NO hardcoded UI strings — every string lives in i18n resource files (ar/en).
- Bilingual CONTENT is stored as paired columns: title_ar/title_en, description_ar/
  description_en, synopsis_ar/synopsis_en, etc. Render with a helper that picks the
  active locale and FALLS BACK to the other language if the field is empty (never show
  a blank or a raw key).
- Only APPROVED titles from ACTIVE studios are visible to viewers.
- Show realistic bilingual seed data so every screen looks alive.
- Every screen must have: empty states, loading skeletons, and error/toast handling.
- Do one focused change per request; don't refactor unrelated code.
```

---

## Recommended build order

1. **P1 — Content approval workflow** (foundation for everything studios publish)
2. **P2 — Viewer sidebar shell** (navigation frame for viewer features)
3. **P3 — Language switcher + RTL plumbing** (do early so later UI is built bilingual)
4. **P4 — Viewer preferences onboarding (KYC)**
5. **P5 — Studio self-registration (UI-first)** → **P6 — Stripe activation (wire-up)**
6. **P7 — Multi-language subtitles**
7. **P8 — Analytics dashboards** (studio + admin) *(this is old "Prompt #2")*
8. **P9 — AI dubbing (UI + status only)** → later phase: real provider
9. **P10 — Arabic/RTL completeness & typography pass** *(this is old "Prompt #3", run last as an audit)*

> AI-written reports / AI sentiment / AI forecasts stay as **"Coming Soon"** stubs until the core product is solid.

---

## OLD PROMPT #1 → split into P1–P7, P9

### P1 — Content approval workflow

```
Add a moderation/approval workflow for studio titles.

Behavior:
- When a studio creates or edits a title, it saves with status = "pending".
- Add an Admin "Moderation queue" showing all pending titles (poster, title (ar+en),
  studio, submitted date) with Approve and Reject actions. Reject requires an optional note.
- Approve → status "approved" + set published_at; Reject → status "rejected" + store the note.
- Viewers only ever see approved titles from active studios.
- On the studio dashboard, show a status badge on each title (pending / approved / rejected)
  and, for rejected titles, display the moderation note and allow resubmission.

Data: titles need status ('pending'|'approved'|'rejected'), moderation_note, published_at.

Done when:
- A newly created title does NOT appear in the viewer catalogue until an admin approves it.
- Reject-with-note shows the note to the studio and lets them resubmit (back to pending).
- Studio dashboard badges reflect status live.
```

### P2 — Viewer sidebar shell

```
Add a collapsible, responsive left sidebar for the viewer area (mirrors to the RIGHT
in Arabic/RTL). Items: Home, Browse, My List, History, Subscriptions, Profile, Settings.

- Collapses to icons on desktop toggle and to a drawer on mobile.
- Active route highlighted with the sparkler-gold accent.
- Persist collapsed/expanded state.
- Use Reem Kufi for item labels; icons flip horizontally in RTL.

Done when: every viewer route is reachable from the sidebar, it mirrors correctly in RTL,
and the collapsed/mobile states work without overflow.
```

### P3 — Language switcher + RTL plumbing

```
Add a header language toggle (العربية / English) and full i18n plumbing.

- Set <html dir> and lang from the active locale (ar → rtl, en → ltr) reactively.
- Move ALL currently-hardcoded UI strings into ar/en resource files.
- Persist the choice in localStorage AND the user profile; auto-detect browser language
  on first visit; default to Arabic.
- Add a localize(field) content helper: picks _ar/_en for the active locale, falls back
  to the other language, logs a warning on a missing string instead of showing a key.
- Mirror layout for RTL: nav side, padding/margins (use logical properties), icon/arrow flips.

Done when: toggling flips direction and translates every visible string on the current
screens with no English left in Arabic mode, and the choice survives a reload.
```

### P4 — Viewer preferences onboarding (KYC)

```
Add a short preferences onboarding shown right after a viewer signs up (skippable, and
re-openable from Settings).

- Steps: favorite genres (multi-select), preferred content language, favorite studios/actors
  (optional), content type (series / films / both).
- Save to the user profile; use these to order the Home rows (preferred genres first).
- Fully bilingual, RTL-correct, with progress indicator and a "Skip for now" option.

Done when: preferences persist to the profile and visibly reorder the Home page rows.
```

### P5 — Studio self-registration (UI-first, no payment yet)

```
Add a "Become a studio" onboarding flow (UI + data only; payment comes next).

- Multi-step form: studio name (ar+en), branding (logo, banner, primary color from the
  brand palette), contact, description (ar+en). Must check Terms & Conditions and Privacy Policy.
- On submit, create the studio as status = "inactive" and route to a "Complete payment to
  activate" screen (placeholder button for now).
- Add a slug, uniqueness check, and preview of the studio page.

Done when: the flow validates all fields bilingually, creates an inactive studio, and lands
on the activation placeholder. Inactive studios and their titles are NOT publicly visible.
```

### P6 — Stripe activation (wire-up)

```
Wire the studio-activation payment using Stripe.

- Connect Stripe (test mode). On the activation screen, start a Stripe Checkout session for
  the studio subscription/one-time activation fee.
- On successful payment (webhook), set the studio status = "active" so its approved titles
  can go live.
- Handle cancel/failure gracefully with a retry and a clear bilingual message.

Note: requires connecting Stripe API keys in project settings.

Done when: a test-card checkout flips the studio to active and unlocks publishing; a cancelled
payment leaves it inactive with a retry path.
```

### P7 — Multi-language subtitles

```
Add subtitle support to titles and the player.

- Studios upload subtitle files (.vtt/.srt) per language on each episode; store language code
  + label + file. Convert .srt to .vtt on upload if needed.
- The player shows a subtitle-track selector; "off" is an option; remember the viewer's choice.
- Bilingual labels, RTL-correct menu.

Done when: a studio can attach ≥2 subtitle languages to an episode and a viewer can switch
between them (and off) during playback.
```

### P9 — AI dubbing (UI + status only; real provider later)

```
Add AI dubbing UI WITHOUT wiring a real provider yet (build the surface; API comes in a
later phase).

- On an episode, studios can request a dubbed audio track per language. Show a job with
  status: queued / processing / ready / failed (mock the transitions for now).
- Player gets an audio-track selector (original + any ready dubs); remember the choice.
- Clearly label AI-generated tracks.

Done when: the full dubbing UX (request → status → selectable track) works against mocked
jobs, so a real provider (e.g. ElevenLabs) can be dropped in later without UI changes.
```

---

## OLD PROMPT #2 → P8 — Analytics dashboards (studio + admin)

```
Upgrade the studio and admin dashboards into rich, data-driven views. Studio dashboard is
scoped to that studio's own data; admin sees platform-wide. Use realistic mock data so all
charts render, plus empty states, loading skeletons, and tooltips.

Layout: a KPI summary row + tabbed sections (Overview, Content Performance, Audience, Revenue,
AI Insights). Add a period selector (7d / 30d / 90d / all-time).

KPI cards (each with sparkline + % change vs previous period):
total views, watch time, average rating, subscribers (+growth delta), active/pending titles, revenue.

Charts (Recharts): views over time; watch time by title (show TOP and BOTTOM performers — hide
nothing); ratings-distribution histogram; subscriber growth; genre-performance donut; audience
retention curve; traffic by device & language; day×hour peak-time heatmap; completion-rate gauge.

Tables (search, sort, pagination, CSV export): titles table (status, views, watch time, rating,
completion, actions); top reviews; admin studios table; admin moderation queue.

AI Insights tab — all as "Coming Soon" with blurred previews + a badge: AI Performance Report,
AI Trend Forecast, AI Content Recommendations, AI Sentiment Analysis, AI Anomaly Alerts.

Brand: apply the Daw el-Leil palette to all charts (gold as the highlight series on the indigo
night background), Reem Kufi headings, fully bilingual + RTL.

Done when: both dashboards render every chart/table with mock data, the period selector and CSV
export work, low-performers are visible (nothing hidden), and the AI tab shows labelled
"Coming Soon" stubs.
```

---

## OLD PROMPT #3 → P10 — Arabic/RTL completeness & typography audit (run LAST)

```
Do a full Arabic/RTL completeness and typography pass across the WHOLE app (this is an audit
+ fix, run after the features exist).

Translations:
- Audit every screen; move any remaining hardcoded strings into ar/en resource files.
- Translate everything: buttons, labels, menus, forms, placeholders, tooltips, empty states,
  errors/toasts, page titles, validation messages, notifications, status badges, dropdowns.
- No English visible when Arabic is active. Missing-translation fallback logs the gap instead
  of showing a key or English.

Content / seed data:
- Provide Arabic versions of all seed content; ensure every localized field has _ar and _en;
  render via the localize() helper with graceful fallback.

Arabic typography:
- Load a quality Arabic web font (IBM Plex Sans Arabic for body; Reem Kufi for headings; Aref
  Ruqaa for display). Tune size, line-height, letter-spacing for Arabic; handle numerals and
  mixed Arabic/Latin text; fix any truncation/overflow.

RTL layout:
- Mirror sidebar/nav, flip icons/arrows, right-align text, mirror padding/margins (logical
  properties), set dir/lang on the root.

Extras:
- Localize numbers, dates, and currency per locale.

Done when: switching to Arabic shows a fully translated, correctly mirrored, typographically
clean app on every screen, with zero English strings, zero raw keys, and no overflow/truncation.
```

---

## Reusable "Definition of Done" checklist (apply to every prompt)

- [ ] Arabic (RTL) and English (LTR) both correct; no hardcoded strings; no raw keys.
- [ ] Bilingual content uses paired `_ar`/`_en` columns with fallback.
- [ ] Approved-only / active-studio visibility respected where relevant.
- [ ] Empty state, loading skeleton, and error/toast handling present.
- [ ] Brand palette + fonts applied (gold used sparingly on indigo night).
- [ ] Realistic bilingual seed data so the screen looks alive.
- [ ] No unrelated refactors; change stays scoped to the prompt.

---

## Notes / flags carried over from the original session

- **Stripe** requires connecting API keys in project settings before P6 works.
- **AI dubbing** is the heaviest lift — build P9's UI against mocked jobs first, wire a real
  provider (e.g. ElevenLabs) in a later phase.
- All **AI report/insight** features stay "Coming Soon" until the core catalogue, roles, and
  dashboards are solid.
- Keep the logo as a standalone SVG export for app stores / a designer, and check trademark +
  domain + app-store availability for **Daw el-Leil / ضو الليل**.
```
