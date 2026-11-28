# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Heavy-music fans who drop by now and then to catch up on the newest music videos without trawling YouTube, label channels and news sites themselves. They come to see what's new, press play on something, and maybe search for a band they've heard about.

## Product Purpose

newheaviness.com is the public home of **New Heaviness**, a curated stream of the best new heavy music videos: heavy metal, heavy rock, hardcore and heavy punk. It shows the **New Heaviness: Latest** YouTube playlist as a player and a song grid. It works when a fan can see what's new in seconds and start watching straight away.

## Positioning

- **Curated, not a firehose:** about 25 reviewed picks a week. Only official music videos make it; lyric videos, live clips, Shorts, re-uploads and AI channels never do.
- **Breadth across scenes:** one place for metal, heavy rock, hardcore and heavy punk (stoner, doom, metalcore, post-hardcore, grind and the rest), drawn from many labels and news feeds instead of one label's catalogue or one magazine's taste.
- **Ranked by real views:** picks are ordered by views per day, not editorial preference or label deals.
- **Always fresh:** Latest holds only the last 3 months. It's updated weekly and synced daily.

## Operating Context

- The owner runs `/run-week` in the pipeline repo (`ryfactored/new-heaviness`), reviews a PR and merges it. GitHub Actions then update the YouTube playlists.
- A daily Action in this repo (`.github/workflows/songs.yml`, `scripts/update_songs.py`) refreshes `songs.json` from the Latest playlist. The page reads that file.
- Each week has one featured video, shown first on the playlist and on the site.

## Capabilities and Constraints

- A static site on GitHub Pages: `index.html` (embedded player, song grid, search by band or song), `privacy.html` (Google requires it for the YouTube app). Domain `newheaviness.com` via Cloudflare.
- Data per song in `songs.json`: YouTube id, artist, song, date added, views per day (`vpd`), plus the playlist id and last-updated date.
- Everything is automatic. The owner keeps no hand-maintained lists, and no feature may depend on one.
- Scope is heavy music only. Pop-punk, pop and other genres are out, and no other genres are planned.

## Brand Commitments

- Name **New Heaviness**, YouTube handle @newheaviness. Tagline: "The best new heavy music videos".
- Channel icon (chrome N locked with an outlined steel H inside a thin steel ring) and banner, with sources in the pipeline repo's `brand/`. Site copies: `icon.png`, `header.png`, `og.png`.
- Brand type: Michroma (wordmark, monogram) and Archivo 500 (tagline). Colours: background `#0D0F14` with a chrome gradient (`#FFFFFF` → `#C9D1DA` → `#4B5563` → `#E8EDF2` → `#8A96A3`). These are recorded brand assets, not a full site design system.

## Evidence on Hand

- The live Latest playlist and `songs.json`, with real view-per-day figures.
- There are no testimonials, subscriber counts, press or partnerships. Never invent them.

## Product Principles

1. The music leads. Videos and bands are the content, and the page gets out of their way.
2. Fresh and trustworthy. Say when it was last updated, and never pad the list.
3. Heavy only, across every heavy scene.
4. Zero upkeep. Anything shown must come from the automated pipeline.

## Accessibility & Inclusion

No product-specific requirement has been set. The page already uses `lang="en"` and ARIA labels, states and a live region; keep them.
