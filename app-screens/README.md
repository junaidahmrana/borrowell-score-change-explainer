# Borrowell app: reference screens

Screenshots of the live Borrowell iOS app, captured by Junaid on **21 Nov 2026** (app version **v16.1.3 (2063)**, shown at the bottom of Account Settings). These screens are the visual source of truth for the micro-project designs: match their layout, components, colours and tone unless a change is deliberate and documented.

> **Privacy:** these screens show a real member's name, credit score, accounts and inquiries. Keep them local. Before any screen goes into a portfolio, deck or the shared research report, redact the name, score, account names and balances, and inquiry details.

**Device:** iPhone at 1179 × 2556 px, which is 393 × 852 pt at @3x (iPhone 15/16 Pro size). Design frames should use 393 × 852.

## Screen index (`2026-11-21-ios/`)

| File | Tab | What it shows |
|---|---|---|
| `01-dashboard-score-header.png` | Dashboard | Score gauge (score redacted, −1 pts), "Updated Nov 20 • Next in 6 days", utilization alert, "View your credit factors"; app-rating prompt ("Not really" / "It's great!"); $25 reward-bonus card |
| `02-dashboard-prequalified-card-offer.png` | Dashboard | "Tell us about yourself" profile prompt; "You're pre-qualified!" card offer with full-width APPLY NOW; "fantastic credit score" note with View updates (2) |
| `03-dashboard-limited-offers-recommendations.png` | Dashboard | "Limited-time offers" carousel (1 of 8) with countdown chip; Recommendations card; "Get notifications" prompt |
| `04-dashboard-more-offers-explore.png` | Dashboard | "More offers" carousel (1 of 3): sponsored card with "Approval Chance: Excellent", fee and rate table; "Explore all your offers" category tiles |
| `05-report-overview.png` | Report | "Your Equifax Credit Report" header; score and "Report last pulled"; Download button; report sections (Trades and Accounts, Inquiries, Collections, Legal Items, Bankruptcies); bank-linking prompt |
| `06-report-sponsored-offer.png` | Report | Bank-linking prompt; "improved product recommendations engine" card; sponsored card offer with "Excellent approval chance" |
| `07-report-equifax-disclosure-footer.png` | Report | Bottom of report: Equifax disclosure and "Your credit score (ERS 2.0) is provided by EQUIFAX" |
| `08-report-trades-revolving.png` | Report › Trades | Revolving accounts list: name, reported date, balance, Open status, expand chevron |
| `09-report-trades-open-mortgages-dispute.png` | Report › Trades | Open accounts (Closed status in red), Mortgages empty state, "Do you see something that doesn't look right?" dispute card |
| `10-report-inquiries.png` | Report › Inquiries | Hard-inquiry explainer header, local and foreign inquiries, dispute card |
| `11-loans-personal-prequalified.png` | Loans | "Complete your profile to unlock pre-qualified offers"; personal-loan card with "You're pre-qualified!*", APR / amount / payment / term grid, QUICK APPLY |
| `12-loans-lenddirect-business.png` | Loans | Personal loan card with "Good approval chance" at 34.99% APR; start of Business loans |
| `13-loans-business-driven-journey.png` | Loans | Business-loan cards with VIEW PRODUCT / LEARN MORE |
| `14-loans-business-journey-capital.png` | Loans | Business-loan card, scrolled |
| `15-loan-detail-spring-prime.png` | Loans › Detail | Loan detail: pre-qualified banner, rate grid, feature checklist, details copy, sticky QUICK APPLY |
| `16-cards-list-top.png` | Cards | Sort and filter bar, $25 reward banner, profile prompt, "Special offer" header |
| `17-cards-special-offer-pc-mastercard.png` | Cards | Offer card anatomy: purple promo ribbon, card art, "You're pre-qualified!" strip, Highlights / Rates & Fees tabs, "first year value", $25 reward banner with "Offer extended: Nov 30", View product / Details / Compare + |
| `18-cards-best-offer-guarantee-cobalt.png` | Cards | Dismissible "We guarantee the best offers!" ($50) notice; "Other offers for you"; "Best rewards card" label header |
| `19-cards-pc-world-mastercard.png` | Cards | Repeated reward banner and action buttons; next offer card |
| `20-cards-best-travel-platinum.png` | Cards | "Best travel card" label; pre-qualified premium card with a large first-year value |
| `21-cards-quicksilver-approval-chance.png` | Cards | Offer card showing "Excellent approval chance" instead of "pre-qualified" |
| `22-cards-amex-gold.png` | Cards | Offer card without a ribbon header; reward banner repeated per card |
| `23-cards-compare-tray-added.png` | Cards | Compare selection: "Added ✓" grey button state; sticky tray "Clear / Compare 2 cards" above the tab bar |
| `24-cards-compare-side-by-side.png` | Cards › Compare | Two-column comparison: approval chance, annual fees, interest rates, highlights, rewards; remove (×) per card |
| `25-recommend-browse-categories.png` | Recommend | Navy header with category tiles (Personal loans, Credit cards, Auto loans, Mortgages, Money, Build, Insurance); "High approval chance" carousel |
| `26-recommend-auto-loans-empty-credit-builder.png` | Recommend › Auto Loans | Zero-results empty state that cross-sells Credit Builder ("Build your credit history") |
| `27-recommend-mortgage-rate-form.png` | Recommend › Mortgages | Partner-styled rate form (different blue, square buttons, outlined fields); floating "Contact a broker" button |
| `28-recommend-mortgage-results.png` | Recommend › Mortgages | Rate results list (102 options) "powered by Homewise" |
| `29-recommend-mortgage-disclosure.png` | Recommend › Mortgages | Rate disclaimer, advertiser disclosure and broker licensing text |
| `30-account-settings-sheet-top.png` | Settings (gear, top right of dashboard) | Full-height modal sheet with close (×). Serif "Account Settings" title, then name and email. Teal-outlined referral card. Rows: Edit Your Profile, Preferences, Wallet, Login and Security, Language, Help Center, Refer a friend |
| `31-account-settings-sheet-bottom.png` | Settings, scrolled | Same rows, then text links (Rate the app, Blog, Privacy policy, Terms of use), Logout, and app version |
| `32-credit-overview-score-history.png` | Dashboard › View your credit factors | Sticky navy banner "Compare personalized product recommendations…" with a grey "View Offers" button; "Back to dashboard" text link; "Here's your credit overview"; last and next update dates; large score with "Excellent / Down 1 point"; score-history line chart (Sep 2026 to Today, 740–800 axis, tooltip with yesterday’s score); "Score calculated using ERS 2.0 ⓘ" |
| `33-credit-factors-top.png` | Credit overview, scrolled | "What's impacting your score": factor cards with name, ⓘ, value, a status chip (grey "no change" or yellow "Increased by 2%"), and View details. Shows Missed payments, Credit utilization, Derogatory marks, Avg. credit age, Total accounts |
| `34-credit-factors-bottom.png` | Credit overview, bottom | Remaining factor cards: Total accounts, Hard inquiries |
| `35-factor-detail-missed-payments.png` | Credit overview › Missed payments › View details | "Back to summary"; title with ⓘ; two stats (count, "Score impact: High ⓘ"); 3-step Good / Fair / Needs work scale with thresholds (0 / 1 / 2+), active step filled teal; "What to know" tip panel (light blue, left accent bar, lightbulb) with bullets and a "Learn more" link |
| `36-factor-detail-credit-utilization.png` | Credit utilization › View details | Same header; scale 1–30% / 31–50% / 51%+; "Accounts total" card with progress bar, total balance and total limit, and a success note ("Great work keeping… under 30% and your total balance under $[redacted]"); "What to know" panel. Recommend tab shows a red badge (6) |
| `37-factor-detail-avg-credit-age.png` | Avg. credit age › View details | "Score impact: Medium"; scale with "Needs work" filled red (0–5 years); plain sections "What is average credit age?" and "How to improve" |
| `38-score-range-info-modal.png` | Dashboard › ⓘ next to "Your score is excellent" | Centred modal over a dimmed screen, with a blue × close. "About credit score range": "760 to 900: Excellent", a line about low-risk borrowers, "Calculated with ERS 2.0" (a legal-toned paragraph saying the score "may not be the same score used by third parties", for "your own educational use"), and a "Learn more about credit scores" link |

