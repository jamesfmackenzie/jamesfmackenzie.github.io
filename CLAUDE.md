# This repo

The published blog — a Jekyll static site at **jamesfmackenzie.com** (built from
`master` by GitHub Pages, canonical repo `jamesfmackenzie/jamesfmackenzie.github.io`).
Subject: fixing and breaking old computers and consoles. Voice: first-person,
personal, understated — James writing about his own work.

This file is the quick-reference for any AI session in this repo. It is the
*downstream* half of a two-repo setup — see the next section.

## Relationship to the Obsidian vault

The vault at `/Users/jamesmackenzie/Documents/Obsidian Sync/` (its own `CLAUDE.md`
explains it) is the **capture layer**: one `Projects/` note per piece of real work,
published or not, tagged `#blog/ideas` → `#blog/published` as it moves through.

This repo is where a project's work becomes **published content**. When writing here:

- **Pull from the vault project note** for ground truth about what actually happened —
  purchase prices and dates, the chronology, the dead ends, the specific quirks.
  The note is the record of the work; this repo is the edited public version of it.
- **Published pages are their own source of truth once live.** Don't rewrite a
  published page just because a vault note phrases something differently — reconcile
  deliberately, and only when it matters.
- **Never invent detail.** If the vault note doesn't say it and the code or photos
  don't show it, don't claim it. (Fact-check hardware specs against primary sources.)
- **Vault notes may hold private material** — email addresses, third-party
  correspondence, personal context. Never copy that verbatim into published content;
  paraphrase and strip identifying details.

## Content types — when to create what

Don't default to the heaviest option. Match the content to its actual shape.

1. **`_posts/` · `layout: post`** — the default publishing unit. One project (or one
   finished phase of one) that tells a complete, self-contained story needing no other
   content to make sense. Most published work lands here first.
2. **`_posts/` · `layout: youtube`** (`videoId:`) — a post built around a video. Body
   text still renders below the embed. Same bar as a post.
3. **`_posts/` · `layout: tweet`** (`tweetId:`) — the lightest unit. Too small for a
   post: "just arrived", a single fact, a before/after. No build narrative.

Tweets and videos can carry hard-coded engagement counts, rendered by
`_includes/post-stats.html` (and mirrored in `infinite-jekyll.js`) under the tweet or
player, on the page and in the feed. Only the counts given are shown:

```yaml
stats:          # tweets: any of these; videos: views
  replies: 24
  reposts: 184
  likes: 1.4K
  views: 350K
```

