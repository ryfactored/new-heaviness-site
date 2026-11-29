---
name: New Heaviness
description: Curated new heavy music videos
colors:
  soot: "#1b1615"
  soot-raised: "#221c1a"
  soot-pressed: "#2c2522"
  soot-line: "#3a312c"
  glow-warm: "#2a201b"
  glow-low: "#201917"
  ash: "#d3cec7"
  ash-dim: "#a39b92"
  glaze: "#dedad3"
  glaze-lo: "#cbc7c0"
  ink: "#1f1a17"
  ink-dim: "#4b433c"
  ember: "#e8692a"
  on-ember: "#1b1615"
  frame-grey: "#5e5956"
  thumb-ground: "#2a2320"
typography:
  display:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "44px"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "40px"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  display-tablet:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "38px"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  display-single:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "34px"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  page-title-phone:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "32px"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.035em"
  display-phone:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "28px"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  headline-phone:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "22px"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  section:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  song:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.3
  small:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.35
  card-artist:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "15px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.005em"
  body:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.45
    fontFeature: "tnum"
  secondary:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.3
  label:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    letterSpacing: "0.16em"
  tag:
    fontFamily: "Schibsted Grotesk, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "11px"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "0.14em"
rounded:
  hair: "1px"
  frame: "2px"
  focus: "3px"
  control: "4px"
  scrollbar: "8px"
  pill: "18px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "22px"
  xl: "40px"
  week: "56px"
  gutter-phone: "16px"
  column: "290px"
components:
  button-follow:
    backgroundColor: "{colors.glaze}"
    textColor: "{colors.ink}"
    typography: "{typography.card-artist}"
    rounded: "{rounded.control}"
    padding: "13px 14px"
  button-more:
    backgroundColor: "{colors.soot-raised}"
    textColor: "{colors.ash}"
    rounded: "{rounded.control}"
    padding: "12px 18px"
    height: "44px"
  button-more-hover:
    backgroundColor: "{colors.soot-pressed}"
  sort-group:
    backgroundColor: "{colors.soot-raised}"
    rounded: "{rounded.control}"
    padding: "3px"
  sort-option:
    textColor: "{colors.ash-dim}"
    rounded: "{rounded.frame}"
    height: "38px"
  sort-option-active:
    backgroundColor: "{colors.soot-pressed}"
    textColor: "{colors.ash}"
  input-search:
    backgroundColor: "{colors.soot-raised}"
    textColor: "{colors.ash}"
    rounded: "{rounded.control}"
    padding: "0 4px 0 10px"
    height: "44px"
  player-frame:
    backgroundColor: "{colors.glaze-lo}"
    rounded: "{rounded.frame}"
    padding: "2px"
  thumb-frame:
    backgroundColor: "{colors.frame-grey}"
    rounded: "{rounded.frame}"
    padding: "2px"
  tag-now-playing:
    backgroundColor: "{colors.ember}"
    textColor: "{colors.on-ember}"
    typography: "{typography.tag}"
    rounded: "{rounded.frame}"
    padding: "4px 7px 3px"
  button-share:
    textColor: "{colors.ash-dim}"
    rounded: "{rounded.pill}"
    padding: "9px"
  now-bar:
    backgroundColor: "{colors.soot-raised}"
    textColor: "{colors.ash}"
---

# Design System: New Heaviness

## Overview

**Creative North Star: "The Raku Vessel"**

The page is a fired pot, not a streaming app. A warm soot-black clay ground carries everything; a silver-white glaze appears on exactly two objects, the player frame and the Follow button; ember orange is reserved for the one hot thing, the video that is playing. Everything else stays quiet so the YouTube thumbnails supply the colour. The chrome NEW HEAVINESS wordmark, with its tagline "Curated new heavy music videos" drawn beneath it, sits top-left as the only metallic flourish, blended into the soot rather than boxed.

Density is moderate and editorial: a main column of bare thumbnails on the left, a narrow side column on the right that holds what is playing, the follow action, order and search, and, further down, each week's date. Weeks read as a log, newest first; older weeks cool slightly. Type is one family, Schibsted Grotesk, worked hard at the extremes: heavy, tight, uppercase dates and band names against small, tracked labels.

The world rejects the category's equal-card gallery with chrome everywhere: no tiles behind names, no glossy panels, no crackle texture, no metal-cliché ornament.

