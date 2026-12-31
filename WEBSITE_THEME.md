# The Rogue's Gallery — Website Theme (Source of Truth)

This document + [`styles.css`](styles.css) define the **canonical look of
roguesgallery.app**. Every future change to this site MUST follow this theme.
When a page and this document disagree, this document and `styles.css` win.

> **For anyone (human or AI) editing this site:** all three pages
> (`index.html`, `privacy.html`, `support.html`) link the single shared
> `styles.css`. Build from its classes and tokens. **Never** hardcode a color,
> font, or spacing value in a page — add/extend a token in `styles.css` so every
> page inherits it.

---

## The Aesthetic

A fusion of two design systems (from getdesign.md):

- **Lamborghini** — *true-black surfaces, gold accents, dramatic uppercase
  typography.* The brand mood: premium, austere, a little dangerous —
  treasure-and-danger energy for a gallery of roguelike card games. (The flagship
  game Scoundrel already uses this gold, `#d4af37`, as its in-app accent.)
- **PlayStation** — *multi-surface depth, quiet-authority type, hover-scale
  tiles.* The layout: games are a storefront gallery of tiles, each leading with
  its own accent color, that lift and glow on hover.

**One line:** *Lamborghini skin, PlayStation bones.*

---

## Design Tokens (defined at the top of `styles.css`)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#050505` | Page canvas (**true black** — never lighten to navy/gray) |
| `--bg-2` | `#0c0c0d` | Alternate section band |
| `--panel` / `--panel-2` | `#141416` / `#1d1d20` | Card surface / hover |
| `--gold` | `#d4af37` | **Primary accent** — the only global accent |
| `--gold-2` | `#f0d77a` | Bright highlight |
| `--gold-deep` | `#8a6d2f` | Gradient/shadow |
| `--text` / `--muted` | `#f4f4f5` / `#a9a9ad` | Text hierarchy |
| `--border` / `--border-gold` | white 8% / gold 35% | Hairlines |
| `--font-display` | Oswald | Headings, buttons, labels — always UPPERCASE + tracked |
| `--font-body` | system sans | Paragraphs, descriptions (normal case) |
| `--radius-card` / `--radius-btn` | `10px` / `2px` | Angular, hypercar-minimal geometry |
| `--g-*` (in `play/play.css`, not here) | the app's Scoundrel palette | **The one exception to "tokens live in `styles.css`".** The playable game box (`.playbox`) is a copy of the app's Scoundrel screen, so inside it the colors, bold system type and rounded buttons are the app's. They are defined once at the top of `.playbox` and used nowhere else. |

> Some class names carry meaning the markup depends on — keep them: per-game tile
> color is passed inline as `style="--c:#hex"`, and `support.html` references
> `var(--text)` inline. Don't rename `--c`, `--text`, or `--gold`.

---

## Rules for Future Changes

1. **Link the shared stylesheet.** Any new page must
   `<link rel="stylesheet" href="styles.css">` and reuse existing classes.
2. **No one-off design values.** Page-level `<style>`/inline styles are for layout
   composition only. New design values become tokens in `styles.css`.
3. **Display font is for LARGE headings only.** The Oswald uppercase display
   font is reserved for big, short text: the hero wordmark (`h1`), section
   titles (`h2`), the brand/footer-brand, and the nav button. **Small in-tile
   text stays in the readable body font** (mixed case): game-card titles
   (`.game-card h3`), game taglines (`.game-sub`), the hero `.tagline`,
   `.hero-meta`, feature headings (`.feature h3`), and the `.tag` pills. Oswald
   at small sizes is hard to read — do not apply it to the game tiles.
4. **True black stays true black** (`--bg` #050505). Depth comes from the gold
   vignette + the panel surface tokens, not from a lighter canvas.
5. **Gold is the only global accent.** Per-game colors appear ONLY inside
   `.game-card` tiles via inline `--c`. Everywhere else use gold.
6. **Games = PlayStation tiles.** Present any list of games as `.game-card`s in a
   `.games-grid`, each with its `--c` accent and the hover lift+glow. Don't swap
   to a different list/layout pattern.
7. **Match the app's game roster.** The tiles mirror `AVAILABLE_GAMES` in the app
   repo (`Scoundrel/types/gallery.ts`): name, subtitle, description, and the
   tile's `--c` = that game's `color`. When a game is added/renamed there, update
   the gallery in `index.html`.
8. **Respect `prefers-reduced-motion`** (already handled in `styles.css`).

---

## Motion & Interaction

Tasteful, modern motion is part of the look. All of it is **progressive
enhancement** — the site is fully usable with JS off and honors
`prefers-reduced-motion`.

- **Aurora hero** — a drifting gold/violet glow behind the hero. Requires
  `<div class="aurora"></div>` as the first child of `.hero`. Pure CSS.
- **Film grain** — a faint fixed `body::after` noise overlay so true black isn't
  flat. Pure CSS.
- **Wordmark shimmer** — a gold light sweeps across the hero `h1` (background-clip
  text). Pure CSS, with an `@supports` fallback to solid text.
- **Cursor-spotlight game tiles** — `.game-card::after` is a radial glow in the
  game's own `--c` color that follows the cursor via `--mx/--my` (set by
  `script.js`). Falls back to a top-centered glow without JS.
