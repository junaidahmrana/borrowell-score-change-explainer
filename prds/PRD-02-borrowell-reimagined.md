# PRD 02: Borrowell, reimagined. A new design system and a working concept app

| | |
|---|---|
| **Type** | Ground-up concept: design system plus a functional app with dummy data |
| **Author** | Junaid (Product Designer candidate) |
| **Status** | Draft v1, 21 Nov 2026 |
| **Evidence** | `research/borrowell-pain-point-audit.html` (review themes), `research/visual-audit/01-heuristic-audit.md` (H1–H9, IA), `research/visual-audit/02-visual-benchmark.md` (P1–P10, principles), `app-screens/` (current state) |
| **Case-study output** | Design system docs, a clickable working app, before/after comparisons, a usability test |

> This is an unofficial concept made for a job application. It is not affiliated with or endorsed by Borrowell. It uses its own design system, no Borrowell logo or brand assets, and only dummy data. Every published screen carries a "Concept" label.

## 1. Problem statement

Borrowell's app does a lot (a free score, a full report, Credit Builder, Rent Advantage, a marketplace for cards, loans, mortgages and insurance), but its structure and visual language hide that value.

- **The marketplace crowds out the member's own credit.** Three of five tabs sell products. The dashboard stacks nine equal-weight modules with six or more primary buttons under a small score (H3).
- **Owned products have no home.** Credit Builder and Rent Advantage can't be found or managed in the navigation or settings (H4). This lines up with the most costly complaints: charged after cancelling, can't find how to cancel, rent not recorded.
- **Trust signals are weak.** "Pre-qualified" is the default label on offers (H2). The score's source is buried (H5). The visual language is inconsistent across tabs (H7).

Digital banks (Wise, Revolut, Wealthsimple, N26) and Credit Karma show calmer patterns that put the member first: one hero number, compact actions, grouped lists, explanations next to the number, dismissible promos, and visible progress (P1–P10).

## 2. Goals

| # | Goal | Measure (concept test, n=5 per version, current vs concept) |
|---|---|---|
| G1 | Members find what they own and how it's going | "Find when your next Rent Advantage payment is reported": ≥80% success (current app: no path) |
| G2 | Members understand their score and its changes at a glance | First-click on "Why did my score change?" ≥80% correct; Single Ease Question score ≥6/7 |
| G3 | Members can end a paid plan without contacting support | "Cancel Credit Builder": ≥80% success in ≤90 s, and 100% can say what happens to their money |
| G4 | Offers feel trustworthy, not pushy | Trust rating on the Offers screen ≥ current app (7-point scale); 0 participants describe it as "spammy" |
| G5 | A system that holds up | 100% of app screens built only from design-system components; WCAG 2.2 AA contrast passes in light and dark |

## 3. Non-goals

- **A real backend, real accounts or real credit data.** It's a concept. All data is dummy and lives on the device.
- **Native iOS or Android production code.** The app is a high-fidelity working prototype (see decision D-P1).
- **Removing the marketplace.** Offers are Borrowell's business model. The goal is to place them honestly, not delete them (D-P4).
- **Every screen in the current app.** Mortgage partner screens, insurance and business loans stay as stubs.
- **Brand identity work** (logo, marketing site). The system covers product UI only.

## 4. Information architecture (decision D-P2)

From the IA hypothesis in `01-heuristic-audit.md`:

| Tab | Purpose | Main screens |
|---|---|---|
| **Home** | "How am I doing and what changed?" | Score hero, change explainer, one next step, dismissible spotlight (one offer at most), upcoming items |
| **Credit** | The member's own credit picture in one place | Score history (interactive), factors, full report (accounts, inquiries, collections), dispute guide, "Why bureaus differ" |
| **Build** | Owned products and progress | Credit Builder and Rent Advantage plan cards, payment-history grid, next payment, **Manage plan** (pause, change, cancel), goals |
| **Offers** | One marketplace | Category chips (Cards, Loans, Mortgages, Insurance), honest approval labels, compare, dismiss, "Why am I seeing this?" |
| **Account** | Everything about the member | Profile, rewards and wallet, notifications, security (with Report fraud and Lost device quick actions), help and live support, legal |

