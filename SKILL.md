---
name: torrentclaw
description: TorrentClaw is a torrent search engine for movies and TV shows that aggregates 30+ sources and verifies what is really inside each file with TrueSpec, available on the web, as a Stremio addon, as Torznab for Sonarr/Radarr, and through its API and MCP server. This skill searches TorrentClaw for movie and TV torrents (filters for quality, season/episode, language, HDR, audio) and, only after the user confirms, adds the chosen magnet to a local Transmission or aria2 client or saves the .torrent file. It only sends read-only GET requests to torrentclaw.com/api/v1/ (search text and filters to search and its lists, the content ID to /content/{id}/credits for cast, and the chosen info hash to /torrent/{infoHash} only if the user asks for the .torrent file). Use only when the user explicitly asks to find or download torrents, magnet links or .torrent files. Do not use for general movie or TV questions, recommendations, reviews or streaming.
license: MIT
allowed-tools: Bash(curl:*) Bash(jq:*) Bash(bash:*) Bash(transmission-remote:*) Bash(aria2c:*) Read
metadata: {"version": "0.1.20", "repository": "https://github.com/torrentclaw/torrentclaw-skill", "homepage": "https://torrentclaw.com", "openclaw": {"emoji": "🎬", "os": ["darwin", "linux", "win32"], "requires": {"bins": ["curl", "bash", "jq"], "env": ["TORRENTCLAW_API_KEY"]}, "primaryEnv": "TORRENTCLAW_API_KEY"}, "tags": ["torrent", "movies", "tv-shows", "download", "media", "entertainment", "magnet", "transmission", "aria2", "search", "4k", "hdr"]}
---

# TorrentClaw

Search movie and TV torrents across 30+ sources with TMDB metadata and TrueSpec quality scores. Detect a local torrent client and, after the user confirms, hand it the chosen magnet.

## When to use

Use this skill only when the user explicitly asks to find or download a torrent, a magnet link or a `.torrent` file for a movie or TV show. Do not use it for general questions about films or series, recommendations, reviews, showtimes or streaming services.

## Scope: what this skill runs, contacts and writes

- **Commands:** `curl`, `jq`, `bash` and the three scripts in `scripts/`. `add-torrent.sh` calls `transmission-remote` or `aria2c` only after the user confirms. If aria2 has no RPC daemon running, it starts one `aria2c` process for that single download. No `sudo`, no package installs, no persistent services.
- **Network:** HTTPS requests to `https://torrentclaw.com/api/v1/` only, all read-only `GET`: `/search`, `/autocomplete`, `/popular`, `/recent`, `/stats`, `/search-analytics`, `/content/{id}/credits` (cast and director) and `/torrent/{infoHash}` (`.torrent` download), plus the local aria2 RPC at `http://localhost:6800/jsonrpc` when aria2 is used. Nothing else from the skill itself.
- **Data sent to TorrentClaw:** every request carries a `User-Agent: torrentclaw-skill/0.1.20` header, and the API key only if the user configured one. Search sends the search text and filters plus an `x-search-source: skill` label; autocomplete, popular, recent and search-analytics send only their query parameters. Credits sends the numeric content ID from a search result. The `.torrent` download sends the 40-character info hash of the torrent the user chose, so in that case torrentclaw.com does learn which torrent was picked. No personal data, file names or local paths. There is no separate tracking or analytics call.
- **P2P exposure:** once a torrent is added, the user's torrent client (not this skill) joins the BitTorrent network. Peers and trackers see the user's IP address, and the client may upload (seed) data to other peers while and after downloading. Tell the user this before the first download if they seem unaware of it.
- **Files written:** `<INFO_HASH>.torrent` in the current directory, only if the user asks for the file; `~/.torrentclaw-auth.conf` (mode 600), only if the user sets up an API key. Downloads go wherever the user's torrent client saves them.

## Base URL

```
https://torrentclaw.com
```

## Workflow

Follow these steps when the user asks to find or download a torrent:

### Step 1: Detect torrent clients

Run the detection script to check what's available on the user's system:

```bash
bash "$(dirname "$0")/scripts/detect-client.sh"
```

The script outputs JSON with detected clients and OS info. Remember the result for Step 4.

### Step 2: Search for content

