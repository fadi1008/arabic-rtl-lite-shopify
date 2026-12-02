# Arabic RTL Lite for Shopify Dawn (unofficial)

A free starting point for displaying Arabic right-to-left on Shopify Dawn 16.2.0. The snippet applies only when the storefront locale starts with `ar`; other locales are not targeted.

أداة مجانية لتفعيل اتجاه العرض من اليمين إلى اليسار للنسخة العربية في قالب Shopify Dawn. تشمل تعديلات أساسية، وتحتاج بعض عناصر المتجر إلى اختبار وتعديلات إضافية.

## What Lite includes

- Sets `dir="rtl"` on the page in Arabic using a small inline script.
- Applies basic text, list, price, arrow and contact-field CSS rules.
- Provides a [40-point checklist](CHECKLIST.md) for testing your store.

These are starting-point rules, not a complete RTL conversion. Results depend on your theme, customizations and apps. Test prices, mixed Arabic/Latin text, telephone numbers and emails in your own store.

## Lite vs. full kit

| | Free Lite | Paid kit |
| --- | --- | --- |
| Arabic page direction | Included | Included, according to the product page |
| Basic text adjustments | Included | Included, according to the product page |
| Layout rules for menus, cart, product pages, filters and carousels | Not complete; further CSS needed | Included for listed theme versions; see product limitations |
| Arabic theme text | Not included | Included for theme text; merchant content is excluded |
| Installation guide | Steps below | English and Arabic guide |

[See the full kit, tested versions and conditions](https://fadiwave871.gumroad.com/l/arabic-rtl-kit-shopify-dawn). The full kit is sold separately. Its claims are described on the product page, not independently verified here.

## Compatibility and limitations

- This snippet targets Arabic storefront locales and is intended as a starting point for Dawn 16.2.0.
- A change to direction alone does not translate your store or fully adapt drawers, sliders, filters, forms, cart or custom sections.
- Test on a duplicate theme across your mobile and desktop layouts, in every published language, before publishing.
- The inline script needs to be allowed and JavaScript enabled for it to set the direction.
- Shopify's Horizon family has its own RTL support; check your theme before installing.

## Installation

1. In Shopify, duplicate your theme and use **Edit code** on the duplicate.
2. Create a snippet named `arabic-rtl-lite` and copy [the snippet](snippets/arabic-rtl-lite.liquid) into it.
3. In `layout/theme.liquid`, just before `</head>`, add:

   ```liquid
   {% render 'arabic-rtl-lite' %}
   ```

4. Preview the Arabic and other language versions. Work through the [checklist](CHECKLIST.md) and fix any theme-specific issues before publishing.

## Undo

Remove the `render` line from `layout/theme.liquid`. The unused snippet can then be removed from the duplicate theme.

## Affiliate program

Write about Shopify or Arabic e-commerce? The creator offers an affiliate program; [check the current terms](https://fadiwave871.gumroad.com/affiliates).

## Licence

MIT applies to this snippet and checklist. No Shopify theme files are included. Independent project, not affiliated with Shopify. No support is promised.