- **Hover "bounce" on feature cards** — `.feature` cards lift + gain a gold edge
  on hover. CSS only. Keep the feature boxes **uniform size** (no bento /
  varied spans — this was a deliberate design decision).
- **Scroll reveal** — elements tagged `.reveal` fade + rise as they enter view
  (`script.js` adds `.in`, lightly staggered). Hidden state is gated behind
  `html.js` (set by a tiny inline script in `<head>`) so no-JS visitors always
  see content. Add `.reveal` to section headings, game tiles, feature cards, and
  screenshots on any new section.

**Rule:** keep motion subtle and on-theme. Don't add new effects beyond this set
without a reason — restraint is what keeps it looking professional.

## Files

| File | Role |
|---|---|
| `styles.css` | **The design system.** Tokens + components. Single source of truth. |
| `index.html` | Reference implementation: hero (with the playable Scoundrel game in it: `.hero-play` > `.hero-split` > `.hero-game` + `.hero-pitch`) → game gallery → features → screenshots → CTA. The game comes first in the markup so a phone opens on it; on wide screens it sits to the right of the pitch. |
| `privacy.html`, `support.html` | Doc pages — use the `.doc` styles. |
| `games/index.html` | Game Rules hub — every game as a `.game-card` tile linking to its rules page. |
| `games/<slug>/index.html` | One How to Play page per game (`.doc.rules`): facts strip, then (when the game has one) its YouTube tutorial as an `a.video-link` (thumbnail in `assets/videos/<slug>.jpg`, opens on YouTube, plus a `VideoObject` in the JSON-LD), rules sections, a `.rules-cta` with store badges, FAQ (mirrored in FAQPage JSON-LD) and three related-game tiles. Rules come from the app's in-game How to Play text and must stay accurate to the app; when a game's rules change in the app, update its page. When a game is added, add a page, a hub tile, a homepage tile link, and a `sitemap.xml` entry. |
| `play/scoundrel/index.html` | The page for the browser game (`.doc.rules.play-page`): the game, short rules, FAQ. The same game also sits in the homepage hero. On both pages it is one element, `<section id="scoundrel-root" class="playbox">`, drawn by `play/scoundrel/game.js`. **`game.js` is built, not written here:** its source is in the app repo (`Scoundrel/web/scoundrel/`) so it plays by the app's own rules file. Rebuild with `node scripts/web/buildWebScoundrel.js` in the app repo, then commit the result here. Standalone: no account, nothing shared with the app; the run and the win/loss record live in the visitor's browser only. |
| `play/scoundrel/art/` | The game's pictures: the app's High Fantasy deck (`cards/<suit>-<rank>.webp`, the 44 cards Scoundrel deals) and the app's Scoundrel table (`table.jpg`). **Copied from the app repo, not made here:** `python scripts/web/buildWebScoundrelArt.py` in the app repo. |
| `play/play.css` | Styles for the game box and its page. Loaded after `styles.css` on any page that shows the game. Inside `.playbox` the look is the app's (see `--g-*` above); the box sizes itself to the screen height, less `--play-gap`, which each page sets to whatever sits above the box. The box is `.playbox`, never `.play`, which is the Google Play store badge. |
| `assets/share-banner.png` | 1200×630 link-preview image (`og:image`, `summary_large_image`) for the homepage and rules pages. |
| `WEBSITE_THEME.md` | This spec — the rules. |

Deployed via **Cloudflare Pages** (Git-connected): every push to `main`
auto-deploys.

### The homepage on a phone (≤640px)

In one column the homepage ran to about fourteen phone screens (9,400 px at
390 px wide). It is now about half that. The rules are one block at the end of
the layout section of `styles.css`, all scoped to `<body class="home">`, so
wider screens and every other page are untouched:

- **Game tiles two across.** Icon, name, tagline and the "How to play" link; the
  Roguelike / Classic tag sits in the tile's corner. The one-line description is
  hidden: the rules page the tile opens has it.
- **Six features, as short rows** (icon beside the words). The six tiles marked
  `feature-extra` in `index.html` are hidden on a phone because the hero and the
  game list have already said them (twelve games, risk and reward, achievements,
  soundtrack, offline, free). To change which six a phone shows, move that class.