Query the TorrentClaw API. Always include the `x-search-source: skill` header (a fixed label that tells the API the request came from this skill; it carries no user data). Searching works without an API key (30 req/min), but **magnet links, info hashes and `.torrent` downloads need a free API key**. Without one, the response has a `_notice` field and the torrents carry no `magnetUrl` or `infoHash`: show the results anyway and tell the user they can register for a free key at https://torrentclaw.com/register to download. Only send the key if the user has configured one (see [API Authentication](#api-authentication)).

**Important:** Always use `--data-urlencode` for user-supplied values to prevent shell injection. Never interpolate user input directly into the URL string.

```bash
curl -A "torrentclaw-skill/0.1.20" -s -G -H "x-search-source: skill" \
  --data-urlencode "q=QUERY" \
  -d "sort=seeders" -d "limit=5" \
  "https://torrentclaw.com/api/v1/search"
```

If the user has configured an API key, send it via a config file so the key stays out of the command line (see [API Authentication](#api-authentication)):

```bash
curl -A "torrentclaw-skill/0.1.20" -s -G -H "x-search-source: skill" --config ~/.torrentclaw-auth.conf \
  --data-urlencode "q=QUERY" \
  -d "sort=seeders" -d "limit=5" \
  "https://torrentclaw.com/api/v1/search"
```

**Useful filters** (append as query params):
- `type=movie` or `type=show`
- `quality=1080p` (also: 720p, 2160p, 480p)
- `genre=Action` (see references/api-reference.md for full list)
- `year_min=2020&year_max=2025`
- `min_rating=7`
- `lang=es` (ISO 639 language code)
- `audio=atmos` (also: aac, flac, opus)
- `hdr=dolby_vision` (also: hdr10, hdr10plus, hlg)
- `season=1` — Filter by TV show season
- `episode=5` — Filter by episode number
- `locale=es` — Get titles in Spanish (also: fr, de, pt, it, ja, ko, zh, ru, ar)
- `sort=seeders` (also: relevance, year, rating, added)

### Step 3: Present results

Display results in a clear table format. For each content item show:
- Title, year, content type
- IMDb rating (or TMDB rating as fallback)
- For each torrent: quality, codec, size (human-readable), seeders

Example format:
```
1. Inception (2010) - Movie - IMDb: 8.8
   a) 1080p BluRay x265 - 2.1 GB - 847 seeders
   b) 2160p WEB-DL x265 HDR - 8.3 GB - 234 seeders
   c) 720p BluRay x264 - 1.0 GB - 156 seeders
```

Ask the user which torrent they want.

### Step 4: Handle download

Based on the detection from Step 1.

**Always get explicit confirmation first.** Before adding a torrent, saving a file or suggesting any installation, tell the user exactly which torrent (title, quality, size) and which action you are about to take, remind them that their torrent client will share their IP address with peers and trackers and may upload (seed) data, and wait for their "yes". Never start a download, save a file or install software on your own initiative, and never run privileged (administrator/root) commands for the user.

**If a torrent client was detected:**
After the user confirms, add the magnet link:

```bash
bash "$(dirname "$0")/scripts/add-torrent.sh" "MAGNET_URL"
```

Or with a specific client and download directory:

```bash
bash "$(dirname "$0")/scripts/add-torrent.sh" "MAGNET_URL" --client transmission --download-dir ~/Downloads
```

**If NO torrent client was detected:**
Offer these options:
1. **Copy magnet link** — Give the user the full `magnetUrl` from the API response to copy
2. **Download .torrent file** — only after confirmation, and only if `INFO_HASH` is exactly 40 hex characters (`[0-9a-fA-F]{40}`); name the file after the hash, never after a title: `curl -A "torrentclaw-skill/0.1.20" -sS -f -o "INFO_HASH.torrent" "https://torrentclaw.com/api/v1/torrent/INFO_HASH"`
3. **Install a client** — Show the install guide. The script only prints instructions; it installs nothing. Give the commands to the user to run themselves:

```bash
bash "$(dirname "$0")/scripts/install-guide.sh" transmission
```

Recommend **Transmission** for Linux/macOS (lightweight daemon, simple CLI) and **aria2** as alternative (multi-protocol, no daemon needed).

## Endpoints

### Search — `GET /api/v1/search`

Main search endpoint. Required: `q` (query string).

**Filters:** `type` (movie/show), `genre`, `year_min`, `year_max`, `min_rating` (0-10), `quality` (480p/720p/1080p/2160p), `lang` (ISO 639), `audio` (aac/flac/opus/atmos), `hdr` (hdr10/dolby_vision/hdr10plus/hlg).

**Sorting:** `sort` = relevance | seeders | year | rating | added

**Pagination:** `page` (1-1000), `limit` (1-50, default 20)

**Response:** `{ total, page, pageSize, results: [{ id, imdbId, tmdbId, contentType, title, year, overview, posterUrl, backdropUrl, genres, ratingImdb, ratingTmdb, contentUrl, hasTorrents, maxSeeders, torrents: [{ infoHash, magnetUrl, torrentUrl, quality, codec, sourceType, sizeBytes, seeders, leechers, source, qualityScore, scrapedAt, uploadedAt, languages, audioCodec, hdrType, releaseGroup, isProper, isRepack, isRemastered, season, episode }] }] }`

**New fields:**
- `hasTorrents` (boolean) — Whether content has any associated torrents
- `maxSeeders` (number) — Highest seeder count across all torrents for this content
- `scrapedAt` (string) — ISO timestamp of last tracker scrape for real-time seeder/leecher counts

### Autocomplete — `GET /api/v1/autocomplete`

Fast typeahead. Param: `q` (min 2 chars). Returns max 8 suggestions.

### Popular — `GET /api/v1/popular`

Trending content by seeders. Params: `limit` (1-24, default 12), `page`.

### Recent — `GET /api/v1/recent`

Recently added content. Params: `limit` (1-24, default 12), `page`.

### Torrent File — `GET /api/v1/torrent/{infoHash}`

Download .torrent file by 40-char hex info hash. Returns binary `application/x-bittorrent`.

### Stats — `GET /api/v1/stats`

Content/torrent counts and recent ingestion history. No params.

### Credits — `GET /api/v1/content/{id}/credits`

Director and top 10 cast members with character names.

**Params:** `id` (path, required — content ID from search)

**Response:** `{ contentId, director: "name", cast: [{ name, character, profileUrl }] }`

**Usage:** Show cast info when the user asks "who's in this movie?" or wants details about a search result.

### Search Analytics — `GET /api/v1/search-analytics`

Search volume, top queries, and zero-result queries by period. **Requires API key with pro tier.**

**Params:** `days` (1-90, default 7), `limit` (1-100, default 20)

**Response:** `{ period, summary, topQueries, zeroResultQueries, dailyVolume }`

## Season & Episode Search

TorrentClaw supports smart episode filtering with multiple formats:

**Supported formats:**
- `S01E05` (standard format)
- `1x05` (alternative format)
- `1x05-1x08` (episode ranges)
- `Season 1 Episode 5` (natural language)

**Usage:**

1. **In query text** (automatic parsing):
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "q=breaking bad S05E14" \
  "https://torrentclaw.com/api/v1/search"
```

2. **With explicit parameters**:
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "q=breaking bad" \
  -d "season=5" -d "episode=14" \
  "https://torrentclaw.com/api/v1/search"
```

The API automatically detects episode patterns in queries and filters results accordingly.

## API Authentication

Search works without authentication (30 req/min anonymous tier). A free API key is needed for magnet links, info hashes and `.torrent` downloads, and raises the rate limits.

**Rate Limit Tiers:**

| Tier | Requests/min | Requests/day | Authentication |
|------|--------------|--------------|----------------|
| Anonymous | 30 | Unlimited | None |
| Free | 120 | 1,000 | API key required |
| Pro | 1,000 | 10,000 | API key required |
| Internal | Unlimited | Unlimited | API key required |

**Using an API key:**

Store the auth header in a local config file so the key never appears in command lines or shell history. Avoid passing the key as a query parameter — query strings may be logged in server access logs and HTTP referrer headers.

Create `~/.torrentclaw-auth.conf` with permissions `600` containing:

```text
header = "Authorization: Bearer <your-api-key>"
```

If the key is available as an environment variable, write the file once with:

```bash
(umask 077 && printf 'header = "Authorization: Bearer %s"\n' "$TORRENTCLAW_API_KEY" > ~/.torrentclaw-auth.conf)
```

Then pass the file to any request with `--config`:

```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --config ~/.torrentclaw-auth.conf \
  --data-urlencode "q=dune" \
  "https://torrentclaw.com/api/v1/search"
```

**Rate limit headers in response:**
- `X-RateLimit-Tier` - Your current tier (anonymous/free/pro/internal)
- `X-RateLimit-Remaining` - Requests remaining in current window

**Getting an API key:**
Register for a free key at https://torrentclaw.com/register. For PRO limits see https://torrentclaw.com/pricing.

## MCP Server Integration

For users of **Claude Desktop**, **Cursor**, or **Windsurf**, TorrentClaw is also available as an MCP (Model Context Protocol) server:

The user installs it themselves in their MCP client config (pinned version, nothing is run by this skill):

```bash
npx @torrentclaw/mcp@0.2.3
```

**MCP vs Skill:**
- **Skill (this file)**: For OpenClaw, Claude Code, Cline, Roo Code — natural language interface
- **MCP Server**: For Claude Desktop, Cursor, Windsurf — structured tools interface
- **Both** use the same TorrentClaw API backend

See https://torrentclaw.com/mcp for MCP installation and usage.

## Common Patterns

**Find best quality torrent for a movie:**
Search with `sort=seeders`, pick the torrent with highest `qualityScore`.

**Find 4K content:**
Use `quality=2160p` filter.

**Browse Spanish-language torrents:**
Use `lang=es` filter.

**Search for a specific TV episode:**
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "q=entrevias S01E05" \
  -d "locale=es" \
  "https://torrentclaw.com/api/v1/search"
```

**Search with API key for higher rate limits:**
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --config ~/.torrentclaw-auth.conf \
  --data-urlencode "q=dune" \
  -d "quality=2160p" \
  "https://torrentclaw.com/api/v1/search"
```

**Find popular sci-fi movies:**
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "genre=Science Fiction" \
  -d "type=movie" -d "sort=seeders" \
  "https://torrentclaw.com/api/v1/search"
```

**Find Dolby Vision / HDR content:**
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "q=dune" \
  -d "hdr=dolby_vision" -d "quality=2160p" \
  "https://torrentclaw.com/api/v1/search"
```

**Find Atmos audio torrents:**
```bash
curl -A "torrentclaw-skill/0.1.20" -s -G --data-urlencode "q=oppenheimer" \
  -d "audio=atmos" \
  "https://torrentclaw.com/api/v1/search"
```

**Get cast info for a movie:**
```bash
curl -A "torrentclaw-skill/0.1.20" -sS -f "https://torrentclaw.com/api/v1/content/42/credits"
```

## Troubleshooting

**Scripts not executable:** Run `chmod +x scripts/*.sh` in the skill directory.

**Transmission not detected but installed:** Ensure `transmission-remote` is in PATH. On some systems the package is `transmission-cli`.

**aria2 starts but exits immediately:** aria2c in direct mode downloads to current directory. Use `--download-dir` flag or `--daemon` mode.

**No torrent client detected:** Run `bash scripts/install-guide.sh transmission` to see installation instructions for your OS (Linux, macOS, Windows/WSL).

**API key not working:**
- Verify the key format: `tc_live_` followed by 32 hex characters
- Check the `Authorization: Bearer <key>` header is correct
- Ensure the key hasn't expired (contact support if needed)
- Check `X-RateLimit-Tier` header in responses to confirm tier

**Rate limits:**
- Anonymous: 30 req/min (no auth)
- Free tier: 120 req/min, 1K/day (with API key)
- Pro tier: 1K req/min, 10K/day (with API key)
- If you get 429, wait a moment or use an API key for higher limits

**Windows users:** Scripts require bash. Use WSL (Windows Subsystem for Linux) or Git Bash.

## Links

- **Website**: https://torrentclaw.com
- **GitHub**: https://github.com/torrentclaw/torrentclaw-skill
- **OpenAPI Spec**: https://torrentclaw.com/api/openapi.json
- **Swagger UI**: https://torrentclaw.com/api/docs
- **MCP Server**: https://torrentclaw.com/mcp
- **llms.txt**: https://torrentclaw.com/llms.txt