**Not captured, by choice:** Credit Builder and Rent Advantage member screens. Junaid has no subscription and won't sign up, so the hub is designed from Borrowell's help-centre steps and public product pages (see the decision log in the report).

**Still worth capturing (free, no sign-up):** Edit Your Profile › Deactivation (stop before confirming), Wallet, Preferences, and the Credit Builder intro reached from Recommend › Build (stop before any agreement or payment).

## UI patterns to reuse

The colours below were sampled from the screenshots, so treat them as close approximations rather than official tokens.

| Role | Sampled value | Where |
|---|---|---|
| Header / brand navy | `#17267B` | Top app bar, report headers |
| Primary action blue | `#304FFF` | Filled pill buttons, text links, active tab |
| Page background | `#EDF0FF` | Behind cards |
| Card surface | `#FFFFFF` | All content cards |
| Heading text | `#262625` | Card titles |
| Body / secondary text | `#4D4B4A` | Supporting copy |
| Inactive tab | `#73716F` | Bottom tab labels and icons |
| Score / positive green | `#089F72` | Score gauge |
| Approval / "Open" teal | `#3BA9AA` to `#4BA2A5` | "Excellent approval chance", Open status |
| Negative red | `#D52F36` (text), `#AF272D` on `#FAE8E9` (pill) | Closed status, score-drop pill |
| Warning | `#FFFBE5` fill | Utilization alert banner |
| Pre-qualified banner | `#E4FFFD` fill | Loan pre-qualified strip |
| Promo navy | `#110A9C` | Reward-bonus card |

