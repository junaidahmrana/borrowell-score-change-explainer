# PRD 01: Score Change Explainer ("Why did my score change?")

| | |
|---|---|
| **Type** | Micro feature in Borrowell's *current* iOS app and design system |
| **Author** | Junaid (Product Designer candidate) |
| **Status** | Draft v1, 21 Nov 2026 |
| **Evidence** | `research/borrowell-pain-point-audit.html`, `research/visual-audit/01-heuristic-audit.md` (H1, H5), `research/visual-audit/02-visual-benchmark.md` (P4, P6), `app-screens/2026-11-21-ios/` |
| **Case-study output** | Problem framing, current-state teardown, 3 annotated flows in the existing UI kit, a content spec, a test plan |

> This is an unofficial concept made for a job application. It is not affiliated with or endorsed by Borrowell, and it uses no Borrowell logos.

## Why this feature (decision D-F1)

We considered three candidates. The rubric is the one used in the research report: frequency, severity, design-ownable, role fit, feasibility, impact.

| Candidate | Score | Why not / why |
|---|---|---|
| **Score Change Explainer** | **25/30** | The second-largest complaint theme (~66 verified negative reviews). Every screen it touches is captured from the live app (01, 05, 07, 32–34), so it can be built *exactly* in the current system. It has a clear competitor precedent (Credit Karma insight card, P4). |
| Membership hub (Credit Builder / Rent Advantage) | 27/30 | Higher severity, but none of the screens it changes can be seen without a paid subscription, so "exactly how the app is built" can't be met. Kept as the flagship flow in PRD 02. |
| Sign-in recovery | 23/30 | The largest theme, but mostly an engineering and security fix. |

## 1. Problem statement

Borrowell shows an Equifax ERS 2.0 score, while most Canadian banks and apps show a TransUnion score. Members see a different number at their bank, or a sudden move in their Borrowell score, and decide the app is wrong.

- **Reviews:** about 66 verified negative reviews from Nov 2023 to Nov 2026 cite score mismatches, unexplained drops, or a score of 0. Examples: "Score 40 points below TD/TransUnion" (App Store, Nov 2024) and "equifax score only, beware" (App Store, Jun 2026).
- **The app already has the data:** the dashboard shows "−1 pts" and, separately, "Utilization increased by 2%" (screen 01). The credit overview puts the six factor cards *below* a chart, with nothing tying them to the change (32–33).
- **The source is hard to find:** it appears in small grey text (32) and at the bottom of the Report tab (07). The dashboard ⓘ opens a score-range modal (38) whose second section says the score "may not be the same score used by third parties". That is accurate but legal-toned: it never names TransUnion or says a gap is normal.
- **What it costs:** lost trust in the core free product, support load, and 1★ reviews. Borrowell's store replies explain the Equifax/TransUnion difference *after* the member has already left a 1★ review.

## 2. Goals

| # | Goal | Type | Measure |
|---|---|---|---|
| G1 | Members understand why their score moved without leaving the screen | User | ≥80% task success on "Find out why your score changed" (usability test, n=5) |
| G2 | Members understand why their bank shows a different number | User | ≥4 of 5 test participants explain the Equifax vs TransUnion difference in their own words |
| G3 | Fewer score-discrepancy support contacts | Business | −20% in tickets tagged "score discrepancy / inaccurate score" within 90 days (hypothesis) |
| G4 | Fewer 1★ reviews about score accuracy | Business | Share of 1–2★ reviews mentioning score mismatch falls from ~17% to ≤12% within 6 months |
| G5 | Offer engagement doesn't drop | Guardrail | Offer CTR from the dashboard stays within −5% of baseline |

## 3. Non-goals

