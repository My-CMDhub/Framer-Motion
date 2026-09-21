# Solar Saver

A single-page landing site, built to find out how much of a page's feeling comes from how it moves rather than what it says.

[![Next.js](https://img.shields.io/badge/Next.js-16-000000)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev)
[![Tailwind](https://img.shields.io/badge/Tailwind-v4-38BDF8)](https://tailwindcss.com)
[![Live](https://img.shields.io/badge/live-solvac.vercel.app-success)](https://solvac.vercel.app)

![Preview](./public/preview.png)

## What it is

It started as the real product page for a solar savings tool and ended up as a template, because the part I actually wanted to work on was the motion. Six sections — Hero, Problem, Waste, Solution, How It Works, Waitlist — paced as one continuous scroll rather than six blocks that each animate on entry.

There is no backend. The copy is placeholder copy for a product that was never built. What is real is the choreography.

## What's in it

- **Scroll as the timeline.** Lenis drives smooth scrolling; GSAP ScrollTrigger drives the two sections that need to be scrubbed rather than triggered (`Waste`, `HowItWorks`); Framer Motion handles entrances and micro-interactions everywhere else. Three libraries because they are good at three different things, not for the sake of it.
- **A dark palette built around one accent.** Orange through coral on near-black, carried from the CSS variables into the 3D backgrounds so the WebGL and the DOM agree on the colour.
- **Two WebGL backgrounds**, configured rather than written — see below.
- **An exit-intent prompt** (`components/ui/ExitPopup.tsx`) and a character-level text reveal (`components/ui/text-reveal.tsx`).
- **Route-generated metadata**: `app/robots.ts`, `app/sitemap.ts`, `app/manifest.ts`, and a dynamic OpenGraph image in `app/opengraph-image.tsx`.

## Third-party components

Two of the visual effects are [React Bits](https://reactbits.dev) components, used under their MIT licence. I integrated and tuned them; I did not write them.

| Component | Source | What I did |
|---|---|---|
| `components/Hyperspeed.tsx` | React Bits — Hyperspeed | Configured through `HYPERSPEED_OPTIONS` in `components/sections/Waitlist.tsx`: the `turbulentDistortion` profile, lane and camera geometry, light-stick and car-light ranges, and a full recolour to the page's orange-on-black palette. Loaded with `next/dynamic` and `ssr: false`, because Three.js has no business running on the server. |
| `components/Orb.tsx` | React Bits — Orb | Used in the hero at `hue={0}`, `hoverIntensity={0.15}` and `rotateOnHover={false}` — hover response dialled most of the way down so it reads as ambient light rather than as a thing you are meant to poke. |

Everything under `components/sections/`, `components/layout/`, `components/ui/` and `app/` is mine.

## Run it locally

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
```

No environment variables. Nothing to configure.

## What it doesn't do yet

- **The waitlist does not submit anywhere.** `handleSubmit` in `components/sections/Waitlist.tsx` is a `setTimeout` that shows the success state. Replace it to connect a backend.
- **Accessibility is not finished.** There is one `aria-label` in the whole project, and the scroll-scrubbed sections have no keyboard equivalent. `prefers-reduced-motion` is honoured in two places, which is not the same as being honoured.
- **The copy is placeholder.** Every number on the page is invented. It is a template, and treating it as a case study for solar savings would be a mistake.
- **No tests, and no Lighthouse run to back the word "performance".** The three animation libraries together are not small.

## Credits

- [React Bits](https://reactbits.dev) — Hyperspeed and Orb, MIT
- [Framer Motion](https://motion.dev), [GSAP](https://gsap.com), [Lenis](https://lenis.darkroom.engineering)
- Icons by [Lucide](https://lucide.dev)
