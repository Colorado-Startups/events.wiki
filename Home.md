# Events Wiki (Customer #1 of Calendriel)

```mermaid
flowchart LR
  ENG["Colorado-Startups/calendriel<br/>product.lock + bump.yml"] -->|"6h sync.yml"| P["28 Feeds + Colorado Geo Filter"]
  P --> GP["OIDC GitHub Pages<br/>colorado-startups.github.io/events/"]
  GP --> W["Website sync-hub.mjs + gate<br/>coloradostartups.org/event-calendar/"]
  W --> M["Calendriel MCP (/mcp/calendriel)<br/>+ /mcp/eventus alias"]
```

## KPIs

| Metric | State |
| --- | --- |
| Upstream engine | [`Colorado-Startups/calendriel`](https://github.com/Colorado-Startups/calendriel) (`product.lock`) |
| Sync cadence | Every `6` hours (`sync.yml` + `bump.yml`, zero-PAT OIDC GitHub Pages) |
| Live JSON & Website | `https://colorado-startups.github.io/events/events.json` (`HTTP 200`) + `venue-geo.json` (`68` upcoming events, `56` street-geocoded with 5 venues added in [`PR #20`](https://github.com/Colorado-Startups/events/pull/20)) |
| Sources & events | `28` curated Colorado feeds (`22` offline events) |
| Calendar channels | `3` (Google, Apple `webcal://`, Outlook) |
| Customer blueprint | [`blueprints/calendriel.yaml`](https://github.com/Colorado-Startups/events/blob/main/blueprints/calendriel.yaml) |
| Commercial companion | `Colorado-Startups/calendriel-pro` (`$99` Mac & Microsoft Store) |
| Live feed | `https://coloradostartups.org/calendar.ics` |
| Web hub | `https://coloradostartups.org/event-calendar/` |
| Named MCP | `https://coloradostartups.org/mcp/calendriel` (`/mcp/eventus` compatibility alias) |
| Discovery | `https://coloradostartups.org/.well-known/ai-catalog.json` |
| Locked regions | `6` (`photon-mountain`, `space-peak`, `fusion-canyon`, `genome-basin`, `aero-plateau`, `therma-mesa`) + `statewide` |

## Calendriel MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `search_events` | Filter events by words, region, and date window |
| `this_week` | Next 7 days in Mountain Time + MCP App card |
| `events_by_region` | Upcoming events for one Colorado region |
| `calendar_subscribe_links` | One-click Google, Apple, and Outlook subscribe URLs |
| `event_details` | Public details for one event by id |

## Board #20 & Next Session Handoff (Ordered by Priority)

| Priority | State | Item | Link |
| :---: | :---: | --- | --- |
| `P1` | `Done` | Hero Agents rename (Brand Decision 147, [`brand@v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0)): Eventus & Calendriel disclosed as AI-powered Hero Agents (`server.json` `v1.0.2`) | [`PR #26`](https://github.com/Colorado-Startups/events/pull/26) |
| `P1` | `Done` | `#20`: Verified physical Colorado venues in `venue-geo.json` + shared `sync-hub.mjs` enrichment | [`PR #20`](https://github.com/Colorado-Startups/events/pull/20) |
| `P1` | `Done` | `#15` (`website#288` `CLOUDFLARE_DEPLOY_HOOK` 6h auto-rebuild live) & `#3`/`#19` Dependabot | [Project #20](https://github.com/orgs/Colorado-Startups/projects/20) |
| `P0` | `Done` | `#1`, `#10` (`#12`), `#14`: Calendriel engine pin + zero-PAT OIDC GitHub Pages sync | [Project #20](https://github.com/orgs/Colorado-Startups/projects/20) |
| `P1` | `Done` | `#4`, `#5`, `#6` (superseded by `#14`), `#8`, `#11` (`#13`): Regions, Wiki, TypeScript checks (`0` open issues) | [Project #20](https://github.com/orgs/Colorado-Startups/projects/20) |
