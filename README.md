# Customer Lifetime Value Prediction & Churn Analytics: Findings and Campaign Recommendations

*Online Retail II (UCI), 2009–2010 · Nov 27, 2026*

## Objective

**To improve profit margin by predicting the CLV of each customer and proposing the right action for each segment.**


## Summary

**If we do nothing, next year's revenue falls about 2% (to £8.64M), led by Champions (−13%) and At Risk (−26%). With the four campaigns, revenue is about £355k (+4.1%) and gross profit about £69k (+2.7%) higher than doing nothing.** These are estimates from the models and stated assumptions; A/B tests confirm them.

![Structure of this report: Descriptive, Diagnostic, Predictive, Prescriptive](figures/flow_report_structure.svg)

## The data

One year (Dec 2009 – Dec 2010) of invoices from a UK online gift wholesaler: **4,314 customers, 19,215 invoices, £8.83M revenue**. Rows without a customer ID and cancelled invoices were removed (77.6% of rows kept).

## How to read the notebook

`notebook.ipynb` holds the code and charts behind every number in this report. It has three parts that follow the report's sections:

| Report section | Notebook part | Notebook sections |
| --- | --- | --- |
| 1. What happened? 2. Why? | Part 1. Exploratory analysis | 1–6 cleaning and monthly revenue; 7–11 RFM segments; 12 where customers are lost; 13 recommendations per segment |
| 3. What happens if we do nothing? | Part 2. Modelling and evaluation | 14 purchase forecast (BG/NBD); 15 time to churn (Kaplan–Meier); 16 value per purchase and CLV (Gamma–Gamma); 17 model accuracy |
| 4. What happens if we act? 5. Business impact | Part 3. From model to action | 18 simulated A/B test, power and break-even; 19 rollout plan |

Each notebook section starts with a short note on what it does, and the *Observations* cells sum up its findings. Run it top to bottom with the `.venv` kernel (about 1–2 minutes).

## 1. What happened? (Descriptive)

![Monthly revenue, Dec 2009 to Dec 2010](figures/monthly_revenue.svg)

**How to read the chart:** each bar is one month's revenue in pounds (£k = thousand pounds), after removing cancelled orders and rows without a customer ID. Blue bars are the peak season (Sep–Nov 2010). The last bar is small only because the data stops on 9 Dec 2010. **What it shows:** sales sit around £0.6M a month until August, then nearly double in Sep–Nov. The business leans on the autumn peak, so campaigns should start before September.

Customers were split into six segments by how **recently**, how **often** and how **much** they buy (RFM).

![Share of customers and share of revenue by RFM segment](figures/segment_share.svg)

**How to read the chart:** for each segment, the grey bar is its share of all 4,314 customers and the blue bar is its share of total revenue (£8.83M). A blue bar longer than the grey one means the segment brings in more money than its size. **What it shows:** Champions are about 1 in 4 customers but bring in 2 of every 3 pounds. Hibernating is also 1 in 4 customers but brings in only 4% of revenue.

- **Champions are few but carry the business.** They order every ~40 days and buy ~95 different products, far wider than anyone else.
- **Takeaway:** protect Champions, and push every other segment toward Champion behaviour (order more often, buy a wider range).

## 2. Why? (Diagnostic)

**Customers leave after the first order.** 33% of customers bought only once. Only half come back within 90 days of their first order, and the chance of coming back rises with every order.

![Share of customers who place their next order within 90 days, by order number](figures/next_order_by_order_number.svg)

**How to read the chart:** each bar is one order number: every customer's 1st order, their 2nd order, and so on. Its height is the share of customers who placed their **next** order within 90 days. **n = number of customers** who placed that order at least 90 days before the data ends, so all of them had 90 days to come back. **What it shows:** the lowest bar is the first one: 51% come back after their 1st order, against 65% after the 2nd and 89% after the 6th. Getting the 2nd order is the weakest point.

**The best buyers went quiet.** At Risk customers spend about £334 per order, as much as Champions (£331), but stopped buying just as the peak season began, likely switching supplier.

