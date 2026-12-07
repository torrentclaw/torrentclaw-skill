# torrentclaw-skill

**Version:** 0.1.20
**License:** MIT
**Homepage:** https://torrentclaw.com/skill

TorrentClaw is a torrent search engine for movies and TV shows that aggregates 30+ sources and verifies what is really inside each file with TrueSpec, available on the web, as a Stremio addon, as Torznab for Sonarr/Radarr, and through its API and MCP server.

**torrentclaw-skill** is the official TorrentClaw skill for AI coding agents. It is for people who already use an agent such as Claude Code, OpenClaw, Codex CLI, Cline or Roo Code and want to find a movie or TV episode by asking in plain language. The agent searches the TorrentClaw API, shows the best matches with their quality score (0–100), size and seeders, and, only after you confirm, adds the magnet to your local Transmission or aria2 client or saves the `.torrent` file. The skill uses the same API as the [TorrentClaw MCP server](https://torrentclaw.com/mcp) (`npx @torrentclaw/mcp@0.2.3`), which is the better fit for Claude Desktop, Cursor or Windsurf. If you want a whole media library instead of single downloads, [unarr](https://unarr.app) is one app to discover, organize and play movies and series from the sources you connect, with an optional agent on your PC or NAS that streams your library to any screen; TorrentClaw PRO includes an unarr+ account. Searching is free with no account (30 requests/min); a free API key unlocks magnet links and `.torrent` downloads and raises the limits, and PRO costs $3.99/month — see [pricing](https://torrentclaw.com/pricing).

Works with any tool that supports the [Agent Skills](https://agentskills.io) specification.

## Features

- Search movies and TV shows across 30+ torrent sources (YTS, EZTV, Knaben, Prowlarr, Bitmagnet, Torrentio, DonTorrent, Torrents.csv, and more)
- Filter by quality (480p–2160p), genre, year, rating, language, audio codec, HDR format, season/episode
- HDR and Dolby Vision filtering (hdr10, dolby_vision) and audio codec filtering (AAC, FLAC, Opus, Atmos)
- Quality scoring (0–100) based on resolution, codec, seeders, source trust
- Multi-language support (11 languages with accent-insensitive search)
- TMDB metadata enrichment: posters, backdrops, genres, cast, director credits
- Detect installed torrent clients (Transmission, aria2) and, after you confirm, add the magnet
- Download .torrent files or copy magnet links
- OS-specific installation guides for torrent clients (Linux, macOS, Windows/WSL)
- Free API key for magnet links, `.torrent` downloads and higher rate limits (anonymous 30/min, free 120/min, pro 1K/min)

## Install

### Claude Code

```bash
# Personal (all projects)
ln -s /path/to/torrentclaw-skill ~/.claude/skills/torrentclaw

# Or project-specific
ln -s /path/to/torrentclaw-skill .claude/skills/torrentclaw
```

### OpenClaw

```bash
claw skill install torrentclaw
# or from local
ln -s /path/to/torrentclaw-skill ~/.openclaw/skills/torrentclaw
```

### ClawHub

```bash
clawhub install torrentclaw
```

## Usage

```
/torrentclaw "Inception 1080p"
/torrentclaw "Breaking Bad S05E14"
/torrentclaw "best 4K movies 2024"
```

Or just ask naturally:

> "Find me Inception in the best quality"
> "I need Breaking Bad season 5 episode 14"
> "Search for sci-fi movies from 2023 in 4K"

The skill will:
1. Detect your torrent client (Transmission, aria2)
2. Search TorrentClaw across 30+ sources
3. Present results ranked by quality score (0-100)
4. Ask you to confirm, then add the torrent you picked to your client or give you the magnet link
5. Show install guide if no client detected (it prints instructions; it installs nothing)

The skill only activates when you explicitly ask to find or download a torrent, magnet link or `.torrent` file. General questions about films or series do not trigger it.

## Safety

What the skill sends, and where:

| Destination | What is sent | When |
|---|---|---|
| `https://torrentclaw.com/api/v1/search` (and the read-only lists `/autocomplete`, `/popular`, `/recent`, `/stats`, `/search-analytics`) | Your search text and filters, `User-Agent: torrentclaw-skill/0.1.20`, the fixed label `x-search-source: skill`, and your API key if you set one | Every search |
| `https://torrentclaw.com/api/v1/content/<id>/credits` | The numeric content ID from a search result and the `User-Agent` | Only when you ask for the cast or director |
| `https://torrentclaw.com/api/v1/torrent/<hash>` | The 40-character info hash of the torrent you chose and the `User-Agent` | Only if you ask for the `.torrent` file |
| `http://localhost:6800/jsonrpc` (your own aria2) | The magnet link | Only after you confirm, if you use aria2 |
| `transmission-remote` (your own Transmission) | The magnet link | Only after you confirm, if you use Transmission |

- No personal data, file names or local paths are sent. There is no separate tracking call (the popularity call used up to 0.1.18 was removed in 0.1.19), but if you ask for the `.torrent` file, torrentclaw.com receives the info hash of the torrent you chose.
- **P2P exposure:** once a torrent is added, your torrent client (not the skill) joins the BitTorrent network. Peers and trackers see your IP address, and the client may upload (seed) data to other peers while and after it downloads. Use a VPN or your client's settings if that matters to you.
- Explicit confirmation before any download, file save or install suggestion. No `sudo`, no package installs, no persistent services (with aria2 and no RPC daemon, it starts one `aria2c` process for that single download).
- User input goes through `curl --data-urlencode` and `jq --arg`; magnet links and info hashes are validated before use.
- The API key never appears on a command line: it lives in `~/.torrentclaw-auth.conf` (mode 600) and is passed with `curl --config`.
- Files written: `<hash>.torrent` (on request) and `~/.torrentclaw-auth.conf` (only if you set up a key).

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/detect-client.sh` | Detect Transmission/aria2 and output JSON |
| `scripts/add-torrent.sh` | Add magnet to detected client |
| `scripts/install-guide.sh` | Show OS-specific install instructions |

## API

Public API at `https://torrentclaw.com/api/v1/`.

**Authentication:** Optional. Anonymous usage allows 30 req/min. API keys provide higher limits:
- **Free tier**: 120 req/min, 1,000 req/day
- **Pro tier**: 1,000 req/min, 10,000 req/day

See [references/api-reference.md](references/api-reference.md) for full documentation and [SKILL.md](SKILL.md) for workflow examples.

## FAQ

**Does it download anything without asking?**
No. The agent shows the exact torrent (title, quality, size) and the action, and waits for your "yes" before adding a magnet or saving a file.

**What data does it send?**
Only your search and filters to torrentclaw.com, plus your API key if you set one. See [Safety](#safety).

**Do I need an account or API key?**
Not to search: anonymous search allows 30 requests/min. To get magnet links or `.torrent` files you need a free API key ([register](https://torrentclaw.com/register)), which also raises the limit; PRO ($3.99/month, see [pricing](https://torrentclaw.com/pricing)) adds higher quotas and debrid streaming on torrentclaw.com.

**Which torrent clients does it support?**
Transmission and aria2. Without a client it gives you the magnet link or the `.torrent` file.

**Skill or MCP server?**
Same API. Use the skill in agents that load Agent Skills (Claude Code, OpenClaw, Codex CLI, Cline, Roo Code); use the [MCP server](https://torrentclaw.com/mcp) in Claude Desktop, Cursor or Windsurf.

**How does it relate to unarr?**
[unarr](https://unarr.app) is a separate app to organize and play your whole library. TorrentClaw PRO includes an unarr+ account. The skill itself does not need unarr.

**Is it legal?**
TorrentClaw indexes publicly available torrents and does not host the media itself. Download only content you have the right to, such as public-domain or Creative Commons works — see [legal uses](https://torrentclaw.com/legal-uses).

## Links

- **Website**: https://torrentclaw.com
- **Skill Documentation**: https://torrentclaw.com/skill
- **MCP Server**: https://torrentclaw.com/mcp
- **Pricing**: https://torrentclaw.com/pricing
- **unarr**: https://unarr.app
- **API Reference**: https://torrentclaw.com/api/docs
- **OpenAPI Spec**: https://torrentclaw.com/api/openapi.json
- **Changelog**: [CHANGELOG.md](CHANGELOG.md)
- **GitHub**: https://github.com/torrentclaw/torrentclaw-skill

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT — See [LICENSE](LICENSE) for details.