This brings marketplace tabs from 3 down to 1, gives owned products a home, and keeps the total to 5 tabs. A card-sort or tree test of this IA is part of the case study (P1).

## 5. Users and stories

**Personas (dummy profiles in the app):**

| Persona | Profile | Main need |
|---|---|---|
| **Maya, Checker** | 771 (excellent), 4 cards, renting | Stay informed with low effort; understand small moves |
| **Daniel, Rebuilder** | 584 (fair), Credit Builder for 7 months, Rent Advantage | See progress; trust what he pays for; leave easily if he wants |
| **Aisha, Newcomer** | New to Canada, thin file, 1 inquiry, first score in 3 weeks | Understand Canadian credit; first steps without pressure |

A persona switcher (a dev/demo control) lets reviewers see all three states.

**Stories (priority order):**
1. As Maya, I want my score and what changed at the top of Home so I can check in within 5 seconds.
2. As Daniel, I want to see each Credit Builder and Rent Advantage payment and whether it was reported, so I know my money is working.
3. As Daniel, I want to pause or cancel a plan in the app and see exactly what happens to my money and credit file first, so I never get an unexpected charge.
4. As Maya, I want offers to say honestly how likely I am to be approved and whether applying causes a hard check, so I don't hurt my score by surprise.
5. As Aisha, I want plain-language explanations of each factor and of why my bank's score differs, so I can learn without jargon.
6. As any member, I want to hide offers I don't care about so Home stays useful.
7. As any member, I want to report fraud or a lost device in two taps.
8. As any member, if my account has an active plan when I try to delete it, I want to be told and helped to cancel it first.

## 6. Requirements

### Part A: the design system (working name "Groundwork", see open questions)

**P0**
- **A1. Tokens** (Swift source of truth, mirrored to JSON; see section 7):
  - colour (neutral ramp, one brand accent, semantic success/warning/critical/info, credit-band scale from poor to excellent)
  - light and dark themes
  - type scale (display, title, body, label, numeric with tabular figures)
  - 4-pt spacing scale, radius, elevation, motion durations and easing
  - defined once in Swift and exported to JSON for the docs
- **A2. Type pairing:** a characterful display face for scores and hero numbers, plus a highly legible UI sans. Free licensing (Google Fonts) so the concept can be shared.
- **A3. Core components, each with states** (default, pressed, disabled, loading, error) **and in both themes:**
  - Button (primary, secondary, ghost, destructive), icon button, quick-action row (P2)
  - List group and list row (P3), card (used sparingly), status chip, credit-band badge
  - Score hero with animated count-up (P1), score change row (P4), history chart with scrubbing
  - Payment-history grid (P5), progress bar, segmented control, category chips
  - Tab bar, top bar, bottom sheet, dialog, toast
  - Offer card with an honest approval label and a "hard check / soft check" indicator (P6)
  - Dismissible spotlight (P7), empty state, skeleton loader
- **A4. Content guidelines:** voice and tone, numbers and dates, approval-label rules (never "pre-qualified" without its qualifier on the same card), "likely" language for causes.
- **A5. Accessibility:** AA contrast checked for every text/background token pair; tap targets ≥44 pt; reduced-motion fallbacks; screen-reader labels for charts.
- **A6. Documentation site:** every token and component with live previews, do's and don'ts, and the principle it serves.

**P1**
- **A7.** Figma library mirroring the code components (for the case study visuals).
- **A8.** Motion spec: a score count-up, a check-mark cascade on the payment grid, a sheet spring, and a subtle confetti or haptic-style pulse on milestones (for example, 12 on-time payments). Delight is tied only to real progress.

