# Events Wiki (Customer #1 of Calendriel)

```mermaid
flowchart LR
  ENG["Colorado-Startups/calendriel<br/>product.lock + bump.yml"] -->|"6h Action + Pin"| P["Parse + Dedup<br/>28 Feeds + Colorado Geo Filter"]
  P --> W["coloradostartups.org<br/>/event-calendar/ + /calendar.ics"]
  P --> M["Calendriel MCP (/mcp/calendriel)<br/>+ /mcp/eventus alias"]
```

## KPIs

| Metric | State |
| --- | --- |
| Upstream engine | [`Colorado-Startups/calendriel`](https://github.com/Colorado-Startups/calendriel) (`product.lock`) |
| Sync cadence | Every `6` hours (`sync.yml` + `bump.yml`) |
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

## Board #20 & Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#20` | Events Project Board | https://github.com/orgs/Colorado-Startups/projects/20 |
| `Done` | `#10` (`#12`) Customer #1 `product.lock` + `blueprints/calendriel.yaml` + `bump.yml` + Apache-2.0; `#11` TypeScript `tools/checks.ts` & doc consolidation | https://github.com/orgs/Colorado-Startups/projects/20 |
| `Next` | `#6` `WEBSITE_SYNC_TOKEN` auto-PR (`sync.yml`) | https://github.com/Colorado-Startups/events/issues/6 |
