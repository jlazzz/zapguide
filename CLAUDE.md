# Televerse

Self-hosted "cable TV". Users turn it on, flip channels, and discover things to watch without choosing. Channels mix free content we can play (public domain, Creative Commons) with mainstream titles we only list (top-rated and newly premiering shows and films), which play a trailer and say where to stream them.

See [ARCHITECTURE.md](ARCHITECTURE.md) for the design, [ROADMAP.md](ROADMAP.md) for phases and status, and [CHANNELS.md](CHANNELS.md) for the default lineup.

## How to respond

- Always be concise. Lead with the answer or action, skip preamble and recaps.
- Use short lists and tables over paragraphs.

## Git

- Never add Claude or AI attribution to commits or PRs: no `Co-Authored-By: Claude`, no "Generated with Claude Code" lines.

## Core decisions (don't re-litigate without a reason)

- **Two kinds of catalogue item:**
  - **Playable:** public domain or openly licensed. We download, cache and broadcast it.
  - **Listing:** any other title. Metadata, trailer and where-to-watch only. Never download it.
- **We do not build a streaming server.** ErsatzTV does playout, XMLTV, M3U and HDHomeRun emulation. We build discovery, catalogue, channel generation, scheduling and just-in-time caching.
- **Playout is behind an adapter.** ErsatzTV is the only target for now. Tunarr or ErsatzTV Next can be added later.
- **The guide never waits for downloads.** Playable items are exported as ErsatzTV Remote Stream YAML pointing at our cache proxy.
- **No Jellyfin or *arr stack required.** `docker compose up` must produce working channels. Jellyfin and Plex are optional TV clients.
- **Code only, never content.** The repo and images never contain media.

## Rules for content and data sources

- Playable items store: source URL, licence, who claimed the licence, jurisdiction, trust tier.
- Never trim, splice or overlay CC-ND works. Format conversion is fine.
- CC-BY items show attribution in the guide description.
- **Never download from YouTube or streaming services.** Trailers play only as official embeds (YouTube IFrame player) in our own clients.
- **No scraping sites whose terms forbid it** (e.g. Rotten Tomatoes).
- **Listing data sources:** TMDB (catalogue, trailers, where-to-watch), IMDb datasets (ratings + vote counts for hidden-gem scoring), Wikidata (awards, festivals). Watchmode is optional, only for deep links. OMDb is not used.
- **Product priority: surface great things people haven't heard of.** Rank by quality *and* obscurity, not popularity alone.
- Show required attribution (TMDB logo, JustWatch for provider data).
- API keys belong to each install (user's own free key), never committed or shared.
- Be a polite client: respect rate limits, generic User-Agent, back off on errors.

## Conventions

- Keep it simple: smallest working change, no speculative config.
- Channel templates live in YAML and ship with the project.
- The scheduler is deterministic: same seed and catalogue give the same guide.
- Never commit media, cache folders, `.env` or API keys.

<!-- claude-reflect: learned rules (saved from the band; edit freely) -->
## Learned rules
- Use the GitHub noreply address (38265364+jlazzz@users.noreply.github.com) as the git commit author email for commits in this repository.
<!-- end claude-reflect -->
