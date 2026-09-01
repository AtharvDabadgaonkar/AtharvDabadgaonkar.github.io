# Atharv Dabadgaonkar — Product Manager Portfolio

A single-page, dependency-free portfolio site. No build step, no framework, no npm install — one `index.html` that runs anywhere.

**Live sections:** hero · 13 case studies with category filtering · about · experience timeline · skills · testimonials · contact

### Interaction

- **Command palette** — `⌘K` / `Ctrl K` (or just `/`) opens fuzzy search across every case study, category, section, and action. Arrow keys to move, `↵` to open.
- **Four playable demos inside the case studies** — see below.
- **Filtering** — category chips, plus click any tag or tool anywhere on the site to filter by it. Skill names in the Skills section are clickable and jump to the work that uses them.
- **Grid / list view** toggle and four sort orders.
- **Case study reader** — slide-in panel with a sticky section nav (scroll-spy), reading progress bar, copy-link button, `←` `→` between studies, `Esc` to close.
- **Process section** — a four-phase stepper (Discover / Define / Deliver / Measure) that auto-advances while on screen, pauses on hover, and links its tools back to the matching case studies.
- **Tools marquee** — an infinite ticker that pauses on hover.
- Light/dark theme with a circular view-transition sweep, remembered across visits. Scroll rail down the left edge, scroll progress, animated counters, sparklines and skill bars, cursor-tracked light in the hero, subtle 3D tilt on cards, word-by-word heading reveals. All motion respects `prefers-reduced-motion`.

### Design system

| | |
|---|---|
| **Display** | Instrument Serif — hero name, section titles, case study titles |
| **UI / body** | Inter |
| **Mono** | JetBrains Mono — section numbers, metrics, labels, timestamps |
| **Texture** | SVG film grain overlay, faded dot grid, drifting aurora gradients in the hero |
| **Accent** | royal indigo `#3348E0` → violet `#7B3FD4`, used as a gradient (`--grad`) on the brand mark, primary buttons, scroll progress, and the hero highlight |
| **Category colours** | five hues, one per category, validated for colour-vision deficiency and contrast in **both** light and dark modes (all six checks pass: lightness band, chroma floor, CVD separation, normal-vision floor, contrast) |

| Category | Light | Dark |
|---|---|---|
| Product Management & Strategy | `#3348E0` | `#6E7DF2` |
| UX & Product Design | `#C2255C` | `#DE6089` |
| Data Analytics & Visualization | `#0089A8` | `#1F9FBA` |
| Data Engineering | `#B45309` | `#C27B31` |
| Machine Learning & AI | `#8E31B4` | `#BC6AD4` |

Dark steps were chosen for the dark surface, not flipped from light. If you change a hue, re-check that it still separates from its neighbours under deuteranopia — an earlier green failed against the pink, and an earlier violet failed against the blue once the accent deepened to indigo.

### The interactive demos

| Case study | Demo | What it does |
|---|---|---|
| Signalboard | **RICE calculator** | Six sample themes with live Reach / Impact / Confidence / Effort sliders. Ranking and the Now/Next/Later buckets re-sort as you drag. |
| Improving Job Application Completion Rate | **Funnel model** | Toggle resume autofill, progress tracking, and save-and-resume; the funnel redraws against a baseline ghost line and explains which cause each one addresses. |
| Product Strategy for Anthropic | **Positioning map** | A 2×2 of distribution depth against willingness to trade capability for safety guarantees. Hover any player for the reasoning. |
| Monetization Strategy for Netflix | **Segment matrix** | Pick one of the four subscriber segments to see the treatment it needs and why a flat price rise fails. |

Two of these use **illustrative inputs, clearly labelled as such** in the demo itself — the RICE sample themes and the funnel step retentions. They demonstrate the method, not measured results. Replace them with your real numbers when you have them (`DEMOS.rice` and `DEMOS.funnel` in the script block).

---

## Deploy to GitHub Pages

1. Create a new public repository. If you name it `AtharvDabadgaonkar.github.io`, the site lives at that domain; any other name gives you `https://atharvdabadgaonkar.github.io/<repo-name>/`.

