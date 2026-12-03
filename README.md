# NeuroLoop: learn effectively with AI

A dark, motion-rich learning site built with **Next.js (App Router) · TypeScript · Tailwind CSS v4 · GSAP + ScrollTrigger · Lenis · Motion · React Three Fiber · PostgreSQL (Drizzle)**.

## Run it

```bash
npm install
cp .env.example .env            # or create .env with DATABASE_URL=postgresql://user:pass@host:5432/db
npx drizzle-kit push            # creates the `subscribers` table (the API also self-heals if you forget)
npm run dev                     # http://localhost:3000
npm run build && npm start      # production
```

Optional env vars: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_ANALYTICS_PROVIDER` (`plausible` | `ga4`), `NEXT_PUBLIC_PLAUSIBLE_DOMAIN`, `NEXT_PUBLIC_GA4_ID`.

## Where things live

| Want to change…                      | Edit                                                    |
| ------------------------------------ | ------------------------------------------------------- |
| Brand name, colours, nav, socials    | `src/config/site.ts` (colours are injected as CSS vars) |
| Analytics / sponsor & ad slots       | `src/config/site.ts`, `src/lib/analytics.ts`, `src/components/ads/SponsorSlot.tsx` |
| All section copy                     | `src/data/copy.ts`                                      |
| The 24 tips                          | `src/data/tips.ts` (each tip also gets its own page, OG image and sitemap entry) |
| Prompt Lab examples                  | `src/data/prompt-lab.ts`                                |
| Quiz, roadmap, FAQ, testimonials     | `src/data/quiz.ts`, `roadmap.ts`, `faq.ts`, `testimonials.ts` |
| "Why AI" statements & stats          | `src/data/why.ts`                                       |
| Fonts                                | `src/app/layout.tsx` imports + `--font-*` in `globals.css` |
| Orb layouts                          | `src/config/orbs.ts`                                    |

Reusable pieces: `SplitText`, `SectionReveal`, `MagneticButton`, `TiltCard`, `Orbs`, `AnimatedNumber`, `Typewriter`, `TransitionLink`, `SaveTipButton`, `SponsorSlot` (`src/components/ui`, `src/components/ads`).

## Notes

- Testimonials are **sample content**; replace them before launch.
- Stats on the "Why AI" section cite Bloom (1984) and Roediger & Karpicke (2006); keep sources if you edit them.
- Easter egg: press **K** (not while typing) or enter the Konami code. On touch devices, tap a letter of the footer wordmark.
- `prefers-reduced-motion` disables Lenis, pinning, the preloader animation, custom cursor, marquee and WebGL motion; layouts fall back to static equivalents.
