# UXRD Lab: Stefan Blazhev's portfolio

Personal portfolio site. Static site built with [Astro](https://docs.astro.build), hosted on GitHub Pages at https://stblazhev.github.io. Every push to `main` deploys automatically (`.github/workflows/deploy.yml`).

This file is the handover for any Claude session or developer picking up the work. It should be enough to continue without any earlier conversation.

## Ownership rules

- The repository, hosting and any domain belong to Stefan's **personal** GitHub account `stblazhev`. Never move them to a company organization or a work account.
- Commits use the GitHub no-reply address of `stblazhev`, set in this repository's local git config.
- Case studies come from past employment. **Anonymise them**: no client or employer names under NDA, no confidential numbers, no internal screenshots with real user data. Describe companies by type (for example "a multi-market online casino platform"). Ask Stefan when unsure.

## Where things are

| What | Where |
| --- | --- |
| Name, headline, intro, contact, About page text, methods, tools, experience | `src/data/site.ts` |
| Case studies (one Markdown file each) | `src/content/projects/*.md` |
| Case study fields (the frontmatter schema) | `src/content.config.ts` |
| Images for a case study | `public/projects/<slug>/` referenced as `/projects/<slug>/file.png` |
| Colours, fonts, shared components (cards, badges, buttons, tiles, KPIs) | `src/styles/global.css` (tokens on `:root`) |
| Page shell: side nav (pages only), sticky section bar with scroll spy, contact dialog, scroll reveal, KPI count-up, footer | `src/layouts/Base.astro` |
| Home page case studies as compact rows (small result tile from the first `outcomes` item, year and read time, title, two-line summary, methods, a fan of `preview` screens on hover, and a "Quick look" panel with outcomes and TL;DR; the title link is stretched over the row) and the purple "Brewing new ideas" placeholder row | `src/components/CaseCards.astro` |
| Highlights flip cards (number count-up, animated picture, story on the back; content from `site.highlights`) | `src/components/Highlights.astro` |
| About > Education "learning map" (two lanes on a year axis: `site.education` = formal, `site.sideEducation` = courses, awards, exchanges; filter, pick a stop for details) | `src/components/LearningMap.astro` |
| "How I work" research loop (ring + tabs, autoplay; content from `site.approach`) | `src/components/ResearchLoop.astro` |
| Icons | `src/components/Icon.astro` |

## Design

The look follows Stefan's Backoffice V3 redesign (Figma): Poppins, a cool grey background (`#F5F8FA`), white cards with 16px corners and a light border, a left side nav whose active item is light green (`#F0FFF0` with a `#6BED6A` border), grey badges, and tables with uppercase grey headers and zebra rows. Light mode only. Keep new elements inside cards and reuse the existing classes rather than adding new styles.
| Home, About, case study, 404 pages | `src/pages/` |

Empty strings and empty lists in `site.ts` are hidden on the site (for example, contact links only appear once filled in).

## Adding a case study

1. Copy `src/content/projects/example-case-study.md` to `src/content/projects/<short-slug>.md`. The filename becomes the URL: `/work/<short-slug>/`.
2. Fill in the frontmatter. `preview` lists 2–3 small phone screens (180px wide JPGs in `public/projects/<slug>/thumbs/`) for the home page: they fan out on hover and appear inside "Quick look", which also shows the `outcomes` and `tldr`. `summary` is one sentence covering problem and result. `outcomes` are 2 to 4 headline numbers. `tldr` is 3 bullets. `order` sets position on the home page (lower is higher).
3. Write the body in the standard structure below.
4. Put images in `public/projects/<short-slug>/`. A cover image (`cover`) is optional; without it the home page shows an arrow instead of a thumbnail.
5. Set `draft: true` while writing. Drafts appear with `npm run dev` but are never built for the live site.
6. Run `npm run build` to check, then commit and push to `main`.

### Case study structure

Use `##` for main sections (they become chips in the sticky section bar at the top) and `###` for sub-sections:

1. **Context**: product type, users, business problem.
2. **The challenge**: the research question and the decision that depended on it, plus constraints.
3. **My role**: what Stefan personally did, and with whom.
4. **Approach**: each method and why it fit the question. A table works well.
5. **What we found**: 2 to 4 insights. Each one: a one-sentence claim, evidence, consequence.
6. **Recommendations and impact**: what changed because of the research, with numbers when shareable.
7. **Reflection**: what Stefan would do differently and what he learned.

Formatting conventions:

- Participant quotes are blockquotes. The quote goes on the first line, then an empty `>` line, then the attribution (`Participant 4, Mexico`).
- Image captions are an italic line directly after the image: `*Caption text.*`
- Tables are fine for comparison matrices; they scroll sideways on mobile. An italic line right after a table is styled as its caption.
- Screen galleries: `<div class="gallery" tabindex="0" role="group" aria-label="…">` with one `<figure><img … loading="lazy"><figcaption><b>Title</b> text</figcaption></figure>` per screen, then an italic caption line. They scroll sideways. Every image in a case study (gallery or not) opens full size in the viewer on the case study page; in a gallery, arrows step through it. The case study page script also enhances every gallery with mouse drag-to-scroll (a drag never opens the viewer), faded ends that only show when there is more to see, arrow buttons (desktop), position dots with a "2–4 of 6" counter, arrow/Home/End keys when focused, and a one-time nudge on the first gallery. Export phone screens from Figma at 1.5x, flatten them onto #0B1216 (dark, so rounded corners vanish in the viewer) and save them as JPG, 540px wide, in `public/projects/<slug>/screens/`.
- A highlighted note: `<p class="note"><b>Title.</b> Text</p>`. A redrawn, unbranded bottom bar: `<p class="tabbar-label">Casino</p>` then `<div class="tabbar" role="img" aria-label="…"><span>Tab</span>…</div>`, with an italic caption line after it.

### Writing style

Plain, direct, first person. Lead with the decision the research informed, not the method. Prefer concrete numbers and observed behaviour over adjectives. Keep each case study readable in about 5 to 7 minutes.

## Branding

The brand is **UXRD Lab**, short for **UX Research and Design Lab**, with a purple flask logo (`public/brand/flask.png`, also the favicon). It evolved from Stefan's original Framer portfolio (uxrlab-portfolio.framer.website). Do not use any nickname; the site uses only his full name. The flask stays purple even though the interface accent is green.

## Planned case studies

Projects listed on the original portfolio, to be written up when Stefan provides the material (do not invent details):

1. **Registration (two phases)**: published as `src/content/projects/registration.md`. Phase 1 = the 2-step registration (live; bonus selector comes later), tested with 11 players (SUS ~82, 6/6 hypotheses). Phase 2 = quick sign-up for LatAm markets (designed by Product Design with Stefan and the PM reviewing, not live; Google/Apple included). The "40%" was never measured (Stefan's estimate from session recordings): do not state it as a result. Naming: "a European market", "LatAm markets", competitors unnamed, brand unnamed, All In Platform named. "Brazil" in the screens is placeholder data.
2. **Octopush: a UX strategy that made productivity personal**: visual research, UX strategy and testing, high-fidelity prototyping.
3. **Bottom bar implementation**: published in full as `src/content/projects/bottom-navigation.md` (research plus design and implementation; burger menu deliberately left out). All In Platform is named (Stefan approved); the brand the research was run for stays unnamed, with "a European market", "a leading competitor" and stakeholders by role. The old "9x faster" claim was never measured: do not use it anywhere. Results after launch are not measured yet. Images come from the Figma file c277VUVOaIlYrdW6yoEd2x, page P 3.2 Prototyping, with brand domains cropped out. Shipped bars: Casino = Switch, Casino, Live Casino, Search, Promotions; Sports = Switch, Sport, Live Betting, Virtuals, Promotions. Members: Casino ends in My Bonuses; Sports = Switch, Sport, Live Betting, My Bets, My Bonuses. Both the earlier iteration and the shipped bar are see-through.
4. **Burger menu restructure**: user needs insights, competitive analysis, high-fidelity prototyping.

From the CV, other candidates: Tournaments UX audit and redesign with a GA4 KPI framework, affiliate funnel UX blockers, sign-up and payment competitor benchmarks, social sign-up for the redesigned registration flow, new brand concept test, and the AI-assisted research process and repository.

## Commands

```bash
npm install        # once, after cloning
npm run dev        # local preview at http://localhost:4321 (shows drafts)
npm run build      # production build into dist/ (hides drafts)
```

Node 22.23 or newer is required.

## Link previews

`public/og.png` (1200x630) is the default image when a page is shared (LinkedIn, Slack, WhatsApp). A page can pass its own `image` to `Base`. The current card is a draft made with Segoe UI; a Poppins version would match the site better.

## Analytics

GoatCounter (free, no cookies, so no consent banner) counts visits on every page; the script is in the `<head>` of `Base.astro`. Dashboard: https://stblazhev.goatcounter.com (Stefan's personal account). It does not count localhost. Key clicks are counted as events with `data-goatcounter-click="name"` (plus `data-goatcounter-title`): contact buttons, email and LinkedIn links, case study cards, highlight flips, hero and Where next links, the case study back arrow. Add the attribute to any new important button.

## Accessibility rules

- Text colours pass WCAG AA (4.5:1) on every background the site uses: use the `--fg-*` and `--accent-fg` tokens, never lighter greys for text. Check new colours before adding them.
- Animations: Stefan chose (2026-11-08) to keep the continuous loops (typing word, hint dot, current-role dot, brewing bubbles). Do not limit them unless he asks. `prefers-reduced-motion` turns all motion off; keep that working.
- Keep a single h1 per page, alt text on content images (empty alt for decorative ones), and names on icon-only buttons.

## Navigation rules

- The side nav lists pages only (Work, About). Never add an item there that scrolls within a page.
- Each page passes `sections` ({ id, text }[]) to `Base`; they show as the sticky section bar. Give every section card a matching `id`.
- About page Toolkit (`src/components/Toolkit.astro`, data still in `site.ts`): a bento with Tools (app-style tiles and filter chips by category; hover only colours the border and grows the logo a little, tiles never move, since a moving tile flickers under the cursor), Methods (icon tiles that draw in; chips on phones), iGaming domain (icon chips) and Languages (CEFR A1–C2 scale; "native" fills all six, a range like "C1–C2" fills to C1 and lightly fills C2). Logos: `logos` in `src/data/logos.ts` are Simple Icons (CC0) single-colour paths; `art` holds the rest, taken from each tool's own site (Useberry's logomark SVG from its header, UXtweak's light and dark favicons, Uxia's app icon, Microsoft Clarity's icon; PNGs at 96px in `public/logos/`) and Amplitude from the CC0 "logos" icon set. `fill: true` marks a full app icon that fills its tile; full-colour vectors in a very dark brand colour get a light backing in dark mode. A new tool needs an entry in the `TOOL` map in the component (category, and a `logo` or `art` key; with neither it gets a two-letter tile); a new method or domain picks its icon by keyword in `ICONS`. Phones: the filter is four equal chips without "All"; tapping the active chip again (× badge) shows all tools.
- Theme tips (`#theme-tip` in `Base.astro`): a small card points at the theme button and the button pulses purple, so visitors learn where the switch is. Two versions, each shown once per device: light mode ("Easier on the eyes?", Switch to dark / Got it) on landing in light or the first switch to light (localStorage `themeTip`), and dark mode ("Prefer a lighter screen?", Switch to light / Got it) on landing in dark (localStorage `themeTipLight`). Each key is set as its card shows; pressing either card's buttons sets both, so a visitor who used the tip never sees the other one. It closes by itself after 12s (9s after a switch), pauses while hovered, closes on Escape or when the button scrolls out of view. The theme button fires a `themechange` event the tip listens to. Desktop: beside the rail button; phones: under it in the top bar. GoatCounter: `theme-tip-dark`, `theme-tip-light`, `theme-tip-ok`, `theme-tip-ok-dark`.
- Phones (checked at 360-375px): case study tables are restyled by the page script. A table with any cell over 32 characters becomes cards (`.t-cards`: a key chip when the first column is short like `#` or `Phase`, a bold title, label/value blocks, short values two to a line); otherwise it stays a tighter table (`.t-compact`). Write table headers as clear labels, since they become the labels on phones. Other phone rules: the case study facts become one compact list and results stay 2 by 2; Highlights are 2 by 2 and compact (220px): the front sets the size and the back is laid over it, showing only title, organisation and story (label and badge hidden), so a flip never moves or resizes a card. A `story` over about 110 characters needs a `short` version in `site.ts`, which phones show instead (desktop keeps the full story); References are a swipe row with dots (up to 760px); tapping an education stop scrolls its details into view, and its switcher is a bar at the top of the details card, so the arrows never move while stepping; the viewer puts its arrows and counter in a bar under the caption; Quick look shows only the numbers and the first TL;DR point; touch targets are 40px or more. The typed topic next to the avatar reserves the height of its longest topic, so wrapping never shifts the page.
- Themes: light (toned down: page #edf1f4, cards #fcfdfd) and dark. All colours are tokens in `src/styles/global.css`; the dark values sit in two identical blocks (`:root[data-theme='dark']` and a `prefers-color-scheme` fallback for no-JS), so edit both. Never hard-code colours in components: use `--fg-strong` for black headings, `--on-accent` for text on the bright green, and the `--accent-bg-2/-line/-dot`, `--pop-bg-2/-hover/-dot`, `--warn-*` and `--dot` tokens for tints. An inline script in `Base.astro`'s head sets `data-theme` before paint (saved choice in localStorage `theme`, else the device setting, which it keeps following until the visitor picks). The switch is a nav item above "Get in touch" (icon in the collapsed rail; icon button in the phone top bar). Its icon wrapper is an `<i>`, because the rail hides nav-item `<span>`s while collapsed. On phones, icon-only nav labels are visually hidden, not `display:none`, so links keep their names; under 420px the current page is icon-only too, so the bar fits one row.
- Case study page top (`src/pages/work/[slug].astro`): the header has two columns, with context chips (first one green), title, lead, icon fact cards (Role/Timeline/Team/Year) and method badges on the left, and a fan of the study's `preview` screens on a dotted green panel on the right (`/thumbs/` is swapped for `/screens/` to get full-size images; the panel stacks under the text on phones). `data-spot` gives it the pointer glow. `outcomes` render as green tiles that pop in and count up (`data-count`). Clicking a header screen opens it in the screen viewer; it borrows the alt text and caption of the same image in the article (matched by `src`), so `preview` screens should also appear in a gallery. `tldr` renders as a stepper (icon nodes on a track that draws in; vertical on phones): with exactly 3 points they are labelled "The problem / What I did / What changed", so write the three points in that order; any other count falls back to "Point n". Fan images need `max-width: none` because the global `img { max-width: 100% }` shrinks them to zero inside the zero-width fan.
- The section bar's back-to-top button scrolls to the very top with script (the `#main` anchor stopped below the phone top bar) and then focuses `<main>` (tabindex -1) without scrolling.
- The end of a case study links its neighbours in the `order`: a Previous study card (none on the first study) and a Next case study card with Open (none on the last). No wrap-around. Two cards sit side by side, one card spans the width, and they stack on phones. GoatCounter counts `case-study-previous` and `case-study-next`. Drafts show in dev, so the local preview can show both cards where the live site shows one.
- Case study pages also pass `back` ({ href, label }) to `Base`: an arrow at the far left of the sticky section bar that shows its label on hover or focus. It replaces the old "All case studies" button above the header, so it stays visible while scrolling.
- "Get in touch" is an action, not a page: any link with `data-contact` opens the contact dialog (it falls back to `mailto:` without JavaScript).
- All motion respects `prefers-reduced-motion`; the research loop also has a pause button.
- Colour: green (`--accent`) is the system colour. The logo purple (`--pop*` tokens, `.btn.pop`, `.badge.pop`) is an attention colour, kept to a few places: the Get in touch / Write an email buttons (tinted, never filled), the hero typing word, the headline highlighter (`site.headlineMark`), the back of the highlight cards, the "Brewing new ideas" placeholder card in Case studies, and the pulsing hint dot on the Case studies section tab (`hint: true` in a page's `sections`; it hides while that section is active). Do not spread it further.
- The side panel has one contact action (Get in touch). Email, LinkedIn and CV live inside the contact dialog only.
- Desktop side nav is a 72px icon rail that widens to 248px on hover or keyboard focus and pushes the content aside, never covering it; it is only as tall as its items (Base.astro, "Collapsing rail"). Below 900px it is a top bar.
- Pointer glow: add `data-spot` to a card and `<span class="spot" aria-hidden="true"></span>` as its first child (Home intro, About me).
- Pages can pass `next` to `Base` for the "Where next?" tiles at the end; `href: 'contact'` opens the contact dialog.
- About > Experience is a timeline; a role whose period contains "now" is highlighted as the current role.
- About > Education keeps formal education (`site.education`: school, Bachelor's, programs) apart from side education (`site.sideEducation`: courses, awards, youth exchanges). Each entry needs `year` (placement), `when` (shown date), `short` (map label) and `type`; `detail` is an optional badge (grade, award level). Stops sharing a lane and year stack in one cell. Newest first, like the Experience list: wide screens put the newest year on the left, below 1100px on top.