**Key Characteristics:**
- Warm soot ground with two faint radial glows, never flat black.
- Silver glaze on two objects only: player frame and Follow button.
- Ember marks only the live state: now-playing rim, tag, dot, the phone now-playing bar's dot and label, and the "new since your last visit" note.
- Bare thumbnails in thin dim-grey frames; names sit directly on the ground.
- One typeface, Schibsted Grotesk 400 to 800, with tabular numerals.
- Small radii (1 to 4px); soft, low shadows only under glazed objects.

## Colors

A warm, low-chroma soot ramp, a pale ash text pair, a silver glaze pair, and a single ember accent.

### Primary
- **Ember** (ember): the hot thing. The 2px inset rim and "Now playing" tag on the current card, the dot and label of the Now playing entry and of the phone now-playing bar, the "New since your last visit" note, and the search caret. Nothing else.
- **On Ember** (on-ember): text on the ember tag; the soot itself.

### Secondary
- **Silver Glaze** (glaze): the Follow on YouTube button surface.
- **Low Glaze** (glaze-lo): the player's 2px frame, slightly dimmer than the button so the video stays the brightest thing.
- **Glaze Ink** (ink) and **Glaze Ink Dim** (ink-dim): text on glaze; the handle line under "Follow on YouTube" uses the dim ink.

### Neutral
- **Soot** (soot): page ground, html background, scrollbar track, theme colour.
- **Raised Soot** (soot-raised): control wells (sort group, search field, Show all button) and the phone now-playing bar.
- **Pressed Soot** (soot-pressed): active sort option, hovered controls (including the round hover behind the Share and dismiss icons), skeleton bars.
- **Soot Line** (soot-line): every 1px rule and control border; scrollbar thumb; resting link underline in the side column.
- **Warm Glow** (glow-warm) and **Low Glow** (glow-low): the two radial gradients on the body (1200x600 at 12% -10%, 900x700 at 100% 40%).
- **Ash** (ash): primary text, band names, week dates, focus outline, selection background.
- **Dim Ash** (ash-dim): song titles, labels, counts, placeholders, icons, cold-week dates.
- **Frame Grey** (frame-grey): thumbnail frames; authored as `color-mix(in srgb, glaze-lo 38%, soot)`.
- **Thumb Ground** (thumb-ground): behind a loading thumbnail image.

### Named Rules
**The One Hot Thing Rule.** Ember means "live now" or "new to you". It never decorates a heading, a button, or a hover state. If two cards wear ember at once, something is wrong.

**The Two Glazes Rule.** Silver glaze appears on the player frame and the Follow button only. A new surface does not earn glaze by being important; it stays on soot.

## Typography

**Display Font:** Schibsted Grotesk (with system-ui, -apple-system, Segoe UI, sans-serif)
**Body Font:** Schibsted Grotesk, same stack
**Label Font:** Schibsted Grotesk, same stack

**Character:** A Norwegian news grotesk with real weight at 800; set tight and uppercase it gives the dates a stamped, heavy presence, and at 400 it stays plain enough for long band and song names. Self-hosted variable font (400 to 800), preloaded so the first paint is already in it.

### Hierarchy
- **Display** (800, 44px, 0.95, -0.035em, uppercase): the week date in the side column ("NOV 23"). 38px under 1100px, 28px on phones; 34px when the section is a single undated list.
- **Headline** (800, 40px, 1.02, -0.03em): the band now playing, balanced, clamped to three lines. 28px under 1100px, 22px on phones. A name whose longest word or line count does not fit steps down 2px at a time (to 18px at least) instead of breaking a word.
- **Title** (700, 26px, 1.1, -0.02em): band name on the week's featured 2x2 card; its song is 18px.
- **Card Artist** (700, 15px, 1.2): band name under each thumbnail; also the Follow button's weight.
- **Body** (400, 16px, 1.45, tabular numerals): base text and notices, max 60ch.
- **Secondary** (400, 14px, 1.3): song titles under thumbnails, in dim ash.
- **Song** (400, 18px, 1.3): the song under the now-playing band and under the featured card.
- **Small** (13px): footer, search status, the Follow handle, and the song line in the phone bar.
- **Section** (700, 20px, 1.25): section headings on the privacy page, whose title uses Display (32px on phones).
- **Label** (600, 12px, 0.16em, uppercase): names of side-column controls and states ("Up first", "Now playing", "Order", "Search") and the week's video count at 13px.
- **Tag** (800, 11px, 0.14em, uppercase): the ember "Now playing" tag on a thumbnail.

