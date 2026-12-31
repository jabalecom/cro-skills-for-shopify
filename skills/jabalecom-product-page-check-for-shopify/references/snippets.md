# Small snippets for themes with a Custom Liquid block

For themes with a "Custom Liquid" block (most free and paid themes since 2021).

1. Online Store, Themes, the ... button, Duplicate. Work on the copy.
2. Edit theme on the copy, product page, inside the product section, right under the buy button.
3. Add block, Custom Liquid, paste, Save.
4. Look at it on a phone. Then publish the copy, or add the same block to the live theme.

## Arrival date line

Put the real days of the courier in `fastest` and `slowest`. The line stays hidden while one of them is 0, or when `slowest` is smaller than `fastest`. `off` holds the days with no delivery: 6 is Saturday, 7 is Sunday, 5 is Friday. `closed` holds
holidays as month-day. The line hides for sold out products and for products that need no shipping.

```liquid
{%- liquid
  assign fastest = 0
  assign slowest = 0
  assign off = '6,7' | split: ','
  assign closed = '12-25,01-01' | split: ','
  assign v = product.selected_or_first_available_variant
  assign first_day = ''
  assign last_day = ''
  assign t = 'now' | date: '%s' | plus: 0
  assign n = 0
  for i in (1..50)
    assign t = t | plus: 86400
    assign weekday = t | date: '%u'
    assign day = t | date: '%m-%d'
    if off contains weekday or closed contains day
      continue
    endif
    assign n = n | plus: 1
    if n >= fastest and first_day == ''
      assign first_day = t | date: '%b %-d'
    endif
    if n >= slowest
      assign last_day = t | date: '%b %-d'
      break
    endif
  endfor
-%}
{%- if fastest > 0 and slowest >= fastest and v.available and v.requires_shipping and last_day != '' -%}
  <p style="margin: 12px 0;">Arrives {{ first_day }}{% if first_day != last_day %} to {{ last_day }}{% endif %}</p>
{%- endif -%}
```

Only use days the courier really meets. A date that is wrong costs more trust than no date.

## Delivery and return lines

Put them right under the arrival date. Delete what the store does not offer. They must say the same as Settings, Shipping and
delivery, and Settings, Policies.

```liquid
<p style="margin: 4px 0;">Delivery [price]. Free over [amount].</p>
<p style="margin: 4px 0;">Not right? Send it back within [number] days, unworn.</p>
```

## Payment marks

Shows the ways to pay that are switched on in Settings, Payments.

```liquid
<div style="display: flex; flex-wrap: wrap; gap: 6px; margin: 12px 0;">
  {%- for type in shop.enabled_payment_types -%}
    {{ type | payment_type_svg_tag }}
  {%- endfor -%}
</div>
```

## Not with a snippet

| Need | Better way |
|---|---|
| Reviews with stars | a review app |
| Back in stock message | an app, or the theme's own block |
| A set with a lower price | Shopify Bundles (free) or an automatic discount |
| A buy button that follows the scroll | the theme's own setting if it has one, or an app. "Sticky content" in Dawn is not that button |