- **Adding a TransUnion score.** It needs a new bureau contract, which is a business decision outside a design micro project.
- **Changing how the score is calculated or reported.** Borrowell receives ERS 2.0 from Equifax and can't edit bureau data (see the existing dispute card, 09).
- **Redesigning the dashboard or navigation.** That is PRD 02. Here we reuse the current layout and components only.
- **Personalised financial advice.** Tips stay educational ("usage under 30% tends to help"), never "do X to gain Y points".
- **Changing the alert delivery system.** P1 aligns alert *copy*, but timing and infrastructure are out of scope.

## 4. Users and stories

**Personas** (from review themes; to be validated in testing):
- **Checker:** opens the app weekly for the score and notices every move. Excellent or good score. This is the most common reviewer of the score-mismatch theme.
- **Applicant:** about to apply for a mortgage, car loan or card, and confused when the lender quotes a different score.
- **Rebuilder:** below 650, paying into Credit Builder or Rent Advantage, and anxious about any drop.

**Stories, in priority order:**
1. As a Checker, when my score changes I want to see the most likely reason right next to the number, so I don't have to work it out from six cards.
2. As an Applicant, I want to know why my bank's score differs from Borrowell's, so I trust both numbers and know which one a lender may use.
3. As a Rebuilder, after a drop I want one concrete next step, so I feel in control rather than alarmed.
4. As a Checker, when my score hasn't moved but a factor has, I want to know that's normal, so I'm not worried by an alert.
5. As any member, if my score shows 0 or can't update, I want to be told what happened and what to do, so I don't assume my credit was wiped. (Edge case, from reviews.)
6. As any member, I want to tell Borrowell whether the explanation helped, so the content improves over time.

## 5. Requirements

### P0: must have

**R1. "What changed" row on the dashboard score card** (screen 01)
- Replace the standalone alert chip with one row under the score: `[↓1 pts] Most likely: credit usage went up 2%`, followed by the existing uppercase link pattern, "SEE WHY".
- Reuse the existing tokens: the red drop pill (`#AF272D` on `#FAE8E9`), the warning chip, and the uppercase blue link.
- *Given* the score changed since the last update, *when* the dashboard loads, *then* the row names the top-ranked factor change and its direction.
- *Given* the score is unchanged, *then* the row reads "No change since Nov 13" and no cause is shown.

**R2. "Why your score moved" section at the top of the credit overview** (screen 32)
- Placed directly under "[score] · Excellent · Down 1 point", *above* the chart.
- Lists 1–3 factor changes ranked by likely impact. Each row has the factor name, the change, its direction (up or down, with icon and colour), and one plain-language sentence.
- Factors with no change collapse into "4 other factors: no change", which expands to the existing factor cards.
- Acceptance:
  - [ ] Ranking uses the impact order defined in the content spec: missed payments > derogatory marks > utilization > hard inquiries > new accounts > credit age. This order is a hypothesis drawn from general credit-education guidance; confirm it with Borrowell's data (see open questions). **Update (screens 35–37):** the app already labels each factor's "Score impact" (High for missed payments and utilization, Medium for credit age). Rank first by that existing label, then by this order within a level.
  - [ ] Wording says "likely" or "may have". Never claim a definite cause.
  - [ ] Each row links to the matching existing factor detail ("VIEW DETAILS").

**R3. "Why is my bank's score different?" bottom sheet**
- Opened from the ⓘ next to "Score calculated using ERS 2.0" (32), from the dashboard "Your score is excellent ⓘ" (01), and from the Report footer (07).
- Uses the existing full-height sheet pattern from Account Settings (30): close ×, serif sheet title, then body.
- Content, in plain language:
  1. Canada has two credit bureaus.
  2. Borrowell shows your Equifax score.
  3. Banks and other apps often show TransUnion, or a different scoring model.
  4. A gap of 20–60 points is common and doesn't mean an error (number range to be confirmed with Borrowell data).
  5. Lenders choose which score they use.
  6. If something on your report looks wrong, here's how to dispute it (reuses the dispute link, 09).
- [ ] Readable at Grade 8 level or below (Hemingway or Flesch-Kincaid check).