- **Screenshots in one row that swipes sideways.** The next one peeks in from the
  right as the hint. They are always drawn there (no scroll-reveal), because a
  screenshot waiting off to the right never counts as scrolled into view.
- **Store badges 44px tall**, so the two sit side by side instead of stacking.
- Sections have 56px above and below instead of 84px.

A new homepage section should be checked at 390 px wide and given a phone rule
in that block if it stacks into a long column.

### Small copies of the pictures (`.webp`)

The originals in `assets/` are app-store size: 1242×2688 screenshots at 4.7 MB
each, game icons up to 1.2 MB, a 512px app icon. Pages show them at 220, 56–72
and 128 px, so the homepage used to cost a phone about 18 MB. Every picture tag
now loads a WebP copy sized for how it is shown (`shot1.webp`,
`games/<slug>.webp`, `icon.webp`); the homepage is under 1 MB.

- **Make the copies with `python scripts/web/buildSiteImages.py` in the app repo**
  (`Scoundrel`), after replacing or adding an original; `--check` fails if a copy
  is missing or older than its original. Commit the copy with the original.
- A picture tag points at the `.webp`. The `.png` originals stay: they are the
  source, and `icon.png` is what search engines and link previews are given.
- Pictures below the first screen carry `loading="lazy"`.

### Stamps on the two game pages (`?v=…`)

The site tells browsers to keep scripts, styles and pictures for **four hours**
but to fetch each page every time. So a page published together with a changed
script or stylesheet runs with the *old* ones in any browser that visited in the
last four hours. On 2026-12-30 that showed returning visitors the new homepage
with the previous game inside it.

To stop it, `index.html` and `play/scoundrel/index.html` load `styles.css`,
`script.js`, `play/play.css` and `play/scoundrel/game.js` with a stamp of each
file's contents (`play.css?v=2587c61b81`). A changed file gets a new address,
which no browser has kept.

- **After editing any of those four files, run `node scripts/web/buildWebScoundrel.js`
  in the app repo** (`Scoundrel`), then commit. It rewrites the stamps in both pages.
  Never type a stamp by hand.
- `node scripts/web/buildWebScoundrel.js --check` fails if a stamp is old.
- The other pages load `styles.css` and `script.js` without a stamp, so a change
  to those files can take up to four hours to reach a returning visitor there.
  When a page there depends on new styles the same day, test it in a private
  window, which keeps nothing.
- A local test server that sends `no-store` hides this. To test what a returning
  visitor gets, serve with the live headers (`max-age=14400` on everything but
  pages) and reuse one browser profile across the old and new versions.

### Yesterday's Daily Dungeon in the game (built 2026-12-30)

The game deals the app's Daily Dungeon from **the day before**: the newest board
whose leaderboard has closed. One attempt per board in a browser, the app's Hard
rules, the app's seed and the app's scoring, so the score can be set against
that day's real leaderboard. When the run ends the page shows the score, how it
adds up, and the place it would have taken. The visitor gives no name and is
never put on a board.

Rules that must hold:

- **Never today's board.** Anyone could practise it here and then take their one
  scored attempt in the app. The game asks the site what time it is before it
  deals (the `Date` header of a fresh `HEAD /robots.txt`), so a device clock set
  a day ahead still gets yesterday's. If the site cannot be reached, nothing is
  dealt. Keep `robots.txt` in place.
- **It only reads.** Three counts off `dailyDungeon/<date>/entries` in the app's
  Firestore, with no sign-in and no key: every run, the runs that scored higher,
  the runs at or above. Nothing is written, and no player names are fetched.
- **It depends on the app's side.** The counts work because `firestore.rules`
  lets anyone read a day's entries, and because App Check is not enforced on
  Firestore. Change either and the place line turns into "Couldn't reach that
  day's leaderboard" (the score still shows). `scripts/verifyWebScoundrel.ts`
  in the app repo fails if the rule or the project id changes.
- The game page's FAQ says what is sent (the score and the date, to count
  against). Keep that answer true if this changes.

Ways in: the first line of the game's Menu (a gold dot sits on the Menu button
until the board has been run), a button on an ordinary result panel, and any
link to **`#daily`** on a page that holds the game (`index.html` and
`play/scoundrel/index.html` each have one under the game). The game removes
`#daily` from the address once it has opened the panel.

The panels are styled under "DAILY DUNGEON" in `play/play.css` and reuse the
game's own pieces (`.g-modal`, `.g-result`, `.g-figures`, `.g-row`). The source
is `web/scoundrel/` in the app repo; the Daily Dungeon's own design notes are in
`docs/TOURNAMENT_DESIGN.md` §15.5 there.
