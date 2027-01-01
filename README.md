# FBA Prep List

Directory of US Amazon FBA prep centers, published at [fbapreplist.com](https://fbapreplist.com).

The site is a static [Jekyll 4](https://jekyllrb.com/) build. A local generator reads `_data/centers.csv` and writes one page per center, state, and service. GitHub Actions deploys the build to GitHub Pages. This repo does not use the `github-pages` gem.

## Build

Ruby 3.2 or newer. CI uses Ruby 3.3.

```sh
bundle config set --local path vendor/bundle
bundle install
JEKYLL_ENV=production bundle exec jekyll build
ruby script/verify
bundle exec jekyll serve
```

`script/verify` checks the built `_site`: page counts, the sitemap, internal links, titles, JSON-LD, `CNAME`, and `robots.txt`.

## Data

`_data/centers.csv` is the publishable subset: rows whose `url_status` is `ok`. This edition has 442 centers in 40 states. December 16, 2026 owner corrections updated Shipux, NOW Fulfillment, and LuckyPrep, and removed Indy Prep. On December 18, 2026, Abanro Inc. in Irvine, California was added from an owner listing request after its public pages were checked, MGM Prep and Ship was updated, and Big Sky Prep N Ship was removed. On December 22, 2026, Kyle Curtis corrected Proven Prep Center in Portland, Oregon. On December 23, 2026, Hardway Enterprises Client Support corrected the Homer Glen, Illinois listing: current FBA/WFS and pick-and-pack rates, prep and 3PL minimums and setup fees, PackemWMS, and the street address. On December 24, 2026, Nixon Melean at PREPIFY Logistics asked to record the digital client portal on the Jacksonville, Florida listing. On December 27, 2026, Dmytro Piskariov corrected FlexDock (id 254): the display name, contact email, Staten Island and Las Vegas street addresses, TikTok Shop and returns flags, `$0 monthly minimums`, and the 24-hour fulfillment turnaround. The published URL stays `/prep-centers/flexdock/`. The phones on the listing remain `(718) 354-5430` and `(725) 274-6805`, which are the numbers on the center's public pages checked that day. On December 27, 2026, PREPIFY Logistics asked to add WhatsApp Business `+1 (904) 525-5182` (`https://wa.me/19045255182`) on the Jacksonville listing. The phone remains `(904) 204-2416` and the email remains `info@prepifylogistics.com`. The published URL stays `/prep-centers/prepify-logistics/`. On December 28, 2026, Edward at EdCo Fulfillment corrected the Fairview, Oregon listing: the hazmat flag is off, ShipBob is removed, and the unit-price and minimum fragments are the published monthly FBA prep tiers and the `$45.00` batch minimum from the second batch. The published URL stays `/prep-centers/edco-fulfillment/`. On December 29, 2026, Matt Brandenburg corrected the Prep Partners Group listing in Rochester, New Hampshire: the hazmat flag is off because they do not accept Class I or Class II hazardous materials, and the warehouse excerpt records customer visits Monday through Friday, 9 a.m. to 4 p.m., by appointment, with other times by arrangement, and dock receiving Monday through Friday, 8 a.m. to 4:30 p.m. The published URL stays `/prep-centers/prep-partners-group/`. On December 30, 2026, Tasdid Siddique at Cura Resource Group asked to list the Memphis, Tennessee warehouse and the Riverside, California warehouse. Cura Resource Group (Memphis) and Cura Resource Group (Riverside) were added from that owner listing request after the public pages were checked. The email on both rows is `info@curagroup.com`, which the owner submitted. The published URLs are `/prep-centers/cura-resource-group-memphis/` and `/prep-centers/cura-resource-group-riverside/`. On December 30, 2026, Gary Gerigorian at Ship Depot, Inc. submitted a listing request for a center that was already in the directory. The existing Palmdale row was updated after the public pages were checked: the warehouse excerpt records `114 Grand Cypress Ave, Palmdale, CA 93551`, Monday–Saturday 8am–4pm hours, and the published facility-size lines; ShipStation is added beside Extensiv; the pricing fragments are the current FBA prep, pallet-storage, and custom-quote lines; and the minimum fragment is the published `$1,500` monthly minimum. The display name stays `Ship Depot`. The hazmat flag stays blank. The Walmart WFS flag stays blank because the site mentions Walmart Marketplace and Walmart orders, and it does not mention WFS. The published URL stays `/prep-centers/ship-depot/`. The phones remain `(818) 510-1499` and `(209) 970-1313`, which are the numbers on the center's public pages checked that day. On December 31, 2026, Gwen Mabry at GBK Solutions asked to list the Moore, South Carolina center. GBK Solutions (id 445) was added from that owner listing request after the public pages were checked in a browser, because the site is JavaScript-rendered. The rendered pages name South Carolina and do not name Moore, so the city is the owner-submitted city and `state_basis` is `owner submission`. The owner asked not to publish a physical receiving address, and the checked pages did not show a street, so the warehouse excerpt is blank. The published URL is `/prep-centers/gbk-solutions/`. Column notes are in `_data/centers-README.md`.

To refresh the directory:

1. Re-check center websites and produce a new CSV with the same columns.
2. Keep only `url_status=ok` rows. Do not commit other statuses.
3. Do not rewrite cell values. Keep each fact's source URL.
4. Replace `_data/centers.csv`.
5. If the center or state count changes, update `EXPECTED_CENTERS` and `EXPECTED_STATES` in `script/verify`.
6. Rebuild and run `ruby script/verify`.

The generator publishes only fields that are present. A service badge means the center's site mentions that service. A blank flag is unknown, not a no. Price, minimum, setup, and turnaround text is shown as a verbatim fragment. Email tokens that are not real addresses (crawl junk, or a placeholder such as `user@domain`) are left out of the page. The CSV itself is not edited.

State-by-service combination pages are not generated. The home page filters by state and service instead, which keeps thin pages out of the index.

## Listing form

`formspree_endpoint` in `_config.yml` is the live Formspree form `https://formspree.io/f/xeagvnrb`.

The list-your-prep-center page shows a warning, and the build prints a warning, until that value is a real Formspree endpoint. Change it in `_config.yml` only. The form posts there and includes a `_gotcha` honeypot.

## Google ratings

`_data/google_ratings.csv` is optional. Columns: `id`, `name`, `match_status`, `google_name`, `google_address`, `rating`, `rating_count`, `checked_on`. `id` matches `centers.csv`. A row is shown only when `match_status` is `matched` and `rating` is present. The center page and the directory cards then show stars and the count, labeled as Google reviews. Any other row, and any center missing from the file, shows nothing. Google ratings are not copied into schema.org markup.

## Seller reviews

Each center page has a Leave a review form. It posts to the same Formspree endpoint, with hidden fields `type` (`review`), `center_id`, and `center_name`, plus a `_gotcha` honeypot. The email is required and is not published.

To approve a review:

1. Read the Formspree submission. Keep it only when the reviewer confirmed they used the center and the text is a real seller review.
2. Append a row to `_data/reviews.csv`: `center_id`, `rating` (1–5), `title`, `body`, `reviewer`, `date` (`YYYY-MM-DD`). Leave the email out. Quote any field that contains a comma.
3. Rebuild. The center page lists the review under Seller reviews, with the average and the count. When a center has at least one approved review, that page's JSON-LD includes schema.org `Review` and `AggregateRating` for those seller reviews only.

The file starts with a header and no rows. Do not add a review that was not submitted and checked.

## Deploy and DNS

Pushes to `main` run `.github/workflows/pages.yml`: Jekyll build, `script/verify`, then `actions/deploy-pages`. Pull requests build and verify, and do not deploy.

In the GitHub repo settings, set Pages to deploy with GitHub Actions.

`CNAME` contains `fbapreplist.com`, so the built site is served at the apex. At the DNS host, point the apex at GitHub Pages with the A records GitHub documents:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

Confirm those addresses in GitHub's Pages docs before you change DNS. They have been stable, and GitHub can change them. For `www`, add a CNAME to `smtlaissezfaire.github.io` if you want that hostname as well. The `CNAME` file in this repo lists the apex only.

The canonical site URL is `https://fbapreplist.com` with no base path.
