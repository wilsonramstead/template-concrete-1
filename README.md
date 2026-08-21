# Concrete Contractor Website Template

A concrete contractor website template by **Wilson Innovations** — a single-page marketing site for driveway, patio and flatwork crews.

- **Build:** self-contained `index.html` (inline CSS + minimal JS) plus a local `assets/` folder of photos. Works from `file://` and degrades gracefully with JS disabled.
- **Status:** ships with a `noindex` robots meta (remove it when a client site goes live).
- **Fictional placeholder brand:** "Truline Concrete Co." serving the Tampa Bay Area. Swap the business name, phone, service area, reviews, and photos for the real client before launch.

## Sections

- Sticky header with logo mark, desktop nav, mobile toggle nav and a click-to-call button
- Full-bleed photo hero with headline, dual CTAs and three stat tiles (5★ rated, local crew, free estimates)
- Trust strip (star rating, driveway-replacement specialists, service area)
- Four-card services grid with photos (driveway replacement & removal, new concrete driveways, patios/walkways/slabs, widen/resurface/repair)
- "Why homeowners call us" feature band — checklist copy beside a pour-in-progress photo
- Full-width featured-review pull quote
- Six-card review grid with initial avatars and a rating kicker
- Contact & service-area block: "How it works" panel plus an hours-and-contact panel that auto-highlights today
- Orange call-to-action band with oversized phone number
- Four-column footer with services, service area, contact and the Wilson Innovations credit

## Design

- **Palette:** cement and paper neutrals (`#e9e8e4` / `#f5f5f2`) with charcoal (`#24262b`) and steel gray (`#58626d`) structure, plus a safety-orange accent (`#ef6a1e` / `#ff7d31`).
- **Fonts:** Frijole (chunky cast-concrete display) + Noto Serif Sinhala (body serif).
- **Motifs:** slab-edge card borders, orange sheen sweep on call buttons, poured-slab section rhythm.
- Style family: **clean-light** — bright, solid, contractor-credible.
- IntersectionObserver reveal animations with a scroll fallback sweep, gated behind `prefers-reduced-motion`. GeneralContractor JSON-LD with service-area framing. Lazy-loaded below-fold imagery, visible focus states, auto-updating copyright year.

## Customizing for a client

1. Replace brand name, logo mark, phone (`tel:` / `sms:` links), and service area.
2. Rewrite the reviews with the client's real testimonials.
3. Swap the placeholder photos in `assets/` for the crew's own jobs.
4. Update the JSON-LD business data, hours, and Open Graph / social tags.
5. Remove the `noindex` robots meta + comment when going live.

Website by Wilson Innovations — https://wilsoninnovations.net
