# False alarms

Go through this list before you name a problem. The dates are from Shopify's help pages, read on 28 December 2026.

| False alarm | Sign | Do this |
|---|---|---|
| New way of counting sessions, 21 to 23 September 2026 | One period is before these days, the other is after. Sessions or conversion rate jump, orders do not | Compare orders and average order value only. Say that sessions and conversion rate are both not safe here, and take the test buy as one of the three checks. For sessions and conversion rate, use days after 23 September 2026 |
| Marketing reports count more sessions, since 8 December 2026 | The rate in "Performance by marketing channel" is lower than the rate on the Analytics page | Read the rate in "Conversion rate over time". Do not mix the two reports |
| New names for sources, 18 October 2026 | One source is gone and a new one is there: Twitter and X, an email tool and Gmail. "Unattributed" has fewer visits and "Direct" has more | Add the old name and the new name together. Do not count "Unattributed" and "Direct" as lost or new visits |
| Season | One period holds Black Friday, Christmas, Ramadan, Eid or another big week of this store | Comparison menu, Previous year. Read orders and sales only, because sessions were counted in another way before 21 September 2026. Big days move: Cyber Monday was 1 December in 2025 and 30 November in 2026, and Ramadan and Eid come about 11 days earlier each year. When such a day is in one of the two years only, choose days without it |
| A sale or a launch ended | The period before was much higher than usual | Compare with four normal weeks before the sale |
| Chance | The fall in orders is smaller than the limit | "Chance" in calculation.md |
| Days do not match | Today is in one period, or 30 days stand against 28 | 28 days without today, against the 28 days before |
| Returns | Total sales is lower, orders are the same | Judge by orders. A return counts on the day it is processed |
| Only the ad account or Google Analytics is lower | The orders in Shopify are the same | The store sells as before. Look at the tracking: the pixel, the tag, the cookie banner |
| Another channel took the orders | Online store lower, another channel higher | "Total sales by sales channel" |
| More visits, same orders | The rate fell, the orders did not | No loss. Use the set "More visits, same orders" in checks.md |
| Fast checkout buttons | Fewer visits with "added to cart", same orders | No loss. These buttons skip the cart |
| Late data | A small warning icon on the card | Hover over it and read the message |

## Details of the new counting

- Shopify changed the method from 21 to 23 September 2026. A visit no longer ends at midnight UTC. Some visits with no page
  view count now, for example from a cart link straight to the checkout. Visits that Shopify marks as bots are left out.
- Old days were not counted again. A chart that crosses these dates shows two methods.
- Orders, sales and customers are counted as before.
- Since 8 December 2026 the data also holds visits with no activity seen in the browser, for days from 21 September 2026.
  The normal session reports leave them out. Reports that join sessions and sales count them, so their rate can be lower.

For the owner to read:

- https://help.shopify.com/en/manual/reports-and-analytics/discrepancies/session-measurement-update
- https://help.shopify.com/en/manual/reports-and-analytics/discrepancies

## Real drop

A false alarm can hide a real drop. The drop is real when orders and sales are also lower than in the same weeks of last year,
and the fall is bigger than chance. Then say both: the part the false alarm explains, and the part that is left.
