# dfamaya.github.io

Static site for dfamaya's Android and Wear OS apps: a home page, landing
pages for Seaglass, Capsule, Brief and the WatchSky, Spiralis, Concentric+ and
Termina Discs watch faces, a watch faces page, and per-app privacy policies and support. Plain
HTML, CSS and a little vanilla JS. No build step.

Published at: <https://enriquedfa.github.io/dfamaya/>

## Pages

- `index.html` — home page (lists all apps)
- `style.css` — shared styles: the design tokens, buttons, sections, text
  pages, header and footer, the motion utilities, and the watch itself (case,
  strap, crown and dial, used by both apps). See [Design system](#design-system).
- `assets/favicon.svg` — site icon

### Seaglass

- `seaglass/index.html` — landing page with the drag-to-the-edge demo
- `seaglass/privacy.html` — privacy policy (text mirrors
  `docs/website/privacy-policy.md` in the app repo, `enriquedfa/Kakera`,
  which kept its old name; only the layout lives here)
- `seaglass/support.html` — support (mirrors `docs/website/support.md`)
- `seaglass/seaglass.css` — landing page, the demo's phone (Seaglass's own UI,
  rebuilt) and the two text pages' extras
- `seaglass/demo.js` — the demo: the library, a piece's screen, the edge
  sidebar, dragging, and the filing pipeline with a port of the app's rules
