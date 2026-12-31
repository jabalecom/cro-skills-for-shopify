# Calculation

You can do all of this by hand. The figures in the examples are made up.

## Three results

Sales are about sessions x conversion rate x average order value.

| Number | Before | Now | Now divided by before |
|---|---|---|---|
| Sessions | 10,000 | 9,500 | 0.95 |
| Conversion rate | 2.0% | 1.4% | 0.70 |
| Average order value | 80 | 82 | 1.03 |

- The lowest result is the number that made the sales fall.
- 0.70 is 30% lower. 1.03 is 3% higher. From 2.0% to 1.4% is 30% lower, not 0.6% lower.
- 0.95 x 0.70 x 1.03 is about 0.68. Sales should be about 32% lower.

## Calculation in money

Change one number at a time, in this order.

| Step | Calculation | Sales | Change |
|---|---|---|---|
| Before | 10,000 x 2.0% x 80 | 16,000 | |
| Sessions of now | 9,500 x 2.0% x 80 | 15,200 | 800 less |
| Rate of now | 9,500 x 1.4% x 80 | 10,640 | 4,560 less |
| Order value of now | 9,500 x 1.4% x 82 | 10,906 | 266 more |

Sales are 5,094 lower. The conversion rate took 4,560 of it. Another order of the steps moves the parts a little, so say
"about".

## Other numbers

| The owner has | Work out |
|---|---|
| Sales and orders | Average order value is sales divided by orders |
| Orders and sessions | Conversion rate is orders divided by sessions. It is a little too high when one visit holds two orders |
| Only sales | Nothing to split yet. Ask for the number of orders |
| Only orders | Do the test in "Chance" first. Inside the limit: say so and use the set "Inside the limit for chance" in checks.md. Bigger than the limit: ask for the sessions and the sales of both periods |
| One bad day | Not enough. Use 28 days. When there is no order at all, use the set "Orders stopped" in checks.md |

## Numbers that do not fit

The three results and the sales of the owner are often a few percent apart. The reasons:

- Average order value has no tax and no delivery in it. Total sales has both.
- A return makes Total sales lower on the day it is processed. The number of orders stays the same.
- Sessions and conversion rate are for the online store only. Total sales has the other channels too.
- One visit can hold two orders.
- One very large order in one period moves the average order value. Take it out and calculate again.

A big gap: look at returns and at "Total sales by sales channel" first.

## Chance

Orders go up and down by chance. In a small store this looks like a drop.

The rule: add the orders of both periods, take the square root, double it. A smaller fall proves nothing. A bigger fall comes
by chance in about 2 of 100 cases.

| Orders before | A fall up to this size can be chance |
|---|---|
| 20 | 10 |
| 50 | 18 |
| 100 | 26 |
| 200 | 38 |
| 500 | 61 |
| 1,000 | 87 |

When the fall is inside the limit:

- Say it in the first line. Do not name a reason that the numbers do not show.
- Give the set "Inside the limit for chance" from checks.md. It looks at 90 days.

A store with orders every day and then no order at all is another case. Use the set "Orders stopped" in checks.md.

## Mix of visitors

The conversion rate of the store can fall while each source buys as before.

| Source | Sessions before | Orders before | Sessions now | Orders now |
|---|---|---|---|---|
| Email | 1,000 | 50 (5%) | 500 | 25 (5%) |
| Ads | 4,000 | 40 (1%) | 6,000 | 60 (1%) |
| Store | 5,000 | 90 (1.8%) | 6,500 | 85 (1.3%) |

In this example nothing on the site is broken. The store lost visits that buy well and got more visits that buy less. The work
is in the emails, not on the product page.
