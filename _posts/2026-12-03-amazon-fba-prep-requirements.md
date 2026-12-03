---
layout: post
title: "Amazon FBA prep requirements in 2026"
description: "What US FBA units still need in 2026: barcodes, labels, bags, sets, and cartons. Amazon no longer does that prep for you."
date: 2026-12-03 14:00:00 -0800
lastmod: 2026-12-03
permalink: /blog/amazon-fba-prep-requirements/
section: blog
wide: false
crumbs:
  - label: Home
    url: /
  - label: Blog
    url: /blog/
  - label: Prep requirements
    url: /blog/amazon-fba-prep-requirements/
faqs:
  - q: "Did Amazon stop requiring prep when it stopped doing prep?"
    a: "No. Amazon's SP-API changelog says US prep and item labeling services ended January 1, 2026. Amazon's packaging overview, dated July 7, 2026, still describes barcodes, bags, sets, bubble wrap, footwear, and carton barcodes. The labor moved. The spec did not."
  - q: "Does Ships in Product Packaging replace item labels?"
    a: "The public SIPP page describes delivery without Amazon-added packaging and a fulfillment-fee discount on certified items. It says certified products are still sent to fulfillment centers the same way. It does not describe SIPP as a substitute for item labels. Confirm the label rule for your ASIN in Seller Central."
  - q: "Where do category rules live?"
    a: "In Seller Central, on the listing and in the prep help for that product. This article summarizes two public Amazon pages. If those pages and Seller Central disagree, Seller Central wins. Category rules change."
---

Every unit you send to US FBA still needs a scannable barcode, a label Amazon can read, and whatever bag, bubble wrap, or "sold as set" mark that unit requires. Since January 1, 2026, Amazon does not do that prep or item labeling for you in the US marketplace. You do it, your supplier does it, or a prep center does it before the carton reaches a fulfillment center.

This is a checklist from two public Amazon pages, not a substitute for the live rule in Seller Central. Category rules change, and some help topics sit behind a seller login. If Seller Central disagrees with this summary, Seller Central wins.

The page that says the service ended is Amazon's [SP-API changelog on US FBA prep and labeling](https://developer-docs.amazon.com/sp-api/changelog/us-fba-prep-and-labeling-services-to-end-january-1-2026){:rel="nofollow noopener" target="_blank"}. The page that still describes the work is ["FBA prep, packaging, and labeling: A beginners guide"](https://sell.amazon.com/blog/fba-packaging-prep-labeling){:rel="nofollow noopener" target="_blank"}, dated July 7, 2026. What the cutoff means for AWD, Amazon Global Logistics, Amazon SEND, and software that still sends `AMAZON` as the prep owner is covered in [Amazon no longer preps US FBA inventory](/blog/amazon-fba-prep-services-ended/). This article stays on the spec.

## The barcode has to match the listing

The July 7, 2026 overview describes three kinds of barcode: a manufacturer barcode (UPC, EAN, JAN, or ISBN), an Amazon barcode (the FNSKU, which identifies you as the seller), and a Transparency code where you use that program. It says manufacturer barcodes are the default unless you change the setting. It says Amazon barcodes are required for products that are not tracked with a manufacturer barcode, for used condition, for media, for restricted or dangerous goods, and for consumable or topical products such as baby items.

It also says non-brand-registered sellers must apply Amazon barcodes to ineligible products, and that brand-registered sellers may be eligible for a manufacturer-barcode exemption through Brand Registry. If you sell the same UPC as other sellers and you need those units to stay yours, an FNSKU is the usual way to do that. Confirm the barcode setting on the listing before anyone prints a label. A prep center cannot guess it from a carton marking.

## The label has to scan

The overview's print guidance is a label about 1 to 2 inches tall and 2 to 3 inches wide, black ink on non-reflective adhesive paper, with the barcode, the FNSKU, the title, and the condition. Place it on a flat face, not a corner, edge, or curve. Cover the original UPC when the unit should scan as your FNSKU only. If the unit is bagged or bubble-wrapped, the label goes on the outside. Amazon says it does not accept damaged or photocopied labels.

That is the whole practical test. A label tucked under a fold, printed on glossy paper, or stuck on top of a curved bottle is a label the receiving scan can miss. When you hire a prep center, the question is not "do you label." It is "where does the label sit, and do you cover the old barcode." [How to choose an FBA prep center](/blog/how-to-choose-an-fba-prep-center/) puts that question in a longer list.

## Sets have to stay sets

