# RIFAD · رِفاد — MVP Prototype

**From your idea to your first customer · من فكرتك إلى أول زبون**

A bilingual (Arabic RTL / English LTR) single-file web app that guides children and teenagers (up to 18) in Al Dhannah City and the wider Al Dhafra region through turning their skills, hobbies, recipes, crafts and family traditions into small, safe business opportunities — a ten-rung ladder from idea to a shareable achievement card.

## Open it

Open `rifad.html` in any modern browser — no server, no build step, no internet needed. Fonts (Outfit, DM Mono, IBM Plex Sans Arabic) are embedded, so the brand typography works offline.

Everything the user types is saved only in that browser (localStorage). "Start over" erases it. Nothing is published, sent, or paid through RIFAD.

## The ten rungs

1. **Your idea** — project name, description, category, age group (under 10 / 10–12 / 13–15 / 16–18)
2. **Business plan** — six auto-drafted fields the child edits and confirms (draft → edited by you → confirmed)
3. **Costs & price** — batch, materials, packaging, fixed costs, chosen margin → suggested starting price, profit per unit, break-even point (formulas shown transparently)
4. **Guardian consent** — guardian details, consent + three acknowledgements, named adult co-host, printable consent summary with signature lines
5. **Safety & readiness** — 10-item food-safety checklist (food/drink projects), 5-item general checklist, allergen grid, printable product label with bold allergen warning
6. **Private practice** — at-home practice sale log; stays on the device, never shared
7. **Feedback & fixes** — three-tap feedback entries + improvement actions
8. **Permissions check** — six yes / not-applicable self-checks (venue rules, food paperwork, official permits, venue permission, price display, privacy plan)
9. **Event matching** — five real opportunities with verified/assumption badges + a 7-question self-check mapped to هوامير فريجنا's public profile (indicative, not official criteria)
10. **Completion & share card** — canvas achievement card (PNG download + print), unlocked only when rungs 1–9 are complete; carries first name, project, age group only

Plus an optional advertising-copy helper that fills three simple, honest templates from the confirmed plan (labelled as templates — not AI).

## Verified vs assumed (event information)

- **Verified from public sources** (cited inside the app): هوامير فريجنا (organiser Mona Al Mansouri with مؤسسة تحقيق أمنية; the التاجر الهامور children's market with ~43 young merchants; Emirates Palace Abu Dhabi; Season 2 "Generations Forum" 13–15 Nov 2026), تاجر الفريج الصغير (Ferjan Dubai + Dubai Municipality + Dubai DET, 35–62 children per edition), مهرجان الحصن (DCT Abu Dhabi, Qasr Al Hosn, vendor applications via official channels).
- **Marked as assumptions needing local validation**: a Al Dhannah edition of تاجر الفريج الصغير, and both **قرب** and **معرض المنفرد** (no public documentation found). The app says so explicitly on each card.
- The matching self-check is **indicative** — the organiser has published no eligibility list. Guardians remain responsible for all applications, fees and official permissions; RIFAD grants no approvals and promises no event places.

## Validation

Automated end-to-end tests (headless Chromium) cover the full journey: idea → plan → pricing math (suggested price, profit, break-even checked to the fils) → consent → safety → practice → feedback → permits → matching → card unlock; plus language switching, RTL layout, mobile/tablet/desktop overflow checks, localStorage persistence and reset. All checks pass with zero console errors.

## Honest "not in this version" list

Voice input, automatic translation, QR codes, WhatsApp booking, AI logo/packaging design, and in-app event registration are **future development opportunities** — intentionally not operational, and the app says so.

## For developers

Parts live in `scripts/app/` (CSS, HTML skeleton, i18n, engine, rungs, tools); `scripts/build_rifad.py` assembles the single file; `scripts/test_rifad.py` runs the E2E suite; `scripts/shoot_rifad.py` captures verification screenshots.
