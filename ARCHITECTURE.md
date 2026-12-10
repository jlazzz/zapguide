# Architecture

## Overview

```
Free sources ──┐
               ├─► Catalogue ─► Channel generator ─► Scheduler / EPG
Listing APIs ──┘                                          │
                                       ┌──────────────────┴──────────────┐
                                       ▼                                 ▼
                         Playable: Cache manager ─► Cache proxy    Listing: Preview card
                                       │                                 │
                                       ▼                                 ▼
                                  ErsatzTV (playout)            Our web / Tizen client
                                       │                         (trailer embed + link)
                                       ▼
                         Jellyfin, Plex, IPTV players
```

## Two kinds of item

| | Playable | Listing |
|---|---|---|
| What | Public domain, Creative Commons | Any other title (new, top-rated, mainstream) |
| Sources | archive.org, NASA, Blender Studio, LoC, PeerTube | TMDB, IMDb datasets, Wikidata; Watchmode optional |
| Downloaded | Yes, just in time | **Never** |
| On air | The program itself | Trailer + "Watch on Netflix" card with link and QR code |
| Guide slot | Real runtime | Short "Preview" slot (trailer length, ~2–5 min) |

**Why short slots for listings:** an hour-long slot that only loops a trailer would feel dead. Listings air like cable promos between programs, plus one dedicated "Premieres" channel that runs them back to back.

## Listing data sources

| Source | Used for | Cost / terms |
|---|---|---|
| **TMDB** | Backbone: titles, artwork, genres, country, language, trailers, where-to-watch per region (JustWatch data), new premieres | Free key per install, non-commercial, logo attribution |
| **IMDb datasets** | Ratings with vote counts. Vote count is the obscurity signal. | Free TSV dumps, personal non-commercial use. Each install downloads its own copy. |
| **Wikidata** | Festival awards and selections (Cannes, Sundance, Berlin, TIFF), Oscars, critics' lists | Free, CC0, no key |
| **Watchmode** (optional) | Deep links that open the title in the streaming app | Free tier ~1,000 calls/month. Without it, links go to TMDB's watch page. |

Not used: OMDb (paid key, adds only Rotten Tomatoes scores), Rotten Tomatoes (no API, scraping forbidden).

## Discovery score

The goal is great things people haven't heard of. Each listing gets a score from:

- **Quality:** IMDb rating (with enough votes to be reliable), awards and festival selections
- **Obscurity:** fewer votes and lower TMDB popularity score higher
- **Variety:** the scheduler penalises repeating the same country, decade or genre back to back

Example "hidden gem" filter: IMDb ≥ 7.5, 1,000–30,000 votes, or any festival award winner.

## Components

| Component | Job |
|---|---|
| **Free-source adapters** | One per source (archive.org first). Metadata, files, licence. |
| **Listing adapters** | TMDB (catalogue, premieres, trailers, watch providers by region), IMDb datasets (ratings and vote counts), Wikidata (awards, festival selections). Watchmode optional for deep links. Metadata only. |
| **Catalogue** | SQLite + FTS5. Items with `kind: playable | listing`, genres, artwork, ratings, licence, provenance, providers per region. |
| **Channel generator** | YAML templates → channels by querying the catalogue. A template can mix playable programs and listing previews. |
| **Scheduler** | Deterministic, seeded. 48 h guide aligned to :00 and :30. Fills gaps with shorts and listing previews. Prefers cached items. |
| **Playout adapter** | Writes ErsatzTV Remote Stream YAML for playable items and preview slots. |
| **Cache manager** | Prefetches playable items for the next N hours, remuxes or transcodes, evicts under a disk budget. |
| **Cache proxy** | `GET /item/{id}`: cached file, else stream from source, else slate. For a listing item: the preview card video. |
| **Preview card renderer** | Builds a short video per listing: poster, title, rating, "Streaming on X in your country", QR code to the deep link. Made with ffmpeg from images we render. No third-party video. |

## Key flow: a playable program that isn't downloaded yet

1. The scheduler puts item 123 on Channel 4 at 21:00.
2. The playout adapter writes a Remote Stream entry: `url: http://televerse:8080/item/123` plus duration.
3. ErsatzTV shows it in the guide right away.
4. Around 19:00 the cache manager downloads and prepares the file.
5. At 21:00 the proxy serves the local file. Fallbacks: stream from source, then slate.

## Key flow: a listing preview

1. The scheduler puts a 3-minute "Preview: Show X" slot on Channel 4 at 21:57.
2. **In our own client** (web, Tizen): we play the official trailer through the YouTube IFrame embed, with an overlay "Streaming on Netflix" and an "Open" button that follows the deep link.
3. **In ErsatzTV clients** (Jellyfin, Plex, IPTV): we can't embed YouTube there, so the slot plays the preview card video with the QR code.

## Region

Set once at install (default: detected from the server's locale, editable in settings). Used for watch-provider lookups.

## Keys and attribution

- TMDB and Watchmode need a free API key per install. Without keys, listings are off and free channels still work.
- Show the TMDB logo and JustWatch credit (TMDB provider data comes from JustWatch).

## Deployment

`docker compose up` starts:

- `televerse`: Python app (adapters, catalogue, scheduler, cache, proxy, preview renderer, web UI)
- `ersatztv`: playout

Volumes: `data/` (SQLite, config), `cache/` (media, disk budget).

## Clients

1. **Now:** Jellyfin or Plex Live TV, IPTV players, VLC. Listings show as preview cards.
2. **Phase 4:** our own web guide and player. Listings show real trailers and clickable links.
3. **Phase 4:** Tizen (Samsung) app from the same web code. Deep-linking into other TV apps is limited; QR code is the fallback.

## Sizing

- 720p H.264 at ~2 Mbps ≈ 0.9 GB per hour
- 25 channels × 6 h buffer ≈ 135 GB
- Preview cards are tiny (static images, a few MB each)
- An Intel N100 with QSV handles a household

## Open questions

- ErsatzTV Legacy now gets security updates only. Watch ErsatzTV Next; keep the adapter thin.
- Deep links: Watchmode free tier limits (~1,000 calls/month). Cache results; refresh daily.
- Can Tizen launch Netflix, Disney+ etc. directly with a title? Test per app.
