# Arabic RTL Lite for Shopify Dawn (unofficial)

Dawn 16.2.0 does not set a right-to-left direction. This small snippet sets it for Arabic visitors and fixes the text basics. Your other languages do not change.

لا يضبط قالب Dawn اتجاه الصفحة من اليمين إلى اليسار. هذا الملف الصغير يضبطه لزوار النسخة العربية فقط.

## What it does
- Sets `dir="rtl"` when the visitor browses in Arabic
- Removes letter spacing, which breaks the joins between Arabic letters
- Flips left and right text alignment, arrows and list indents
- Keeps prices, phone numbers and emails in order

## What it does not do
Drawers, carousels, filters, forms and the cart keep left-to-right spacing. Use it as a start and finish with your own CSS. A 40-point list of what to check is in [CHECKLIST.md](CHECKLIST.md).

## Install
1. Duplicate your theme, then open **Edit code** on the copy.
2. Create the snippet `arabic-rtl-lite` and paste [snippets/arabic-rtl-lite.liquid](snippets/arabic-rtl-lite.liquid).
3. In `layout/theme.liquid`, just before `</head>`, add `{% render 'arabic-rtl-lite' %}`.

To undo, remove that line.

## Full version
A paid kit covers the parts above, with a guide in English and Arabic: https://fadiwave871.gumroad.com/l/arabic-rtl-kit-shopify-dawn.

Write about Shopify or Arabic e-commerce? Earn 30% on each sale of the full kit: https://fadiwave871.gumroad.com/affiliates

If your theme is Horizon, you probably need neither: it already sets the direction.

## Licence
MIT for this snippet and checklist. Contains no Shopify theme files. Not affiliated with Shopify. No support is promised.
