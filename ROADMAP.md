# Roadmap

Time estimates assume one developer working evenings.

**Current phase: 0 (not started)**

## Phase 0: Test the feel (1 weekend)

Goal: decide whether flipping through public-domain channels feels like TV before writing code.

- [ ] Run ErsatzTV in Docker
- [ ] Download ~50 hours by hand from archive.org (`feature_films`, `classic_cartoons`, `prelinger`)
- [ ] Build 5 channels in ErsatzTV from a local folder
- [ ] Watch on a Samsung TV through Jellyfin Live TV (HDHomeRun tuner)
- [ ] Write down what felt good and what felt dead

## Phase 1: Catalogue and archive.org adapter (2–3 weeks)

- [ ] Repo skeleton, Docker Compose with `televerse` + `ersatztv`
- [ ] SQLite schema: items, files, licences, genres, artwork, provenance
- [ ] archive.org adapter: search collections, pull metadata, durations, file lists
- [ ] Metadata cleanup and a quality score (bad titles, wrong durations, poor rips)
- [ ] Full-text search (FTS5) and a CLI to query it

Done when: one command fills a searchable catalogue of 1,000+ items with licence fields.

## Phase 2: Automatic channels and guide (2–3 weeks)

- [ ] Channel templates in YAML (Cartoon Classics, Noir Nights, B-Movie Drive-In, Space, Silent Cinema)
- [ ] Deterministic scheduler aligned to :00 and :30, with shorts as filler
- [ ] Time-of-day blocks (Saturday-morning cartoons, late night)
- [ ] Export to ErsatzTV Remote Stream YAML
- [ ] First-boot flow: templates → schedule 48 h → channels appear

Done when: a fresh install shows a full guide with no manual setup.

## Phase 3: Cache manager and proxy (2 weeks)

- [ ] Proxy: serve the cached file, otherwise stream from the source
- [ ] Prefetch window (default 2 h for all channels, deeper for recently watched ones)
- [ ] Remux when possible, transcode only when needed (H.264/AAC, 720p, loudness normalised)
- [ ] LRU eviction with a disk budget; prefer reruns of cached content
- [ ] "Technical difficulties" slate when nothing is available

Done when: programs are ready before air time and the disk stays under budget.

## Phase 3.5: Listings for mainstream titles (2–3 weeks)

- [ ] TMDB adapter: catalogue, new premieres, trailers, watch providers by region
- [ ] IMDb datasets import (ratings + vote counts), refreshed weekly
- [ ] Wikidata awards and festival import
- [ ] Discovery score (quality × obscurity × variety)
- [ ] Optional Watchmode adapter for deep links (cached, refreshed daily)
- [ ] Preview card renderer: poster, rating, "Streaming on X", QR code
- [ ] Scheduler: preview slots between programs, plus a "Premieres" channel
- [ ] Region setting and API-key setup (listings off when no key)

Done when: flipping channels shows previews of real new shows with where to watch them in your country.

## Phase 4: Polish (1–2 months)

- [ ] Web guide and player with channel up/down and fast tuning
- [ ] Trailer playback via YouTube embed with "Open in Netflix" button
- [ ] Bumpers, idents, "Up next" cards, logo bug
- [ ] More sources: NASA, Blender Studio, Library of Congress, Wikimedia Commons, PeerTube, Musopen
- [ ] Tizen (Samsung) web app
- [ ] Settings page: disk budget, trust tier, channels on and off

## Later / maybe

- Tunarr or ErsatzTV Next playout adapter
- Own HLS playout (pre-packaged segments, near-zero CPU per channel)
- Import from an existing Jellyfin library