- `seaglass/icon.svg`, `seaglass/icon-180.png` — Seaglass's icon: the
  designer's adaptive layers from the app repo's `brand/icon/` in one SVG (the
  background follows dark mode, as the launcher's does); the PNG is the Play
  icon, scaled
- `seaglass/og.png` — link preview image (1200×630)
- `seaglass/img/` — screenshots rendered by the app's own code (see
  [The Seaglass page](#the-seaglass-page)); `img/samples/` holds the demo's
  made-up pictures (SVG, drawn for this page)

### Brief

- `brief/index.html` — landing page with the live watch demo
- `brief/privacy.html` — privacy policy (text mirrors `docs/PRIVACY_POLICY.md`
  in the Brief repo; only the layout lives here)
- `brief/brief.css` — landing page + Brief's face styles (also used on the home page)
- `brief/demo.js` — the demo: one glance state drawn on every surface
  (the complications, the tile, the Wear OS widget and the phone widget)
- `brief/icon.svg`, `brief/icon-180.png` — Brief's icon, redrawn from the app's
  launcher vectors
- `brief/og.png` — link preview image (1200×630)
- `brief/img/` — phone app screenshots (dark and light; the watch's Bluetooth
  name is painted out). They start at the app bar: the page draws the status
  bar above them (the live clock, the camera, wifi, signal and battery), on
  each screenshot's own background colour

### Capsule

- `capsule/index.html` — landing page: blocking (before and after), Hide
  things, Mini Capsule, tabs and groups, Gemini Nano, Reader, three clips
  (Peek, site search, open in the app), a gallery, privacy, a FAQ. The call to action is the Play listing
  (<https://play.google.com/store/apps/details?id=com.dfamaya.capsule>)
- `capsule/capsule.css` — the page's look: Capsule's indigo (the app's
  palette, `brand/palette.json` in the app repo), the phone frame with a
  drawn status bar, and the sections it shares in shape with Seaglass's
- `capsule/privacy.html` — privacy policy (text mirrors
  `docs/website/privacy-policy.md` in the app repo, `enriquedfa/Spec-Browser`;
  only the layout lives here)
- `capsule/icon.svg`, `capsule/icon-180.png` — Capsule's launcher icon; the
  PNG is the Play icon, scaled
- `capsule/og.png` — link preview image (1200×630)
- `capsule/img/` — real screenshots and screen recordings from Capsule 0.9.6
  on a Galaxy S26 Ultra, on public sites. Screenshots are 720 px wide WebP;
  recordings are muted H.264 MP4 at 720 px and 30 fps with a WebP poster of
  their first frame, cropped to the screenshots' area (the phone's 112 px
  status bar and 42 px gesture bar removed), and play only while on screen
  (never with Reduce motion). The frame draws a status bar above each, on the
  capture's own top colour. Most come in pairs: `name` (light theme) and
  `name-dark`. Pictures switch with `<picture>`; a clip's dark file is in its
  `data-dark` and `data-dark-poster`, and the page's script swaps it in while
  the page is dark (and back when the theme changes). `hero.mp4` is the
  hero's demo (tabs, Hide things, the mini player);
  `hero-light.webp` and `hero-dark.webp` are its stills for the home card and
  `og.png`. `landscape` is the phone sideways

### Wear OS Watch Faces

- `watchfaces/index.html` — the watch faces page: every face as a card with
  its live face (the same cards as the home page), and links to the shared
  privacy policy and support
- `watchfaces/privacy.html` — privacy policy (covers all watch faces by dfamaya)
- `watchfaces/support.html` — support / contact info

### WatchSky

- `watchsky/index.html` — WatchSky landing page with a live copy of the face
  and its settings, and a short FAQ (the same `.faq` as Brief's, in
  `style.css`; the full list is the shared support page). Privacy and
  support are the shared watch-face pages in `watchfaces/`. (It lived at
  `watchfaces/` until that became the page for all the faces.)
- `watchsky/watchsky.js` — draws the face (also on the home page and the
  watch faces page) and wires up the page's controls
- `watchsky/watchsky.css` — landing page + face styles
- `watchsky/img/` — assets from the WatchSky repo: the Play Store icon, the
  face's `preview.png` (shown until the script runs), the weather glyphs and
  the editor icons (`drawable-nodpi`, at 96px), under their drawable names
- `watchsky/og.png` — link preview image (1200×630)

### Spiralis

- `spiralis/index.html` — Spiralis landing page with a live copy of the face
  and its settings. Privacy and support are the shared watch-face pages in
  `watchfaces/`.
- `spiralis/spiralis.js` — draws the face (also on the home page) and wires
  up the page's controls
- `spiralis/spiralis.css` — landing page + face styles
- `spiralis/img/` — assets from the Spiralis repo (`docs/assets/` and the
  watch editor's `drawable-nodpi` icons): the Play Store icon, the watch
  captures (`face_*.webp`, also the preset chips and the gallery), the phone
  app screenshot and the editor icons
- `spiralis/og.png` — link preview image (1200×630), cut from the Play
  feature graphic

### Concentric+

- `concentric/index.html` — Concentric+ landing page with a live copy of the
  face and its settings, what makes it the closest replica of the Pixel
  Watch's Concentric, and why Watch Face Format matters. A short FAQ (the
  shared `.faq`) covers Half Dial and the Wear OS versions. Privacy and support
  are the shared watch-face pages in `watchfaces/`.
- `concentric/concentric.js` — draws the face (also on the home page and the
  watch faces page) and wires up the page's controls
- `concentric/concentric.css` — landing page + face styles
- `concentric/img/` — assets from the Concentric repo (`enriquedfa/Concentric-Fork`):
  the tick rings and the editor icons (`drawable-nodpi`, under their drawable
  names; the editor icons are small previews of the face, so they're shown
  as round thumbnails, not masks), the Play icon, the Play listing's Wear OS
  screenshots (`docs/play/wear_*`, as `face_*.webp`: the flavor chips, the
  gallery and the picture shown until the script runs) and the companion's
  phone screenshot
- `concentric/og.png` — link preview image (1200×630), the Play feature
  graphic on black

### Termina Discs

- `termina/index.html` — Termina Discs landing page with a live copy of the
  face and its settings. The face is in closed alpha, so every call to action
  is the testers group (<https://groups.google.com/g/termina-watch>) until it
  is public on Play. Privacy and support are the shared watch-face pages in
  `watchfaces/`.
- `termina/termina.js` — draws the face (also on the home page and the watch
  faces page) and wires up the page's controls
- `termina/termina.css` — landing page + face styles
- `termina/img/` — assets from the face (`enriquedfa/WF-Termina`): the dial
  art the face tints at runtime (`ring_ticks`, `plate_grooves`,
  `index_kite`), the editor's theme swatches and Seconds previews
  (`drawable-nodpi`), the Play icon, and the Play listing's Wear OS
  screenshots (`docs/play/wear-*`, as `face_*.webp`: the gallery and the
  picture shown until the script runs)
- `termina/og.png` — link preview image (1200×630), the Play feature graphic
  on its own background

### Redirect stubs

The watch-face pages used to live at the repo root. To keep any URLs already
submitted to Google Play working, the old paths now redirect to their new home:

- `privacy.html` → `watchfaces/privacy.html`
- `support.html` → `watchfaces/support.html`

`watchfaces/` itself was WatchSky's page and is now the page for all the
faces, with a WatchSky card, so a link to it still finds WatchSky.

## Design system

No framework and no build step: `style.css` opens with a set of tokens
(CSS custom properties) and a few shared components, and every page builds on
them. When you add or change something, reach for a token before typing a
raw value.

- **Spacing.** `--space-N` is N × 4px (`--space-4` is 16px). The scale has
  1–8, 10, 12, 14, 16, 18, 22, 24 and 28. Three roles sit on top of it:
  `--gutter` (page edges), `--card-pad` (inside a card, 20px, 28px from
  720px wide) and `--section-y` (top and bottom of a `.section`, 64px, 112px
  from 960px).
- **Type.** Fixed steps for UI and body copy (`--text-2xs` 0.8rem up to
  `--text-2xl` 1.6rem) and fluid ones for headings: `--text-3xl` (section
  headings), `--text-4xl` (page titles), `--text-5xl` (hero headlines), plus
  `--text-lede` and `--text-lede-sm` for the paragraph under a headline.
- **Motion.** `--dur-fast` (0.18s, hovers and presses), `--dur-base` (0.3s,
  toggles), `--dur-slow` (0.45s, cards) and `--dur-slower` (0.8s, colour
  washes). `--ease` settles quickly with no overshoot; `--ease-spring` is a
  damped spring (about 5% overshoot) written with CSS `linear()`, used with
  `--dur-spring` for things that move under the pointer.
- **Radius.** `--radius-sm`, `--radius`, `--radius-lg` and `--radius-full`
  (pills).

The watch faces, the tile and the two widgets are drawings of real
hardware, sized in `cqw` from the dial or copied from the apps' own values,
so they keep their literal numbers.

### Buttons

Every pill or round button is a `.btn`, with a variant and an optional size:

| Class | What it is |
| --- | --- |
| `.btn-primary` | Brand gradient: the main action in a block |
| `.btn-ghost` | Outlined: second actions, toggles, controls |
| `.btn-md`, `.btn-sm` | 40px and 36px tall (the default is 48px) |
| `.btn-icon` | A circle holding only an icon (give it an `aria-label`) |
| `.nudge-x`, `.nudge-y` | On a trailing arrow icon: it steps forward on hover |

A press shrinks the button quickly and letting go springs it back. Page
looks build on the base rather than starting over: Brief's source chips are
`.btn .btn-icon .chip`, the watch faces' play button is `.btn .btn-ghost .btn-md
.btn-icon`. A size can be changed from a page's CSS by setting `--btn-h` (and
`--btn-px`, `--btn-icon`) on the button.

The playground's settings chips and switches are real radios and checkboxes, not
buttons, but they press and spring the same way.

### Shared blocks

`.section` (a page section with a top border), `.section-head` (eyebrow,
`h2` and `.lede`; add `.center` to centre it), `.lede`, `.app-badge` (the
app's icon and name above a hero headline), `.fine` (small print under the
hero buttons), `.card` and `.gallery`.

`.gallery` is a row of screenshots, each a `figure` with a
`<figcaption><strong>Title</strong>detail</figcaption>`. It is a swipe row on
phones, a centred grid that wraps from 640px and one row from 1100px, so a
mouse never meets a sideways scrollbar. A page sets `--gallery-cols` (the one
row, default 6), `--gallery-cols-md` (from 640px, default 3) and
`--gallery-w` (a shot's width in the swipe row), and draws its own shots:
Seaglass's are phones (`.shot`), Spiralis's are round faces (`.sp-gallery`).

### Playground

The watch-face pages share one layout, the `.pg-*` classes in
`style.css`: a hero (`.pg-hero`, `.pg-grid`, `.pg-intro`), the live watch
pinned beside the settings (`.pg-visual`, `.pg-stage`, with a glow in
`--pg-glow`), the time slider row (`.pg-scrub`, `.pg-play`, `.pg-range`,
`.pg-now`, `.pg-caption`), the settings cards (`.pg-panel`, `.pg-group`,
`.pg-chips`, `.pg-chip`, `.pg-switches`, `.pg-switch`, `.pg-moments`) and the
numbered steps below (`.pg-cards`, `.pg-card`). Each page draws its own
face, sets `--pg-glow`, and adds its own touches (WatchSky's sky chips,
Spiralis's palette swatches and preset captures, Concentric+'s flavor and
option thumbnails and its 64 colorway chips).

One catch: a `url()` inside a custom property resolves against the
stylesheet that *uses* it. The editor icons pass their image as
`style="--i:url(img/…)"`, so the `mask-image: var(--i)` line lives in each
page's own stylesheet (next to its `img/`), not in `style.css`.

### Motion utilities

None of these run for people who prefer reduced motion; there everything
simply sits still, fully visible.

- `.rise`: eases in once on load. Stagger with `style="--d:1"`, `--d:2`…
- `.reveal`: fades up as it scrolls into view.
- `.stagger`: on a grid of `.reveal` cards, each card in a row arrives a beat
  after the one before it.
- `.lift`: a card rises toward the pointer on hover, on a spring.
- `.hero-exit`: a hero drifts up and fades as it scrolls away.

Also built in: the watches on the home page drift against the scroll, long
text pages (any page with a `.page-head`) get a reading-progress line under
the header, and FAQ answers fade in as they open.

## The Brief page

`brief/demo.js` runs one glance state and draws it on every surface on the
page at once: the three complication slots on the watch face, the tile, the
Wear OS widget and the phone widget. The clock, the countdowns and the song
position are live; on Now playing the ring slot counts the song up from 00:00.

- **The story.** The hero and the list of sources share one section. The watch
  is `position: sticky` (beside the list on desktop, pinned under the header
  on phones), and whichever step is nearest the middle of the screen takes
  over the watch. Above the list it cycles on its own, like the app's
  onboarding. Tapping a step or a source button shows it too.
- **Which surfaces exist** is decided by markup (`data-cx`, `data-surface`,
  `data-chip`, `data-step`, `data-clock`, `data-tilt`, `data-song-toggle`),
  so the same script runs the landing page and the small watch on the home
  page.
- **What each slot shows** (title vs. text line, icon, uppercase short text,
  the weather ring's marker dot) follows the watch's `ComplicationRenderer`.
- **The tile** follows `BriefTileRenderer` (Material 3 `primaryLayout`, on a
  227 dp screen): a title, then the Tiles Design Kit card each glance uses — a
  data card with its ring inside (event, reminder, low battery), a title card
  (the track, over its cover once the preview plays; the date, in the tonal
  colour), an app card (a notification) or weather's own hero, rain chip and
  high/low — and the glance's own action on the edge button (Calendar,
  play/pause, mark done, open) or Brief's mark. Weather has no button, just
  "Updated 4m ago". Countdowns read like the tile's: "12 min", "1 h", "Now".
- **The Wear OS widget** follows `BriefWearWidget` at the code previews'
  squircle sizes, a 166 × 60 dp card and a 166 × 96 dp one (8 dp container
  padding, 26 dp corners), drawn at 1 dp = 1px and zoomed to the cell. Each
  card leads with its source: a ring with the glyph, weather's gauge, or a
  disc; the tall card trades the ring for a disc over a bar (weather's
  carries today's low and high). A reminder gets the mark-done button
  instead, music is a player (one ringed play/pause on the small card,
  ⏮ ⏯ ⏭ on the tall one) and the date is just its lines. Colours are Brief's
  dark scheme from `BriefWearWidgetTheme.kt`, each source on its tonal
  container, as the widget always draws them.
- **The phone widget** follows `BriefGlanceWidget`, ported from the widget
  prototype: the launcher's grid cell for each size (`data-pw-size`), the
  responsive bin the host picks, and that bin's template (CompactCard,
  RowCard or StackCard), with Brief's light or dark scheme following the
  page and the card at 70% over a wallpaper. The event pill is a ticking
  Chronometer.
- **Buttons work.** Play/pause, ⏮ and ⏭, and mark done (`data-act`) do the
  same on every surface: ▶ is a tap on the watch (it plays the song), ⏸
  pauses it (or, before the song has played, pauses the silent made-up
  track where it is), ⏮ starts it over, ⏭ moves on to the next glance, and
  mark done drops the reminder to the date.
- **Colour.** Each source has its tone-30 / tone-90 pair from the phone app's
  `Theme.kt`. The page glow, the chips and the watch face all ease to the
  current source's colour. The headline gradient stays fixed, so no glance
  can wash it out.
- **Icons** are an inline SVG sprite built from the watch app's own
  `res/drawable` Material Symbols, the phone widget's from `:mobile`'s
  (the `m-` symbols: rounded, filled), plus a few rounded symbols for the
  page.
- It pauses when it's off screen or the tab is hidden, has a pause button, and
  uses a plain crossfade for people who prefer reduced motion.
- **Running order.** The demo follows the app's priority order, the same
  order as the numbered list and the source buttons. On the Brief page
  (`data-demo-wait`) it opens on Now playing (`data-demo-start`) and waits
  for a first tap: a ▶ in the middle of the watch gives off a soft wave
  until someone taps the watch or ▶/⏸, the button at the start of the row
  that runs the demo from then on. (Where the song can't play there's no ▶
  on the watch, and ▶/⏸ gives off the wave instead.) The home page's small
  watch rolls on its own.
- **The song.** The first tap (the watch or ▶) plays Apple's official
  30-second preview of Night Tapes · storm, streamed straight from Apple's
  servers (it is never hosted in this repo) and credited with a link to
  Apple Music in the Now playing step, the same approach as tryalcove.com.
  The song starts inside
  that tap, which is what browsers want before a page may play sound, so it
  works everywhere. The watch holds on music while it plays, as Brief does,
  and the demo moves on the moment it ends; ⏸ pauses both. Tapping the
  watch during the music turn plays or pauses too, like tapping the
  complication on a real one. If someone skips ▶
  and reaches music another way (scrolling to it, say), the song tries to
  start by itself, which browsers allow only after an earlier tap; without
  one the turn runs silently. It starts by
  itself at most once per visit, and never with Data Saver on. It plays at
  a low volume (`SONG_VOLUME`; iOS ignores page volume). The sound belongs
  to the music glance: it fades out when another glance takes over and
  comes back when music does, until someone pauses it. While it plays, the
  watch, tile and widgets follow the real position, the complication's glyph
  flips between play and pause like the watch app's, the tile and the Wear
  OS widget put Apple's cover art behind the track (it's only fetched once
  the preview plays), and the Media Session API puts the track in the
  phone's own media controls. Only a page with
  `data-song-autoplay` starts the song by itself, so the small watch on the
  home page stays silent. Browsers that can't play AAC never see any of it,
  and there ▶ just starts the demo. The track details are the `SONG` object
  in `demo.js`; a preview URL can change, so if it ever 404s, look the song
  up again with the iTunes Search API
  (`https://itunes.apple.com/search?term=night+tapes+storm&entity=song`).

To change the sample content, edit the `SOURCES` array at the top of
`demo.js`.

## The Seaglass page

The hero is the demo: a phone running Seaglass's library, with the **edge
sidebar** on its right edge and four pieces beside it (a photo, a link, a
message and a PDF), each drawn as if it sat in another app.

- **Picking a piece up.** A mouse or pen drags it; on touch it's a long press
  and then a drag, as on Android (the page doesn't scroll while a piece is
  held). A tap or Enter sends it to the edge by itself.
- **The sidebar** follows the app's `SidebarContent`: a 112 × 320 dp tile,
  8 dp off the edge, that slides in when a drag starts, leans toward the
  pointer, opens its box over it ("Let go to save"), swallows the drop
  ("Got it"), then says "Saved" with Open and Undo for 4 s. A repeat says
  "Already saved", moves the piece to the top and offers no Undo. The first
  time the phone is on screen it shows itself for a moment, like the app's
  Settings preview.
- **Filing** runs one piece at a time, the way the app does, and the log
  beside the phone narrates it: saved first, then enriched (the link preview,
  the thumbnail, a file's words), then **Seaglass's rules** (a port of
  `KindRules` and `HeuristicAnalyzer`'s table in `demo.js`), then **Gemini
  Nano**, whose answer replaces the rules' wholesale except a title that
  outranks it (a page's own). The samples carry a hand-written answer in
  Nano's shape (`SAMPLES` in `demo.js`); the log says so.
- **Your own drops.** Files, links and text dragged in from elsewhere (another
  tab, the desktop) get the rules for real, in the browser: a screenshot by
  its name, a YouTube link as a video, a list by its shape. Pictures stay
  object URLs in the tab and nothing is uploaded. There's no Nano and no
  unfurl here, and the log says that too.
- **The phone's UI** is the app's, rebuilt in `seaglass.css` at its dp sizes
  (1 dp is a 411th of the screen) in Seafoam's light and dark schemes. The card
  footers wear each made-up app's colour as the app grows it. If the app's
  library, card, piece screen or sidebar changes, change it here too.
- **The screenshots** (`seaglass/img/*.webp`) are drawn by the app's own code
  under Robolectric, the technique of the app repo's `ScreenshotTest`
  (`docs/testing.md#screenshots`), with the same made-up pieces as the demo,
  then converted to 720px-wide WebP. The test hands the screens a 32 dp
  status bar and a 24 dp gesture bar (`statusBars` and `navigationBars`, and
  the same "ignoring visibility", which the hero's back button reads), the way
  `CutoutInsets.kt` hands a cutout, and draws Android 16's status bar (time,
  signal, wifi, pill battery) and the gesture handle over them, so heroes run
  under the bar as on a phone. The page adds only the camera. To retake them,
  render the screens with a library seeded like `SAMPLES` and replace the
  files.
- **"Three ways in"** shows three HTML mocks of other apps (`.mock` in
  `seaglass.css`), not renders: a browser with the share sheet open and
  Seaglass's "Save" in it; the same browser with words selected and the
  selection menu's extra options open, "Save to Seaglass" among them; and a
  recipe page whose photo is being dragged (Android's see-through drag
  shadow) to the edge sidebar, which turns to "Let go to save" on a loop.
  The site, the people and the apps are made up. Each card shows part of a
  phone and fades it out before the card's edge, so no frame is cut. The demo
  phone and the mocks draw the same status bar as the renders.
- **Screenshots never overlap.** Two phones side by side keep a gap: one
  screen showing round the other's rounded corner reads as a screenshot
  spilling out of its frame.
- **"A closer look"** is the shared `.gallery` (see Shared blocks): six
  phones, three across from 640px and all six from 1100px.

- **Versioned links.** The Seaglass pages, Spiralis and the home page (for
  `style.css`) link their stylesheets and script with a `?v=` number, so a
  browser never pairs new HTML with a cached stylesheet: the hosts let CSS be
  cached (GitHub Pages for 10 minutes, the githack preview for a minute and
  then reused while it refetches). Bump the number in every page that links a
  file when you change that file.

## The WatchSky page

`watchsky/watchsky.js` redraws the watch face from the WatchSky repo's
`watchface/src/main/res/raw/watchface.xml` into an SVG with the watch's own
450×450 canvas. Coordinates, colours and timings are copied as they are, so
the two read side by side:

- **The sun** follows the face's solar model (from 1.4): a latitude band and
  the date give the declination, the hour angle and the sun's height, with
  solar noon at 12:00 local, the equation of time and DST, as in the XML.
  `tools/wff_solar_expressions.py` in the WatchSky repo generates the XML's
  side of it; `sunDay()` / `sunAt()` are the same formulas.
- **The sky** is the XML's base gradient plus five layers (nautical, blue
  hour, civil, golden, day), each fading in over its band of solar altitude,
  so evening is the morning in reverse and the seasons move dawn and dusk.
  The civil, golden and day layers swap palette by weather (clear, partly
  cloudy, overcast, stormy). The slider's track is today's sky at the chosen
  latitude, sampled across 24 hours. **Dark ground** squeezes the sky into
  the top 315px (the XML's `scaleY` 0.7) and fades its last 45px to black.
- **The sun or moon** rides the dashed arc with the XML's orbit maths. The
  sun is two discs (ochre under cream, the cream's alpha is the sun's
  height) and its glow grows from half size on the horizon to full at 25°.
  Live moon phase is worked out from the date.
- **The stars** are the XML's 132-star field, clipped above the horizon and
  turning 15° an hour about the pole |latitude| below it.
- **The settings** (weather, moon phase, middle bar, bottom complication,
  latitude, date, border shadow, dark ground, always-on) are real radios, checkboxes and a range,
  drawn with the watch editor's own icons. The latitude slider's track is
  today's length of day at each band; the moment buttons jump to when the
  sun crosses an altitude today, and turn off when it doesn't (no sunrise in
  the polar night).
- The bottom complication shows a made-up calendar (`EVENTS` in the script).
  **Bottom complication: Curved pair** draws the wff5 face's layout (Wear OS
  7 only, from `src/wff5/res/raw/watchface.xml`): two slots on the sun
  arc's circle, mirrored about 6 o'clock, with their default providers,
  battery as a ranged value on the right and steps as short text with an
  icon on the left, laid out with the XML's per-character width estimates.

If the face changes in the WatchSky repo (a new palette, a new setting), make
the same change here: the constants at the top of `watchsky.js` mirror the
XML. The face stops ticking while it's off screen or the tab is hidden.
`watchsky/og.png` is a 1200×630 capture of this page's hero, so retake it
when the hero copy or the face's look changes.

## The Spiralis page

`spiralis/spiralis.js` redraws the face into an SVG with the watch's 450×450
canvas. The geometry is the design prototype's (Spiralis repo,
`reference/claude-design/spiralis/`, the `renderVals()` logic), which the
face's `watchface.xml` follows, so the numbers read 1:1 against both:

- **The spiral** r = 5·φ^(2θ/π) is drawn once and turned 30° an hour. The
  12 hour lines are pieces of the same curve at the rotation it has on each
  hour, with the numerals slid along them. The current line lights up in
  the palette's tertiary colour, or, with Minutes set to Hour line fill,
  fills from its outer end over the hour, as the XML does.
- **The complications** are the ones in the Play Store captures (and in the
  later design iteration, `reference/claude-design/spiralis-face/` in the
  Spiralis repo): the weather as a ranged value with a marker (left ring),
  time and date (right ring), watch battery (top arc, from the Battery API
  where the browser has it) and a two-line weather text (bottom-left
  edge). The weather is sample data (`WX` in the script). The spiral is masked in a
  tight halo around each filled slot. The presets fill the same slots as
  the XML's Flavors.
- **The settings** (preset, colour, minutes, seconds hand, always-on,
  complications in always-on) are real radios and checkboxes, with the
  watch editor's own icons.
- **Colour.** The palette's four roles are registered custom properties
  (`--sp-pri`, `--sp-acc`, `--sp-con`, `--sp-ter`), so a palette change
  eases across the face, the glow and the headline together.
- **Type.** The face's text is Roboto, the watch's system font, with
  contextual alternates and ligatures off: Google Sans Flex would turn
  "77°/99°" into a fraction, which falls apart on a curved path.
- **Palette chips** are drawn like the watch editor's swatch: the primary on
  top, the spiral colour bottom right, the container bottom left.
- During 11:23 the Fibonacci numerals light up, like on the watch.

If the face changes in the Spiralis repo (a new palette, a new preset), make
the same change here: the constants at the top of `spiralis.js` mirror the
XML. The face stops ticking while it's off screen or the tab is hidden.

## The Concentric+ page

`concentric/concentric.js` redraws the face from the Concentric repo's
`watchface.xml` (all three versions are generated by its face generator)
into an SVG with the watch's 450×450 canvas. Like the XML, the geometry is
written in Google's 456 units and scaled by 450/456, so the constants read
1:1 against the face:

- **The rings.** The minute ring (304 px) turns with the minute and second,
  the second ring with the second; both sweep every frame (once a second
  with reduced motion), and their twelve digits turn back to stay upright,
  so the current minute and second sit at the pill. The ticks are the
  watch's own images, tinted in colour b at 50% through an SVG mask.
- **The time.** The hour (centred between the two pills, at 84 px; with the
  left pill off it's Google's larger hour, offset left), the minute in its
  pill, and the two masks: a rounded rect that hides the ring digit under
  the pill, a circle that does it in always-on.
- **Layouts.** Dials (the left pill only), Dials and Arcs (four corner arcs
  plus the left pill) and Half Dial (the clock shifted left, three bulbs).
  The arcs lay out as the XML does: icon, text, then the track, short text
  centred, with the text's width estimated per character as the XML must.
  With the left pill off, the left arcs reach 13.5° from 9 o'clock. The sample data is
  the Play listing's (an event, battery, heart rate, the weather), with
  this device's battery where the browser shares it. The bottom-left arc is
  the weather as a rating: the temperature, today's low and high either side
  of a track, and a dot for now; its icon is the sun or, from 19:00 to 6:00,
  the moon. A rating's track stops short either side of its dot with
  round ends, and the weather's provider colour ramp becomes the
  colorway's ramp, colour c into d (drawn in short pieces: SVG has no
  conic gradient). The Half Dial bulbs (the weather, steps against a goal,
  battery) have a ring twice as thick as the arcs, open at the bottom for
  the icon, and a screen-fixed shade fades the rings out at the screen's
  edge.
- **Settings.** Flavors, the 64 colorways (`COLORWAYS`, in the picker's
  order), layout, ticks, the four always-on styles, complications in
  always-on, the left pill, placeholder bars and hiding the second digits
  are real radios and checkboxes. Placeholder bars start on here (on the
  watch they start off): they put a track either side of the heart rate, a
  short text.
- **Colour.** The colorway's four roles are registered custom properties
  (`--cc-a` … `--cc-d`), so a colorway change eases across the face, the
  glow and the headline.
- **Type.** Google Sans Flex at the axes of the face's static fonts: the
  hour at weight 500 / optical size 32, the minute and ring digits at
  600 / 28, the complications at 600 / 12.
- **Always-on** follows the XML's ambient variants: the rings shrink 3% and
  swap to their always-on ticks, the second digits go, the pill collapses
  onto its left cap and shrinks into a ring (and grows back on wake), and the complications stay whole, arcs included (only a short-text
  bulb's disc goes).

If the face changes in the Concentric repo (new geometry, a colorway, an
option), make the same change here: the constants at the top of
`concentric.js` mirror the XML. The page tells the face's story (closest
replica, Watch Face Format native), not how it's built: see
[Public repo](#public-repo).

## The Termina Discs page

`termina/termina.js` redraws the face from the WF-Termina repo's
`watchface.xml` (generated by its `tools/build_watchface.py`, radii from
`tools/layout.py`) into an SVG with the watch's 450×450 canvas, so the
constants read 1:1 against the generator:

- **The ring** (seconds in Outer ring, the default, and Game time; minutes
  otherwise) has value k
  drawn at −6k° and turns by value × 6°; **the plate** has hour h at −30h°
  and turns 30° once an hour, so the current hour sits under the kite. The
  five the ring's value is in, and the hour under the kite, light up in the
  theme's ink. The sun/moon window rides at the plate's 6, upright (day is
  06:00–18:00, the XML's fallback without weather).
- **Motion** is the XML's: every step is the 0.3 s ratchet
  (`cubic-bezier(0.25, 1.8, 0.4, 1)`), Game time's jump is `CLUNK`, and its
  rattle is the same two nested groups (`SHAKE`, `RECOIL`), as CSS
  transitions. A small step forward animates; scrubbing or a setting change
  jumps.
- **Themes** are the generator's `THEMES` rows (accent, ink, sub, plate,
  ring) plus `HUB_ACCENT`; the tinted bitmaps are drawn as masks over a fill.
- **Text** is Barlow SemiBold placed by the runtime's rules: a PartText
  centres the font's line box (ascent 1.0 em, descent 0.2 em) in its height;
  a TextCircular centres it on its radius, so the baseline sits 0.4 em inside
  clockwise text and 0.4 em outside counter-clockwise text.
- **The complications** show the three arc kinds with made-up data: steps
  as a goal, a fill along the gauge (10); today's weather as a rating, a dot
  on its low-to-high track with the ends labelled (2, `WX` in the script); the
  date as short text (6); and battery in the centre, from the Battery API
  where the browser has it.
- **The surprises** on the Termina theme are not drawn or described: the page
  only hints at them, in the Play listing's words.

If the face changes in WF-Termina (a theme, a radius, an option), make the
same change here: the constants at the top of `termina.js` mirror the
generator. Once the face is public on Play, swap the testers-group buttons
for store buttons (header, hero, the install steps, and the cards on the home
and watch faces pages).

### Newer web platform features in use

Most are progressive: a browser without one just skips the effect. The
exception is `light-dark()`, which the colour tokens depend on; it needs Chrome
or Edge 123, Safari 17.5 or Firefox 120 (all from 2024).

- Cross-document **view transitions** (`@view-transition`): the header stays
  put between pages, and the Brief, WatchSky, Spiralis, Concentric+ and Termina Discs watches and icons morph from
  the home page into their pages.
- **Scroll-driven animations**: the header's bottom border, sections fading
  in (`.reveal`, `.stagger`), heroes fading out (`.hero-exit`), the home
  page's watches drifting, the reading-progress line on text pages, and the
  watch crown turning as you scroll.
- **`linear()` easing** for the spring (`--ease-spring`): a sampled damped
  spring, so buttons, cards and switches bounce slightly with no JavaScript.
- **`scroll-state()` container queries**: the pinned watch tucks in slightly
  once it's stuck on a phone.
- **`light-dark()`** colour tokens with `color-scheme`, **relative colour
  syntax** (`oklch(from …)`) to lift the pastel source tones on the black
  dial, and **`@property`** so those colours can transition.
- **Container query units** (`cqw`) size everything on the watch face from the
  dial's width.
- **`interpolate-size`** + `::details-content` for FAQ answers that open
  smoothly, and `<details name>` so only one is open at a time.

## Play Store URLs

When submitting an app on Google Play, use:

**Wear OS Watch Faces** (WatchSky, Spiralis, Concentric+, Termina Discs and any later face:
one shared policy, so these URLs never change)

- Privacy policy URL: `https://enriquedfa.github.io/dfamaya/watchfaces/privacy.html`
- Support URL: `https://enriquedfa.github.io/dfamaya/watchfaces/support.html`
- Website URL: `https://enriquedfa.github.io/dfamaya/watchsky/` (WatchSky),
  `https://enriquedfa.github.io/dfamaya/spiralis/` (Spiralis),
  `https://enriquedfa.github.io/dfamaya/concentric/` (Concentric+) or
  `https://enriquedfa.github.io/dfamaya/termina/` (Termina Discs). WatchSky's
  listing may still say `watchfaces/`, which now shows all the faces.

**Seaglass**

- Privacy policy URL: `https://enriquedfa.github.io/dfamaya/seaglass/privacy.html`
- Support URL: `https://enriquedfa.github.io/dfamaya/seaglass/support.html`
- Website URL: `https://enriquedfa.github.io/dfamaya/seaglass/`

**Brief**

- Privacy policy URL: `https://enriquedfa.github.io/dfamaya/brief/privacy.html`
- Website URL: `https://enriquedfa.github.io/dfamaya/brief/`

**Capsule**

- Privacy policy URL: `https://enriquedfa.github.io/dfamaya/capsule/privacy.html`

**Contact email:** `developerdfa@gmail.com`

## Google Play links

- Developer page (all apps): <https://play.google.com/store/apps/developer?id=Enrique+Amaya>
- Brief: <https://play.google.com/store/apps/details?id=com.dfamaya.briefcomplication>
- Wear OS Watch Faces: <https://play.google.com/store/apps/details?id=com.dfamaya.watchsky>
- Spiralis: <https://play.google.com/store/apps/details?id=com.dfamaya.spiralis>
- Concentric+: <https://play.google.com/store/apps/details?id=com.dfamaya.concentric>
- Seaglass: <https://play.google.com/store/apps/details?id=com.dfamaya.seaglass>
- Termina Discs: in closed alpha (`com.dfamaya.terminawatch`); testers join
  <https://groups.google.com/g/termina-watch>. Once it's public, add the store
  link here.
- Capsule: not on Google Play yet (`com.dfamaya.capsule`). Once it's out, add
  a store button to the policy's header and the link here.

## Adding another app

1. Create a folder for the app (e.g. `myapp/`).
2. Add `myapp/index.html` and `myapp/privacy.html`, linking `../style.css`.
   Copy the header from `spiralis/index.html`: the `crumbs` block, two or
   three `nav-links`, and the `head-cta` store button. Keep the header to one
   row: check it at 360px wide.
   Build the page from the shared pieces (`.section`, `.section-head`,
   `.btn`, the tokens) so it matches the others. A watch face can reuse the
   playground (`.pg-*`); `spiralis/` is the smallest example.
3. Add an `app-card rise lift` for it in the Apps section of `index.html`
   (a watch face also gets one on `watchfaces/index.html`, and a link in the
   footers that list the faces).
4. List its Play Store link above.

## Public repo

This repo is public, and so is everything GitHub Pages serves from it. The
apps' own repos are private. Keep it to what a visitor should see:

- **No secrets.** No keys, tokens, keystores, passwords, signing details,
  Play Console or Firebase internals, or private email addresses (only the
  public contact address, `developerdfa@gmail.com`).
- **No secret sauce.** Show what an app does, not how it's built. A page may
  mirror an app's look and behaviour (that's what the demos are), but don't
  copy over an app's source, its private docs or design notes, prompts, the
  tooling behind it (generators, build scripts, pipelines), or unreleased
  plans. Name an app's private repo only as a pointer for the maintainer, as
  this README does, never as a link on a page.
- **Assets** come from what ships or is already public: the store listing's
  graphics, the drawables in the APK, screenshots. Not from a private repo's
  `reference/` or research folders, and nothing taken from other companies'
  apps.