![Monthly revenue from today's At Risk customers, Dec 2009 to Dec 2010](figures/at_risk_monthly_revenue.svg)

**How to read the chart:** each bar is the revenue, in thousand pounds (£k), that the 593 customers who are At Risk today brought in each month. The shaded months are the peak season. The dashed line is their average month before they stopped. **What it shows:** this group bought steadily, about £113k a month, and £147k in September, then nothing from October. A customer is At Risk precisely because they have not bought lately, so the empty months are expected. The point is what was lost: in the months when everyone else spent the most, this group spent nothing.

**Revenue depends on few accounts.**

![Share of segment revenue brought in by the top x% of customers, Champions and At Risk](figures/revenue_concentration.svg)

**How to read the chart:** the customers of each segment are lined up from the biggest spender to the smallest. A point on the line reads: the top x% of customers (across) bring in y% of the segment's revenue (up). The dashed diagonal is what it would look like if every customer spent the same; the higher a line bows above it, the more the revenue sits with a few customers. **What it shows:** the top 10% of Champions (114 customers) bring in 56% of Champion revenue, and the top 100 At Risk customers bring in 52% of At Risk revenue. Losing a handful of these accounts costs as much as losing hundreds of small ones, so they are the ones to call personally.

**Why a model is needed:** segments only describe the past. To decide where to spend, we need to know what each customer will be worth **in the future**, and which ones are likely to stay.

## 3. What happens if we do nothing? (Predictive)

The models forecast each customer's next 12 months **if nothing changes**: expected number of purchases × expected value per purchase (BG/NBD and Gamma–Gamma), plus the chance of buying again within 90 days (Kaplan–Meier).

| Segment | Revenue, last 12 months | Forecast, next 12 months | Change | Not back within 90 days |
| --- | --- | --- | --- | --- |
| Champions | £5.95M | £5.15M | **−13%** | 19% |
| At Risk | £1.13M | £0.83M | **−26%** | 45% |
| Loyal | £1.11M | £1.11M | 0% | 30% |
| New & Potential | £0.30M | £0.96M | up (only part of a year so far) | 51–55% |
| Hibernating | £0.35M | £0.59M | up (model too optimistic) | 63% |
| **Total** | **£8.83M** | **£8.64M** | **−2%** | |

- **The biggest loss is where the money is:** Champions and At Risk together lose about £1.1M of revenue a year if left alone.
- **Half of new customers never place a 2nd order**, so the gains from New & Potential stay small unless they come back.
- **The real drop is likely larger:** the model assumes almost no one leaves for good, so it overstates inactive customers (e.g. Hibernating).
- **Is it reliable?** On 173 days it had not seen, it explains 72% of the revenue differences between customers (a "same as last period" rule explains none). It ranks customers well but runs ~16% low in peak season.

![Share of past revenue vs share of forecast 12-month CLV by segment](figures/clv_vs_past.svg)

**How to read the chart:** the grey dot is a segment's share of last year's revenue; the blue dot is its share of the revenue forecast for the next 12 months (CLV). A dot moving right means the segment becomes more important; "×3" means its share triples. **What it shows:** Champions still hold most of the future value (60%), but less than last year (67%). At Risk shrinks from 13% to 10%. New and Potential grow 3–5× only because they started buying recently and have not had a full year yet.

**Who stays loyal (Kaplan–Meier curves).** The curve shows the share of customers who have bought again t days after an order; the faster it rises, the more loyal the group.

![Kaplan–Meier curves of time to next purchase by purchase order](figures/km_by_purchase_order.png)

**How to read the chart:** the top panel shows the share of customers who have already placed their next order t days after a purchase (higher = better). The bottom panel shows the same thing from the other side: the share who have not come back yet (lower = better). Each colour is a purchase number: after the 1st, 2nd, 3rd–5th or 6th-or-later purchase. **n = number of purchases** in that group (not customers, not pounds). The dotted line at 113 days is where we treat a customer as lost.

- **Each order builds the habit.** Half come back within 96 days after the 1st order, 62 after the 2nd, 14 after the 6th. Losing a customer is most likely between the 1st and 2nd order.
- **A bigger, broader first order means a more loyal customer** (a shop restocking a range, not a one-off gift).
- **At Risk is still winnable:** 55% did come back within 90 days, more than New or Potential, so acting now pays off. Country makes no difference.

### Which customers stay longer?

![Kaplan–Meier curves of customer lifetime by first order value, number of products in the first order, and country](figures/km_first_order.png)

**How to read the chart:** each line is a group of customers, and its height is the share of them still buying (S(t)) t days after their first order. A customer counts as lost after 113 days with no purchase. Higher line = customers stay longer. "Median" first order value = **£301**; median number of different products in the first order = **19**; **n = number of customers** in the group.

- **Customers whose first order is £301 or more stay longer.** After 250 days, 71% of them are still buying, against 61% of those whose first order was under £301.
- **Customers who buy 19 or more different products in their first order also stay longer:** 71% still buying after 250 days, against 61% for fewer than 19 products.
- **Country makes no difference:** 66% of UK customers and 64% of customers outside the UK are still buying after 250 days.
- **Most of the gap appears right after the first order:** 23% of customers with a small first order never come back, against 13% of those with a big one. So the first order is the moment to act: suggest bundles, then send the 2nd-order voucher.
- Big orders usually contain many products, so these two groups are mostly the same customers. Do not add the two effects together.

## 4. What happens if we act? (Prescriptive)

| Segment | Treatment | Next 12 months: do nothing → with treatment | Success measure |
| --- | --- | --- | --- |
| Champions | Key-account care for top CLV accounts (tiered prices, priority delivery, named contact); alert when one goes 2× their usual gap without ordering | £5.15M → £5.27M (**+£119k**): keeps 2% of revenue that would be lost | Share still buying |
| At Risk | Personal call + tailored offer to the top 100; automated win-back email for the rest, before the autumn peak | £0.83M → £0.92M (**+£88k**): 15 more of the top 100 come back | Share who return; revenue recovered |
| New & Potential | £5 voucher for the 2nd order, 30–60 days after the first; suggest bundles on the first order | £0.96M → £1.06M (**+£93k**): repeat rate 32% → 36% | 2nd order within 60 days |
| Loyal | Reorder reminders timed to each customer; suggest products Champions buy | £1.11M → £1.16M (**+£55k**): order 5% more often | Days between orders |
| Hibernating | Automated emails only | Not counted (low cost, low value) | Cost per reactivated customer |
| **Total** | | **£8.64M → £9.00M (+£355k, +4.1%)** | |

**The voucher, tested before rollout (simulated A/B test on 2,734 new customers):**

- A test with ~1,370 customers per group detects the effect when it is 16% or more; if the voucher lifts repeat orders by +15%, the test catches it 72% of the time.
- Break-even at a 30% margin: £5 voucher needs +4%, £10 needs +7%, £20 needs +15%, so **start with £5**.
- Measure the share who come back, not revenue (revenue varies too much to show a significant change).

## 5. Business impact

**Compared with doing nothing, the four campaigns add about £355k revenue (+4.1%) and £69k gross profit (+2.7%) a year** (do-nothing forecast: £8.64M revenue, £2.59M gross profit at a 30% margin). They turn a 2% revenue decline into a 2% rise over last year.

| Campaign | Key assumption | Extra revenue / year | Extra gross profit / year, after campaign cost |
| --- | --- | --- | --- |
| 2nd-order voucher (£5) | ~3,600 new customers a year; +15% come back (the effect used in the test); a returning customer spends £542 in 60 days | £93k | £21k |
| At Risk win-back | Calls bring back 15 of the top 100 who would otherwise not return, buying as before (~£5.9k a year each); cost £40 per call + 10% discount | £88k | £14k |
| Champions care | Saves 2% of Champion revenue (£5.95M) that would otherwise be lost; cost 5% discount + £10k account management | £119k | £20k |
| Loyal reminders | Loyal customers order 5% more often (on £1.1M); cost 5% cross-sell discount | £55k | £14k |
| **Total** | | **£355k (+4.1%)** | **£69k (+2.7%)** |

If every campaign delivers only half the assumed effect, the gain is about £29k (+1.1% gross profit). These are planning estimates: each line becomes a measured number once its campaign runs with a control group.
