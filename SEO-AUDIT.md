# thegrounds.ae SEO audit (26 November 2026)

Baseline audit of the new site, run without Search Console or GA4 data (the domain is new). It follows the offplanproject.ae playbook (`offplanproject.ae/.cursor/rules/seo-playbook.mdc` and `document-campaign-keyword-silo.mdc`).

No search volumes are given. None are invented. Once Search Console has 4 to 6 weeks of impressions, re-rank the secondary keywords below with real query data.

## How to work on this site

- `python3 scripts/seo_build.py` owns every `<head>`, the header and nav, the footer, breadcrumbs, JSON-LD, image dimensions, table labels, `sitemap.xml`, `sitemap-images.xml` and `images-map.json`. Change titles, descriptions and OG images in its `PAGES` dict, never in the HTML.
- Run it after every content change. It prints an audit table and must end with `0 audit flag(s)`.
- After a deploy, run `bash scripts/submit-indexnow.sh`.
- Update `llms.txt` and `llms-full.txt` by hand when facts change.

## Keyword map (one primary cluster per URL)

| URL | Primary keyword | Secondary keywords | Intent |
|---|---|---|---|
| `/` (pillar) | the grounds by aldar | the grounds aldar, the grounds dubai, the grounds dubai silicon oasis, aldar dubai silicon oasis, aldar dubai holding new launch, vitality community dubai | Entity / navigational |
| `/townhouses/` | the grounds townhouses | aldar townhouses dubai silicon oasis, 3 bedroom townhouse dubai silicon oasis, 4 bedroom townhouse the grounds | Commercial |
| `/villas/` | the grounds villas | aldar villas dubai, twin villa dubai silicon oasis, 4 bedroom villa dubai silicon oasis | Commercial |
| `/amenities/` | the grounds amenities | vital house the grounds, the grounds life club, the grounds trails, vitality community dubai amenities | Informational |
| `/masterplan/` | the grounds masterplan | the grounds phase 1, the grounds aldar master plan, arden the grounds | Informational |
| `/location/` | the grounds location | where is the grounds by aldar, the grounds dubai silicon oasis location, the grounds nad al sheba, the grounds metro station | Informational |
| `/price-list/` | the grounds aldar price list | the grounds by aldar price, the grounds starting price, the grounds price per sq ft | Commercial |
| `/payment-plan/` | the grounds payment plan | the grounds aldar payment plan, 60/40 payment plan, the grounds booking amount | Commercial |
| `/brochure/` | the grounds aldar brochure | the grounds brochure pdf, the grounds interiors | Document (gated) |
| `/floor-plans/` | the grounds floor plans | the grounds townhouse floor plan, the grounds villa sizes | Document (gated) |

Silo rules:

- The pillar title never contains brochure, floor plans, payment plan or price list. The build script checks this.
- Each spoke title leads with its own keyword. No two titles or H1s are the same. The build script checks this too.
- Pillar schema: Residence, WebSite and FAQPage. Spoke schema: BreadcrumbList and FAQPage only, with no duplicate entity.
- The price table lives on `/price-list/`. The schedule, fees, escrow and steps live on `/payment-plan/`. Other pages carry one line on each and a link.

## Findings and fixes

