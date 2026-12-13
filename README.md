# Vantage Motors

A Nigerian car dealership site built around transparent naira pricing, full specifications and a direct WhatsApp enquiry — no "call for price".

[![Vantage Motors homepage](docs/preview.jpg)](https://dealership-omega.vercel.app)

**Live:** https://dealership-omega.vercel.app

## Screenshots

### Homepage
![Homepage](./assets/screenshots/homepage.png)

### Vehicle listing
![Vehicle listing](./assets/screenshots/vehicle.png)

### Mobile view
![Mobile view](./assets/screenshots/mobile.png)

## The problem

Most dealership listings in Lagos make the buyer do unnecessary work. The price is hidden behind a phone call, the specification is a paragraph of adjectives, and the only way to ask a question is to submit a form and wait.

Vantage Motors treats the listing as the salesperson. Every vehicle has a visible price, structured specifications, real photography and a WhatsApp link that opens with the car already named in the message. The buyer can shortlist before anyone has to call them.

## What it is

- **Filterable inventory** — browse new and pre-owned cars by body type, price, transmission, fuel and year, with sorting.
- **Vehicle detail pages** — price, mileage, specification, features, gallery and a context-aware enquiry action.
- **New arrivals** — a dated feed of recently listed stock.
- **Sell your car** — an owner submission flow for trade-ins and consignments.
- **Test drive and contact flows** — short, purpose-specific forms rather than one generic contact page.
- **WhatsApp-first enquiries** — the primary CTA opens a prefilled chat with the vehicle and page context.
- **Trust pages** — about, FAQ, privacy and terms, plus transparent "illustrative photography" labelling where images are not the actual unit.

## Stack

| Concern | Choice |
| --- | --- |
| Framework | Nuxt 4 (Vue 3, SSR/SSG) |
| Language | TypeScript |
| UI | Nuxt UI components with a custom showroom theme |
| Images | `@nuxt/image` with local assets and responsive sizes |
| SEO | `@nuxtjs/sitemap` and `@nuxtjs/robots` |
| Icons | Lucide via `@nuxt/icon` |
| Hosting | Vercel |

The inventory is modelled in typed data and repositories under `app/data`, `app/repositories` and `app/services`, keeping page components independent of where the stock comes from.

## Run it locally

```bash
npm install
npm run dev        # http://localhost:3000
```

| Script | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run generate` | Static generation |
| `npm run preview` | Preview the build |
| `npm run typecheck` | Type checks |
| `npm run lint` | Lint |

## Structure

```
app/
  pages/            # home, inventory, vehicle detail, new arrivals, sell, test drive
  components/       # cards, filters, gallery, enquiry panels
  data/             # vehicle inventory and site content
  repositories/     # inventory access layer
  services/         # enquiry and WhatsApp helpers
  composables/      # SEO and shared state
server/             # API handlers for enquiries
```

## What I'd do next

1. **Connect inventory to a real source.** A CMS or dealer feed would replace editing data files, and would let staff mark a car sold without a deploy.
2. **Add vehicle history and inspection notes.** For pre-owned stock, condition and history are the deciding factors; structured fields beat prose.
3. **Build a finance estimator.** Monthly payment ranges, deposit and tenure would answer the second question every buyer asks.
4. **Track enquiry quality.** Log which vehicle and CTA produced each WhatsApp click so the showroom knows what is actually being shortlisted.
5. **Automate image checks.** Enforce dimensions, aspect ratio and file size at build time so listings stay visually consistent as stock grows.

## License

Application code is MIT. Vehicle photography and marques belong to their respective owners.
