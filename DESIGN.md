# DESIGN.md — dabaz.me

**Status:** Current · 2026-11-28
**Scope:** the live site on `dabaz.me` (`main`, Astro 7, static output). This
document describes what ships. It is not a proposal, and no section is marked
superseded.
**Normative upstream:** [DabDesign](https://github.com/dabaz-official/DabDesign)
`core.md` v1.0.1 + `DabDesign.md` (personal series) v1.0.1,
[DabFonts](https://github.com/dabaz-official/DabFonts) v1.0.1, and
[DabAgents](https://github.com/dabaz-official/DabAgents) v1.0.2. The pins are in
`AGENTS.md`.
**This file owns:** composition, section order, component patterns, content
model, and the Astro mapping. Design values are declared in
`src/styles/tokens.css`; this file names roles and token steps rather than
declaring them. Where this file and an upstream file disagree, upstream wins;
the fix is a `DEC-` in DabDesign's `GOVERNANCE.md`, not a local override. Local
departures are recorded in `AGENTS.md` → Exceptions.

---

## 1. Principles

1. **Two tones, one scale.** One near-black carries structure; one quiet gray
   carries everything supporting. Hierarchy comes from size, weight, and space,
   never from a third tone. The scale is DabDesign's, mapped once in tokens; no
   component sets a size of its own.
2. **Neutral first.** The page is white, the bands are one step of gray, and
   colour is punctuation. No tinted cards, no gradient, no decorative
   illustration.
3. **One accent, rare.** The accent is a text colour for inline links. It does
   not fill a button, a surface, a heading, or a nav item. The ink fill is
   neutral.
4. **Flat at rest.** Separation comes from the band tone, a 1px hairline, and
   the type itself. There is one shadow, and only a pill in hover state wears
   it. Nothing else lifts.
5. **Apple's rhythm.** A full-screen opener, generous band padding, one featured
   gallery, a newsroom shelf, and a footer that maps the site. The reference is
   structure and pacing, not a copied surface.
6. **Dated and factual.** Work is a list of things that shipped, with years,
   links, and months where they exist. No invented metrics, no adjectives
   standing in for evidence.
7. **Fast is part of the look.** Static HTML, self-hosted fonts, no framework,
   and four small client scripts with named jobs.

## 2. References and what we take from each

These are prior art, not standards. Each borrow is translated into DabDesign
tokens; nothing is copied as a value.

| Source | Measured | We take | We leave |
|---|---|---|---|
| apple.com | Full-bleed product stages, pill-tab galleries, a newsroom footer of link columns, a 100/300/400/500ms motion ladder, 44px circular media controls | The hero stage, the showcase's dissolve, the footer map, the motion ladder, the media medallion, the two-tone hierarchy | Its product typography, its gradients, its scroll-driven effects |
| craigweiss.dev | Narrow column, small meta type, accent only as a prefix, hairline rows | Restraint, quiet metadata, dated entries | Mono UI labels, terminal prefixes, the narrow column |
| arisacoba.com | Moderate shell, generous outer padding, calm gray on white, round portrait | Shell width, outer breathing room, gray-on-white calm | Its 1.5px borders, its blue, its type scale |
| muhid.de | Pill chips, rounded covers, avatar rings, dense sections | The friendly pill and the rounded cover | Dual accent, chips as status, the soft lift on every card |

The synthesis: **Craig's restraint, Aris's width and calm, Apple's staging and
rhythm, Muhid's component warmth where a component needs it.**

## 3. Color and surface

Roles come from DabDesign core §3.3; the accent mapping comes from
`DabDesign.md` §2. No hex is written here.

- **Page:** `color-background` is white on this site, one step above upstream
  `gray-50` (`AGENTS.md` → Exceptions). A band is `color-surface-secondary`, one
  step of gray. Cards use `color-surface` (white), so a card lifts off a band by
  tone alone.
- **Text:** `color-text-primary` for structure, headings, names, and body.
  `color-text-secondary` for support, decks, summaries, nav, and footer items.
  `color-text-tertiary` for dates, eyebrows, kickers, captions, and legal copy.
  Secondary and tertiary share one value: the project runs two tones, not three
  (`AGENTS.md` → Exceptions).
- **Borders:** `color-border` for every hairline — the footer's legal rule, the
  release list, prose tables, the prose blockquote's left rule, and image
  frames. `color-border-strong` is reserved for a boundary that must be
  perceived; the site has no input today.
- **Fills:** `color-primary` is neutral ink, used by the pill buttons and the
  showcase's selected tab. `color-on-primary` is the label on it.
- **Accent:** `color-primary-text` appears in inline links only — today that is
  a link inside prose and the writing pager. The section index would be the
  second place if a surface adopts `SectionHeader`; nothing else earns it. The
  nav has no current-item marker, so the old third slot is unused.
- **Focus and selection:** core-fixed, never overridden, never accented.

**Surface map.** The page alternates white and one gray band. A route can also
run its whole body on the gray tone; there the footer merges with the page and
only the legal rule marks its edge.

| Surface | Bands and routes |
|---|---|
| White page tone | The home from the intro through the music band; a post; a project; the 404 |
| Gray second tone | The hero stage; the home writing shelf; the footer everywhere; `/work`, `/music`, `/contact`, `/writing` and its paginated and tag routes, in both locales |
| One field | The list routes: body and footer are the same gray, with no seam between them |

**Theme.** Light only. `<html>` carries `data-theme="light"`; there is no toggle,
no stored preference, and no theme script. The dark values stay in `tokens.css`
for a possible return, but they are dormant: no page resolves to dark and the
system preference is ignored. Restoring dark mode is a decision plus a script,
not a styling patch.

`color-scheme: light dark` is declared in the head and on `:root` on purpose:
Safari 27.3's Adaptive Dark Mode repaints light pages that do not declare dark
support, and `light dark` is the declaration it honours. Every colour on the
page is a token, so the declaration changes no pixel while the attribute stays
`light`. Do not "fix" it to `light`.

**Glass is allowed in exactly one place: the site header** (§7.1). Every other
surface — footer, cards, figures, the showcase — stays opaque. Upstream
`DabDesign.md` §1 bans glassmorphism, so the header is a recorded exception with
an open `DEC-` upstream, not a licence to blur anything else. The scrim never
drops below 80% opacity.

## 4. Typography

Families and loading are DabFonts'. Roles and values are DabDesign core §4. This
site adds a mapping, plus three site roles for the wordmark, the lede, and the
caps label: `type-display-xl`, `type-lede`, `type-label-caps`.

| Slot | Role | Tone |
|---|---|---|
| Home wordmark | `type-display-xl` | primary (flat white on the hero, set by the band) |
| Every page `h1`; home section titles | `type-display` | primary |
| Contact page name | `type-h1` | primary |
| Intro lede; post and project deck | `type-lede` | secondary |
| Intro role line; music links; showcase project name | `type-h3` | primary |
| Card headline; the post's `Share article` heading | `type-h4` | primary |
| Post and case-study prose | `type-body-lg` | primary, with quiet support |
| Shell body copy, contact descriptors, pills | `type-body` | primary |
| Card summaries; showcase tab labels | `type-body-sm` | secondary |
| Footer group headings, skip link, pager | `type-label` | primary |
| Eyebrows, kickers, group labels | `type-label-caps` | tertiary |
| Dates, nav, meta, legal row, figure captions | `type-caption` (+ `tabular`) | tertiary or secondary |
| Prose `h2`; the `More from` shelf title | `type-h2` | primary |
| Prose `h3` / `h4` | `type-h3` / `type-h4` | primary |

**The home ladder.** The home reads on five steps: the wordmark, the section
title, the lede and role line, the card headline, the caption. Two supporting
roles live inside components only — the pill's label and the showcase summary in
`type-body`, the tab and the footer heading in `type-body-sm`. Section titles
are not a second heading scale: they are set at the same `type-display` as a
page `h1`, because a band is a page-level division on this site.

Rules:

- One sans family. No second display face and no italics; Dab Sans has none, and
  `em`/`i` are forced upright rather than synthesised.
- **No monospace in UI.** Dab Mono is for `code`, `pre`, `kbd`, `samp`, and
  tabular data. Metadata is `type-caption` in the sans.
- Tracking is zero everywhere. The two exceptions are the wordmark's slight
  tightening and the caps label's Latin tracking, both declared in tokens; a
  `zh-CN` document drops the latter because Han carries no uppercase device.
- Chinese copy follows DabFonts: Chinese punctuation, one space between Han and
  Latin, no `text-autospace`, no body tracking. One recorded departure: an
  opening bracket or quote takes one space before it, the English way
  (`AGENTS.md` → Exceptions; `scripts/check-copy.mjs` enforces it).

## 5. Layout

- **Shell:** `container-lg` less the gutter, held off the viewport edges by
  auto margins rather than padding. The header, every band, and the footer share
  one left and right edge.
- **Text column:** the prose measure is `36em`, the middle of DabDesign's
  34–38em range. A post and a project centre that column in the shell; their
  headline, deck, and body share it. A section page keeps its title and cards on
  the shell, start-aligned.
- **Band rhythm:** each band owns `space-16` above and below. The one turn is
  `--dab-section-turn` between the hero and the intro, and again around the 404.
  A post and a project open at the article beat — `space-12` less the caption's
  leading — and close at `space-16`.
- **Band fill:** a section after the hero paints its fill on `::before` and owns
  a stacking context; the section itself has no background. This exists because
  WebKit paints a section's own background box as the selection when a drag
  crosses its blocks, and it ignores a backing pseudo-element. Wrappers between
  text blocks are `display: contents`, and single-line centred blocks shrink to
  `fit-content`, so a selection paints the words rather than the column. These
  are composition constraints, not cleanup opportunities.
- **Grids:** the home shelf is one column, two from the medium width, three from
  the wide one. A writing list is one or two. A work list is one or two. Every
  row of cards shares its cover, eyebrow, headline, summary, and date tracks
  through `subgrid`, so a one-line headline leaves the room its neighbour needs.
- **Responsive:** nothing meaning-bearing is hidden on a small screen. The
  header's four items tighten their gaps rather than wrap; the showcase nav
  becomes a scrollable pill track with paddles; the contact spread folds to one
  column with the photo first.
- Verify at the widths and zoom levels named in DabDesign core §7, including
  320px overflow and 200% zoom.

## 6. Page structure

**Home** (the owner-designed composition; §16):

```
Header        mark · Work Music Contact Writing        (sticky, glass)
Hero          one screen less the header: portrait over the wordmark,
              scroll cue                                 (gray band)
Intro         role · DabAZ · one sentence                (white)
Work          section title + project showcase           (white)
Music         section title + streaming, player, releases (white)
Writing       section title + View All + three cards     (gray, conditional)
Footer        mark (+ trail on inner pages), four columns, legal row (gray, merges)
```

The hero and header together fill the first screen. The hero scrolls with the
page rather than pinning; the later bands simply follow it. The page's only `h1`
is the wordmark in the intro, not a heading in the hero.

There is **no contact band**: contact is a header item, a footer column, and its
own page. The Writing band appears only when the current locale has a published
post; an empty heading is never rendered. `View All` appears only when more than
the three shelf posts exist.

**Routes:**

| Route | Body |
|---|---|
| `/`, `/zh` | Home in the order above |
| `/work`, `/zh/work` | `type-display` title, then the project cards |
| `/work/<id>`, `/zh/work/<id>` | One project |
| `/music`, `/zh/music` | `type-display` title, then the music body under an `h2` |
| `/contact`, `/zh/contact` | `type-display` title, then the contact spread |
| `/writing`, `/zh/writing` | `type-display` title, then cards with summaries |
| `/writing/page/<n>` | The same list at page *n*; ten posts per page |
| `/writing/tag/<tag>` | `Tag: <label>`, the tagged cards, a closing `Read more` pill |
| `/writing/<slug>` | One post |
| `/404` | The dead end; English, `noindex` |

**Post page.** A centred measure, text start-aligned: date and tag links above
the title, the title at `type-display`, the record's summary as a `type-lede`
deck, the two share marks under the deck; the 16:9 cover runs the container, not
the measure; the prose is `type-body-lg`. The body closes with `Share article`,
a hairline, the `More from DabAZ` shelf of the newest same-locale posts, and a
centred `Read more` pill back to the list. The shelf is omitted when there are no
siblings.

**Project page.** The post's rhythm, without its share row or script: the
project's span and shipping quarter as a `type-caption` meta block, the name at
`type-display`, the summary as a deck, the `Visit site` pill on the same beat as
a post's share row, the 16:9 cover running the container, then the locale's case
study at the prose measure. A project without a case study in that locale shows
its facts and no body.

**Contact page.** The title, then a magazine spread: a square photo on the left;
on the right the name, the role, and a one-line descriptor, the email and CV
pills, and two rows of platform marks. On a phone the spread is one column with
the photo first; from the tablet width the two halves start on the same line.

**404.** Centred, `type-display` title, one sentence at `type-body-lg`, and an
ink pill back home. `--dab-section-turn` above and below.

## 7. Components

Every component is a composition of upstream tokens. No component declares a
colour, radius, or type size of its own. The one exception is the hero cue's
black drop shadow, which exists only to hold white type over a light photograph
and never touches a text surface.

### 7.1 Header

- **Sticky** at every width, `--dab-header-height`, with no bottom border. The
  scrim alone separates it from content; content scrolling under the bar is what
  makes it legible.
- Glass: `--dab-header-bg` (the band tone, translucent) with
  `--dab-header-blur`. On the home, one screen of scroll sets `data-past` and the
  scrim fades to the white tone over `duration-slower`; the alpha is unchanged,
  so the bar never becomes opaque. Every other route keeps the band tone.
- No `backdrop-filter`, or `prefers-reduced-transparency: reduce`, renders the
  bar fully opaque with no blur. Contrast is measured over the composited
  surface; never rely on the blur.
- Left: the DabAZ mark, `size-icon-lg` in a `target-min` target, with a negative
  start margin so the glyph sits on the shell edge. Right: Work · Music ·
  Contact · Writing at `type-caption`, secondary, hover to primary. No current
  marker, no theme control.
- Anchored sections set `scroll-margin-top` to the bar plus `space-4`.

### 7.2 Hero stage

- One screen less the header, `overflow: clip`, in flow. Band tone behind.
- The cutout portrait covers the stage, anchored centre top. It is art-directed
  in three crops — tall phone, desktop, wide — each already sized for its slot,
  so no bitmap is scaled up.
- The `DabAZ` wordmark is an inline SVG behind the portrait, at the shell width,
  flat white (`color-surface`), and starts at 27% of the stage height: it reads
  as a watermark on the gray band, not as type.
- The scroll cue sits `space-6` from the bottom, centred: `Scroll down` in
  `type-caption` plus a 24×36 outline mouse whose wheel travels on a 1.8s loop.
  Both are white with a shadow so they hold over a light photo; the cue is
  `aria-hidden` and stops under reduced motion.
- The portrait is the page's `fetchpriority="high"` image; the three files are
  preloaded per breakpoint from the head.

### 7.3 Section header

The primitive stays in the tree but **no shipped surface renders it** today. It
is one row: an accent index in tabular numerals, a `type-label` label, and a 1px
rule filling the rest. If no surface adopts it, delete it rather than keeping a
second heading grammar alive.

### 7.4 Intro

- `--dab-section-turn` above, `space-16` below, centred on the shell.
- Role line at `type-h3` in primary; the wordmark at `type-display-xl` in
  primary, `space-4` below; the sentence at `type-lede` in secondary, capped at
  34em and `space-8` below the name.
- The wordmark is the page's only `h1`; `lang="en"` keeps the Latin name out of
  the Chinese run.

### 7.5 Band head

- One row: the band title at `type-display` in primary, and — on the writing
  shelf — the `View All` pill at the far edge. The row sits `space-6` above the
  cards.
- The work and music bands put `space-10` under the title. The title block is
  `fit-content`, so a selection paints the words.

### 7.6 Work showcase

- One 16:9 screenshot per project in a single grid cell, at `radius-lg`, with no
  frame. The record supplies a light and a dark capture; the dark one takes over
  if the theme ever flips. A record with one capture keeps it in both.
- A pill track of project names sits under the media: band-tone track, ink
  selected indicator that slides at `duration-slow`, `type-body-sm` labels with
  a `target-min` target and `space-4` inline padding. The track scrolls when it
  overflows; each side that still has tabs gets a `target-min` paddle, a fade
  mask, and no tab-order entry.
- The current project's summary sits under the tabs, centred, capped at the
  measure, in `type-body` secondary. Every panel's caption occupies the same
  grid track, sized by the tallest summary, so changing tabs never moves the
  page. The project name is in the document for the no-script view and hidden
  when the tab already names it.
- A `target-min` medallion at `space-5` from the bottom-right links to the
  project's page: a `size-icon-lg` plus on the media scrim, hover lightens the
  scrim, press dips. It is the only control that sits on an image.
- No scripting: the pill track is hidden and the panels stack in document order,
  screenshot then name then summary, `space-10` apart. The tab module adds
  selection, roving `tabindex`, arrow/Home/End keys, and the indicator; it never
  owns content.

### 7.7 Music content

- Two kickers at `type-label-caps` in tertiary: `Streaming` and `Own player`.
- Streaming links are `type-h3` in primary, wrapped with `space-8` between
  columns and `space-2` between rows, with a tertiary `↗` that steps out on
  hover. The block closes with `space-8`.
- The own player is one line: the DabMusic link and a `type-caption` note, on a
  baseline.
- `Latest` is a kicker `space-16` below, then the release rows. The list opens
  with a 1px rule and each row closes with one. A row is a square cover, a
  flexible text block, and a `↗`: name at `type-h3`, meta at `type-caption`
  (`kind · date · platform`), `space-6` gaps and `space-4` block padding. On a
  phone the cover steps down and the gap becomes `space-4`.
- Release dates use the short form (`Nov 3, 2025`); writing uses the long form
  (`November 24, 2026`). Both come from `src/lib/dates.ts`.

### 7.8 Buttons, pills, links, tags

- **Pill:** the `button` primitive plus the pill radius, `space-6` label
  padding, and the one hover shadow with a 1px lift at `duration-base`. Height
  is the `target-min` floor; `fill` takes the caller's column at the large
  control height. It is the site's only button and carries `View All`,
  `Read more`, the contact email, the CV, and `Visit site`.
- **Primitive button:** neutral ink fill, `radius-md`, `type-label` in markup,
  `target-min`. Secondary is transparent with a `color-border-strong` boundary;
  no surface uses it yet.
- **Inline link:** accent text, always underlined, 2px offset. Never colour-only.
- **Tag links on a post:** plain `type-caption` in tertiary, separated by a
  slash, no chrome; hover moves to primary with an underline. A coarse pointer
  gets a `target-min` target. They are metadata, not pills.
- Icons never carry meaning alone: every icon-only control has an `aria-label`
  and a `target-min` target, usually on a pseudo-element so the visible box
  stays `size-icon-lg`.

### 7.9 Cards

Two card grids share one grammar: `PostCards` for writing and `WorkGallery` for
the work list. Both are whole-surface links on a rounded `color-surface` card
with a flush 16:9 cover, and both align their rows through `subgrid` so a
one-line headline leaves the room its neighbour's two-line headline needs.

- **Writing card** (`PostCards`): the home shelf (three across) and the list and
  tag pages (two across, with summaries). Cover, then the eyebrow (first tag,
  else `Writing`) in caps, the headline at `type-h4`, an optional summary at
  `type-body-sm`, and the date at `type-caption` held at the card's bottom. Every
  text row carries a `space-6` side inset; the vertical rhythm is `space-6` above
  the eyebrow, `space-2` to the headline, `space-2` to the summary, `space-4` to
  the date, `space-6` below it.
- **Work card** (`WorkGallery`): one or two across. Cover, then the localized
  keywords joined by a middot, the name at `type-h4`, the summary at
  `type-body-sm`, and the year at `type-caption` held at the bottom. The whole
  card opens `/work/<id>`; the product's own site is that page's action.
- No border and no shadow at rest. Hover scales the cover to 1.03 over
  `duration-slow`; the text does not move. A work card draws its own focus ring,
  because the card's clip would hide the frame's.
- Below the medium width there is one card per row, so each card sizes its own
  tracks and no empty space is reserved.
- A post without a cover uses the neutral 16:9 placeholder; a work without one
  shows the media box's band tone. Neither ever shows a broken image.
- A work record's dark capture replaces its light one if the theme ever flips;
  a record with one capture keeps it in both.

### 7.10 Writing rows

The post page's related shelf, deliberately not a card grid: one article per
row, always one article wide. A 16:9 cover at `radius-md` on the left in a
thumbnail column that widens from the medium width, the eyebrow, `type-h4`
headline, and date stacked on the right, with a hairline between rows. Hover
scales the cover. Three related posts read as a list, not as a second promotion
band.

### 7.11 Post page

- Page-owned `<article>`, not `Section`: the top is `space-12` less the
  caption's leading, the bottom `space-16`.
- Head at the measure, `type-body-lg` so `36em` resolves against the reading
  size: the date and tag links stacked with a `space-1` gap, the title
  `space-4` below, the deck `space-4` below the title, the share marks at a
  `space-12` beat under the deck, less the descender.
- Cover: full container, `radius-lg`, `space-12` below. It belongs to the
  article's column, not the prose column.
- Prose: `type-body-lg`, the 36em measure, centred; text inside stays
  start-aligned.
- `Share article` at `space-16`, heading at `type-h4`, marks `space-4` under it.
- Hairline at `space-16` above and `space-12` below, then `More from DabAZ` at
  `type-h2` with `space-2` under it, then the rows.
- `Read more` pill centred, `space-12` above.
- Two share rows, one script. Both rows are the same marks `space-3` apart: the
  X intent link and the copy button. Copy swaps the link glyph for a check and
  its accessible name for `Copied` for two seconds; with scripting off the X
  link still works and the copy button is inert.

### 7.12 Project page

- Same article frame and top beat as a post, same measure and cover.
- Meta: `2025.10 – now` and `Shipped Q4 2025`, stacked at `type-caption` in
  tertiary. The span uses the record's months; an open end reads `now` (至今 in
  Chinese).
- Title at `type-display`, summary as a `type-lede` deck, `Visit site` at the
  post's share beat. No role line, no share row, no script.
- Case study at the prose measure under the cover; facts render through
  `WorkDetails` as a two-column list, labels bold, values beside them, stacked
  on a phone.

### 7.13 Contact page

- Title, `space-8` below; one column until the tablet width, then a two-column
  spread with `space-12` (large: `space-16`) between the halves.
- The photo is square, `radius-lg`, no hairline: a photograph, not a card.
- Right column: name at `type-h1`, role at `type-body-lg` secondary `space-2`
  below, descriptor at `type-body` secondary `space-1` below that. The identity
  block, the pills, and the marks are `space-8` apart.
- Two filled pills at `space-3`, then `Elsewhere` and the music row:
  `size-icon-lg` marks, `space-5` gap, start-aligned; the two rows are `space-8`
  apart. Pills take the marks' width at the tablet spread and the full column on
  a phone.

### 7.14 Footer

The second tone closes every page. On a list route the body is already that
tone, so the band disappears into the page and the legal rule is what marks the
edge.

- **Crumb row.** The `size-icon-sm` mark links home; the trail sits to its right
  on the same centre line, with `space-3` between mark and trail. The mark is
  one step above the trail's `type-caption` and smaller than the header's. No
  rule divides this row from the map.
- **Trail.** Derived from the route, never passed by pages
  (`src/lib/breadcrumbs.ts`): the mark is the root, each crumb takes a 6×11
  chevron, the current page closes the trail as plain text with
  `aria-current="page"`. One line always: only the last crumb gives width back,
  so a long title truncates while the section keeps its label. The home has no
  trail and its row stays unruled.
- **Map.** Two columns below the tablet width, four from it; `space-8` between
  rows, `space-6` between columns (both `space-8` from the tablet width), and
  `space-6` above the map. Work lists each shipped record under `/work/<id>`;
  Music lists the streaming platforms and DabMusic; Contact lists the profiles;
  Writing lists the four newest posts and `View All`. Headings are `type-label`
  in primary with `space-3` under; items are `type-caption` in secondary,
  `space-2` apart, hover to primary with the site's underline. `View All` is in
  primary.
- **Legal row.** The footer's only rule: 1px `color-border` at `space-8` above
  it, then a `type-caption` line between `space-3` padding on both sides, so the
  row is the rule plus one caption line and its air. Left: `© <year> DabAZ.`
  Right: `RSS` and the language switch, `space-4` apart. Text is tertiary, hover
  to primary. The switch lives here because the header's four items already fill
  the shell at 320px.
- No newsletter box, no oversized sign-off, no built date, no decorative
  imagery.

### 7.15 Prose

`Prose` owns the reading role and the measure. Post bodies ask for
`type-body-lg`; shell copy keeps `type-body`.

- Paragraph to paragraph takes `space-8` plus `space-1` — one longer breath than
  the shell's `space-4`.
- A figure takes `space-12` from the text or figure around it; `PostFigure` also
  sets its own `space-6` margin, which is what a figure keeps when it opens or
  closes a body.
- A subheading opens `space-16` above and takes the paragraph beat below it.
- Lists indent by `space-6`, markers are restored (the reset removes them),
  markers are tertiary, and list items take `space-1`.
- A code block is a `radius-md` surface on the second tone with a hairline; an
  inline code chip is `radius-xs`. Syntax highlighting is off, so no outside
  palette can enter.
- Images keep the 1px `radius-lg` frame; a caption is `type-caption` in tertiary
  `space-2` below. A figure caption keeps the caption role regardless of the
  reading size.
- Tables use hairlines only; headings in a table are secondary and semibold.
- A blockquote is a `color-border-strong` left rule with `space-4` padding and
  secondary text.
- A citation mark is a `type-caption` superscript without brackets, always
  underlined, in the text colour, so it stays outside the accent budget. A
  reference target clears the sticky header.

### 7.16 404

Centred, the turn above and below, `type-display` title, one `type-body-lg`
sentence capped at 34em in secondary, and the ink pill `Back to Home`
`space-8` below. `noindex`, English only, because the requested URL carries no
locale.

## 8. Motion and interaction

The ladder is Apple's, and every transition uses it:

| Role | Duration | Used by |
|---|---|---|
| `fast` | 100ms | nav, tag and share-mark colour; the pill's fill; release and music arrows; paddles |
| `base` | 300ms | the pill's shadow and 1px lift; the showcase tab's label |
| `slow` | 400ms | card cover scale; the showcase indicator and its caption |
| `slower` | 500ms | the header scrim; the showcase media dissolve; the media medallion |

`easing-standard` is the standard curve — quick start, flat settle — and
`easing-linear` is used only for colour. Nothing uses an ease-in.

- Content does not animate in. No scroll reveals, no parallax, no page
  transitions.
- The hero's mouse wheel is the one looping animation: 1.8s, standard curve,
  decorative and `aria-hidden`.
- The showcase dissolves one layer at a time: the incoming screenshot fades
  over the outgoing, which drops in a step once covered. Fading both at once
  would dip through the page background and read as a flash.
- `prefers-reduced-motion` removes movement and looping, not colour feedback.
  The header's scrim still changes tone; it does not travel.
- Every hover affordance has a focus equivalent, and every focus ring is the
  shared 2px outline at 2px offset. The work card draws the ring itself because
  the card's clip would hide the frame's.

## 9. Iconography and imagery

- UI icons are Tabler outline, 24×24, stroke 2, `currentColor`, inline SVG. The
  showcase's chevrons, the medallion's plus, the paddles, and the scroll mouse
  are the whole set.
- The DabAZ mark is the plate's path, drawn in `currentColor`; the social and
  music marks are simple-icons paths at 24×24, with the DabAZ mark standing in
  for DabMusic.
- Decorative icons are `aria-hidden`; icon-only controls carry `aria-label` and
  a `target-min` box.
- Imagery: the art-directed hero portrait; 16:9 work captures, one light and one
  dark where the product has both; 16:9 post covers or the neutral placeholder;
  square release covers; one square contact photograph.
- No stock photos, no device mockups with fake browser chrome, no gradient
  thumbnails, no filters on the portrait. A work capture is the product's own
  screen, and a dark pair is the same screen in the dark theme.

## 10. Content model

The site is defined by these records; the pages are views over them.

```ts
type Localized<T = string> = { en: T; zh: T };

type Work = {
  title: string;              // proper noun, never translated
  year?: number;              // the card's year and the order fallback
  start?: string;             // ISO month, YYYY-MM
  end?: string;               // omitted while ongoing
  shipped?: string;           // YYYY-Qn, the project page's second line
  order?: number;             // curated order, lower first
  role: Localized;
  org?: string;
  summary: Localized;         // one sentence, outcome first
  tags: Localized<string[]>;  // card keywords, e.g. ["Game", "Web"]
  href?: string;              // the product's own site
  cover?: { src: ImageMetadata; dark?: ImageMetadata; alt: Localized };
  status: "live" | "archived";
};

type Writing = {
  title: string;              // in the file's locale
  locale: "en" | "zh";
  date: string;               // ISO day, YYYY-MM-DD
  summary: string;            // the deck, the card summary, the feed
  cover?: { src: ImageMetadata; alt: string };
  tags: string[];             // display strings in the post's language
  draft?: boolean;            // excluded from production builds
};

type WorkDetail = {
  locale: "en" | "zh";        // must match the directory
};                            // the body is the case study

type Release = {
  title: string;
  kind: "Track" | "Single" | "Album";
  date: string;               // ISO day
  platform: string;
  href: string;
  cover: ImageMetadata;
};

type Social = { label: string; zh?: string; href: string };
```

`HomeCopy` (`src/content/profile.ts`) holds the home copy: role, intro, `now`,
`about`, portrait and its alt text, plus section and label strings. The shipped
home renders role, intro, and portrait; the rest is held copy, not a section.
The `experience` collection is defined but no surface renders it today.

Authoring rules:

- `title` and `org` are proper nouns and stay untranslated. Everything else that
  is copy is `Localized`; a new locale fails the build until every branch is
  filled, with no silent English fallback. Social labels are proper nouns too,
  with one exception: `CV` reads 简历 on a Chinese page.
- A missing fact is omitted, never filled with a placeholder in production.
  Dates are quoted in frontmatter, or the loader normalises the YAML date.
- Work is ordered by the curated `order`, then newest `year`, once in
  `src/lib/works.ts`; the home showcase and the `/work` grid read the same order.
  The visible card year still comes from `year`.
- Writing is newest first per locale, ten per page. A post exists only in the
  locale it was written in; the other locale's list omits it rather than falling
  back. The same slug may exist once per locale.
- A case study is `work-details/<locale>/<slug>.mdx` and renders only in its own
  locale; a project without one still shows its facts and cover.
- Work tags are localized because a category label is copy. Post tags are author
  strings in the post's language and are not auto-translated.
- Dates: writing uses the long form, releases the short form, both from
  `src/lib/dates.ts`. Chinese uses its counters and spaces the numerals from the
  Han.
- Copy voice follows DabAgents rule 07; this document does not set tone.

## 11. Astro implementation

- **Output:** fully static. No adapter. Astro 7 with MDX as a build-time
  integration only.
- **Pages:** `/` and `/zh`; `/work` and `/work/<id>`; `/music`; `/contact`;
  `/writing`, `/writing/page/<n>`, `/writing/<slug>`, `/writing/tag/<tag>`; the
  same tree under `/zh`; `/404`; `/rss.xml` and `/zh/rss.xml`; the sitemap.
- **Components:** `.astro` by default. No framework integration and no island.
- **Client JavaScript is four artifacts, no more** (`CONVENTIONS.md` §6):
  1. the inline bootstrap that swaps `no-js` for `js` before paint, on every
     route;
  2. the showcase module on the two home routes, inlined while it stays small;
  3. the home's header-tone script, which sets `data-past` once the first screen
     is behind;
  4. the post's copy-link script, once per post page, serving both share rows.
  `scripts/check-meta.mjs` allows exactly these and fails on any other script or
  bundle. Everything renders and reads with scripting off; a new script is a new
  budget line and needs a recorded decision.
- **Content:** `works`, `writing`, `workDetails`, and `experience` in
  `src/content.config.ts`; profile, UI copy, site identity, socials, and music in
  `src/content/` and `src/data/`. Frontmatter schemas mirror §10.
- **Styling:** Tailwind CSS 4 through `@tailwindcss/vite`. Tokens are declared
  once in `src/styles/tokens.css`; base element styles and the shared primitives
  are in `global.css`. The stylesheet is inlined at build time.
- **Fonts:** the DabFonts `@font-face` block verbatim, self-hosted. `/` and `/zh`
  switch to the generated home subset (`Dab Sans Home`), which contains exactly
  the characters those routes render; every other route keeps the full faces. No
  face is preloaded: the hero owns the critical path and `swap` paints the
  fallback. Regenerate the subset after any home copy change.
- **Images:** `astro:assets` with local sources and explicit dimensions. The hero
  is preloaded per breakpoint; covers are lazy with low fetch priority.
- **Metadata:** canonical, `hreflang` plus `x-default`, Open Graph and Twitter
  with the supplied home card on `/` and `/zh` and one generated 1200×630 card
  per locale everywhere else, `Person`/`WebSite`, `BlogPosting`, and
  `CollectionPage` JSON-LD, the sitemap, robots, the manifest, and the 404.
  Document titles are `DabAZ - <tagline>` on the home and `<page> - DabAZ`
  elsewhere, with one spaced hyphen in both locales. JSON-LD is data, not client
  code.
- **Metadata colour mirror:** `theme-color` and the manifest need a literal, and
  neither can read a custom property. The two values mirror
  `--dab-color-background` and appear only in `src/data/site.ts` and
  `public/site.webmanifest`; the token guard does not scan `public/`
  (`AGENTS.md` → Exceptions).

## 12. Gates

- Blocking: `pnpm check` — the token guard, the Chinese copy guard, `astro sync
  && tsc --noEmit`, the static build, the metadata and script guard, and the
  home-subset guard.
- Blocking: every width named in DabDesign core §7 checked on a layout change,
  plus 320px overflow and 200% zoom.
- Blocking: keyboard path, visible focus, `target-min` targets, and contrast
  measured on the real surfaces in the pinned light theme (`CONVENTIONS.md`
  §13). Re-measure when dark returns.
- Blocking: client JavaScript stays at the four artifacts in §11, and every
  surface still works with scripting off.
- Blocking for a UI change: design sign-off with screenshots at 375, 768, 1024,
  and 1440, one sentence of intent per section, and a checked preview
  (`AGENTS.md` → Definition of Done).
- Reported, not blocking: Lighthouse performance and best-practice scores.
- `astro check` is not part of the gate: `@astrojs/check` is outside the
  foundation dependency whitelist. The Astro compiler catches template errors
  at build time (`AGENTS.md` → Exceptions).

## 13. Non-goals

- No second accent hue, no gradient, no illustration system.
- No third text tone; hierarchy is size, weight, and space.
- No glass outside the site header (§7.1, `AGENTS.md` → Exceptions).
- No dark-pattern motion, autoplay media, cursor effects, or scroll reveals.
- No shadow or lift on a card; the cover scale and the pill's hover are the only
  movement.
- No CMS, database, client router, analytics, or framework island.
- No page that exists only to host an animation.

## 14. Open items

1. **Dark mode.** Dormant by decision. The tokens are in place; returning it
   needs an owner decision and a stated script budget, not a styling patch.
2. **`SectionHeader` and the `experience` collection.** Both are in the tree and
   neither is rendered. Adopt them on a surface that needs them, or delete them,
   so the repository does not carry a second grammar and an unused record type.
3. **Held home copy.** `HomeCopy.now`, `HomeCopy.about`, and the section and
   label strings have no surface since the contact band left the home. Keep them
   only if a later section returns; otherwise trim the model.

## 15. Decision log

| Date | Decision | Source |
|---|---|---|
| 2026-11-19 | Accent is the approved personal-series blue; teal stays out | Owner |
| 2026-11-19 | A real portrait is required, in the hero | Owner |
| 2026-11-19 | Writing ships in v1 with per-post pages | Owner |
| 2026-11-19 | No system preference means light | Owner |
| 2026-11-19 | Shell is `container-lg`; no new container token | §5 |
| 2026-11-19 | Header is sticky and the only surface allowed glass; exception recorded | Owner |
| 2026-11-22 | The owner designed the shipped home directly; the thread 1.5 options are archived | Owner |
| 2026-11-22 | The home runs a five-step type ladder on two text tones; secondary and tertiary share one value | Owner, `e0d3c8e` |
| 2026-11-22 | White page with gray bands; a band paints its fill on `::before` | Owner, `0159278` |
| 2026-11-22 | The header's nav items are real routes, not home anchors | Owner |
| 2026-11-24 | Apple's duration ladder and curve replace the ad-hoc transitions | Owner, `967d0e9` |
| 2026-11-24 | Writing ships as cards: one component, three across on the home, two on lists | Owner, `409e846` |
| 2026-11-24 | The post page is a centred measure with the meta above the title and the share marks under the deck | Owner, `025678c` |
| 2026-11-25 | The footer opens with the mark and a derived trail on one line; the legal rule is its only rule | Owner |
| 2026-11-26 | A project page takes the post's rhythm, without the share row or a script | Owner, `2c0ef95` |
| 2026-11-26 | Client JavaScript is budgeted at four artifacts; the showcase is the only module | §11, `CONVENTIONS.md` §6 |

## 16. Visual direction

The owner designed the shipped composition directly. There is no pending
proposal and no separate approval step: this document describes the implemented
site, and the thread 1.5 exploration in `docs/design/direction.md` is archived
with neither option adopted.

- **Signature device:** the full-screen cutout portrait over the oversized
  `DabAZ` wordmark, with the page's bands following it and the writing shelf
  closing on the second tone.
- **Language:** neutral structure, one quiet tone, one ink fill, one accent,
  flat surfaces, and hairlines. The staging is Apple's; the restraint is the
  site's own.
- **Owner:** the owner owns composition, rhythm, and visual detail.
- **Authority:** the owner approves; HQ records the decision and holds the merge
  veto. A UI change still needs design sign-off (`AGENTS.md` → Definition of
  Done).
- **Current scope:** no new visual devices, effects, or layout variants until a
  later direction is approved. The header glass is the only approved exception.
- **Constraints:** the accent budget (§3), the one measure (§5), the four-artifact
  script budget (§11), and the token-only rule still apply to every new section.