| # | Finding | Severity | Fix |
|---|---|---|---|
| 1 | `/price-payment-plan/` duplicated the price table and 5/45/50 plan from `/price-list/` and `/payment-plan/`. It had no canonical and was still in the sitemap and llms.txt. | High (cannibalisation) | Page deleted. A 301 to `/price-list/` is in `vercel.json`. Its unique content (fees, steps, escrow, finance, Golden Visa FAQs) moved to the spoke that owns each intent. |
| 2 | No canonical on 5 of 9 pages, including the home page. | High | Self-referencing canonical with a trailing slash on every page. `vercel.json` sets `trailingSlash: true` and redirects `index.html` URLs. |
| 3 | H1s had no keyword: "The compact family home", "More ground, more quiet", "Dubai Silicon Oasis", "Floor plans & layouts". | High | H1s now carry the page keyword: "Townhouses at The Grounds by Aldar", "The Grounds location: Dubai Silicon Oasis", and so on. The old taglines moved into the lede. |
| 4 | No JSON-LD on 6 pages. No FAQPage or BreadcrumbList anywhere. | High | Generated from page content. FAQPage is built from the visible FAQ, so schema always matches the page. |
| 5 | Price list (118 words), payment plan (116), floor plans (220) and brochure (316) were thin, with no FAQ. | High | All pages are now 410 to 1,229 words, with 4 to 6 FAQs each, question-style H2s and register CTAs. Payment plan has a worked 5/45/50 table for every home. |
| 6 | 13 real renders were listed in the image sitemap but shown on no page. Google ignores sitemap images that are not on the page. | Medium | Renders placed on pages: four pillar images and a six-image amenities gallery on home, plus interiors on townhouses, villas, brochure and floor plans. The image sitemap and `images-map.json` are now generated from what the pages really show. |
| 7 | The hero image declared 1000×1240 but is 2880×1990, causing layout shift (CLS). Other images also had wrong sizes. | Medium | Every `.webp` gets its real width and height, read from the file. The hero image is preloaded with `fetchpriority="high"`. |
| 8 | The home page never linked to `/brochure/` or `/floor-plans/`. The footer nav differed on every page. Payment plan had a broken header (no logo, no menu bars). | Medium | Added a "Launch documents" section on home. One standard header, and a footer linking all 8 pages, on every page. Descriptive anchors replace "See villas". |
| 9 | Open Graph and Twitter tags were missing or partial on 7 pages. | Medium | Full OG and Twitter tags on every page, with image size and alt. |
| 10 | Em and en dashes in visible copy, against the house style. | Low | Removed. The build audit flags any that come back. |
| 11 | On mobile, the table labels were hardcoded, so the floor-plans "Plans" column showed as "Guide price". | Low | Labels now come from each table's header (`data-label`). |
| 12 | No 404 page. robots.txt had no AI-crawler groups and listed child sitemaps twice. | Low | Added a `404.html` with `noindex`. robots.txt now allows AI crawlers and points at the sitemap index. Sitemaps carry `lastmod`. |
| 13 | No visible statement that this is an independent site. Real estate is a YMYL topic. | Medium (E-E-A-T) | The footer now says "Independent marketing site" and gives a "Last reviewed" date. |

## Fixed in the follow-up pass (26 November 2026)

- **Lead capture:** The form now POSTs to `/api/leads/` (`api/leads.js`, a Vercel function with no dependencies). It is a line-for-line port of the offplanproject.ae pipeline: the same request fields, Salesforce payload, email layout and fields, Supabase row, and accept-on-failure behaviour. Leads go to Salesforce Web-to-Lead with the same org and fields as offplanproject.ae (project "The Grounds by Aldar", inquiry type SEO). A Resend email goes out when `RESEND_API_KEY` is set, and a Supabase row is saved when `SUPABASE_URL` and `SUPABASE_SECRET_KEY` are set. The function has a hidden bot-trap field, a rate limit and server-side validation.
- **Analytics:** No name, email or phone goes to the dataLayer. A successful lead fires `generate_lead`, plus the legacy `enquire_submit` without the phone number.
- **Privacy:** Added `/privacy-policy/` (`noindex`, kept out of the sitemap). The footer and the form link to it.
- **Hero image:** `home_banner-960.webp` (130 KB) and `home_banner-1600.webp` (294 KB) are served with `srcset` and a matching preload. The 2880 px original is kept for OG and Google Images.

## Official brochure update (8 December 2026)

Source: Aldar’s 99-page Phase 1 launch brochure. Every page was rewritten from it, and two spokes were added.

- **New spokes:** `/amenities/` (Vital House, Life Club, trails, sports, play, Night Trails) and `/masterplan/` (destination facts, landscape zones, 15-minute plan, Phase 1, eastern corridor). Both are in the header nav, footer and sitemap, and are linked from body copy on home, location, price list and brochure.
- **Corrected facts:** about 1,800 homes became almost 12,000 in the masterplan and 1,081 in Phase 1. Townhouse and villa areas are now GSA from the brochure (2,121, 2,642, 3,232, 3,039 and 3,553 sq. ft.). The cycle track figure is 11 km, not 12. The location is D54 opposite Nad Al Sheba, near DSO rather than in it, with access from Al Awir Road and Dubai to Al Ain Road. The Blue Line station is Dubai International City 2 and 3, a 400 m walk. The Q2 2030 completion date was removed because it is not in the brochure.
- **Added:** all 10 floor plan drawings, room dimensions, drive-time table, service charges by home, interior schemes, façade styles, 69 new WebP images from the brochure and the supplied renders (max 1600 px), and Residence schema with five SingleFamilyResidence entries.
- **Flag:** the brochure's Aldar page says "Entry from AED 2.7M" while its price table says AED 2,650,000. The site uses the table.

