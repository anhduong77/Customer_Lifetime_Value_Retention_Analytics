# Customer Lifetime Value & Churn Analytics: Findings and Campaign Recommendations

*Online Retail II (UCI), 2009–2010 · Nov 27, 2026*

## Summary

**Goal: +2.6% gross profit (about £69k a year) and +4% revenue**, by protecting the top accounts, winning back lapsed high-value buyers, and getting new customers to a second order. This is an estimate from the data and stated assumptions; A/B tests confirm it.

Structure of this report: **Descriptive → Diagnostic → Predictive → Prescriptive → Business impact**.

## The data

One year (Dec 2009 – Dec 2010) of invoices from a UK online gift wholesaler: **4,314 customers, 19,215 invoices, £8.83M revenue**. Rows without a customer ID and cancelled invoices were removed (77.6% of rows kept).

## 1. What happened? (Descriptive)

*Chart: monthly revenue, 13 months (see `notebook.ipynb`).*

Customers were split into six segments by how **recently**, how **often** and how **much** they buy (RFM).

*Chart: RFM segments of 4,314 customers (`notebook.ipynb`, section 10). Champions are 26.4% of customers but 67.3% of revenue.*

- **Champions are few but carry the business.** They order every ~40 days and buy ~95 different products, far wider than anyone else.
- **Takeaway:** protect Champions, and push every other segment toward Champion behaviour (order more often, buy a wider range).

## 2. Why? (Diagnostic)

- **Customers leave after the first order.** 33% bought only once; only half come back within 90 days.
- **The best buyers went quiet.** At Risk customers had the highest order value (~£334) but stopped buying during the peak season, likely switching supplier. The top 100 of them hold 52% of the segment's revenue.
- **Revenue depends on few accounts.** Half of Champion revenue comes from the top 10% of Champions.

**Why a model is needed:** segments only describe the past. To decide where to spend, we need to know what each customer will be worth **in the future**, and which ones are likely to stay.

## 3. What happens next? (Predictive)

**Customer value (CLV) = expected number of purchases × expected value per purchase**, forecast per customer for the next 12 months (BG/NBD and Gamma–Gamma models).

- **Is it reliable?** Tested on 173 days the model had not seen, it explains 72% of the differences in revenue between customers (a simple "same as last period" rule explains none). It ranks customers well but runs ~16% low in the peak season, so it is used to **rank**, not as a sales target.
- **What it says:** total 12-month value ≈ £8.6M; the top 20% of customers hold 61% of it.

*Chart: predicted CLV vs past revenue (`notebook.ipynb`, sections 10 and 16.3).*

**Who stays loyal (Kaplan–Meier curves).** The curve shows the share of customers who have bought again t days after an order; the faster it rises, the more loyal the group.

*Chart: Kaplan–Meier curves of time to next purchase by purchase order (`notebook.ipynb`, section 15).*

- **Each order builds the habit.** Half come back within 96 days after the 1st order, 62 after the 2nd, 14 after the 6th. The 1st → 2nd order is the critical step.
- **A bigger, broader first order means a more loyal customer** (it signals a shop restocking a range, not a one-off gift).
- **At Risk is still winnable:** 55% bought again within 90 days of 31 Aug 2010, more than New (49%) or Potential (45%). Champions: 81%. Country makes no difference.

## 4. What should we do? (Prescriptive)

| Segment | Campaign | Success measure |
| --- | --- | --- |
| Champions | Key-account care for top CLV accounts (tiered prices, priority delivery, named contact); alert when one goes 2× their usual gap without ordering | Share still buying |
| At Risk | Personal call + tailored offer to the top 100; automated win-back email for the rest, before the autumn peak | Share who return; revenue recovered |
| New & Potential | £5 voucher for the 2nd order, 30–60 days after the first; suggest bundles on the first order | 2nd order within 60 days |
| Loyal | Reorder reminders timed to each customer; suggest products Champions buy | Days between orders |
| Hibernating | Automated emails only | Cost per reactivated customer |

**The voucher, tested before rollout (simulated A/B test on 2,734 new customers):**

- A test with ~1,370 customers per group detects the effect when it is 16% or more; if the voucher lifts repeat orders by +15%, the test catches it 72% of the time.
- Break-even at a 30% margin: £5 voucher needs +4%, £10 needs +7%, £20 needs +15%, so **start with £5**.
- Measure the share who come back, not revenue (revenue varies too much to show a significant change).

## 5. Business impact

**The four campaigns together are expected to add about £355k revenue (+4.0%) and £69k gross profit (+2.6%) a year**, against last year's £8.83M revenue and £2.65M gross profit (at a 30% margin).

| Campaign | Key assumption | Extra revenue / year | Extra gross profit / year, after campaign cost |
| --- | --- | --- | --- |
| 2nd-order voucher (£5) | ~3,600 new customers a year; +15% come back (the effect used in the test); a returning customer spends £542 in 60 days | £93k | £21k |
| At Risk win-back | Calls bring back 15 of the top 100 who would otherwise not return, buying as before (~£5.9k a year each); cost £40 per call + 10% discount | £88k | £14k |
| Champions care | Saves 2% of Champion revenue (£5.95M) that would otherwise be lost; cost 5% discount + £10k account management | £119k | £20k |
| Loyal reminders | Loyal customers order 5% more often (on £1.1M); cost 5% cross-sell discount | £55k | £14k |
| **Total** | | **£355k (+4.0%)** | **£69k (+2.6%)** |

If every campaign delivers only half the assumed effect, the gain is about £29k (+1.1% gross profit). These are planning estimates: each line becomes a measured number once its campaign runs with a control group.
