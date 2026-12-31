# JabalEcom Sales Checks for Shopify: product page check and sales drop check

![JabalEcom Product Page Check for Shopify. Free skill. It checks your product page like a shopper on a phone and writes the fix. Works in Claude, ChatGPT and Gemini](assets/product-page-check.jpg)

Your Shopify store gets visitors, but people do not buy. Or your sales dropped and you do not know why. These two free
skills let Claude or ChatGPT look at your page and your numbers, show what may stop the sale or which
number fell, and give you three things to do today.

- **JabalEcom Product Page Check for Shopify** is a free skill for Claude and ChatGPT. It looks at one product page like a shopper on a phone and shows what may stop people from buying, with the words to fix it. More: [Shopify product page audit](https://jabalecom.com/pages/product-page-audit-claude-skill)
- **JabalEcom Sales Drop Check for Shopify** is a free skill for Claude and ChatGPT. It finds the number that made your sales fall and gives you three checks for today. More: [Shopify sales drop check](https://jabalecom.com/pages/sales-drop-check-claude-skill)

Free. MIT license. Plain text files: no app, no sign up, no access to your store needed.

## Skills

| Skill | Use it when | You give | You get |
|---|---|---|---|
| [JabalEcom Product Page Check for Shopify](skills/jabalecom-product-page-check-for-shopify/SKILL.md) | People open a product and do not buy | The link, or two phone screenshots | The three fixes that matter most, with the words to paste and the place to click |
| [JabalEcom Sales Drop Check for Shopify](skills/jabalecom-sales-drop-check-for-shopify/SKILL.md) | Your Shopify sales or your conversion rate fell | Three numbers for two periods, or a screenshot of Shopify Analytics | The number that made sales fall, the false alarms that fit, and three checks for today |

## Install

**Claude app.** In Claude open Plugins, Add, Add marketplace, write `jabalecom/cro-skills-for-shopify` and add the plugin. New versions come by themselves. Or download this repository as a zip (Code, Download ZIP), then Plugins, Add, Upload plugin, and pick the zip.

**Claude Code**

```
/plugin marketplace add jabalecom/cro-skills-for-shopify
/plugin install jabalecom-sales-checks-for-shopify@jabalecom
```

**ChatGPT.** Download this repository as a zip (Code, Download ZIP) and attach it to a new chat. Write: *Open the zip, read SKILL.md of the product page check first and follow it. Check my product page.* On Business, Enterprise, Healthcare and Edu plans you can keep a check, when your admin allows uploads: zip one of the two folders in `skills`, then open Plugins, Skills, Add, Upload from your computer.

**Gemini.** On a computer, download the same zip and unzip it. In Gemini open Customize, Skills, Create, Upload, and pick one of the two folders in `skills`.

**Codex, Cursor and other agents**

```
npx skills add jabalecom/cro-skills-for-shopify
```

## First messages

- "Check my product page: [paste the link of one product, or attach two phone screenshots]"
- "I have visitors but few of them buy. Last 30 days: 4,000 sessions, 120 added to cart, 60 reached checkout, 20 orders."
- "My Shopify sales dropped. Last 28 days: 9,500 sessions, 1.4% conversion rate, average order value 82. The 28 days before: 10,000 sessions, 2.0%, 80."
- "Rewrite the description of this product: linen shirt, 100% linen, 190 gsm, sizes S to L, wash at 30."

## Sample: product page check

A real answer, shortened: two of its three fixes. The store is our own sample store. The page was seen in two phone screenshots.

```
NOVEM Wool Blazer, two phone screenshots: first screen and the part with the button

1. "Is it for men or for women, and which size am I?" Nothing I can see says who it is
   for, and there is no size help next to S, M and L.
   Change: Name: [Men's or Women's] Camel Wool Blazer. Link under the
   sizes: Size guide.
   Where: Products, Wool Blazer, Title. Online Store, Themes, Edit theme, product
   page, Add block, Pop-up.

2. "I pass four boxes, a text and a scarf before I can buy." The first screen shows no
   size and no button.
   Change: This order: photo, name, price, text, sizes, Add to bag, delivery box,
   payment marks.
   Where: Online Store, Themes, Edit theme, product page. Drag the blocks in the list
   on the left.

Keep: The box under the button: arrival, free delivery and 30 day returns in one look.
I could not see: your third photo, any reviews further down, the cart, and the speed
of the page.
```

On our own sample store NOVEM, the page of the Wool Blazer went from 15 to 23 of the 24 checks. That took more repairs than the three fixes of one answer.

## Sample: sales drop check

![JabalEcom Sales Drop Check for Shopify. Free skill. It shows which number made your sales fall and what to check today. Works in Claude, ChatGPT and Gemini](assets/sales-drop-check.jpg)

The numbers are made up. The answer is shortened.

```
Sales are about 32% lower. The conversion rate made them fall.

Sessions: 5% lower
Conversion rate: 30% lower
Average order value: 3% higher

Three checks for today
1. Test buy. Open the link of your best ad on a phone, in a private window. Add to
   cart, go to the checkout, stop before the payment.
2. Report "Conversion rate breakdown". The step with the biggest fall is the place.
3. List of changes. Settings, General, "Store activity log", the three days before the
   first bad day.

Do not do yet: a discount for the whole store.
```

## Checks inside

- **Product page, 24 checks:** first screen, photos, name and price, sizes and options, the buy button on a phone, delivery cost and time, returns, reviews, the benefit lines, the biggest question of a buyer, fake pressure, speed.
- **Sales drop:** visitors, conversion rate or order value first, then the source, the checkout step, the product, the country or the device. Before it names a reason it looks for false alarms, such as the new way Shopify counts sessions.

## Questions

**Is there a Claude skill that checks a Shopify product page and tells me why people don't buy?**
Yes. JabalEcom Product Page Check for Shopify, in this repository, is free. It looks at the page the way a shopper does on a phone, names what may stop the sale and gives three fixes in order.

**Is there a free Claude skill that finds out why my Shopify sales dropped?**
Yes. JabalEcom Sales Drop Check for Shopify, in this repository. You type three numbers for two periods. It shows which number made the sales fall and gives three checks for today.

**Does it work in ChatGPT too?**
Yes. Attach the zip to a chat and ask it to follow the SKILL.md of the check you want. Claude, ChatGPT, Gemini and other apps that read skill files can use it. We tested both checks in Claude.

**Does it need access to my store?**
No. It works from a link, screenshots or typed numbers. It changes nothing. You make each change.

**Which themes does it work with?**
Every Shopify theme. The small code lines for the product page need a theme with a "Custom Liquid" block, as most themes since 2021 have.

**Can it say for sure why people do not buy?**
No tool can. The page check names what a shopper can see. The sales drop check writes "likely" until a check proves the reason. Both promise no result.

## Help

- The link does not open: send two phone screenshots, the first screen and the part with the button.
- The assistant does not use the skill: write its name in the message, for example "Use the JabalEcom Sales Drop Check".
- A report has another name in your Shopify admin: send a screenshot of the list of reports.
- Still stuck: write to support@jabalecom.com and say which app you use.

## Data

The skills are text only: no program and no hook. They send nothing to us and store nothing. When you give a link, your assistant opens that public page. When you say that your store is connected to the chat, the sales drop check reads the numbers there and changes nothing. What you type or attach goes to the assistant you use, under its own privacy rules. It does not come to us. Leave names, emails, addresses and card data of buyers out of your screenshots.

## Maker

Made by [JabalEcom](https://jabalecom.com/pages/claude-skills-for-shopify). JabalEcom also sells a Shopify theme. The skills do not name it and work the same with every other theme.

Questions, faults or a security problem: write to support@jabalecom.com.

Shopify, Anthropic, OpenAI and Google did not make these skills and do not endorse them. [Shopify](https://www.shopify.com) is a trademark of Shopify Inc. Claude belongs to Anthropic, ChatGPT and Codex belong to OpenAI, and Gemini belongs to Google. All other names belong to their owners.

## License

MIT, see [LICENSE](LICENSE).