### Part B: the working app

**P0** (each with acceptance criteria verified in the build)
- **B1. Shell:**
  - five-tab navigation per section 4, persona switcher, light and dark mode
  - runs full screen on any iPhone size (tested on 6.1" and 6.9" simulators)
- **B2. Home:**
  - score hero, change row with a "See why" sheet, one next step
  - up to one dismissible spotlight offer, upcoming items (next payment, next score update)
  - *Given* Daniel's persona, *then* Home shows his Credit Builder next payment under upcoming items
- **B3. Credit:**
  - interactive history chart (scrub to see a past score, with a ranged y-axis that doesn't exaggerate moves)
  - factor list with detail screens, report (accounts, inquiries), "Why bureaus differ" sheet, dispute guide
- **B4. Build:**
  - plan cards; payment-history grid with statuses: reported, pending, needs proof, missed
  - "Confirm this month's rent" flow, including an upload-proof state and an error state
- **B5. Manage plan:**
  - plan details, next charge
  - "What happens if I cancel" (tradeline closes, no fee, what you do and don't get back)
  - pause or change, cancel with one honest retention step, confirmation, and a receipt screen
  - *Given* Daniel cancels, *then* the plan shows "Cancelled. Final charge Dec 3", and no further charges appear in the dummy ledger
- **B6. Offers:**
  - category chips, offer cards with honest approval labels and soft/hard-check badges, compare (2–3), dismiss, "Why am I seeing this?"
  - "Sponsored" disclosure on every sponsored card
- **B7. Account:**
  - profile, notifications preferences, security with Report fraud and Lost device quick actions, help with live-chat entry (stub), **Delete account guard**: blocks deletion while plans are active and offers to cancel them first
- **B8. Data:**
  - all content comes from local JSON fixtures per persona
  - state changes (dismiss, cancel, confirm rent) persist in local storage, with a "Reset demo" control

**P1**
- **B9.** Onboarding for Aisha (newcomer): 3 screens explaining Canadian credit, then the first score reveal.
- **B10.** Notifications centre, with alert copy that uses the PRD 01 explainer logic.
- **B11.** Before/after toggle on key screens, linking to the matching current-app screenshot (for the case study).

**P2**
- **B12.** A goal planner ("Get to 700 by June").
- **B13.** French language support (the current app has a Language setting, screen 30).
- **B14.** Native SwiftUI build of Home and Build.

## 7. Technical approach (decision D-P1: SwiftUI, chosen 21 Nov 2026)

**Platform:** a native SwiftUI iOS app. It matches Borrowell's real platform and gets native gestures, haptics, Dynamic Type and VoiceOver.

**Stack:**
- SwiftUI, iOS 17+, iPhone only, portrait
- Tokens live in one Swift source (`Tokens.swift`: colours as asset-catalog colour sets with light and dark variants, plus type, spacing, radius and motion) and are mirrored to `tokens.json` for the docs
- Bundled Google Fonts (free licences)
- Charts built with Swift Charts
- State held in `@Observable` view models, with demo state persisted in `UserDefaults`
- Dummy data from bundled JSON fixtures per persona
- No network calls

**Sharing for the case study** (reviewers can't run Xcode):
- Screen recordings and GIFs of each key flow from the Simulator
- High-resolution before/after stills
- The design-system docs published as a web page (A6) with token tables and component screenshots
- Optional: TestFlight for hiring managers who want to install it

**Requirement changes from this decision:**
- B1 (already updated above): full screen on any iPhone size, not a desktop frame.
- A1: export tokens from the Swift source to JSON (for docs), not CSS variables.
- A5: add Dynamic Type support up to the AX3 size, and VoiceOver labels on every custom control.

**Options considered:** a React web app (easiest to share, but not native) and a Figma-only prototype (not functional).

## 8. Success metrics (concept)

| Indicator | Metric | Target |
|---|---|---|
| Usability | Task success on 5 tasks (G1–G4) | ≥80% each, vs current-app baseline |
| Usability | Single Ease Question score per task | ≥6/7 |
| Findability | Tree-test success for "Manage Credit Builder" | ≥80% (current IA: expected near 0) |
| Trust | 7-point trust rating, Home and Offers | Concept > current |
| System | Screens built only from system components | 100% |
| Accessibility | AA contrast, axe-core violations | 0 critical |
| Case study | Time for a reviewer to grasp the story | One scroll: problem → before/after → result |

## 9. Open questions

| Question | Owner | Blocking? |
|---|---|---|
| ~~Web prototype or SwiftUI?~~ **Resolved: SwiftUI** (D-P1) | Junaid | — |
| Design system name: "Groundwork" or something else? | Junaid | No |
| ~~Brand direction?~~ **Resolved: evolve Borrowell's blue/navy** (D-P7) | Junaid | — |
| Minimum Xcode/iOS version on your Mac, and do you have an Apple Developer account (for TestFlight)? | Junaid | No (needed before sharing) |
| Will Figma be used alongside code (A7)? | Junaid | No |
| Where will the app be hosted: public link or private? | Junaid | No |
| Recruiting 5 + 5 test participants: who and where? | Junaid | No, needed by week 3 |

## 10. Timeline and phasing

| Phase | Work | Output |
|---|---|---|
| **1. Foundations** (days 1–3) | Brand direction, tokens, type, colour, dark mode, accessibility check | Token JSON and a docs page |
| **2. Components** (days 4–7) | A3 components with states | Design-system docs site |
| **3. App core** (days 8–12) | Shell, Home, Credit, Build, Manage plan | Working app, Maya and Daniel personas |
| **4. App complete** (days 13–15) | Offers, Account, delete guard, Aisha, polish, motion | Full demo |
| **5. Validate and write up** (days 16–20) | Tree test, 5+5 usability test, before/after visuals, case study | Case study |

## 11. Case-study structure

1. **The opportunity:** 4M members, strong ratings, and recurring pain in the reviews
2. **Diagnosis:** the heuristic audit and IA map of the current app (annotated before screens)
3. **What leaders do:** the P1–P10 patterns from digital banks and Credit Karma
4. **Principles:** the 8 principles from the benchmark
5. **The system:** tokens, type, components, accessibility
6. **The app:** the 5 tabs, 3 personas and key flows (score explainer, manage plan, honest offers)
7. **Results:** test numbers, before vs after
8. **What I'd do next at Borrowell:** PRD 01 shipped in the current system; phase the redesign

## 12. Decision log

| ID | Decision | Why |
|---|---|---|
| D-P1 | Build as a native SwiftUI app (Junaid's choice, 21 Nov 2026; the web app was recommended) | Matches Borrowell's real platform and shows native craft. Shareability is handled with recordings, a docs web page and optional TestFlight. |
| D-P7 | Evolve Borrowell's navy/blue rather than a fresh palette (Junaid's choice) | Reads as a credible next step for Borrowell. Calmer: neutral surfaces and one accent, with colour kept for meaning (benchmark P10). |
| D-P2 | Five tabs: Home / Credit / Build / Offers / Account | Comes from heuristic-audit IA problems and the benchmark P8; fixes 3 marketplace tabs and the missing home for owned products |
| D-P3 | Three personas with a switcher | Covers excellent, rebuilding and thin-file states, which match the review themes; one demo can show every edge state |
| D-P4 | Keep the marketplace, make it honest | It's Borrowell's revenue model (cf. Credit Karma, D-V2); a concept that deletes it wouldn't be credible to the hiring team |
| D-P5 | Own design system, no Borrowell brand assets | Avoids impersonation; shows systems thinking from scratch, as asked |
| D-P6 | Build the membership hub here, not in PRD 01 | PRD 01 must match the live app exactly, and the paid screens can't be observed; a concept is free to propose them |
