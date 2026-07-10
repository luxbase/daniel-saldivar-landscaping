# Daniel Saldivar Landscaping

Single-page marketing site for Daniel Saldivar Landscaping, a residential landscaping business serving Greater San Antonio, TX — services, gallery, testimonials, and a lead-capture contact form.

## Why it exists

Local service businesses win or lose on first impressions and ease of contact. This site turns searches for "landscaping San Antonio" into leads: clear service breakdown, visual proof, and a contact form plus tap-to-call/floating CTA on mobile.

## Live site

**[luxbase.github.io/dsl](https://luxbase.github.io/dsl/)**

![screenshot](docs/screenshot.jpg)

## Stack

- Next.js 15 (App Router, static export) · React 19 · TypeScript
- Tailwind CSS 3 · Framer Motion · next-themes (light/dark) · lucide-react
- Web3Forms for the contact form (client-side access key)

## Content model

All site content — business info, services, gallery, testimonials, trust signals — lives in [`lib/constants.ts`](lib/constants.ts). Edit that one file to update the site.

**Pending real content:** gallery/service images are Unsplash stock marked for replacement with real job photos.

## Develop

```bash
npm install
npm run dev      # http://localhost:3000
npm run build    # static export → out/
npm run lint
```

No environment variables required. The Web3Forms access key in `lib/constants.ts` is a publishable client-side key (it ships in the static bundle by design); leads are delivered to the email registered with that key.

## Structure

- `app/` — root layout (fonts, metadata, theme provider) and the single page
- `components/sections/` — Hero, Services, Gallery, About, Testimonials, Contact, CTA
- `components/layout/` — Header, Footer
- `components/ui/` — scroll animations, floating CTA, theme toggle
- `lib/constants.ts` — all content and business data

## Deploy

Push to `main` triggers [.github/workflows/pages.yml](.github/workflows/pages.yml): static build with `NEXT_PUBLIC_BASE_PATH=/dsl` → GitHub Pages.
