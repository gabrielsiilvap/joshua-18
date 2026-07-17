# Joshua 18

The public website for Joshua 18, a YWAM young leaders gathering. Static Astro site —
no CMS, no backend, no trackers.

## Stack

- **Astro** (static output)
- Vanilla CSS with custom properties — no Tailwind, no framework
- Self-hosted fonts: Bricolage Grotesque, Space Grotesk, Space Mono (`/public/fonts`)
- Near-zero JS: one shared scroll-reveal `IntersectionObserver` and a mobile nav toggle.
  Everything renders and reads fully with JavaScript disabled.

## Running it

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # outputs static site to /dist
npm run preview   # serve the built /dist locally
```

`/dist` is a plain static folder — deploy it as-is.

## Deploying

**Netlify** — connect the repo, or drag-and-drop `/dist`. Build command `npm run build`,
publish directory `dist`. No environment variables needed.

**GitHub Pages** — build locally (`npm run build`) and push the contents of `/dist` to a
`gh-pages` branch (or use an action that runs `npm run build` and publishes `dist`). If the
site is served from a subpath (`username.github.io/repo`), set `base` in `astro.config.mjs`
accordingly and update `site` to match the final URL.

## Placeholder tokens

Real-world details (dates, cost, location, the registration form's actual endpoint) aren't
invented — they're left as `[[ TOKEN ]]` placeholders for Gabe to fill in before launch.

| Token | File | What it needs |
| --- | --- | --- |
| `[[ DATES TBC ]]` | `src/pages/gathering.astro` | Gathering dates |
| `[[ LOCATION TBC ]]` | `src/pages/gathering.astro` | Gathering location |
| `[[ DATES ]]` | `src/pages/register.astro` | Gathering dates (register page) |
| `[[ COST ]]` | `src/pages/register.astro` | Registration cost |
| `[[ WHAT'S INCLUDED ]]` | `src/pages/register.astro` | What's included in the cost |
| `[[ FORM EMBED URL ]]` | `src/pages/register.astro` | The registration form has no backend. Replace the `<form action="...">` value with a real form service endpoint (Formspree, Google Forms POST URL, etc.) |

Search the codebase for `[[` to find all of them at once:

```bash
grep -rn '\[\[' src/pages
```

## Photography

Every `ImagePlate` renders a marked placeholder (`[ FULL-BLEED B&W FILM — ... ]`) until a
real photo is supplied. Drop black-and-white images into `/public/img/` and pass them as the
`src` prop to `ImagePlate` — the component applies the grayscale/contrast treatment
automatically. No images have been sourced or generated for this build; that's intentional.

## Content

`/field-notes` is powered by an Astro content collection (`src/content/field-notes/*.md`,
config in `src/content.config.ts`). Add a new Markdown file with `title`, `date`, and
`excerpt` frontmatter to publish a new note.

## Structure

```
src/
  components/   Nav, Tag, Marquee, ImagePlate, Steps, Footer, Reveal
  layouts/       Layout.astro (head, fonts, nav, footer, reveal script)
  pages/         index, motion, gathering, register, 404, field-notes/
  styles/        global.css — design tokens (§4 of the brief) and shared primitives
  content/       field-notes markdown collection
public/
  fonts/         self-hosted woff2 files
```
