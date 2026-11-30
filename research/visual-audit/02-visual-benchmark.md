# Visual benchmark: digital banks vs Borrowell

**Goal:** answer the five research questions in `01-heuristic-audit.md` by looking at how apps that are redefining everyday banking structure their screens. Apps: Wise, Revolut, Wealthsimple and N26 (the user's picks), plus Intuit Credit Karma as the closest direct comparison (a free credit-score app that also sells cards and loans).

**Source:** each app's public App Store listing, downloaded 21 Nov 2026 into `references/<app>/` with a `SOURCE.txt` giving the listing URL. Wise, Revolut, Wealthsimple and N26 come from the Canadian store; Credit Karma from the US store (its Canadian listing returned an empty page).

**Why not Mobbin:** the Mobbin connector needs a paid plan, the built-in browser is blocked (403), and the free account in Chrome shows only the first 6 screens per app (sign-up), with the rest blurred. Decision D-V1 below.

**Citation shorthand:** `wise-01` means `references/wise/wise-appstore-01.jpg`, and likewise for the other apps.

**Limits:** these are marketing screenshots. They show each app at its best, often cropped, with sample data, and in some cases UK, EU or US versions. They're good evidence of *patterns and visual language*, not of how the full app behaves. Every claim below names the screenshot it comes from.

## Pattern findings

### P1. One hero number, big and alone
- **Wise:** the balance ($9,868.00) is the largest element, with currency rows under it (`wise-01`).
- **Revolut:** the account balance (£5,120) is centred over a photo, with nothing competing (`revolut-02`, `-04`, `-05`).
- **Wealthsimple:** the chequing balance ($24,014.75) sits top left in large type on a plain background (`wealthsimple-03`).
- **N26:** "Your balance 8.873,26 €" (`n26-03`).
- **Borrowell today:** the score is small inside a gauge, shares its card with a welcome line, update dates and an alert, and is followed by eight more modules (01–04). On the credit overview the score *is* large (32), so the pattern already exists one tap deeper.
- **Answers:** RQ1. **Fixes:** H3.

### P2. Quick actions as a compact icon row, not stacked full-width buttons
- **Revolut:** Add money, Move, Info, More: four round icon buttons under the balance (`revolut-02`, `-04`, `-05`).
- **Wealthsimple:** Add, Transfer, e-Transfer, Pay bill (`wealthsimple-03`).
- **N26:** four round actions under the savings balance (`n26-03`).
- **Credit Karma:** Move money, Free ATMs, Cash advances (`creditkarma-04`).
- **Borrowell today:** every action is a full-width blue pill: GET STARTED, APPLY NOW, VIEW PRODUCT, GET NOTIFICATIONS (01–04). Six on one scroll.
- **Answers:** RQ1. **Fixes:** H3, H8.

### P3. Lists grouped in one container, with status on the right
- **Revolut:** transactions (`revolut-02`, `-04`) and the Security settings (`revolut-03`) are rows in a single rounded group, each with an icon, title, subtitle and value or chevron.
- **Wealthsimple:** holdings show the ticker, share count and a gain or loss in green or red (`wealthsimple-02`, `-05`).
- **N26:** pill rows such as "Interest earned −50,96 €" and "Next payout September 1st" (`n26-03`).
- **Borrowell today:** each item is its own card with its own button (factor cards 33–34, offer cards 17–22). The trades list (08) already uses the grouped pattern well.
- **Answers:** RQ1. **Fixes:** H3, "everything looks the same".

### P4. Explain the change right under the number
- **Credit Karma:** the home screen shows both bureau scores (TransUnion 705, Equifax 710), each marked "No change". Directly below is an insight card: "Your credit card use is up 5%. Your credit usage has risen to 55% from last week, try to stay under 30%. Learn more." Then a "Next steps" list (`creditkarma-01`).
- **Wealthsimple:** the credit card screen shows "March statement $369.91" with a "Paid on time" chip and "Auto-pay is off" in context (`wealthsimple-04`).
- **Borrowell today:** "−1 pts" and "Utilization increased by 2%" are both on the dashboard but not tied together as cause and effect. The overview separates them by a chart and six cards (01, 32–33).
- **Answers:** RQ2. **Fixes:** H1, and the "why did my score change?" theme from public reviews. This is the strongest single reference for the score-explainer project.

### P5. Payment history as a visual record of progress
- **Credit Karma (Credit Spark):** a month-by-month grid of check marks across 2025–2026 for bill payments that build credit, with each bill listed below with its amount and date (`creditkarma-03`). Its caption also says "Not all lenders use TransUnion credit reports or scores impacted by Credit Spark", a plain disclosure about what the product won't do.
- **Revolut:** an "Upcoming payment, due in 2 days" row (`revolut-04`).
- **N26:** "Next payout September 1st" (`n26-03`).
- **Borrowell today:** no member-facing view of Credit Builder or Rent Advantage payments was available (no subscription). Public reviews say rent payments go unrecorded and members can't see progress.
- **Answers:** RQ4. **Fixes:** H4. This is the direct model for "rent payment status" and "Credit Builder progress" in the membership hub.

### P6. Honest qualification language, shown next to the claim
- **Credit Karma:** the "Approval odds: outstanding!" screenshot carries a caption saying approval odds are not a guarantee of approval. It explains they are based on how your profile compares with approved members (`creditkarma-05`). The caption appears in the store image; whether the same wording sits next to the label inside the app isn't visible here.
- **Revolut:** the investing screens label "Capital at risk" right on the balance (`revolut-05`).
- **Borrowell today:** "You're pre-qualified!" and "Excellent approval chance" are shown without nearby qualification. The explanation sits behind an ⓘ or an asterisk (02, 04, 11, 17–24).
- **Answers:** RQ1 (trust). **Fixes:** H2.

### P7. Promotions are contained and can be dismissed
- **Wise:** a single "Explore" promo card with a × (`wise-05`).
- **Wealthsimple:** "6 new coins to trade" as one dismissible card at the top of Crypto (`wealthsimple-05`).
- **Credit Karma:** the "Unlock up to $500 cash advances" banner has a × (`creditkarma-04`).
- **Borrowell today:** most promo modules can't be dismissed. Only the "We guarantee the best offers!" notice has a × (18). The $25 reward banner repeats under every card offer (17–22).
- **Answers:** RQ1, RQ5. **Fixes:** H3.

### P8. Navigation organised around what the member owns and does
| App | Tabs as shown | Notes |
|---|---|---|
| Wise | Home, Card, Recipients, Payments | 4 tabs, all about the member's own money (`wise-05`) |
| Wealthsimple | Home, Search, Transfer, Activity | 4 icon-only tabs; product areas live inside Home and Search (`wealthsimple-02`–`06`) |
| N26 | 5 icon tabs | Labels not legible in the marketing images (`n26-03`, `-04`) |
| Credit Karma | For you, Cards, Loans, Insurance, Banking | Also marketplace-heavy, like Borrowell, but "For you" has a top sub-navigation (Dashboard, Credit, Debt, Property) that groups the member's own data (`creditkarma-01`, `-02`, `-03`) |
| Borrowell | Dashboard, Report, Loans, Cards, Recommend | 3 of 5 tabs are marketplaces; owned products have no home |

The banks put the member's money first and products second. Credit Karma, a direct competitor with the same business model, still dedicates tabs to offers. It keeps the member's own credit picture together under "For you" with sub-tabs instead of splitting it across a Dashboard link and a separate Report tab.
- **Answers:** RQ3. **Fixes:** IA problems in `01-heuristic-audit.md`.

### P9. Security and help one tap away, as actions
- **Revolut:** the Security screen opens with three quick actions (Report fraud, Lost card, Lost device), then grouped settings (`revolut-03`).
- **Wise:** "24/7 human support" is a headline claim (`wise-01`).
- **Borrowell today:** Login and Security is a plain settings row (30). Public reviews describe no phone line to report fraud.
- **Answers:** RQ5 (trust).

### P10. Calm visual language: a restrained palette, one accent, a characterful type pairing
- **Wealthsimple:** near-monochrome UI with a serif display face for headlines and colour reserved for gains and losses (`wealthsimple-*`).
- **Revolut:** dark UI with white type; colour comes from imagery, not from UI chrome.
- **Wise:** a bold brand green in marketing, but the in-app screen is mostly white with black type (`wise-04`, `-05`).
- **Borrowell today:** saturated navy header, saturated blue on every button and link, teal, purple ribbons, lilac labels and yellow coins all on one scroll (01–04, 17–22). The serif title on Account Settings (30) hints at an existing brand serif that could be used more widely.
- **Answers:** RQ5. **Fixes:** H7, H8.

## Design principles for the Borrowell concept

These come from the patterns above combined with the public-review themes:

1. **One hero per screen.** On Home, that's the score and what changed (P1, P4).
2. **Explain before you sell.** The reason for a score change comes before any offer (P4, H1).
3. **Your stuff, then offers.** Owned products and progress get a home in the navigation, and offers live in one place (P8).
4. **Honest labels in plain sight.** Qualifiers sit next to approval or pre-qualified claims (P6, H2).
5. **Quiet chrome, loud content.** Use a neutral surface with one accent for actions, and keep colour for meaning (P10).
6. **Compact actions.** Use an icon row instead of stacked pills, with one primary button per screen at most (P2).
7. **Show progress visually.** Payment-history grids and next-payment rows (P5) build trust in paid products.
8. **Let members dismiss what they don't want.** Every promotional module gets a × (P7).

## Decision log (visual research)

| ID | Decision | Why |
|---|---|---|
| D-V1 | Use App Store screenshots instead of Mobbin | The Mobbin connector needs a paid plan, the built-in browser is blocked, and the free web account shows about 6 onboarding screens per app. The user chose public sources for the four named banks. |
| D-V2 | Add Credit Karma to the set | It's the closest competitor (a free credit score with marketplace revenue), so it shows what's possible under the same business model. The banks alone could suggest "just remove the offers", which isn't realistic for Borrowell. |
| D-V3 | Treat references as pattern evidence only | Marketing images are idealised. No claim here is about how the full competitor apps behave, and no competitor UI should be copied. |
| D-V4 | Note Credit Karma's US and other regional versions | The screenshots aren't from the Canadian app. Patterns transfer, but product details (TransUnion and Equifax side by side, Credit Spark) may differ in Canada. |
