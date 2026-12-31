# Ten checks

Give the owner three, not the whole list. The limits in the pass rules are rules of thumb from JabalEcom, not from Shopify.

## Set of three for each case

| Case | First | Second | Third |
|---|---|---|---|
| Orders stopped | 1 Store open | 2 Test buy | 3 Payment |
| Sessions, source not known | Report "Performance by marketing channel" | Report "Sessions by landing page" | 6 List of changes |
| Sessions, source known | The check of that source: 7, 8 or 9 | Report "Sessions by landing page" | 6 List of changes |
| More visits, same orders | Report "Performance by marketing channel" | Report "Sessions by location" | 7 Ads |
| Conversion rate, step not known | 2 Test buy | Report "Conversion rate breakdown" | 6 List of changes |
| Fewer carts | 5 Stock and price | 6 List of changes | Report "Performance by marketing channel", for the mix of visitors |
| Fewer checkouts | 2 Test buy | 4 Delivery | 6 List of changes |
| Fewer completed checkouts | 2 Test buy | 3 Payment | 4 Delivery |
| Average order value | Report "Orders over time" | Report "Sales by discount codes" | 5 Stock and price |
| One product | 5 Stock and price | 7 Ads that lead to it | The product page |
| One country | 4 Delivery | 3 Payment | 7 Ads for that country |
| One device | 2 Test buy on that device | 6 List of changes | The product page on that device |
| Inside the limit for chance | Analytics page, 90 days | 2 Test buy | 6 List of changes |
| Never had orders | Report "Conversion rate breakdown" | 1 Store open | 2 Test buy |
| Orders, one period only | 2 Test buy | 4 Delivery | The product page |

## Reports as a check

Open: Analytics, Reports, the name of the report, both periods.

| Report | Pass | If it fails |
|---|---|---|
| "Performance by marketing channel", the column Sessions | Each big source fell by about the same percent | The source that lost the most visits is the place. Go on with that source |
| "Performance by marketing channel", when the visits went up | Each big source grew by about the same percent | The source that grew the most brought visits that did not buy. Look at the money spent on these visits. The store sells as before |
| "Sessions by location", when the visits went up | The new visits come from countries you deliver to | Many new visits from one far place, or from one city with data centers such as Ashburn, can be bots. Judge by orders |
| "Sessions by landing page" | Each big page fell by about the same percent | The page that lost the most visits is the place. Open it on a phone. When it is gone, make a redirect: Content, Menus, "URL redirects" |
| "Conversion rate breakdown" | No step fell clearly more than the others | The step with the biggest fall is the place. Go on with that step |
| "Conversion rate breakdown", when the store never had orders | Last 30 days, one period only. People reach the checkout | The last step that still has visits is the place. No carts: the product page. Carts and no orders: test buy, payment, delivery |
| "Orders over time" | "Average units ordered" is within 5% of before | Fewer products in an order. Look for a bundle, an extra product or an amount for free delivery that changed |
| "Sales by discount codes" | No new discount, and no discount with a much bigger share of the sales than before | Look at this discount first: who has the code, and does it work together with another one |
| Analytics page, last 90 days against the 90 days before | The fall in orders is inside the limit in "Chance", calculation.md, and no period holds a season or a sale | A season or a sale in one of the two periods: compare with the previous year, orders and sales only. No season and no sale: the fall is not chance, do the calculation again. When a period starts before 24 September 2026, use only orders and average order value |

## 1. Store open

- Open: the store on a phone, in a private window, with mobile data. Then Shopify admin, Online Store. The menu for the store
  access shows Public or Private.
- Pass: the home page and the best seller open with no password. The menu shows Public.
- If it fails: click Private, choose Public, click Update. A store that was never open shows "Launch store" there. When the address does not open at all, look at Settings, Domains.

## 2. Test buy

- Open: the link of the best ad or post, on a phone, in a private window.
- Do: pick an option, add to cart, go to the checkout, type a real address. Stop before the payment.
- To test the payment with no charge, with Shopify Payments: Settings, Checkout, View checkout, click "Test mode Off", then
  "Turn on". Use "Autofill payment". Only this one checkout is in test mode.