2. Push these files to the repo root:

   ```bash
   cd portfolio
   git init
   git add .
   git commit -m "Portfolio site"
   git branch -M main
   git remote add origin https://github.com/AtharvDabadgaonkar/<repo-name>.git
   git push -u origin main
   ```

3. In the repo: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder: **/ (root)**
   - Save. The site goes live in about a minute.

That's it. `.nojekyll` is included so GitHub Pages serves the files as-is.

### Custom domain (optional)
Add a file named `CNAME` at the repo root containing just your domain (e.g. `atharv.dev`), then point a CNAME DNS record at `atharvdabadgaonkar.github.io`.

---

## Deep links

Every case study has its own URL, so you can link one directly from a job application:

```
https://<your-site>/#/work/jobseer-ai-job-search-assistant
https://<your-site>/#/work/signalboard-feedback-prioritization
https://<your-site>/#/work/anthropic-product-strategy
```

Full slug list is in the `P` array near the top of the `<script>` block in `index.html`.

---

## Editing content

Everything lives in `index.html`. Two places matter:

**Case studies** — the `P` array in the `<script>` block. Each entry:

```js
{
  slug:"url-slug",                        // becomes #/work/url-slug
  title:"Case study title",
  category:"Product Management & Strategy", // must match one of the 5 categories
  role:"Product Manager — end-to-end",
  outcome:"+28% click-through",           // set to null to hide the outcome badge
  summary:"One sentence for the card.",
  tags:["…"],                              // first 4 show on the card
  tools:["…"],
  link:"https://github.com/…",             // null if none
  linkLabel:"View on GitHub",
  featured:true,
  demo:"rice",                             // omit for no demo; see DEMOS below
  demoAfter:"Solution",                    // which section the demo renders under
  sections:[ {h:"Problem", html:"<p>…</p>"} ],
  impact:{cols:["Metric","Result"], rows:[["…","…"]]}  // null to hide the table
}
```

Section headings become the reader's sticky nav automatically. The four demo builders live in the `DEMOS` object — `rice`, `funnel`, `map`, `segments`. To attach an existing demo to another case study, just set `demo` and `demoAfter`.

Reorder the array to reorder the grid. Categories are defined in `CATS` — the colour tokens (`--c-pm`, `--c-ux`, …) are in the `:root` block at the top of the stylesheet.

**Skills** — the `SKILL_GROUPS` array, same script block.

### Adding your resume
Drop the PDF in `assets/` and add a button next to the LinkedIn/GitHub buttons in the hero:

```html
<a class="btn btn-ghost" href="assets/Atharv_Dabadgaonkar_Resume.pdf" target="_blank" rel="noopener">Resume</a>
```

### Adding case study images
Put them in `assets/` and reference them inside a section's `html` string:

```js
{h:"Solution", html:"<p>…</p><img src='assets/foodbear-flow.png' alt='MVP user flow' style='border-radius:12px;border:1px solid var(--border)'>"}
```

---

## Three decks to drop in

Three case studies — **Improving Perplexity**, **Walmart Last-Mile Delivery**, and **Mountain Man Brewing** — exist in Notion as attached PDF decks with no page text. On the site they carry the brief and the method, plus an "Open the deck (PDF)" button that expects the file in `assets/`. Exact filenames are listed in `assets/README.md`. Until you add them, those three buttons 404.

If you'd rather they read like the other thirteen (Problem / My Role / Process / Solution / Impact), send the decks over and they can be written up properly — right now nothing is claimed about their findings, because the findings aren't in Notion.

## Missing numbers

Several case studies came across from Notion with bracketed placeholders instead of real figures. Those rows were left out rather than published as `[X%]`. See `MISSING-METRICS.md` for the exact list — filling those in is the highest-leverage edit you can make to this site.

---

## Source

Content mirrors the **Framer CMS Source** databases in Notion (Projects, Work Experience, Skills, Testimonials, Education) plus the Site Copy page. If you update Notion, update the arrays in `index.html` to match.