**Type:** a humanist sans that appears to be Lato (unconfirmed). Titles are bold and sentence case. Primary button labels are uppercase and medium weight, and text links are uppercase with wide letter-spacing (e.g. "VIEW YOUR CREDIT FACTORS").

**Components:**
- **Bottom tab bar:** five tabs (Dashboard, Report, Loans, Cards, Recommend). Icons are outlined; the active tab is blue.
- **App bar:** navy, with a "Borrowell" wordmark on the left and Gift, Wallet (with a red dot) and Settings on the right.
- **Cards:** white, with a large radius (about 20 pt), a hairline border and generous padding. Card sections are split by a full-width divider with a centred text link below it.
- **Buttons:** primary is a full-width pill, about 56 pt tall, solid blue with white uppercase text. Secondary is an outlined pill. Tertiary is an uppercase text link.
- **Carousels:** "Showing 1 of N" counter on the right of the section title, with dot pagination.
- **Status:** coloured words (Open in teal, Closed in red) rather than chips. Small chips are used for score change and countdown ("Ends Nov 27").
- **Data grids:** two-column label-over-value grid on a grey inset (APR, Amount, Payment est., Term).
- **List rows:** title, then "Reported: date" on the next line, value and status on the right, expand chevron.
- **Disclosure pattern:** "Sponsored ⓘ" label and an "Ad disclosure" link at the top right of each marketplace tab.
- **Offer card (Cards tab):** optional ribbon header (purple promo text, or a lilac label such as "Best rewards card"), centred product name and card art, a teal "You're pre-qualified!" strip or "Excellent approval chance" line, a Highlights / Rates & Fees segmented tab, icon rows (yellow reward icon, green $ icon), then a filled primary button above two outlined secondary buttons.
- **Selection state:** an outlined secondary button turns into a grey filled "Added ✓" pill. A sticky bottom tray (Clear / Compare N cards) appears above the tab bar.
- **Comparison table:** lilac section header rows with icons; two value columns divided by a navy rule.
- **Category tiles:** pastel square tiles with large line icons on the navy header (Recommend tab).
- **Empty state:** illustration, plain-language headline, and a cross-sell card with a primary button (screen 26).
- **Partner-embedded screens** (mortgages, 27–29) use a different visual language (a different blue, square buttons, outlined fields). Don't copy them as Borrowell patterns.

## Observations that connect to the research

These are first-hand readings of the screens. Each links to a theme in `research/borrowell-pain-point-audit.html`.

