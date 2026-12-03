---
layout: post
title: "Amazon no longer preps US FBA inventory: what sellers should do in 2026"
description: "Amazon stopped US FBA prep and item labeling on January 1, 2026. What each unit still needs, and three ways sellers can get that work done."
date: 2026-12-02 15:00:00 -0800
lastmod: 2026-12-03
permalink: /blog/amazon-fba-prep-services-ended/
section: blog
wide: false
crumbs:
  - label: Home
    url: /
  - label: Blog
    url: /blog/
  - label: US prep service ended
    url: /blog/amazon-fba-prep-services-ended/
faqs:
  - q: "Did Amazon end FBA prep outside the United States?"
    a: "The SP-API changelog cited here is about the US marketplace. This article does not claim the same cutoff for Canada or any other marketplace, because we do not have an official Amazon page saying that."
  - q: "Does Ships in Product Packaging replace FNSKU labels?"
    a: "Amazon’s public SIPP page describes delivery without Amazon-added packaging and a fulfillment-fee discount on certified items. It says certified products are still sent to fulfillment centers the same way. It does not describe SIPP as a substitute for item labels. Confirm the label rule for your ASIN in Seller Central."
  - q: "Does the cutoff include AWD and Amazon Global Logistics?"
    a: "Yes. Amazon’s changelog says the end of US prep and item labeling applies to inventory sent directly to FBA and to inventory that reaches FBA through AWD, Amazon Global Logistics, Amazon SEND, or Supply Chain Portal."
---

Amazon no longer preps or item-labels Fulfillment by Amazon shipments in the US marketplace. The change started January 1, 2026. If a unit needs a label, a bag, bubble wrap, or a "sold as set" mark, that work now has to be finished before the carton reaches Amazon, by you, by your supplier, or by a third-party prep center.

This is an explanation of public Amazon pages, not a substitute for the live rule in Seller Central. Category rules change, and some help pages require a seller login.

## What Amazon published

