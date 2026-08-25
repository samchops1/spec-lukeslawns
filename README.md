# Luke's Lawn and Landscaping — spec-site preview

- **Suggested slug:** `lukeslawns`
- **Target host (not live, do not claim it is):** lukeslawns.capitalreconsulting.com
- **Current public site:** https://lukeslawnllc.wixsite.com/lukeslawns
- **Also live:** /about-us, /services-1, /faq-s
- **Site path:** `/workspace/previews/lukeslawns/index.html`
- **One-line note (Outreach):** Replaced the thin Wix brochure — leftover 2022 Summer Services pitch and “4 years / current Junior” copy — with a Parker Saturday-route card for Luke's Lawns: neighborhood crew, 80 houses weekly, click-to-call 720-326-9508.

This folder is a static preview only. Do not deploy. Do not treat the target host as live.

## What changed vs their current site

Stripped the Wix chrome, the leftover “Contact us NOW for 2022 Summer Services” CTA, the stale “Serving the Parker Community for 4 years” line, the leftover “current Junior at CU Boulder” bios, awkward “infiltrating tight-knit communities” wording, and Wix “press to zoom” stock/owner tiles. Rebuilt a mobile-first four-page shop as a Parker Saturday route card: sun-bleached sidewalk paper `#efe8d6`, wet-turf green `#2a8a3e`, late-day gold `#f0b429`, work-boot brown `#6b4226`, pickup navy `#1e2d4a`, Fraunces + Outfit, a sticky call/email dock on phones, and type + original SVG instead of Wix media.

## Facts used (with sources)

| Fact | Source |
| --- | --- |
| Brand **Luke's Lawn and Landscaping** / **Luke's Lawns** / **Luke’s Lawns** | Homepage / Wix title |
| **Lawn Care Services in Parker, Colorado** | Homepage |
| City **Parker, CO 80134** | Homepage / About / FAQ |
| Founded by **Luke Bille** (Co-Founder and CEO) and **Cameron Klein** (Co-founder and CFO) | Homepage owners + About |
| Luke: Ponderosa High School class of 2020; started mowing at 15 | About bio (usable parts only) |
| Cameron: Ponderosa alum | About bio (usable parts only) |
| Neighborhood lawn service; hardworking local young men **16-21** | About Us |
| Grown from a few houses around the block per week to **over 80 houses weekly** | About Us |
| Started in high school; **2017** printed as the start year | FAQ (“started sophomore year of high school back in 2017”) |
| Formula: supporting local communities, putting high school kids to work, high quality dependable landscaping, affordable prices | Homepage |
| College money / experience / fun summer job | Homepage about blurb |
| Phone **720-326-9508** / `tel:+17203269508` (“Text or Call”) | Homepage + Services — primary CTA |
| Phone **720-882-2842** / `tel:+17208822842` | FAQ Contact — second line |
| Email **lukeslawnco@gmail.com** | Printed mailto |
| Hours **Monday–Saturday 8am–6pm, Sunday Closed** | FAQ |
| Quote form **https://forms.gle/QLonJi5ns6zk93B77** | Services |
| Services: Lawn Mowing / Native Mowing (weekly, bi-weekly, or sporadic; trimming, edging, bagging, blowing clippings); Drought cautious landscape makeover; Mulch, Sod, Gravel, Rock, and Planting; Full Yard Clean Ups; Tree Removal or Installation; Weeding Service (full weed clean out at **$100 an hour**); Misc. Landscaping Projects (“You name it, we do it!”); Aeration (Spring and Fall only) | Services |
| Bad weather: resume the following day and double up the team | FAQ |
| Winter: employees and exec board are in high school or college; winter is school / getting ready for next season | FAQ |
| Billing: invoice by email, card online; also check or PayPal; invoice preferred | FAQ |
| ©**2022** | Footer — copyright only |

## Facts deliberately omitted / stale

- **“Serving the Parker Community for 4 years”** — leftover homepage claim. Not printed as current. Do not invent “9 years.”
- **“Coming up on four summers later”** / **“Contact us NOW for 2022 Summer Services”** — leftover 2022 pitch. Not copied into customer copy.
- **Luke / Cameron “current Junior at CU Boulder”** — leftover 2022 bios. Names, roles, Ponderosa (Luke class of 2020), and Luke mowing since 15 are used. Do not present “current junior” as 2026-true. Do not invent graduation, a new major, or an MBA.
- **“Started sophomore year of high school back in 2017”** — 2017 is used as `foundingDate` in JSON-LD and a soft “started in high school” line. The “4 years” arithmetic is not printed.
- **©2022** is copyright only. Not treated as a founding year.
- **Street address, insurance, license, reviews, extra cities, extra services, extra prices, extra people** — not printed as facts on the live pages. Not invented.
- **Wix “press to zoom” frames** — leftover stock or unnamed owner tiles. Not treated as job photos. Not downloaded.
- **Wix builder banner** and template chrome.
- **Any claim this preview is live** at lukeslawns.capitalreconsulting.com.

## Pages

- `index.html` — Parker lawn care hero, 80 houses weekly, high-school kids / college money, primary call 720-326-9508, mailto, service snapshot
- `services.html` — the eight printed services only
- `about.html` — Luke + Cameron as printed (junior-status stripped), neighborhood crew, 80 houses
- `contact.html` — both phones, email, Parker CO 80134, hours, Google form link, mailto draft form

Forms open a mail draft to lukeslawnco@gmail.com. They do not post to Wix. The printed Google form is linked as-is.

## Images

No real job photo. Live Wix frames are leftover stock or unnamed zoom tiles. Hero is `assets/hero.svg` (Parker lot with a mower route). Logo is a navy-and-turf SVG plus an SVG favicon. No 1MB+ files. No fat original.

## JSON-LD

`LawnService` on the homepage only, verified fields: name, both telephones, email, live Wix URL, Parker CO 80134, openingHours Mo-Sa 08:00-18:00, description, founder Luke Bille + Cameron Klein, foundingDate 2017. No aggregateRating, no street, no invented geo.

## Blockers

- Owner bios on the live Wix page are leftover 2022 copy (current junior / CU Boulder). Usable: names, roles, Ponderosa, Luke mowing since 15.
- No street address, insurance, license, or reviews on the live Wix pages.
- Thin Wix brochure still pitching 2022 Summer Services.