1. **Offers outnumber the score on the dashboard.** The score is one card. Below it are a rating prompt, a reward offer, a profile prompt, a pre-qualified card offer, an 8-item offer carousel, recommendations, a notifications prompt and a 3-item offer carousel. This fits the "upsell and ad clutter" complaints, including the request to remove the giant APPLY NOW button.
2. **Approval language is prominent.** "You're pre-qualified!", "Approval Chance: Excellent" and "Good approval chance" sit on sponsored offers, including a 34.99% APR loan. This is the same language behind the "excellent chance, then declined" complaints.
3. **The score source is easy to miss.** The dashboard says "Your score is excellent" with only an ⓘ. The source appears in two quieter places: "Score calculated using ERS 2.0 ⓘ" in small grey text under the history chart (screen 32), and "ERS 2.0 … provided by EQUIFAX" in the Report tab footer (screen 07). The dashboard ⓘ does open an explanation (screen 38), but only as the second section of a score-range modal, in legal language ("may not be the same score used by third parties"). It never names TransUnion, never says a gap is normal, and never explains why scores differ. This fits the "why is my score different?" theme. *(Corrected twice: after screens 32–34, because ERS 2.0 also appears under the chart, and after screen 38, because an earlier version said nothing in the app mentions other scores.)*
4. **The rating prompt asks happy members first.** "It's great!" is the filled primary button and "Not really" is outlined. That is a common pattern for sending satisfied users to the App Store, and it may help explain why store ratings (4.7–4.8★) sit well above the tone of the written reviews. This is a hypothesis, not confirmed.
5. **No visible home for paid products.** None of the five tabs mentions Credit Builder or Rent Advantage. Credit Builder appears only as a sign-up cross-sell: the "Build" tile under Recommend, and the zero-results Auto Loans screen (26). Managing it is reached through Settings, which isn't captured yet. This supports the case for a "Manage my membership" hub.
6. **Pre-qualified is the default label on the Cards tab.** Nearly every card shown carries "You're pre-qualified!", and the comparison view puts "Approval chance" in the first row. The same $25 reward banner repeats under every card. This deepens the "excellent chance, then declined" and upsell themes.
7. **Reusable for the membership hub:** the Highlights / Rates & Fees tabs (for "Your plan / What happens if you cancel"), the comparison table (for plan vs pause vs cancel), the "Added ✓" selection state, and the sticky bottom tray (for a confirm-cancel action).
8. **Good patterns to keep.** The dispute card states plainly that Borrowell can't change bureau data and links to Equifax. The Inquiries header explains hard inquiries in plain language. "Next in 6 days" sets update expectations.
9. **Account Settings has no subscriptions entry.** The settings sheet lists profile, preferences, wallet, security, language, help and referrals. There is no "Subscriptions", "My products" or "Billing" row. Per the help centre, a paying member manages Rent Advantage from its own dashboard's gear icon and cancels Credit Builder by contacting support. A "Manage my membership" row here is the natural entry point for the hub.
10. **The settings sheet uses a serif display title** ("Account Settings"), unlike the sans titles elsewhere. Keep using it for sheet-level titles so new screens match.
11. **The score change isn't connected to its cause.** The overview says "Down 1 point", but the factor cards sit far below the chart and only one of six shows a change ("Credit utilization 4%, Increased by 2%"). Nothing says "this is the likely reason your score moved", so members have to make the link themselves. This is exactly where the runner-up project, a score-change explainer, would sit.
12. **The credit overview looks different from the rest of the app.** It has no navy app bar, uses a "Back to dashboard" text link instead of a nav back arrow, a grey "View Offers" button that matches no other button style, and a sticky offers banner. This is consistent with a web page embedded in the app, which some Google Play reviewers complained about in 2025 ("the app isn't even an app", Google Play, May 2025, review ending 2b525184; similar Jun 2025 …260a6ad4). That's an inference from the visuals, not confirmed.
13. **Chart details:** the axis labels (800 / 770 / 740) sit under the tooltip line, so "770" is partly hidden. The history covers only about three months. The y-axis range (740–800) makes small moves look large.
14. **Borrowell already rates each factor's "Score impact"** (High for missed payments and utilization, Medium for credit age; screens 35–37), and shows a Good / Fair / Needs work scale with thresholds. The score-change explainer can rank changes using this existing data instead of inventing a new model, and reuse the scale and the "What to know" panel.

## Full dashboard inventory (screens 39–42, captured 21 Nov 2026, 11:02)

| File | What it shows |
|---|---|
| `39-dashboard-full-1-feedback-reward-profile.png` | Feedback prompt ("How are you enjoying the app?"), $25 reward-bonus card with GET STARTED and "*Conditions apply", "Tell us about yourself" profile card |
| `40-dashboard-full-2-prequalified-updates-limited-offers.png` | "You've been pre-qualified!" card offer with APPLY NOW, "You have a fantastic credit score!" with VIEW UPDATES (2), "Limited-time offers · Showing 1 of 8" |
| `41-dashboard-full-3-recommendations-notifications-more-offers.png` | "Recommendations" with VIEW ALL, "Get notifications to stay informed" with GET NOTIFICATIONS, "More offers · Showing 1 of 3" |
| `42-dashboard-full-4-sponsored-offer-explore-categories.png` | Sponsored card offer ("Approval Chance: Excellent", fees and rates), carousel dots, "Explore all your offers" with 6 category tiles (Loans, Credit Cards, Auto Loans, Mortgages, Money, Insurance) |

15. **The dashboard has 11 modules below the app bar:**
    1. Score card
    2. Feedback prompt
    3. $25 reward bonus
    4. Profile prompt
    5. Pre-qualified offer
    6. Report updates
    7. Limited-time offers (8)
    8. Recommendations
    9. Notifications prompt
    10. More offers (3)
    11. Explore categories (6)

    Six of the 11 sell products. They use at least four different offer-card layouts. Three separate "see more" entries (Recommendations, More offers, Explore) lead to overlapping places. Module order also differs between captures (compare screens 01–04 with 39–42), so the order appears to be personalised or rotated.
16. **Raw formatting shows in a live offer card.** The sponsored offer reads "\*\*Exclusive Offer:\*\*Get $50 Cashback¹", with the markdown asterisks visible and no space after the colon (screens 04, 41, 42). It's a small content bug, but it undercuts trust on a money screen.