If you sell items together that are not a manufacturer set, the overview says to package them as one unit and mark the outside "Sold as set," "Ready to ship," or "This is a set. Do not separate." A loose pair of items in one carton is how a fulfillment center splits a bundle. The stranded unit is then your problem, not a prep detail you can fix after check-in.

Say the set rule in the instructions you send a supplier or a prep center. "Bundle the SKU" is weaker than the sentence Amazon tells you to print on the outside.

## Bags, bubble wrap, and footwear

The overview says powders, pellets, apparel, textiles, plush, jewelry, small items, baby products, and liquids need a sealed transparent bag, with a suffocation warning when the bag opening is larger than 5 inches. Sharp items, fragile items, ceramics, and glass need bubble wrap, with the label on the outside. Footwear must be boxed or bagged so no material is exposed, and the bag needs the suffocation warning. The overview also says Amazon does not accept units that need multi-piece assembly, such as a wheelbarrow with the handles off.

One figure on that packaging page looks wrong enough that this article does not repeat it. Use the bag, the warning, and the "label on the outside" rule, then confirm the live spec for your product in Seller Central. A prep center's poly-bag line item is this rule, priced. It is not optional packaging they invented.

## The carton barcode is part of prep

Cover or black out barcodes already printed on the shipping carton so receiving does not scan the wrong one. This is the step people skip because the unit labels look finished. A carton that still shows the supplier's barcode can be received as the wrong shipment. Put "cover the carton barcodes" in the same instruction as the FNSKU.

## What Amazon says it may do if you skip this

The overview says Amazon may refuse, return, or repackage non-compliant units at your expense, and may add prep requirements later if damage returns show up. That is the cost of a bad afternoon: freight both ways, a delayed check-in, and a listing that goes out of stock while you fix the units. It is also why a cheap per-unit quote that leaves out bags or set marks is not cheaper. The refusal is priced in freight, not in the prep line you thought you saved.

None of that is a fee schedule. The overview does not publish a single dollar amount for a refused carton on the page cited here. Do not invent one. Ask the carrier what the return leg costs, and ask the prep center who pays if Amazon refuses a carton they prepped.

## SIPP does not label the unit

[Ships in Product Packaging](https://sell.amazon.com/programs/custom-packaging){:rel="nofollow noopener" target="_blank"} is Amazon's program for certified items that can ship to the customer in your packaging, without an Amazon overbox. The public page does not show a date. It says enrollment is free, that you may have to pay to redesign packaging or to run an ISTA 6 lab test for fragile, liquid, or sharp products, and that certified items can receive a discount on FBA fulfillment costs between $0.04 and $1.32 per item. It also says you keep sending certified products to fulfillment centers the same way you send other FBA inventory.

Read that last sentence against the January 1 change. SIPP can lower the outbound fulfillment fee and skip Amazon's added mailer. It is not, on that page, a waiver of inbound prep or of item labels. A certified unit still needs a scannable barcode. If the product needs a bag or bubble wrap to survive the building, SIPP does not delete that need. Eligibility for a given ASIN is in Seller Central. The certification steps, the self-test limit, and what to tell a prep center are in [Amazon SIPP and FBA prep](/blog/amazon-sipp-fba-prep/).

## A checklist to send with the goods

Use this with a supplier or a prep center. It is the July 7, 2026 overview, turned into questions, not a new rule.

1. Which barcode does this SKU use, and did someone confirm it on the listing?
2. Is the label the size and contrast the overview describes, on a flat face, covering the old UPC if the unit should scan as an FNSKU only?
3. If the SKU is a set, is it one package, marked sold-as-set on the outside? The wording Amazon asks for, and why a kitting badge is not that package, is in [FBA bundling and kitting](/blog/fba-bundling-and-kitting/).
4. Does this product need a sealed bag, and does the opening need a suffocation warning?
5. Does it need bubble wrap, a shoe box, or a shoe bag, with the label on the outside?
6. Are you asking them to assemble something Amazon says it will not receive in pieces?
7. Are the extra barcodes on the carton covered?
8. Who pays if Amazon refuses the carton?

Centers whose sites mention FBA prep are on [the FBA prep service page](/services/fba-prep/). As of this directory's current data, that is 425 of 440 listings. A badge means we found the words. It does not mean we placed a test order. [FBA prep center vs DIY](/blog/fba-prep-center-vs-diy/) is the decision about whether you should be the person holding the labeler.

Nothing here is Amazon policy advice beyond the two public pages linked above.
