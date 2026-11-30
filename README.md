# Dee Hnatko — Tri-City Real Estate · Redesign Concept

An **unsolicited redesign concept** by [MoinWeb](https://moinweb.info) for
**Dee Hnatko, Personal Real Estate Corporation — RE/MAX Sabre Realty Group,
Port Coquitlam, BC**.

> **This is NOT the official website of Dee Hnatko / Tri-City Real Estate.**
> It is a design concept created for outreach, to show what a modern version
> of her website could look like. It is not affiliated with Dee Hnatko or
> RE/MAX. Her current official site is
> <https://homeforsalevancouverbc.com/>.

## What is in this demo

- `index.html` — hero, services (buying / selling / relocation / condos &
  new construction / luxury & investment / staging advice), why-choose-Dee,
  service areas, real client testimonials (cited), FAQ, call-to-action.
- `about.html` — Dee's story, awards (RE/MAX Hall of Fame, Gold Master
  Medallion, MLS® Medallion Club Top 10%, RE/MAX 100% Club, Top 100 RE/MAX
  Western Canada for Customer Satisfaction), specialties, community work.
- `contact.html` — contact details and a **demo form**. The form does not
  send anything by itself: it opens the visitor's own email app addressed
  to `dhnatko@remax.net` (mailto). The page says this clearly.
- `netlify.toml` — static deploy config (`publish = "."`, no build command).

Design: modern, mobile-responsive, fast (Tailwind CDN), dark theme with
coral accent in the style of [moinweb.info](https://moinweb.info).
All visuals are CSS/SVG/gradient only — no photos were copied or hotlinked
from Dee's site.

## Facts used — and where they were verified (30 Nov 2026)

| Fact | Source |
|---|---|
| Cell 604-831-3215; Office 604-942-0606; Toll free 888-942-0606; email dhnatko@remax.net | <https://homeforsalevancouverbc.com/> (homepage + footer) |
| Office address 340 – 2755 Lougheed Hwy, Port Coquitlam, BC V3B 5Y9 | <https://www.remax.ca/bc/dee-hnatko-107321-ag> (current RE/MAX profile) |
| 25 years experience; languages English & Greek; specialties (investment, condos, new construction, relocation, foreclosure, luxury); hobbies (travel, gardening, reading); civic work (Hospice, Chamber of Commerce, Children's Miracle Network) | <https://www.remax.ca/bc/dee-hnatko-107321-ag> |
| Awards: RE/MAX Hall of Fame, Gold Master Medallion, MLS Medallion Club Top 10%, RE/MAX 100% Club, Top 100 RE/MAX Western Canada for Customer Satisfaction; interior decorating background; Children's Miracle Network + Annual Blanket Drive | <https://homeforsalevancouverbc.com/about-dee-hnatko.html> |
| Service areas: Coquitlam, Port Coquitlam, Port Moody, Vancouver, Burnaby, New Westminster, Langley, Maple Ridge, Pitt Meadows | About page + RE/MAX profile |
| Free home evaluation; buying/selling guidance | <https://homeforsalevancouverbc.com/buying.html> and homepage |
| Testimonial quotes (Meryl & Jack Glazier; Sylvia & Nick) | <https://homeforsalevancouverbc.com/testimonials.html> — short excerpts, attributed |
| 5.0★, 24 reviews + Birdeye quote | <https://reviews.birdeye.com/re-max-sabre-realty-group-dee-hnatko-173504548429607> |
| Facebook facebook.com/deehnatko; LinkedIn linkedin.com/in/deehnatko | <https://homeforsalevancouverbc.com/> |
| Slogan “Get Packing!” | RE/MAX profile + About page |

**Notes / discrepancies found during research:**

- Dee's own site footer lists the office as **#102 – 2748 Lougheed Highway,
  Port Coquitlam, BC V3B 6P2**, while her current RE/MAX profile lists
  **340 – 2755 Lougheed Highway, Port Coquitlam, BC V3B 5Y9**. This demo
  uses the RE/MAX profile address (the more current source). Worth
  confirming with Dee before any live use.
- The fax number (604-945-5053) shown on her old site was deliberately
  left out of this modern demo.
- Her old site's Twitter link uses a legacy format
  (`twitter.com/#!/RemaxSabre`); it was not included as a link — only the
  verified Facebook and LinkedIn profiles are linked.
- No sales volumes, days-on-market or other performance numbers are claimed
  anywhere in this demo (third-party estimates were found but not used).

## Deploy

Static site — deploy the repository root as-is (Netlify: `netlify.toml`
already included; publish directory `.`, no build command).

## Contact (MoinWeb)

- Website: <https://moinweb.info>
- This concept was built for outreach to Dee Hnatko. If she would like it
  changed, corrected or taken down, MoinWeb will do so on request.
