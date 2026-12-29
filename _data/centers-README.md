# Note for this repository

`centers.csv` in this folder is the publishable subset: only rows whose `url_status` is `ok` (439 centers in 40 states). The November 24, 2026 research export contributed 349 of those rows. 89 centers (ids 353–441) were added December 2, 2026. On December 16, 2026, owner emails corrected Shipux, NOW Fulfillment, and LuckyPrep, and Indy Prep was removed because the owner said it is not an FBA prep center. On December 18, 2026, Abanro Inc. (id 442) was added from an owner listing request after its public pages were checked, MGM Prep and Ship was updated, and Big Sky Prep N Ship was removed because the owner said she is semi-retired. On December 22, 2026, Kyle Curtis corrected Proven Prep Center (id 279): the display name, Portland street address, Amazon FBA unit-price tiers, and the photography and international/import flags. The published URL stays `/prep-centers/proven-prep/`. On December 23, 2026, Hardway Enterprises Client Support corrected Hardway Enterprises (id 137): FBA/WFS prep and pick-and-pack rates from the 3PL pricing page, prep and 3PL minimums and setup fees, PackemWMS in place of ShipBob, and the Homer Glen street address. The published URL stays `/prep-centers/hardway-enterprises/`. The phone on the listing remains `(815) 524-0805`, which is the number on the center's public pages checked that day. On December 24, 2026, Nixon Melean at PREPIFY Logistics (id 370) asked to record the digital client portal: clients can track lots and access inventory information online. The software column now includes `client portal mentioned`. The published URL stays `/prep-centers/prepify-logistics/`. On December 27, 2026, Dmytro Piskariov at FlexDock (id 254) corrected the Staten Island listing: the display name is `FlexDock`, the contact email is `id@flexdock.us`, the warehouse excerpt records `101M Ellis St, STE-9, Staten Island, NY 10307` and `3170 Polaris Ave, Unit 11, Las Vegas, NV 89102`, and the TikTok Shop and returns flags are Y. The minimum fragment is `$0 monthly minimums`. The turnaround fragment is `Orders Are Picked, Packed and Shipped in 24 Hours or Less`. The published URL stays `/prep-centers/flexdock/`. The phones remain `(718) 354-5430` and `(725) 274-6805`, which are the numbers on the center's public pages checked that day. On December 27, 2026, PREPIFY Logistics (id 370) asked to add WhatsApp Business as an extra contact. The optional `whatsapp` column is `+1 (904) 525-5182`, which the listing turns into `https://wa.me/19045255182`. The phone remains `(904) 204-2416` and the email remains `info@prepifylogistics.com`. The published URL stays `/prep-centers/prepify-logistics/`. On December 28, 2026, Edward at EdCo Fulfillment (id 421) corrected the Fairview, Oregon listing: the hazmat flag is blank because they do not accept hazardous materials or loose lithium batteries, ShipBob is removed from software, the unit-price fragments are `$1.60 per unit for units 1-300`, `$1.35 per unit for units 301-1,000`, and `$1.10 per unit from unit 1,001`, and the minimum fragment is `$45.00 minimum per batch from the second batch`. The published URL stays `/prep-centers/edco-fulfillment/`. On December 29, 2026, Matt Brandenburg at Prep Partners Group (id 219) corrected the Rochester, New Hampshire listing: the hazmat flag is blank because they do not accept Class I or Class II hazardous materials, and the warehouse excerpt records `Customer visits: Monday through Friday, 9 a.m. to 4 p.m., by appointment. Other times can be arranged.` and `Dock receiving: Monday through Friday, 8 a.m. to 4:30 p.m.` from `https://preppartnersgroup.com/geo-northeast`. The published URL stays `/prep-centers/prep-partners-group/`. Rows with any other status were left out of the site repository on purpose.

The rest of this document describes the research file and every column.

# prep-centers.csv: US Amazon FBA prep center seed dataset

Built Nov 24, 2026 (PT), following the Directory Guide's "Data: collect, enrich, keep fresh" and "Curate the data" pages.
We used other directories only to discover centers. Every fact in the file comes from the center's own website, except the `directory_listed_location` column. No descriptions were copied.

## Counts
- 475 unique US candidate domains after merging the 4 discovery sources and removing duplicates by domain.
- **352 `ok`**: the site loads and its own text mentions Amazon, FBA, FNSKU or prep center.
- 38 `live_no_amazon_mention`: the site loads but its HTML never mentions Amazon or FBA. It may be built with JavaScript, may have changed business, or may not be a prep center.
- 30 `unreachable_connection_error`: the domain has DNS records, but the site didn't respond or returned a TLS/connection error on Nov 24.
- 55 `dead_no_dns`: no A record (NXDOMAIN, checked with Google DNS-over-HTTPS). These businesses have most likely closed.
- 3P Mercury was removed: it's seller software (sourcing, shipments, and a "3P Certified" prep-center network), not a prep center. EnZone PrepWorks (Conroe, TX) and Elkhorn Prep & Ship (Billings, MT) say on their own sites that they're 3P Mercury certified.

