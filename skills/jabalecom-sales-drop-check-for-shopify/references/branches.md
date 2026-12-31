# Branches

Reports are in Shopify admin, Analytics, Reports. Click the name. Set the two periods again:

1. The date menu, Last, 28 Days. "Include current period" is on here: switch it off. Apply.
2. "No comparison" or "Compare to", then "Comparison to past", "Previous period", Apply.

A short way: the owner asks Sidekick, the assistant inside the Shopify admin, "Why did my sales drop in the last 28 days
compared with the 28 days before? Break it down by channel, product and traffic source." and pastes the answer here. Use the
numbers in it. Check the reason yourself.

## Speed of the drop

"Orders over time", by day, shows it.

| Drop | Likely |
|---|---|
| From one day to the next | A change or a fault. No orders at all: the set "Orders stopped" in checks.md. Fewer orders: the set of the number that fell, and check 6 next |
| Slowly, over weeks | Fewer people want it now: a season, ads that people have seen too often, fewer searches, a competitor |
| High for some days, then the old level | A sale, a post or an article ended. No drop |

## A. Sessions

Report: "Performance by marketing channel". It has a row for each source, splits paid and free visits, and shows Sessions and
Orders. Read both columns, because the source that lost the most visits is not always the one that lost the buyers.

1. The source that lost the most orders is the place. Count orders, not percent.
2. Each source lost only a few orders: take the one that lost the most visits, and write "likely".
3. Leave out "Direct" and "Unattributed". In this report an order counts for the last source that is not direct, and an order
   in "Unattributed" has no visit.

Its sessions are higher than on the Analytics page. Compare them only with this report, and only for days from 24 September
2026 on. When a period starts before that day, compare the orders of each source and leave the sessions out.

| Source that fell | Likely | Check |
|---|---|---|
| All about the same | The store is closed for some visitors, the cookie banner changed, or a season | 1, 10 |
| Search | A page address changed with no redirect, a page is gone, fewer people search | 8 |
| Paid ads | A campaign is off, the budget is lower, the payment for the ads failed, an ad was rejected | 7 |
| Social | Fewer posts, or the link in the profile changed | Compare the posts of both periods |
| Email and messages | Fewer messages sent, or an automatic message is off | 9 |
| Another website | A link or an article is gone | Open the page that had the link |
| Direct | Often mixed. Since 18 October 2026 visits that come from the store's own pages count here too | Not enough to name a reason |

A shorter report with visits only: "Sessions by referrer". It shows direct, search and links, and does not split paid from free.

Sessions fell and orders did not: the lost visits did not buy. No alarm.

## B. Conversion rate

Report: "Conversion rate breakdown". It shows all sessions, sessions with cart additions, sessions that reached checkout and
sessions that completed checkout. Divide each step by the step before it, for both periods. The step with the biggest fall is
the place.

| Step that fell | Likely | Check |
|---|---|---|
| Fewer carts for each visit | A best seller is sold out, a price or a photo changed, an offer ended, the ad promises something else, other visitors than before | 5, 6, then the product page |
| Fewer checkouts for each cart | The delivery cost or the amount for free delivery changed, the cart button is broken, a new app in the cart, sign in is required before the checkout | 2, 4, 6 |
| Fewer orders for each checkout | A payment method is missing, test mode is on, no delivery to a country, a field is now required, cards are refused | 2, 3, 4 |
| All steps a little | Other visitors than before, or a season | "Mix of visitors" in calculation.md |

The checkout rules that stop buyers are in Settings, Checkout: "Require customers to sign in to their account before
checkout", and the fields for company name, second address line and phone number. "Required" stops the most people.

## C. Average order value

Report: "Orders over time". It has "Average units ordered" and "Average order value".

| Sign | Likely | Check |
|---|---|---|
| Fewer products in an order | A bundle, an extra product or an amount for free delivery was changed or taken away | 6 |
| Same number of products | Cheaper products sell more, the main product is sold out, a price is lower | 5 |
| More discount | A code is shared in public, or two discounts work together | Report "Sales by discount codes" |

## D. One part of the store

One product, country or device with more than half of the fall is the real place. Look there first.

| Part | Report | Check |
|---|---|---|
| Product | "Total sales by product" | 5, then the product page |
| Country | "Total sales by billing location" and "Sessions by location" | 4 |
| Device | "Conversion rate over time". In the panel on the right: Dimensions, add "Session device type" | 2, on that device |
| Channel | "Total sales by sales channel" | The admin of that channel |

Phones fell and computers did not: a fault of the page on a phone is likely. Check 2 on a phone shows it.

## E. Visitors but no sales

The store never had orders, or the numbers are from one period only. There is no drop to split, so look at the steps. Use the answer
form without the three lines for the numbers. No orders at all: the set "Never had orders" from checks.md and points 1 to 4.
Some orders, but one period only: point 5.

1. Report "Conversion rate breakdown", last 30 days. Look for the last step that still has visits.
2. Fewer than about 300 visits: too early to judge by numbers. Offer the product page check.
3. No carts: the product page, the price, or visitors who do not want this product. Offer the product page check.
4. Carts and no orders: checks 2, 3 and 4 in checks.md.
5. Some orders, but one period only: the set "Orders, one period only" from checks.md. Divide each step by the step before it
   and write these results in place of the three lines. Leave out "False alarm" and "Likely" when you have two totals only: they
   do not show where people stop. At the end ask for one thing: a screenshot of "Conversion rate breakdown" with both periods.
   When the period before holds a big sale, such as Black Friday, say so and take four normal weeks. When the owner speaks of
   a drop, add: one period cannot show a drop.