### Named Rules
**The Band First Rule.** The band name is always the heavier line (700 to 800, ash); the song is always lighter and dimmer beneath it.

**The Label Names a Thing Rule.** Tracked uppercase labels name a control, a state, or a count. They never sit above a headline as decoration.

## Layout

A 1360px max-width wrap with 40px side padding (16px on phones). Two columns share one rhythm throughout: a flexible main column and a fixed side column (290px, 240px under 1100px) separated by a 40px gap (28px under 1100px). The player and its side column form the stage; below, each week repeats the same split, with thumbnails left and a sticky date head right (sticky at 24px from the top, topped by a 1px soot line).

The player's height is capped at the window height minus 300px (min 300px) so the newest week starts inside the first screen. Thumbnail grids are five columns (four under 1100px); the newest week runs four (three under 1100px) with its featured video spanning 2x2. Grid gap is 22px vertical, 12px horizontal. Weeks are 56px apart; side-column entries are divided by 1px rules with 16px/18px padding.

On phones (720px and below) the stage stacks: player full width, then the side column, with Order and Search sharing one row. Week heads become a static inline row (date, count, new note) above a single-column list of compact rows, a 140px thumbnail beside the names.

## Elevation & Depth

Mostly flat, with depth carried by tone: the soot ramp steps from ground to raised well to pressed state, and two faint warm glows give the ground its fired-clay warmth. Shadows are soft, dark, and low, and appear only under glazed objects and the ember tag, as if those objects sit slightly proud of the clay.

### Shadow Vocabulary
- **Player lift** (`box-shadow: 0 10px 24px -14px rgba(0,0,0,.6)`): under the glazed player frame.
- **Follow rest** (`box-shadow: 0 6px 14px -6px rgba(0,0,0,.7)`) and **Follow hover** (`0 10px 20px -8px rgba(0,0,0,.8)`, no rise).
- **Pressed option** (`box-shadow: 0 1px 3px rgba(0,0,0,.4)`): the active sort option.
- **Tag** (`box-shadow: 0 2px 6px rgba(0,0,0,.45)`): the ember Now playing tag.
- **Screen edge** (`box-shadow: inset 0 0 0 1px rgba(31,26,23,.6)`): inside the player frame.

### Named Rules
**The Proud Glaze Rule.** Only glazed or ember objects cast a shadow. Soot surfaces separate by tone and 1px soot lines, never by shadow.

## Shapes

Corners are barely softened: 1px on images inside frames, 2px on the player, thumbnail frames, tags and skeletons, 3px on the focus outline, 4px on controls. Frames are padding, not borders: the player is a 2px glaze rim, a thumbnail a 2px dim-grey rim. Rules are 1px soot lines. The only round forms are the ember dots beside "Now playing" (7px in the column, 8px in the phone bar) and the circular hover behind icon-only buttons (Share, dismiss).

## Components

### Buttons
- **Follow (primary):** the glazed object in the column. Glaze surface, ink text at 700/15px with a 500/13px dim-ink handle line below, a 28x20 outlined YouTube-play SVG at the right, 4px radius, 13px 14px padding. Hover brightens the glaze slightly and deepens the shadow; it does not move.
- **Show all (secondary):** raised soot well, 1px soot-line border, ash text 600/15px, 12px 18px, 44px min height. Hover: border to dim ash, surface to pressed soot. Full width on phones.
- **Share (icon only):** the three-joined-dots share symbol, 18px, dim ash, at the right end of the Now playing label line, with a 9px padded round hit area that fills pressed soot on hover (pointer devices only). On touch it opens the device share sheet; elsewhere it copies the video link and shows "Link copied" in 600/13px ash beside the icon for 2s. Its accessible name is "Share" and the copy note is announced politely.
- **Playlist link (tertiary):** "All N on YouTube", 600/15px ash with a soot-line underline that turns ash on hover, and a 14px outbound arrow that brightens from dim ash to ash on hover (no movement).

### Segmented Control (Order)
- **Style:** a raised soot well with 1px soot-line border, 4px radius, 3px inner padding and gap; two equal options, 600/15px, 38px tall (40px on phones).
- **State:** resting options are dim ash; the pressed option is ash on pressed soot with the pressed-option shadow.

