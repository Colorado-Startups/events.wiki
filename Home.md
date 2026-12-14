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
| Live JSON & Website | `https://colorado-startups.github.io/events/events.json` (`HTTP 200`) + `venue-geo.json` (`69` upcoming events mapped on `coloradostartups.org`) |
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
| `P1` | `Next` | `#15` Optional: Configure `WEBSITE_DEPLOY_HOOK` for 6h Cloudflare Workers rebuilds | https://github.com/Colorado-Startups/events/issues/15 |
| `P2` | `Next` | `#3` Dependabot GitHub Actions pin bump (`dependabot`) | https://github.com/Colorado-Startups/events/pull/3 |
| `P0` | `Done` | `#1`, `#10` (`#12`), `#14`: Calendriel engine pin + zero-PAT OIDC GitHub Pages sync | https://github.com/orgs/Colorado-Startups/projects/20 |
| `P1` | `Done` | `#4`, `#5`, `#6` (superseded by `#14`), `#8`, `#11` (`#13`): Regions, Wiki, TypeScript checks | https://github.com/orgs/Colorado-Startups/projects/20 |
