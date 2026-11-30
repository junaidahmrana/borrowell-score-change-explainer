# Borrowell iOS: heuristic and IA audit

**Scope:** 34 screens of the live iOS app (v16.1.3 (2063)), captured 21 Nov 2026. Screens are in `app-screens/2026-11-21-ios/` and cited below by number.
**Method:** expert review against Nielsen's 10 usability heuristics, visual-hierarchy principles (contrast, scale, grouping, Gestalt proximity) and information-architecture checks (navigation labels, depth, findability). Findings are cross-referenced to the public-review themes in `research/borrowell-pain-point-audit.html`.
**Limits:** a single reviewer (Junaid's observations, checked and expanded here), one account with an excellent score, iOS only, no paid products. An expert review generates hypotheses; usability testing would confirm them.

## Research questions for the visual study

1. How do well-regarded fintech apps keep one thing primary on the home screen when the business also needs to show offers?
2. How do credit apps explain *why* a score changed, close to the score itself?
3. How do they organise navigation so that owned products (accounts, subscriptions) are separate from marketplace offers?
4. How do they let members see and manage paid plans, including cancelling?
5. Which small interactions add delight and trust without adding clutter?

## Checking Junaid's observations

| Observation | Verdict | Evidence |
|---|---|---|
| "Everything looks the same; things don't pop" | **Supported** | The score card, rating prompt, offer cards, profile prompt, notifications prompt and recommendation card all share one container: white card, about 20 pt radius, hairline border, full-width blue pill button (01–04). Within the first two screen-heights of the dashboard there are **six** filled primary buttons or CTA-styled links (GET STARTED ×2, APPLY NOW, VIEW PRODUCT, GET NOTIFICATIONS, IT'S GREAT!). With that many equal-weight CTAs, nothing reads as the main action (Von Restorff effect). |
| "No hierarchy in text" | **Partly supported** | Page titles do have scale (05, 32). Within cards, though, the product name, promo copy and supporting text sit at similar sizes and weights (17–22), and the uppercase, letter-spaced links ("VIEW YOUR CREDIT FACTORS", "VIEW DETAILS") are louder than the content above them (01, 33). The score itself is well-sized on the overview (32) but small on the dashboard gauge (01). |
| "Random Borrowell label top left" | **Supported, with nuance** | It's a plain-text wordmark, not a logo or a page title. On the dashboard it takes the title slot and tells members nothing about where they are. Other tabs drop the app bar entirely (05, 11, 16), so the header changes from tab to tab (consistency heuristic). |
| "Bottom nav doesn't articulate a good IA" | **Supported** | See the IA analysis below: 3 of 5 tabs are marketplaces, and the member's own products have no home. |
| "Recommend hides features seen there for the first time" | **Supported** | Mortgages, Money, Build (Credit Builder), Insurance and Auto loans appear only as tiles inside Recommend (25). Credit Builder's main entry point is a zero-results empty state (26). This is a findability problem (recognition rather than recall). |
| "Needs interactivity and delight" | **Plausible, needs care** | The score chart has a tooltip (32), but most of the app is static lists. Delight in a credit app has to build trust (clear progress, celebrations of real milestones) rather than decorate. |

## Information architecture

**Current tabs:** Dashboard · Report · Loans · Cards · Recommend

| Problem | Evidence | Heuristic |
|---|---|---|
| Three of five tabs sell products | Loans (11–15), Cards (16–24) and Recommend (25–29) are all marketplaces. Recommend repeats Loans and Cards as its first two tiles (25). | Match between system and real world; minimalist design |
| The member's own credit is split across two places | The score history and factors live under Dashboard › "View your credit factors" (32–34). The report lives under the Report tab (05–10). Both answer "how is my credit?" | Consistency; recognition over recall |
| Paid products have no home | Neither the tabs nor Account Settings (30–31) has Credit Builder, Rent Advantage, subscriptions or billing. | Visibility of system status; user control and freedom |
| Settings holds the wallet twice | Wallet is in the app bar (01) and again in Settings (30). Gift (01) and "Refer a friend" (30, 31) also overlap. | Consistency; minimalist design |
| Header changes by tab | Navy bar with wordmark (Dashboard), large white title (Loans, Cards), full-bleed navy (Report, Recommend), none (credit overview). | Consistency and standards |

**Hypothesis for a clearer IA, to test with a card sort or tree test:**

- **Home:** score, what changed, one next step.
- **Credit:** score history, factors, full report, disputes.
- **Build:** Credit Builder, Rent Advantage, goals and progress. This is also where membership is managed.
- **Offers:** one marketplace with category filters (cards, loans, mortgages, insurance).
- **Account:** profile, wallet and rewards, notifications, security, help.

This moves from 3 marketplace tabs to 1 and gives owned products a home. It keeps the five-tab limit.

## Heuristic findings (severity uses the scale in the research report)

| # | Finding | Screens | Heuristic | Severity |
|---|---|---|---|---|
| H1 | The score change isn't explained next to the score. "Down 1 point" and "Utilization increased by 2%" appear separately, and the overview puts the causes under the chart and six factor cards with no link between them. | 01, 32–33 | Visibility of system status; help users understand | High |
| H2 | Approval language is the default on offers ("You're pre-qualified!", "Excellent approval chance"), including on a 34.99% APR loan, and the compare table leads with approval chance. In reviews, members report declines with hard inquiries after seeing these labels. | 02, 04, 11–12, 17–24 | Error prevention; trust | High |
| H3 | The dashboard has no single primary action. Six or more equal-weight CTAs and nine stacked modules sit below one score card. | 01–04 | Aesthetic and minimalist design | High |
| H4 | Paid plans can't be found or managed in the app. | 25–26, 30–31 | User control and freedom | High (Critical for paying members, per the research) |
| H5 | The score's source (ERS 2.0, Equifax) appears in small grey text. The only explanation of other scores is a legal-toned line inside the ⓘ score-range modal ("may not be the same score used by third parties"), which doesn't name TransUnion or say a gap is normal. *(Corrected after screen 38.)* | 07, 32, 38 | Match between system and real world | Moderate |
| H6 | The rating prompt makes the positive answer the filled primary button, and it sits high on the dashboard. | 01 | Honest feedback; possible rating bias | Moderate |
| H7 | Visual styles are inconsistent: partner-built mortgage screens (27–29), the credit overview's web-style header and grey button (32), and the serif title on the settings sheet (30). | 27–32 | Consistency and standards | Moderate |
| H8 | Uppercase, letter-spaced text links are used for everything, so secondary links compete with headings. | 01, 05, 33 | Aesthetic and minimalist design | Low |
| H9 | The chart's axis labels sit under the tooltip line, and the narrow 740–800 range exaggerates small moves. | 32 | Visibility; accuracy | Low |

## What works and should stay

- **Dispute card:** a plain statement that Borrowell can't change bureau data, with a direct link to Equifax (09, 10).
- **Update timing:** "Next in 6 days" sets expectations about when the score refreshes (01, 32).
- **Inquiries explainer:** the header defines hard inquiries in plain language (10).
- **Factor cards:** they carry status in both form and colour (grey "no change" versus a yellow "increased" chip) (33).
- **Card comparison:** a strong pattern with a clear sticky tray (23–24).
- **Disclosures:** "Sponsored" and "Ad disclosure" labels are present on the marketplace tabs.
