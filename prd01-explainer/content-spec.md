# PRD 01 content spec: Score Change Explainer

All copy is a draft for the concept. Rules come from PRD 01 (R1–R7). Persona data is invented.

## Voice rules

1. **Say "likely" or "may have".** Never state a cause as certain. Borrowell can see factor changes, not the scoring model.
2. **Lead with what changed, then why it matters, then one thing the member can do.** One sentence each.
3. **Use plain words.** Say "credit usage", with "(utilization)" only on first mention in detail views. Say "late payment", not "derogatory".
4. **Educate, don't advise.** Write "Usage under 30% tends to help", not "Pay $500 to gain 20 points".
5. **Never blame.** Write "A late payment was reported", not "You missed a payment".
6. **Reading level:** Grade 8 or below.

## Factor-to-copy matrix

**Ranking:**
1. Rank first by Borrowell's existing "Score impact" label for each factor (High > Medium > Low; seen on factor detail screens 35–37).
2. Within the same label, use this order: missed payments > derogatory marks > credit usage > hard inquiries > new accounts > credit age. This order is a hypothesis to confirm with data.

| Factor | Change | Row title | One-line explanation | Tip (R7, P1) |
|---|---|---|---|---|
| Missed payments | +1 | A late payment was reported | Payments 30+ days late can lower scores more than any other factor. | If it's a mistake, you can dispute it with Equifax. |
| Derogatory marks | +1 | A new collection or public record | These can stay on your report for several years. | Check the details; dispute anything you don't recognise. |
| Credit usage (utilization) | Up | Credit usage went up to {x}% | Your balances are higher compared with your limits. Usage above 30% often lowers scores. | Paying before your statement date lowers the balance that gets reported. |
| Credit usage | Down | Credit usage went down to {x}% | Lower balances compared with your limits usually help. | — |
| Hard inquiries | +1 | {Lender} checked your credit | A lender checks your credit when you apply. The effect is usually small and short-term. | Spacing out applications can help. |
| Total accounts | +1 | A new account was opened | New accounts can lower your average credit age for a while. | — |
| Total accounts | −1 | An account was closed | Closing a card can raise your usage, because you have less available credit. | — |
| Avg. credit age | Up | Your credit history got older | Longer history usually helps over time. | — |

## State copy (R1, R4)

| State | Dashboard pill | Dashboard row | Link |
|---|---|---|---|
| Score dropped | ↓ 14 pts (red) | **Most likely:** credit usage went up to 34%. *+1 more change* | SEE WHY YOUR SCORE MOVED |
| Score rose | ↑ 9 pts (green) | **Most likely:** credit usage went down to 8%. | SEE WHY YOUR SCORE MOVED |
| No change | No change (grey) | No change since Nov 13. Small moves week to week are normal. | VIEW YOUR CREDIT FACTORS |
| Factor changed, score held | No change (grey) | Credit usage went up 2%, but your score held steady. Not every change moves your score. | SEE WHAT CHANGED |
| Big drop (≥30) | ↓ 41 pts (red) | **Most likely:** a late payment was reported on Northline Visa. Check your report for anything you don't recognise. | SEE WHY YOUR SCORE MOVED |
| Unavailable / 0 | — | We couldn't get your score from Equifax this week. This doesn't mean your credit changed. We'll try again Nov 27. | CONTACT SUPPORT |
| First score | — | This is your first score. We'll explain any changes after your next update on Nov 27. | LEARN WHAT SHAPES YOUR SCORE |

## Bureau sheet (R3)

- **Title:** Why your bank's score may be different
- **Body:**
  1. Canada has two credit bureaus: Equifax and TransUnion.
  2. Borrowell shows your **Equifax** score (model: ERS 2.0).
  3. Many banks and apps show your **TransUnion** score, or use a different scoring model.
  4. Each bureau gets slightly different information at different times, so a gap is normal and doesn't mean anything is wrong.
  5. Lenders choose which bureau and which score to use.
- **Footer:** See something on your report that looks wrong? FILE A DISPUTE WITH EQUIFAX
- **Note:** no gap range is quoted until Borrowell confirms one with data (PRD 01 open question).