- Pass: no error, the delivery price shows before the payment, each payment method of the store is there, and the total is the
  one a shopper expects.
- If it fails: write down the step and take a screenshot. A fault in the cart: the list of changes. A sign in page before the
  checkout: Settings, Checkout, "Require customers to sign in to their account before checkout". No delivery price: the
  delivery check. A fault at the payment: the payment check.

## 3. Payment

- Open: Settings, Payments. With Shopify Payments: Manage, then the part "Test mode". After that Orders, Abandoned checkouts:
  open the last five, go to Timeline, click the payment event, read "Message".
- Pass: each payment method is active, test mode is off, and no message comes back again and again.
- If it fails: when test mode is on, switch it off. No real card payment comes in while it is on. When every
  payment fails for every buyer, look at https://www.shopifystatus.com first. When the same message comes many times, send its words to the support of the payment company. Names and card data of buyers stay out of the chat.

## 4. Delivery

- Open: the cart and the checkout, with an address in the country that fell. No country fell: take the country you sell to
  most. Then Settings, Shipping and delivery. In some stores the delivery prices are in Markets now.
- Pass: a delivery price shows, it is the price on the product page, and the price and the amount for free delivery are the
  same as in the period before.
- If it fails: "Shipping not available" in the checkout has three common reasons. The country has no rate. The product is in
  the wrong shipping profile. Or the stock is at a location that does not send online orders. Another price than on
  the product page: make them the same. A new price or a new amount for free delivery: this change is the first suspect.
  Compare its day with the first bad day.

## 5. Stock and price

- Open: Analytics, Reports, "Total sales by product", both periods. Then Products: the five that sold most in the period
  before.
- Pass: all five are active, the sizes and colors that sold most are in stock, and the prices are the same.
- If it fails: for a sold out product, write on the page when it is back, and stop the ads that lead to it. For a new price,
  compare the day of the change with the first bad day.

## 6. List of changes

- Open: "Orders over time", by day. Find the first bad day. Then Settings, General, "Store activity log": the three days
  before it. Themes and apps also show on the chart "Conversion rate over time": Visualization, "Show annotations".
- Pass: no change of theme, app, price, discount, delivery, payment or checkout in these days.
- If it fails: this change is the first suspect. Take back this one change and compare two full weeks after it with two full weeks before it. The old theme is still in
  Online Store, under "Draft themes".
- Limits: the log starts on 6 October 2026. Only the owner and administrators see all entries. The marks for themes and apps on
  the chart cover the last 90 days and can come two days late.

## 7. Ads

- Open: each ad account. In Google Ads: Campaigns, "Change history". In Meta Ads Manager: the status of each campaign, ad set
  and ad.
- Pass: the same campaigns run, the spend is about the same, no payment problem, no rejected ad, and each ad opens the right
  page.
- If it fails: repair the payment or the rejected ad first. A lower budget explains fewer visits. That was a choice, not a
  fault.

## 8. Google search

- Open: Google Search Console, Performance, Search results. Click the date, then Compare: the last 28 days with the period
  before. Then the tab Pages.
- Pass: no single page lost most of the clicks.
- If it fails: open that page. When it says "not found", make a redirect in Shopify admin, Content, Menus, "URL redirects".
  When it opens well, look at the tab Queries. Fewer people search, or another site is now above this one.

## 9. Email and messages

- Open: the app for emails and messages. Count the messages sent in both periods.
- Pass: about the same number of messages to about the same number of people, and the welcome and cart messages are on.
- If it fails: fewer messages explain fewer orders from email. Switch on the automatic message that is off, or plan the
  message that is missing.

## 10. Counting

- Open: Settings, Customer privacy, Cookie banner. Then the list of changes for apps that track visits.
- Pass: nothing changed in the two periods.
- If it fails: Shopify can count fewer visits when people do not accept cookies. Judge by orders and sales, not by sessions.
