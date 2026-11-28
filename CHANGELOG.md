# Changelog

All notable changes to this project will be documented in this file.

## [0.1.18] - 2026-11-28

### Security

- Keep the API key out of curl command lines: auth header now lives in `~/.torrentclaw-auth.conf` (mode 600, created with `umask 077`) passed via `--config` (thanks @masontmorris, #1)
- `install-guide.sh` no longer prints privileged, chained or auto-confirmed commands (no `sudo`, `&&`, `-y`, service-manager calls); it states the user runs them as administrator
- Require explicit user confirmation before adding torrents, saving `.torrent` files or suggesting installs; never run privileged commands
- `.torrent` download: validate the 40-hex info hash, name the file after it, use `curl -sS -f`
- Pin the MCP server example to `@torrentclaw/mcp@0.2.1`

### Fixed

- Send `User-Agent: torrentclaw-skill/0.1.18` (`curl -A`) in every curl example and script; the API rejects curl's default User-Agent with 403

Fixes the Hermes Agent `dangerous` verdict (#2).

## [0.1.17] - 2026-02-16

### Security

- Fix shell injection vulnerability in SKILL.md curl search commands
- Replace direct URL interpolation with `curl -G --data-urlencode` for all user-supplied query parameters
- Add explicit instruction to never interpolate user input directly into URL strings
- Update all curl examples (search, episode, common patterns, auth) to use safe parameter encoding

## [0.1.16] - 2026-02-14

### Security

- Fix shell injection vulnerability in aria2 RPC JSON construction (add-torrent.sh)
- Add magnet URL format validation before passing to torrent clients
- Replace shell string interpolation with `jq --arg` for safe JSON construction
- Refactor detect-client.sh JSON output to use `jq` instead of heredoc interpolation
- Add CI security pattern check to prevent unsafe curl payload regression

## [0.1.13] - 2026-02-13

### Features

- Search movies and TV shows across 30+ torrent sources
- Filter by quality (480p–2160p), genre, year, rating, language, season/episode
- HDR and Dolby Vision filtering (hdr10, dolby_vision, hdr10plus, hlg)
- Audio codec filtering (AAC, FLAC, Opus, Atmos)
- API key authentication with tiered rate limits (anonymous, free, pro)
- Quality scoring (0–100) based on resolution, codec, seeders, source trust
- Multi-language support (11 languages with accent-insensitive search)
- TMDB metadata enrichment: posters, backdrops, genres, cast, director credits
- Detect installed torrent clients (Transmission, aria2)
- Add magnet links directly to torrent clients
- Download .torrent files or copy magnet links
- OS-specific installation guides for torrent clients (Linux, macOS, Windows/WSL)
- MCP server alternative for Claude Desktop, Cursor, and Windsurf