## Assumptions in the prototype

- **Band labels:** 300–559 Poor, 560–659 Fair, 660–724 Good, 725–759 Very good, 760–900 Excellent. Source: Borrowell's own published ranges (borrowell.com/blog/what-is-a-good-credit-score, checked 22 Nov 2026), which match Equifax Canada's guidance. *(Corrected 22 Nov 2026; earlier marked as assumed.)*
- **Invented data:** the lender names (Northline Bank, Northline Visa) and every number.

---

# v2 copy (21 Nov 2026)

v1 added the explainer inside the current layout. v2 keeps Borrowell's colours, type and components, but changes the hierarchy and rewrites the copy. All three versions stay in the prototype (toggle: Current app / v1 / v2).

## Copy principles added in v2

1. **Plain names first, bureau terms second.** "Credit usage" with "Credit utilization" beside it; "Late payments" (Missed payments); "Credit checks" (Hard inquiries); "Open accounts" (Total accounts); "Credit age" (Average credit age). Members recognise the plain name; the bureau term connects to their report.
2. **Say "likely" once per surface** (the "Most likely first" caption, the change line), not on every row.
3. **Lead with the change, then the number, then the context:** "Credit balances went up" → "34% of your limits · up from 6%".
4. **Impact as an eyebrow, not an alarm.** "HIGH IMPACT" or "LOW IMPACT", using Borrowell's own labels, replaces "LIKELY BIGGEST FACTOR".
5. **Show good news.** "No change" is its own group with green checks, not a collapsed row.
6. **Make guidance concrete without advising:** "To get under 30%, total balances need to be below $7,650, about $1,020 less than now."
7. **Shorter sentences.** Most explanations are 9–14 words, down from 18–22.

## v1 → v2 copy table

| Surface | v1 | v2 |
|---|---|---|
| Home greeting | Welcome, Maya | Hi, Maya |
| Score status | Your score is very good | (band shown inside the meter) Very good |
| Change | ↓ 14 pts (pill beside the gauge) | ↓ 14 pts since Nov 13 (chip under the number) |
| Source | Updated Nov 20 • Next in 6 days | Equifax score · Updated Nov 20 · Next Nov 27 ⓘ |
| Card title | (row inside the score card) | What changed · Most likely first |
| Change row 1 | **Most likely:** your credit usage went up to 34%. | HIGH IMPACT · **Credit balances went up** · 34% of your limits · up from 6% |
| Change row 2 | +1 more change · Northline Bank checked your credit | LOW IMPACT · **New credit check** · Northline Bank · Nov 12 |
| Home link | SEE WHY YOUR SCORE MOVED | See full breakdown › |
| Overview title | Here's your credit overview | Score breakdown (nav title) |
| Section | Why your score moved · vs. Nov 13 | What moved your score · Most likely first |
| Unchanged | 4 other factors: no change ▾ | No change · 4 of 6 · ✓ Late payments 0 › … |
| Tip | ONE THING YOU COULD DO · Paying your card before the statement date lowers the balance that gets reported. | Tip · Paying before your statement date lowers the balance that's reported. |
| Bank link | Why is my bank's score different? | (unchanged, moved to the end group) |
| Feedback | Was this helpful? | Did this explain your score? |
| Detail header | Credit utilization · CREDIT UTILIZATION 4% · SCORE IMPACT High | CREDIT USAGE · Credit utilization · **34%** [Fair] · High impact on your score |
| Detail change | Changed since Nov 13: 6% → 34% of your total limit. This is likely the biggest reason your score moved. | Changed since Nov 13 · likely a reason your score moved · **34% of your limits · up from 6%** |
| Sheet | 4 numbered sentences | Picture of two bureaus · "Three reasons scores differ": Different bureaus / Different formulas / Different dates · "Which one do lenders use?" |
| Unavailable | We couldn't get your score from Equifax this week. This doesn't mean your credit changed. | (same; it already tested well against the review complaint) |
| First score | This is your first score. We'll explain any changes after your next update on Nov 27. | Welcome! We'll show what changed after your next update on Nov 27. |