## Discovery sources (`discovered_via`)
| key | URL | what we took |
|---|---|---|
| fbaprepfinder | https://fbaprepfinder.com/prep-centers/ (499 profiles) | name, listed city/state, domain |
| ecomcircles | https://ecomcircles.com/prep-centers/ (287 profiles) | name, listed city/state, website |
| cleartheshelf | https://cleartheshelf.com/amazon-fba-prep-center-services/ (289 rows) | name, state, website |
| scott | Scott's own list | PrepWorx |
Not mined: fbaprepcenters.org (554 listings; it blocked our crawler), prepcentersearch.com (334; contains spam), Google Maps, Reddit and Facebook groups, and the Amazon Service Provider Network (requires a seller login).

## Columns
- `id`, `name` (shortest name given by the directories), `website` (the URL after redirects), `domain`
- `url_status`: ok / live_no_amazon_mention / unreachable_connection_error / dead_no_dns. `http_code` is the home page status. `redirects_to` is filled when the site redirects to a different domain.
- `hq_city`, `hq_state`: the first US address ("City, ST 12345") found on the center's own site. `address_source_url` is the page it came from.
- `warehouse_states_on_site`: every state that appears in an address on the site.
- `directory_listed_location`: the location the discovery directories give, shown separately because it's third-party.
- `state_for_filtering`: the state from the center's own site, or from the directory listing when the site has none. `state_basis` says which.
- `sales_tax_free_state`: Y when `state_for_filtering` is DE, OR, NH, MT or AK; N for any other state; blank when the state is unknown.
- Service flags (`fba_prep`, `fbm_dtc_fulfillment`, `walmart_wfs`, `tiktok_shop`, `returns_removals`, `bundling_kitting`, `photography`, `storage`, `international_import`, `hazmat`, `wholesale_prep`): **Y means the center's own pages mention the service.** Blank means we found no mention, which is not proof they don't offer it. `wholesale_prep` was added December 18, 2026 and uses that same Y/blank rule. Centers not rechecked for it stay blank. `services_source_urls` lists the pages we read (the home page plus up to 5 pricing, services, contact, about or FAQ pages).
- `unit_pricing_excerpt` and `pricing_source_url`: up to 3 verbatim "$X per unit/item" excerpts. Keep each excerpt as a complete phrase. If a length cap is needed, break at a word boundary and end with "…". The original research extract used a regex of `$… per unit` plus 40 characters, which cut many lines mid-word; those lines were completed from the center's site text, or ended at a word boundary with an ellipsis when the site could not be recovered.
- `minimum_excerpt`, `setup_fee_excerpt`, `turnaround_excerpt`: the verbatim sentence fragments that mention each, with the source URL. **Read these, don't treat them as values.** A fragment can be a "no minimums" statement, an FAQ question, or a testimonial.
- `warehouse_excerpt` and `warehouse_source_url` (optional): verbatim fragments that name warehouse locations or hours when those facts do not fit the city and state columns. Blank for listings that do not use them.
- `software_mentioned`: named software (ShipStation, Extensiv, 3P Mercury, InventoryLab...), or "client portal mentioned". This is a mention only. ShipBob and ShipStation are sometimes named as competitors rather than tools the center uses.
- `email`, `phone`: from mailto/tel links and visible text on the center's own site. These are business contacts only. `contact_source_url` is the page.
- `whatsapp` (optional): WhatsApp Business number when the center asks to publish one. Blank means the listing does not show WhatsApp. The generator builds a `https://wa.me/` link from the digits.
- `discovered_via`, `discovery_urls`, `checked_on`. The original research pass is 2026-11-24. Centers added December 2, 2026 use 2026-12-02. A later refresh of one listing uses the date that listing's public pages were checked. The directory-wide "checked" line is the latest of these dates.

## Coverage notes and gaps
- Field fill rate among the 352 ok rows: own-site address 226, unit pricing 135, minimums 131, setup-fee fragment 74, turnaround 107, software 112, email 268, phone 200.
- About 36% of state values come from the directory listing, not the center's own site.
- The crawler reads raw HTML only, so sites built with JavaScript (Wix, some React sites) undercount services and pricing.
- The list mixes prep specialists with general 3PLs that offer FBA prep. A prep-specialist vs 3PL type column still needs a human pass.
- The guide's Step 4: check a random 10% by hand before publishing. If that check finds errors, check everything.
- To keep it fresh: re-run `prep/crawl.py` and then `prep/extract.py` every month and flag changes. Working files are in `prep/`.
