# Real Estate Agent Framework — "Sarah Coleman Realty"

A sellable **real-estate agent** website: featured property listings with a detail modal,
a **mortgage calculator**, an agent bio with stats, a **free home-evaluation (seller) form**,
testimonials, and a book-a-showing flow. Pure HTML/CSS/JS, no build step, hosts free on
GitHub Pages.

Built on the shared design-system starter kit, re-skinned upscale **navy + gold** with serif
headings, and reuses the catalog-grid + Pexels-image pattern from the other frameworks.

## Why it sells to agents

Solo agents need a personal site that does three jobs — **show listings**, **capture buyer
leads** (book a showing), and **capture seller leads** (home valuation). This template does
all three, plus a mortgage estimator to keep visitors engaged.

## Features

- **Listings grid** — filter by property type (House / Condo / Townhouse) and sort by price,
  bedrooms, or size. Status badges (New / Open House / Just Listed / Sold).
- **Property detail modal** — full specs (beds, baths, sqft, year, garage, lot), features,
  and "Book a showing" (prefills the contact form) / "Estimate mortgage" (loads the price
  into the calculator).
- **Mortgage calculator** — live monthly payment from price, down payment, amortization, and
  rate. Estimate only.
- **Agent about** section with credibility stats and badges.
- **Free home-evaluation form** (seller lead capture) + **contact / showing form** (buyer lead).

## Personalising for a client

1. **Brand & colours** — `:root` tokens in `styles.css`; agent name + brokerage in
   `index.html` (header, hero, about, footer).
2. **Listings** — edit the `LISTINGS` array in `app.js` (price, address, area, type, beds,
   baths, sqft, year, garage, lot, optional `badge`/`badgeAlt`/`badgeSold`, `features`, and
   a Pexels `query`).
3. **Real photos** — give a listing an `image:` path (e.g. `image:"assets/123-maple.jpg"`),
   and set the agent's real headshot. Real listing + headshot photos are what convert.
4. **Forms** — wire the valuation + contact forms to **Formspree** or a **Firebase** `leads`
   collection (the two highest-value lead sources for an agent).

## Local preview

```bash
python3 -m http.server 5550   # then open http://localhost:5550
```

## Notes

- Demo photos are pinned Pexels images — direct URLs in the `PEXELS_PHOTOS` map in
  `app.js`, so they load instantly with no API key or runtime fetching. To change a
  photo, paste a new pexels.com image address into the map; swap in the client's real
  photos (an `image:` path per listing) when sold.
- Demo only — the footer notes it's not affiliated with any real brokerage; update the
  brokerage, license #, and MLS disclaimers for a live agent.
- Hosting upgrade path for paying clients: Netlify / Cloudflare Pages + custom domain.

## Selling this site to a client (lead delivery)

Both forms (free home evaluation + contact/showing) are wired to **Web3Forms** so leads email the client automatically.

1. Get a FREE key at [web3forms.com](https://web3forms.com) using the **client's email**.
2. Paste it into `CONFIG.web3formsKey` in `app.js`.
3. Set `CONFIG.contactEmail` to the client's email (fallback + error message).
4. Test both forms from the live site and confirm the `🔔 NEW LEAD` emails arrive.

Free tier = 250 submissions/month per key. Both forms share one key.

## Legal pages, consent & accessibility (PowerStudio compliance kit)

Settings live in `site.json`. After editing it, rebuild the legal pages:

```bash
python3 ../_compliance-kit/build.py .
```

- **Pages:** `privacy.html`, `terms.html`, `cookies.html`, `accessibility.html`, all linked in the footer with a **Cookie settings** button.
- **Cookie consent:** an opt-in banner where "Reject" is as prominent as "Accept", plus a preferences dialog (`consent.js`).
- **Forms:** every form has a required, unticked privacy-consent checkbox (added by `form-consent.js`), plus a separate, unticked marketing opt-in (CASL). Each submission email includes the consent and its timestamp, which is your record of consent.
- **Modals and drawers** (`dialog-a11y.js`): focus moves in when they open, Tab stays inside, Esc closes them, focus returns to where you were, and the page behind can't be reached.
- **Accessibility:** passes an automated axe scan (WCAG 2.2 AA + best practices) with 0 violations, on desktop and mobile, on the home page and every legal page.

**Before going live:** the client must read and approve every policy (they're plain-language templates, not legal advice). Replace the placeholder business details and any sample testimonials. Set `"demo"` correctly in `site.json`, then rebuild.