## Keyword coverage audit (8 December 2026)

Checked the live SERP for "the grounds by aldar" and related queries. Ranking pages are broker listings (famproperties, luxhabitat, metropolitan, offplan-dubai, opr). They quote conflicting prices (AED 2.8M, 2.9M), plans (5/45/50, 60/40) and handover (Q2 2030, Dec 2030). This site is the only one carrying the brochure's 2,650,000 price table, GSA, service charges and floor plans.

Fixed gaps: "the grounds aldar" and "aldar the grounds" variants (home FAQ; price list, payment plan and brochure H2s), "the grounds dubai silicon oasis" (home), handover FAQ (home, payment plan), investment and Golden Visa FAQ (home), "master plan" spelling, "off-plan" and "new launch" on home. Inbound body links to /location/ and /brochure/ raised from 2 to 5 each.

Not covered on purpose: rental yield and ROI figures (none published, none invented); reviews.

## Full audit (24 December 2026)

Checked: live site against the repo, status codes and redirects, Lighthouse, schema, internal links, sitemaps, copy, competitor pages and Aldar's project page (https://www.aldar.com/properties/en/thegrounds).

**Healthy:** all 11 pages return 200; http, www and non-slash URLs redirect; live mobile Lighthouse before the changes was 98 (home) and 100 (price list) for performance, 100 for SEO. GA4 page views fire. The domain has a Google site verification DNS record.

**Fixed:**

| Finding | Fix |
|---|---|
| Site said no handover date was published | Q1 2031 estimate from Aldar's page on home, payment plan, masterplan, schema and llms files |
| Vital House read as if it came with Phase 1 | Marked as a later phase; Phase 1 amenities FAQ added |
| Aldar's page now shows prices from AED 2.9M | Dated note and FAQ on the price list, and in the home FAQ. Brochure table and titles unchanged, see open items |
| No WebPage schema or link to the official project page | WebPage with `dateModified` on every page; `sameAs` to Aldar on the Residence |
| Every rebuild stamped all pages as changed today | Dates now move only when page copy, title or description changes (`scripts/seo_lastmod.json`, commit it) |
| Brass label text failed WCAG contrast (4.31:1) | Darker `--brass-deep`; Lighthouse accessibility 96 to 100 |
| CSS and JS revalidated on every page view | Content-hashed URLs, cached for a year |
| No favicon.ico or Apple touch icon | Added both |
| Form text said the project is in Dubai Silicon Oasis | Now "near" |

**Left alone:** smaller mobile images (the CSS crop needs the full 1100 px on phones). Instalment dates quoted by a broker site (June 2027 to June 2030), because Aldar's page does not show them.

## Still open

0. **Prices:** 3-bedroom townhouse moved from AED 2.65M to AED 2.9M on 24 December 2026 (first homes sold). Confirm availability and prices for the other four home types.

1. **Vercel environment variables** for the thegrounds project, using the same names as offplanproject.ae: `RESEND_API_KEY`, `RESEND_FROM` and `LEAD_TO_EMAIL` (the inbox; with the Resend sandbox sender it must be the Resend login email). These are required for the inbox email. Optionally add `SUPABASE_URL` and `SUPABASE_SECRET_KEY`. Until then, leads go to Salesforce only.
2. **Privacy policy entity:** add the operating company name, RERA ORN and a contact email once confirmed.
3. **Done 8 December 2026:** official brochure data is live (see below). Deploy, then run IndexNow so the two new URLs and the corrected pages are recrawled.
4. **Search Console and Bing Webmaster Tools:** a Google verification DNS record exists; confirm access, then submit `sitemap-index.xml` and request indexing for the 10 URLs.
5. **GTM:** if any tag used the `enquire_phone` variable, update it. Point conversion tags at `generate_lead`.