**R4. Edge states**
- **No change:** "Your score held steady. Small moves of a few points are normal week to week."
- **Factor changed, score didn't:** explain that not every change moves the score.
- **Big drop (≥30 points):** lead with the top cause, add "Check your report for anything you don't recognise", and link to Inquiries and Trades.
- **Score 0 / unavailable:** "We couldn't get your score from Equifax this week. This doesn't mean your credit changed." Include the next update date and a contact link. *(From reviews: "760+ to 0 overnight".)*
- **First score:** "We'll explain changes after your next update on [date]."
- **Score went up (R11):** the same explanation for good news, for example "Up 9 points · Credit balances went down, likely helped".

**R6. Alert copy alignment** *(moved from P1 to P0, 30 Nov 2026)*
- Push and email score alerts name the likely cause using the same logic and words as Home: "Your score went down 14 points, likely because credit balances went up. Tap to see why."
- Why P0: members usually learn about a drop from the alert, and reviews describe alarming alerts sent at night that named no reason.

**R8. Facts-only fallback when causes can't be ranked** *(new, 30 Nov 2026)*
- Equifax does not publish how ERS 2.0 weighs each factor. When several factors change at once, or the ranking is not validated, the card lists what changed on the report ("What changed on your report · Not ranked") and says it can't tell which one moved the score.
- The ranked "likely cause" view is an upgrade that is switched on only when Borrowell's data team confirms the ranking is reliable.