Tweet counts are entered by hand (X can't be read without login). Video views are
snapshotted from YouTube with `python3 tools/youtube-views.py` (dry run) /
`--write` — re-run it to refresh them.
4. **`_howto/` (Guides)** — a reproducible procedure someone else follows to get the
   same result. A *post* narrates what I did and learned (dead ends, opinions); a
   *guide* is the distilled steps that work, in order, with the detours removed. Often
   spun out of a post once the process is nailed down. `layout: post`, tag `How To`.
5. **`_hardware/`** — a canonical reference for a specific piece of hardware: what it
   is, spec, verdict, where it fits. Stays generic — never a testing-session narrative
   (that belongs in the post). Create one only when the item clears at least one of:
   **reused** (genuinely linked from a second, independent piece of content, not just
   back to its own origin post); **is the subject** (a post/guide is actually *about*
   this item — a review, a "why I chose this," a comparison against alternatives — not
   a supporting prop in someone else's story); **generalizable insight** (a fact or
   gotcha about the item that's useful independent of the project that surfaced it);
   or **novel/undocumented** (genuinely hard to find good information on elsewhere —
   the page is worth writing precisely because nothing else does the job). Otherwise
   it's a supporting prop — one appearance, nothing to say beyond what that piece
   already says — and stays embedded: image + inline mention in the post, no page.
6. **`_software/`** — same rule, for a tool / driver / patch / emulator / utility.
7. **`_reference/`** — a maintained list or table (compatibility lists, "games with X").
   A living document updated over time, not a narrative.
8. **`_projects/`** — the highest bar, and downstream of the others rather than a
   substitute. Create one only when there is **a specific, statable goal** ("get GT3
   running across three screens", "get a modern Radeon GPU working on a Pi 5") **and**
   **2+ already-published separate pieces** working toward that same goal, with no
   single one telling the whole story. A hardware item that simply accumulates
   mentions over time — a tweet when it arrived, an unrelated tutorial, a later
   repair — is not a project by itself; that's reuse, not a shared goal, and belongs
   on the hardware page's own Related links, not a project page. If a post already
   links out to its hardware page, that post *is* the sewn-together home — a project
   page on top adds nothing. `projects.html` lists these by `status:`
   (`in progress` / `completed`).

**Series** — not a content type, but a field: posts that tell one story in order
carry the same `series: "Name"` in their front matter (exact same text; a typo
makes a second series). Only `_posts/` entries can be parts. Order is publish date;
there are no part numbers. From that one field:

- the post page shows the series name as the kicker, linked to the series'
  project page when there is one (on a video or tweet post it follows the type:
  "Video · Series");
- home-feed cards show the same linked kicker (`index.html`, `infinite-jekyll.js`
  and `all-posts.json`, which carries `seriesUrl`);
- `feed.xml` adds an Atom `<category scheme=".../series/">` and a "Part of my
  series" line; the `<head>` gets schema.org `BlogPosting` → `isPartOf` a
  `CreativeWorkSeries`. Titles stay plain everywhere.

The list of parts is placed by hand: put `{% include series-list.html %}` on its own
line just above `### Related on this site` (above `More details:` on a project
page). Nothing adds it automatically, so a series page without that line has no
list. Under the heading "Posts in this series" it prints the published parts oldest
first, the current one marked "(this post)". Only published posts are listed,
so a draft is never linked.

Page order is always: the page's own text → the series list → Related. The two
lists are mutually exclusive: don't repeat the series posts, or the project page,
in a series post's Related list (the kicker already links the project).

A guide called out on the home page by a stub post (`redirect_to:` the guide) is
handled the same way: the stub is the part, giving the order and the feed label,
and the list links the stub. The guide carries the same `series:` line too, which
only gives it the kicker ("Guide · Series") and lets its include print the list.
"(this post)" can't mark the current part there; that's accepted.

A project page with the same `series:` value becomes the series' landing page. Its
text stays a hand-written narrative, with hard-coded post links telling the story
(preludes included); add a new post to the narrative once it's live.

## Repo mechanics

- **Jekyll.** Posts use `permalink: pretty` → `/YYYY/MM/DD/title/`. Named collections
  (`projects`, `howto`, `hardware`, `software`, `reference`) use `/:collection/:path/`,
  slug from filename.
- **`future: false`** — a post dated after the build machine's clock is silently
  excluded until a build runs after that date. This is how scheduling works:
  `.github/workflows/daily-pages-rebuild.yml` requests a Pages rebuild every day at
  10:17 UTC, so a future-dated post appears on its date by itself. GitHub runs
  scheduled workflows best-effort and can start them hours late (the first one,
  2026-09-30, ran at 16:23 UTC) — promise "on its date", never a time. Rules:
  - Post dates carry no timezone and GitHub's builders run in UTC, so `09:00`
    means 09:00 UTC (05:00 US Eastern). Date scheduled posts **before 10:00** to
    have them appear that morning.
  - When publishing *now* rather than scheduling, check `date "+%F %T %Z"` and date
    the post in the past — a time later today will silently hold it back.
  - Never `{% link %}` / `{% post_url %}` *to* a post that isn't live yet: the
    target is excluded, so the link fails and breaks the entire build. Add
    backlinks after it has published.
  - Preview a scheduled post with `bundle exec jekyll build --future`.
- **Layouts** inherit from `default` (the shared shell: `<head>`, site header,
  footer, analytics — change site-wide markup there, once). Children: `post`
  (article), `tweet` and `youtube` (both inherit `post`, adding the quoted-tweet /
  video block above `{{ content }}`, so body prose still displays), `section`
  (listing pages: collection landings, `reference.html`, and the 404), `sitemap`,
  `index` (home). Don't add a new layout for a one-off variation — use a child
  layout's front matter (e.g. `main_class`) instead.
- **`summary:`** feeds the `<meta description>`, the home-feed preview text, and the
  visible intro line on `youtube` / `tweet` layouts. It is **not** shown as a deck on
  regular post pages, and shouldn't be added as one without an editorial pass — many
  existing summaries are written as truncated teasers ending "…" or as SEO strings.
- **`jekyll-redirect-from`** — use `redirect_from:` (or `redirect_to:`) whenever a
  published URL changes.
- **`_drafts/`** — unpublished WIP. Skeleton drafts carry `<!-- DRAFT -->`,
  `<!-- TODO -->`, `<!-- HOLD -->` markers. `bundle exec jekyll build --drafts`
  validates their `{% link %}` tags.
- **Build check before every commit:**
  `bundle exec jekyll build --drafts 2>&1 | grep -iE "error|warn|liquid|could not find|done in"`
  then `rm -rf _site`.
- **Verify the Pages deploy:**
  `gh api repos/jamesfmackenzie/jamesfmackenzie.github.io/pages/builds/latest --jq '"\(.status) \(.commit[0:8]) \(.error.message // "no error")"'`
- **Home page is infinite scroll** (`js/infinite-jekyll.js` + `all-posts.json`). The
  feed markup exists twice — in `_layouts/index.html` (Liquid) and `infinite-jekyll.js`
  (JS-injected) — keep them in sync. The footer is unreachable on the home page.
- **`hardware.html` and `howto.html` list by a fixed set of category tags**, not the
  generic `How To` tag or any catch-all. A page whose tags don't match one of those
  specific categories is invisible on that listing page even though it's live and
  correctly tagged otherwise — check the category list in the file itself before
  assuming a tag is "close enough." `sitemap.html`, by contrast, is fully dynamic: it
  collects every tag used anywhere on the site and gives each one its own browsable
  section, no fixed list to match.

## Voice & tone

Model page: `_hardware/dell-optiplex-760.md`.

- First person, personal, understated. Ground everything concrete — the real price, the
  real date, the actual quirk, the actual dead end.
- **Tell a post as a journey, not a report.** An experimental write-up runs: the goal →
  what I thought → what I looked at or tried → what worked and what didn't → the
  conclusion. Don't give the answer away early. The `summary:` poses the question, the
  intro sets up the mission, and the finding lands where it happened in the story.
  Aim for an engaging read, not flat documentation, while staying understated.
- When writing from your own project notes, write in first person. Not "the notes
  suggest" — it's your work.

**AI-tells to cut:**

- rhetorical section headers ("The card is not magic")
- "That [verb]…" as a repeated sentence opener
- marketing superlatives and breathless enthusiasm
- staccato rhetorical questions ("Wait… 3D? As in shutter-glasses 3D? I had to learn more!")
- `---` horizontal-rule section dividers — they read as AI; use whitespace and headings
- triple-redundant sections restating the same point
- the "My take is that X is one of the…" template opener on hardware pages

## Design

`css/main.css` is a single stylesheet built on `:root` tokens (colour + type +
layout). Ground `#f8f5ef` (warm paper), ink `#222a33`, accent `#0f8576`, dark code
blocks. **Source Serif 4** body / **Space Grotesk** headings + UI (loaded in
`_includes/head-includes.md`); `code.css` is the matching dark syntax theme. Layout is
a centred ~928px frame (`--wrap`) with everything left-aligned to the header's name:
one ~720px reading column (`--measure`), shared by running text and all media
(images, code, embeds, tables, feed thumbnails; `--wide` equals `--measure` on
purpose). The hero is the one exception: ~880px (`--hero`), overhanging to the right.
Keep new CSS token-driven and in that file.

CSS conventions (learned the hard way — see the Sep 2026 tweet-stats alignment bugs):

- **Colours come from `:root` tokens.** No hex literals outside `:root`.
- **Page context is the class on `<main>`:** `.page-home`, `.page-article` (+
  `.page-tweet` / `.page-video`), `.page-listing`, `.page-sitemap`. Scope
  page-specific rules to these, not to layout-era names.
- **Prose defaults that can collide with components are zero-specificity**
  (`:where(...)`) — lists and images inside article bodies. A component dropped
  into a body (`.post-stats`, `.image-row`, …) then styles its own box and wins
  without writing resets. If you find yourself writing `border: 0` / `margin: 0` to
  undo a prose rule, fix the prose rule's scope instead.
- **Lowering specificity isn't enough on its own:** a component only wins if it
  actually declares the property. (The first tweet-stats fix `:where()`-ed the
  `li + li` margin rule but `.tweet-stats li` never set `margin-top`, so it kept
  losing.)
- **Beware shorthands:** `text-decoration: underline` also resets underline
  thickness; `border: 0` resets colour and style too.
- **Check CSS or layout changes with the regression harness** before committing:
  `python3 tools/css-regression.py baseline` on the unchanged code, make the change,
  then `python3 tools/css-regression.py compare`. It diffs computed styles and
  screenshots of 13 page types at desktop and mobile width, and exits 1 on real
  differences. Needs `pip3 install selenium pillow`. Headless Chrome is Blink — for
  anything WebKit-sensitive, also check real Safari.

## House styles

- **Hardware page shape:** personal-hook intro → `### What it is` / `### Specifications`
  → `### Why I like it` (bullets) → `### My take` / `### Where it fits` → single
  `### Pros` / `### Cons` (lighter for consoles) → `### Related on this site`.
  Sentence-case headers.
- **Project page body:** `### Project Notes`, then loose two-column `Status | In progress`
  / `Goal | …` lines, then prose, then a `More details:` link list, then video
  embed(s), then `<br />`.
- **Cross-linking:** every hardware / project / post ends with `### Related on this
  site`. When pointing at "how I used it", link the build *post*, not the hardware page.
- **Kicker:** the small label above a page title — `HARDWARE`, `GUIDE`, `SOFTWARE`,
  `PROJECT`, `REFERENCE`, `VIDEO`, `TWEET`. Derived from the collection (or the
  `youtube` / `tweet` layout) in `_includes/post-intro.md`. Plain `_posts` get no kicker.
- The page intro (kicker + `<h1>` + one-line meta + optional hero) is
  `_includes/post-intro.md`, used by `post` (and so `tweet` / `youtube`); `section`
  and `sitemap` render their own `.intro`.
- **`Posts` tag is reserved for `_posts/`** — never add it to `_hardware`, `_software`,
  `_howto`, or `_reference` pages. `Lists` is the equivalent for `_reference/` pages
  that are a maintained list or table (as opposed to `Posts`' narrative shape).

### Images

- `img/` is a single flat folder — no subfolders. Reference every image as `/img/<file>`.
- **`hero:`** — the lead image, in frontmatter (filename only; `hero_alt:`,
  `hero_caption:` optional). Rendered frameless in a fixed slot below the title, a
  little wider than the text column (it overhangs to the right), sitting directly on the ground colour `#f8f5ef`.
- Hero images are **re-matted onto `#f8f5ef` and margin-trimmed** by
  `tools/hero-rematte.py` (transparent → composite; near-white studio bg → replace;
  trim dead space, never below 50% of a dimension; opaque photo-PNGs → JPEG with refs
  updated). Re-run it if the ground colour ever changes. Full-frame photos and
  screenshots are left alone.
- **`image:`** — the home-page / feed thumbnail (filename only). **If absent, the
  thumbnail falls back to `hero:`.** Set `image:` explicitly only when the thumbnail
  should differ from the hero.
- **Feed thumbnails are frameless too** (same treatment as heroes). **Body images**
  (anything inside the article) are framed on a white card — hairline + rounded corners;
  add `{: .cutout}` for a transparent render that needs inner padding.
- **Prefer James's own photos** over stock product renders where one exists, and caption
  a personal photo to say so — e.g. *"My own Saturn — a boxed Model 2 I picked up in
  Tokyo."*
- `{: width="680"}` IAL to constrain a wide inline image; `.image-row` for a
  side-by-side pair.
- Source limits: 1600px long edge; JPEG ~q82; PNG only where an alpha channel is
  actually needed (convert photo PNGs to JPEG otherwise); `gifsicle -O3 --colors 256`
  for animated GIFs; `pngquant` for screenshot PNGs.
- On a filename collision when consolidating, rename the less-canonical file (precedent:
  the stock hardware Saturn shot became `sega-saturn-console.jpg`, later dropped once
  the personal photo took over).

## Working practices

- **Commit / push only when asked.** Small content and style changes go direct to
  `master` (repo convention); larger multi-phase work goes on a branch first.
- **Stage explicit paths** — never `git add -A` / `git add .`. Staging bleed has
  produced wrong commit messages here.
- **Commit messages:** concise imperative subject; body explains the *why* plus any
  verification done; end with the `Co-Authored-By:` and `Claude-Session:` trailers.
- **Before deleting or overwriting** an image or page, look at it — if it's not what
  it was described as, or you didn't create it, surface that first.