### Inputs / Fields
- **Search:** raised soot well, 1px soot-line border, 4px radius, a 16px magnifier SVG in dim ash, 15px ash text, 44px tall, ember caret. A 36px clear button appears when there is text.
- **Focus:** border to dim ash plus a 2px ash outline offset 2px.
- **Status:** 13px dim-ash live text beneath the field (match count, or the no-match note with a link to the year playlists).

### Cards (Video)
- **Corner Style:** 2px frame, 1px image.
- **Background:** none. The 16:9 thumbnail sits in a 2px frame-grey rim; band and song sit on the soot below (beside, on phones).
- **Shadow Strategy:** none at rest (see Elevation).
- **Hover / Focus:** hover underlines the band name; keyboard focus draws the 2px ash outline around the thumbnail frame.
- **Now playing:** a 2px ember inset rim on the frame, the ember tag at the top-left, and full saturation even in a cold week.
- **Cooling:** thumbnails in weeks other than the newest drop to 78% saturation; their dates turn dim ash.

### Navigation
There is no navigation bar. The masthead is the chrome wordmark image (tagline "Curated new heavy music videos" drawn in, between two thin rules), up to 560px wide, set with `mix-blend-mode: lighten` and a negative left margin so its own dark box dissolves into the soot. The footer is a 1px-ruled row of 13px dim-ash text with ash links.

### Now Playing Entry (signature)
The head of the side column: a label line with a 7px dot (ember when playing, dim ash "Up first" before anything plays) and the Share icon at its right end, then the band in the 800 headline and the song in 18px dim ash beneath.

### Follow Prompt
A quiet line under the player that appears only after a video has played to the end: 15px dim-ash "Enjoying these?" and an ash 700 link "Follow New Heaviness on YouTube" ("Follow on YouTube" on phones), with a 32px round dismiss icon at the right. It sits in the gap below the player (positioned, taking no space), so the list never moves when it appears, and it only fades in (none with reduced motion). Desktop and tablet only: on phones the Follow button is directly below the player anyway. Dismissing it or following hides it for good on that browser. No glaze: the glazed Follow button stays the only one.

### Phone Now-Playing Bar
On phones only, once something has played and the player is scrolled out of view: a fixed bar at the bottom, raised soot with a 1px soot-line top rule and safe-area padding. An 8px ember dot, the ember "Now playing" label, the band (700/15px ash) and song (13px dim ash), each one line with ellipsis, and an up-chevron. Tapping it scrolls back to the player. Tapping a video on a phone keeps the scroll position; the bar is how you get back. The page reserves 84px at the bottom so the bar never covers the footer.

### Video Links
The address follows what's playing (`#v=<YouTube video id>`), so it can be copied and shared; opening such a link queues that video first and shows it as "Up first". An unknown id falls back to the newest video.

### Week Head (signature)
The date in the 800 uppercase display size, sticky in the side column under a 1px rule, followed by the count label and, when relevant, the ember "New since your last visit" note.

## Do's and Don'ts

### Do:
- **Do** keep the ground soot with its two warm radial glows; set new surfaces on soot-raised or soot-pressed, divided by 1px soot lines.
- **Do** reserve ember for what is playing and what is new to this visitor.
- **Do** frame imagery with padding rims (2px frame-grey for thumbnails, 2px glaze-lo for the player) rather than borders or tiles.
- **Do** set band names heavier and brighter than song titles, in Schibsted Grotesk only.
- **Do** keep the two-column rhythm (flexible main, 290px side column, 40px gap) for any new section.
- **Do** keep controls at 44px touch height and the 2px ash focus outline.

### Don't:
- **Don't** put glaze on anything beyond the player frame and the Follow button.
- **Don't** use ember on headings, hovers, or decorative accents.
- **Don't** put tiles, cards, or panels behind thumbnail names; the names sit on the ground.
- **Don't** add crackle or other surface texture, metal-cliché ornament, or chrome effects beyond the wordmark.
- **Don't** cast shadows from soot surfaces.
- **Don't** set a tracked uppercase label above a headline as an eyebrow.
- **Don't** make things move on hover or shift the layout when something appears: no lifts, nudges or bounces; hover changes colour or shadow only, and late-arriving elements take reserved or empty space.
- **Don't** add new labelled rows to the side column; small actions go on an existing line as an icon (as Share does) or outside the column.
- **Don't** make claims in copy ("the best", "every week", view counts); describe what the site is.