**R9. "Something doesn't look right?"** *(new, 30 Nov 2026)*
- A first-class entry on Home and the breakdown, not only at the bottom of a detail screen.
- It routes by problem: dispute an account or payment with Equifax, tell Borrowell the score looks stale, or report possible fraud.
- Why: some of the 66 reviews describe wrong data (a score of 0, no update for a year, accounts that aren't theirs). An explanation can't fix wrong data.

### P1: nice to have

- **R5. Feedback control.** "Was this helpful? 👍 👎" on R2 and R3, logged per factor type.
- **R7. One next step.** An educational tip matched to the top factor. Example for utilization: "Usage under 30% of your limit tends to help. Paying before your statement date lowers what's reported."
- **R10. Check your bank's number** *(new, 30 Nov 2026).* On the bank-score page the member types the score their bank shows and gets a plain read on the gap: close (20 points or less), common (21–60), or worth checking both reports (over 60). Nothing entered is stored. The gap bands are a content hypothesis to confirm with Borrowell data.

### P2: future

- **R12.** A dual-bureau view if Borrowell adds TransUnion. R3's layout should leave room for a second score.
- **R13.** Score simulator ("What if I paid $300 off my Visa?").
- **R14.** Change history: a list of past explanations on the chart tooltip.
- *(R8–R10 were renumbered on 30 Nov 2026 when the new requirements above were added.)*

## 6. Design constraints (current system, exactly)

From `app-screens/README.md`:
- **Colours:** navy app bar `#17267B`, primary blue `#304FFF`, page `#EDF0FF`, white cards, heading text `#262625`, body text `#4D4B4A`, red text `#D52F36`, red pill `#AF272D` on `#FAE8E9`, warning `#FFFBE5`.
- **Type:** a humanist sans (appears to be Lato), uppercase letter-spaced text links, and the serif face for sheet titles.
- **Components reused, none invented:** score card (01), status chip (33), factor card (33), uppercase link row, ⓘ tooltip trigger, full-height sheet (30), list rows (08).
- **Frame:** 393 × 852 pt.

## 7. Success metrics

| Indicator | Metric | Target | When |
|---|---|---|---|
| Leading | Tap-through on "SEE WHY" when the score changed | ≥25% of sessions with a change | 2 weeks |
| Leading | Sheet opens (R3) | Baseline, then track | 2 weeks |
| Leading | "Helpful" rate (R5) | ≥70% thumbs-up | 4 weeks |
| Lagging | Score-discrepancy tickets | −20% | 90 days |
| Lagging | 1–2★ reviews mentioning mismatch | ≤12% of negatives | 6 months |
| Guardrail | Dashboard offer CTR | No worse than −5% | 4 weeks |

**Concept validation (for the case study):** 5-person unmoderated test of the current flow vs the concept.
- **Tasks:**
  1. "Your score dropped. Find out why."
  2. "Your bank says your score is 790. Why might that be different?"
  3. "What could you do next?"
- **Measures:** task success, Single Ease Question score, and an open explanation scored against a rubric.

## 8. Open questions

| Question | Owner | Blocking? |
|---|---|---|
| Is there a reliable mapping from Equifax factor deltas to score movement, or only heuristics? | Data / Equifax partnership | Yes, for "most likely" wording |
| What is the typical ERS 2.0 vs TransUnion gap across members? | Data | No (copy can stay qualitative) |
| What wording does legal or compliance need for educational tips? | Legal | Yes, for R7 |
| Are alerts generated from the same data pipeline (R6)? | Engineering | No |

## 9. Timeline (case study)

| Day | Work |
|---|---|
| 1 | Current-state teardown: annotate screens 01, 32–34, 07 with H1 and H5 |
| 2 | Content spec: factor-to-copy matrix and edge-state copy |
| 3–4 | High-fidelity screens in the current UI kit: dashboard row, overview section, sheet, 5 edge states |
| 5 | Clickable prototype, 5-person unmoderated test, write-up |

## 10. Case-study structure

1. The problem, in members' words (3 review quotes, ~66 count, link to evidence)
2. What the app already knew but didn't say (annotated screens 01 and 32)
3. What good looks like elsewhere (Credit Karma P4, Wealthsimple status chips)
4. The design: 3 surfaces and 5 edge states, built only with existing components
5. Content design: the factor-to-copy matrix
6. Test results and next steps (R6–R10)

## 11. Build log and decisions

| ID | Decision | Why |
|---|---|---|
| D-F2 | Build the prototype as HTML inside an iPhone frame, with journey tabs on the left (Junaid's choice) | A design manager can open one link and click through every state. Files: `prd01-explainer/score-explainer-prototype.html` and `prd01-explainer/content-spec.md`. |
| D-F3 | Recreate the current screens with invented data (persona "Maya") instead of embedding real screenshots | The real screenshots contain Junaid's personal credit data. The recreation also allows a live before/after toggle. |
| D-F4 | Before/after toggle only on journeys 1–2 | States 3–7 don't exist in the current app, so there is nothing to compare. |
| D-F5 | Rank causes by Borrowell's own "Score impact" labels | The labels already exist on factor detail screens 35–37, so ranking reuses existing data rather than inventing a model. |
| D-F6 | Add a "Changed since Nov 13" line to the existing factor detail screen | Keeps the cause visible after the member drills in; reuses the existing detail layout. |
| D-F7 | Publish as a private Artifact with an "Unofficial concept" label and no logo | Shareable for review; avoids implying it is an official Borrowell page. |
| D-F8 | Add a v2 that keeps Borrowell's tokens, type and components but redesigns the hierarchy: score as a hero out of the card, a 300–900 meter, a grouped breakdown, a zone bar on detail screens, a per-credit usage list (Junaid's direction, 21 Nov 2026) | v1 proved the explainer fits the current layout. v2 shows how far hierarchy and placement alone can go without a new design system. PRD 02 then goes further with a new system. |
| D-F9 | Keep all three versions in one prototype (Current app / v1 / v2) | The case study can show the iteration: the problem, a minimal fix, and a considered fix. |
| D-F10 | Remove the sticky offers banner and the "Back to dashboard" text link on the breakdown, in v2 only | These were heuristic issues H3 and H7. Offers still appear on Home and in their own tabs. |

Published (private): https://claude.ai/artifact/JsJcwphGM7nXpbGEJsHBuy
| D-F11 | Dashboard tab icon redrawn as an outline of Borrowell's "B" mark | No official line or SVG version exists online (web search and borrowell.com source checked, 21 Nov 2026). Traced from the public logo on borrowell.com, saved in `app-screens/brand-reference/` with its source. It replaces an inaccurate earlier drawing in all three versions. |
| D-F12 | Home meter in v2 reuses the live app's dashed green gauge, with breaks exactly at the score-band boundaries (559|560, 659|660, 724|725, 759|760) on the 300–900 scale, with one continuous green fill up to the exact score and a marker at its end | Stays close to Borrowell's existing visual language (screen 01). An earlier version filled whole band segments separately; Junaid asked for a single fill running across the dashes, which also shows the exact position. |
| D-F13 | Breakdown summary reworked as one idea per line: label, number with band and change beside it, band bar, source in the label row | In v2.0 the number, band and change sat on one row and competed for attention. |
| D-F14 | "Current app" view now opens a recreation of the real score-range modal from the dashboard ⓘ (screen 38) | It makes the before/after honest: the app does explain ERS 2.0, but only in legal wording inside a band description. The Excellent band copy is verbatim; copy for other bands is assumed and flagged in the code. |
| D-F15 | Band cut-offs: 300–559 Poor, 560–659 Fair, 660–724 Good, 725–759 Very good, 760–900 Excellent. *Corrected 22 Nov 2026:* these were first marked as assumed, but they are Borrowell's own published ranges (borrowell.com/blog/what-is-a-good-credit-score, checked 22 Nov 2026), which match Equifax Canada's guidance, and screen 38 confirms the Excellent band in the app | Needed to place the meter breaks. Confirm the rest by capturing the same modal at other scores. |
| D-F16 | In v2 the score ⓘ opens "How your score works": the source (ERS 2.0, weekly, no impact on the score), the five ranges with "You're here", and the factors grouped by High, Medium and Low impact (Junaid's direction) | The ⓘ sits next to the number, so it should explain the number. Impact levels reuse Borrowell's labels (High and Medium are confirmed on screens 35–37; the levels for collections, credit checks and accounts are assumed). No percentage weights are shown, because Equifax doesn't publish them. |
| D-F17 | The Equifax vs TransUnion explanation moves off the score ⓘ. It now opens from "Seeing a different score at your bank?" at the end of "How your score works" and from the breakdown's final group | It shows up where the member is already questioning the number, and costs no space on Home. This amends R3's entry points. |
| D-F18 | Home real estate: the meter is about 25% smaller (290 → 216 pt) and the hero about 110 pt shorter. The other dashboard items stay as compact one-line rows (report updates with a count, one dismissible sponsored offer, the feedback prompt) | The first screen now shows the score, what changed and the report updates. Nothing from the current dashboard is removed, only compressed. |
| D-F19 | v2 Home regroups all 11 current dashboard modules (screens 39–42) by intent, in this order: how am I doing (score, what changed, report updates); what to set up (one "Finish setting up" checklist for notifications and profile); what I could get (one swipeable "Offers for you" carousel merging pre-qualified, limited-time, more offers, the $25 reward and recommendations, with Sponsored labels, a hide per card and "See all"); explore chips; feedback | Nothing is removed. Six selling modules with at least four card styles become one offer pattern placed after the member's own credit. Offer names in the prototype are invented. |
| D-F20 | "Offers for you" category chips (All, Credit cards, Loans, Mortgages, Auto loans, Insurance, Money) sit directly above the offer cards and filter them, with an empty state for categories with no matched offers (Junaid's direction) | Filtering and browsing happen in one place, and the chips read as controls for the cards below them rather than a separate "Explore" block. |
| D-F21 | Score history moves into the top "Your Equifax score" card on the breakdown, under the number and change. The band bar is dropped from that card (Junaid's direction) | The chart sits with the number it plots, and the change and its trend read as one unit. Score ranges stay available in "How your score works" and on the Home meter. |
| D-F22 | Equifax score card hierarchy: eyebrow "Equifax score · Nov 20" → large number with "/ 900" → one meta line (band pill + change) → divider → range label and control → chart. "How it works" becomes an ⓘ button; the chart's date and score readout appears only as a tooltip while dragging | The previous card had two competing labels at the top, a band label floating out of line, and a readout that repeated the score. Now there is one large element per card. |
| D-F23 | The prototype's left nav lists pages (Home, Score breakdown, Factor detail, Score info ⓘ, Why bank scores differ), each for the one scenario we captured (score dropped). Each page shows what changed in v1 and v2. "Current app" appears only where the live screen was captured. Edge states move to a separate "Other states · proposed design only" group (Junaid's direction) | The earlier task list implied current-app versions of states we never saw, which meant guessing. Pages map one-to-one to real screenshots, so every comparison is grounded. |
| D-F24 | The version switch moves to the top of the nav and filters it. "Current app" lists only the four pages we captured (Home, Score breakdown, Factor detail, Score info) and hides the bank-score page and the other states. v1 hides Score info, which it never had (Junaid's direction) | Missing states are removed rather than shown greyed out, so each version shows only what really exists in it. |
| D-F25 | v1 removed from the prototype; the switch is now Current app / v2 (Junaid's direction). v1's history stays in this log and in the content spec | v2 supersedes v1. Two versions make the before/after clearer for a reviewer. |
| D-F26 | The current-app Home now recreates all 11 dashboard sections in the order captured on 21 Nov 2026 (screens 01, 39–42), including the tab-bar badge (6) and the raw "\*\*Exclusive Offer:\*\*" text seen in the live app. Product names are invented. "Great credit score" for a Very good score is assumed | The earlier recreation showed only 3 sections, which understated how crowded the real dashboard is and made the v2 comparison unfair. |
| D-F27 | Add a guided review to the prototype, modelled on the Relay guided review: a launcher card ("Take the guided review"), 14 steps (intro, Today, Home, score info, dashboard, breakdown, factor detail, bank scores, two edge states, wrap-up), each with Problem and Solution, a dashed spotlight ring inside the phone, and an optional "Show me" action. During the review the side columns hide and the narration card sits beside the phone, aligned to the highlighted element. Steps are linkable as #tour-N (Junaid's direction, 30 Nov 2026) | The three-column layout made reviewers' eyes jump between the page list, the phone and the notes. The review keeps attention on one area and explains each change where it appears. |
| D-F28 | After a critical review of the concept (30 Nov 2026), seven changes: (1) a facts-only fallback when causes can't be ranked (R8); (2) a first-class "Something doesn't look right?" path (R9); (3) score alerts promoted to P0 and shown as a page (R6); (4) a score-up state (R11); (5) "Check your bank's number" on the bank page (R10); (6) the case study separates the explainer from the Home regroup, which is now labelled an exploration; (7) a usability test kit, with no results claimed until a test is run | The biggest risks were that "likely cause" may not be knowable, that some complaints are about wrong data rather than confusion, that the alarm happens in notifications, and that nothing had been tested. |
| D-F29 | Guided review shows which version is on screen: a label above the phone ("Current app · recreated from screenshots" or "Proposed design"), and a "See today's app" button on every step that has a captured current-app screen (Junaid's feedback, 30 Nov 2026) | The intro mentioned the current app, but nothing on screen said which version was showing. |
| D-F30 | Credit usage covers lines of credit, and Total accounts lists every account type | Borrowell’s own Trades and Accounts page lists a line of credit under Revolving and mobile phone accounts under Open (screen 08). The concept had said “card balances” and listed only cards, which was wrong for members with a credit line. Usage now reads “credit balances”, the detail lists cards and credit lines, and Total accounts shows Revolving, Open and Instalment groups. | User feedback, 30 Nov 2026; screen 08 |