Amazon’s [SP-API changelog on US FBA prep and labeling](https://developer-docs.amazon.com/sp-api/changelog/us-fba-prep-and-labeling-services-to-end-january-1-2026){:rel="nofollow noopener" target="_blank"} says: "Starting January 1, 2026, prep and item labeling services for Fulfillment by Amazon (FBA) shipments will no longer be available in the US marketplace."

The same notice says the change covers all inventory sent to the US FBA service, including:

- Inventory sent directly to FBA.
- Inventory that reaches FBA through Amazon Warehousing and Distribution (AWD), Amazon Global Logistics (AGL), Amazon SEND, or Supply Chain Portal.

On the API side, `AMAZON` is no longer an accepted value for `prepOwner` or `labelOwner` on US Fulfillment Inbound operations. Sellers who ship through software should check that the software is not still sending Amazon as the owner of prep or labels. If you ship only through Seller Central, the practical version is simpler: you cannot add Amazon’s old prep or labeling service to a US shipment and expect Amazon to do it on arrival.

The changelog points readers to Amazon’s FBA Prep Service help for more detail. That help page often sits behind a seller login, so this article stays with the public changelog and the public packaging overview below. Re-read Seller Central before you change a live shipment.

We are not stating a date for Canada or any other marketplace. A secondary article has claimed Canada followed later in 2026. Until an official Amazon page says that, leave it out of your plan.

## What still has to happen to each unit

Ending the service did not end the requirements. Amazon’s public overview, ["FBA prep, packaging, and labeling: A beginners guide"](https://sell.amazon.com/blog/fba-packaging-prep-labeling){:rel="nofollow noopener" target="_blank"} (dated July 7, 2026), still describes the work. Treat that page as an overview. The help topic inside Seller Central is the spec for a given product, and it can be stricter than a blog summary. The checklist version of those rules is [Amazon FBA prep requirements in 2026](/blog/amazon-fba-prep-requirements/).

From that July 7, 2026 overview, the work that still sits on the seller side is:

**A scannable barcode on every unit.** Amazon describes three kinds: a manufacturer barcode (UPC, EAN, JAN, or ISBN), an Amazon barcode (the FNSKU, which identifies you as the seller), and a Transparency code where you use that program. The overview says manufacturer barcodes are the default unless you change the setting, and that Amazon barcodes are required for products that are not tracked with a manufacturer barcode, used condition, media, restricted or dangerous goods, and consumable or topical products such as baby items. It also says non-brand-registered sellers must apply Amazon barcodes to ineligible products. Brand-registered sellers may be eligible for a manufacturer-barcode exemption through Brand Registry. If you sell the same UPC as other sellers and you need your own inventory, an FNSKU is the usual way to keep those units yours. Confirm the barcode setting on the listing before anyone prints labels.

**Labels that can actually be scanned.** The overview’s print guidance is a label about 1 to 2 inches tall and 2 to 3 inches wide, black ink on non-reflective adhesive paper, with the barcode, the FNSKU, the title, and the condition. Place it on a flat face, not a corner, edge, or curve. Cover the original UPC when the unit should scan as your FNSKU only. If the unit is bagged or bubble-wrapped, the label goes on the outside. Amazon says it does not accept damaged or photocopied labels.

**Sets stay sets.** If you sell items together that are not a manufacturer set, the overview says to package them as one unit and mark the outside "Sold as set," "Ready to ship," or "This is a set. Do not separate." A loose pair of items in one carton is how a fulfillment center splits a bundle and strands you with a stranded-inventory problem.

**Bags, bubble, and footwear.** The overview says powders, pellets, apparel, textiles, plush, jewelry, small items, baby products, and liquids need a sealed transparent bag, with a suffocation warning when the bag opening is larger than 5 inches. Sharp items, fragile items, ceramics, and glass need bubble wrap, with the label on the outside. Footwear must be boxed or bagged so no material is exposed, and the bag needs the suffocation warning. The overview also says Amazon does not accept units that need multi-piece assembly, such as a wheelbarrow with the handles off.

**The carton itself.** Cover or black out barcodes already printed on the shipping carton so receiving does not scan the wrong one.

**The penalty for skipping it.** The overview says Amazon may refuse, return, or repackage non-compliant units at your expense, and may add prep requirements later if damage returns show up. That cost is the real price of a bad DIY afternoon: freight both ways, delayed check-in, and a listing that goes out of stock while you fix it.

Those are the rules a prep center is selling you. They are also the rules if you prep on a folding table. The January 1 change moved the labor. It did not create a lighter spec.

## Three ways to get the work done

Every US unit now goes down one of three paths. Most sellers use more than one, depending on the SKU.

**You do it.** This still fits simple wholesale: one SKU, cases already boxed, a manufacturer barcode Amazon will accept, and a printer that can produce a scannable FNSKU when you need one. It gets expensive in time as soon as you are bagging, bubbling, building sets, or opening retail packaging to cover a sticker. The error is also yours. A prep center can mislabel too, but your agreement can say who pays. When you mislabel, Amazon’s refusal language above is the whole remedy. Read [FBA prep center vs DIY](/blog/fba-prep-center-vs-diy/) before you assume home prep is cheaper. There is no honest single unit count where outsourcing "starts to win." It depends on the SKU.

**Your supplier does it.** A factory can apply FNSKUs, bag, and carton to Amazon’s spec before the goods leave. That is often the right path for a stable private-label SKU with a repeat order. It is a bad path for a test order, for retail arbitrage, and for any supplier who has not done FBA labels before. You still own the spec. Send the label file, a photo of a finished unit, and the carton rules in writing. "They said they know FBA" is how unlabeled cartons show up at a dock.

**A third party does it.** A prep center receives your goods, does the work the SKU needs, and creates the FBA shipment. That is the path this directory covers. The directory currently lists 441 US centers in 40 states. Public pages were checked on November 24, 2026 or December 2, 2026, and each listing uses its own check date. Browse them from the [home page](/) or the [FBA prep service page](/services/fba-prep/), which includes centers whose own sites mention FBA prep (426 of the 441). The service page is a mention list, not a ranking and not a certification.

Which path you pick is an operations choice: who has the product, who can apply a label without covering the barcode, and who pays if Amazon refuses the carton. It is not a moral choice between "real sellers prep their own" and everyone else. Amazon’s own notice tells sellers the prep will not be done at the fulfillment center.

## What to tell your software and your forwarder

If a person creates the shipment in Seller Central, look at the prep and labeling owner on each SKU before you approve the shipment. The owner should be you or your prep center’s process, not Amazon.

If software creates the shipment through the Fulfillment Inbound API, the changelog’s required action is to stop sending `AMAZON` as `prepOwner` or `labelOwner` for the US marketplace. Ask the tool’s support page, or look at a recent shipment, rather than assuming an update shipped. A tool that still offers "Amazon will prep this" as a checkbox is showing you a retired option.

If a freight forwarder or AWD is in the middle, the changelog is explicit that those paths do not keep Amazon’s prep service alive. The unit still has to arrive prepped. Say that in the standing instructions to the forwarder. "Ship to Amazon" is no longer a complete instruction.

## SIPP reduces one kind of packaging. It does not label the unit.

[Ships in Product Packaging](https://sell.amazon.com/programs/custom-packaging){:rel="nofollow noopener" target="_blank"} (SIPP) is Amazon’s program for certified items that can ship to the customer in your packaging, without an Amazon overbox. The public page says enrollment is free, that you may have to pay to redesign packaging or to run an ISTA 6 lab test for fragile, liquid, or sharp products, and that certified items can receive a discount on FBA fulfillment costs between $0.04 and $1.32 per item. It also says you keep sending certified products to fulfillment centers the same way you send other FBA inventory.

Read that last sentence against the January 1 change. SIPP can lower the outbound fulfillment fee and skip Amazon’s added mailer. It is not, on that page, a waiver of inbound prep or of item labels. A certified unit still needs a scannable barcode. If your product needs a bag or bubble wrap to survive the fulfillment center, SIPP does not delete that need. Eligibility, the test, and the discount for a given ASIN are in Seller Central. The public page is the overview. The certification steps and what to hand a prep center are in [Amazon SIPP and FBA prep](/blog/amazon-sipp-fba-prep/).

## How to find a US prep center now

Use the directory as a map, then verify the center.

- Start with [all 441 listings](/) or [FBA prep centers by state](/fba-prep-centers/).
- Open [centers whose sites mention FBA prep](/services/fba-prep/). A badge means we found the words on the center’s site. It does not mean we placed a test order.
- For 311 centers, the state you are browsing comes from an address on that site. For 130, it comes from a third-party directory because no US address was on the site. Those listings say so. Do not treat a directory-only state as a confirmed warehouse.
- Pricing lines on a listing are verbatim fragments from the center’s site, checked November 24, 2026 or December 2, 2026. They are not a quote. The guide to [what FBA prep costs in 2026](/blog/fba-prep-cost-per-unit/) shows how to read them, and [how to choose a prep center](/blog/how-to-choose-an-fba-prep-center/) is the checklist to use before you ship.

If you run a center and the listing is missing or wrong, use [List your prep center](/list-your-prep-center/).

Nothing here is Amazon policy advice beyond the two public pages linked above. If Seller Central disagrees with this summary, Seller Central wins.
