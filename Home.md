# 📅 Events Wiki (`Eventus`)

```mermaid
flowchart LR
  S["Google Cal · Luma · Meetup\nEventbrite · BSW/CSW · Univs"] -->|"6h Action"| P["Parse + Dedup\nColorado Geo Filter"]
  P --> W["coloradostartups.org\n/event-calendar/ · /calendar.ics"]
  P --> M["Eventus MCP\n/mcp/eventus"]
  classDef src fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef out fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class S,P src
  class W out
  class M mcp
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Sync cadence | Every `6` hours (`sync.yml`) |
| Calendar channels | `3` (Google, Apple `webcal://`, Outlook) |
| Live feed | `https://coloradostartups.org/calendar.ics` |
| Web hub | `https://coloradostartups.org/event-calendar/` |
| Named MCP | `https://coloradostartups.org/mcp/eventus` |
| Discovery | `https://coloradostartups.org/mcp/eventus/server-card` · `https://coloradostartups.org/.well-known/ai-catalog.json` |
| Locked regions | `6` (`photon-mountain`, `space-peak`, `fusion-canyon`, `genome-basin`, `aero-plateau`, `therma-mesa`) |

## 🤖 Eventus MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `search_events` | Filter events by words, region, and date window |
| `this_week` | Next 7 days in Mountain Time + MCP App card |
| `events_by_region` | Upcoming events for one Colorado region |
| `calendar_subscribe_links` | One-click Google, Apple, and Outlook subscribe URLs |
| `event_details` | Public details for one event by id |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#20` | Events Project Board | https://github.com/orgs/Colorado-Startups/projects/20 |
| `Done` | `#1` Aggregator + Eventus MCP · `PR #4` 6-region sync · `#5` Visual Wiki | https://github.com/Colorado-Startups/events/issues/1 |
| `Next` | `#6` `WEBSITE_SYNC_TOKEN` auto-PR · `PR #3` Dependabot | https://github.com/Colorado-Startups/events/issues/6 |
| `Ideas` | `#7` Expand feeds for 3 new `.co` corridors | https://github.com/Colorado-Startups/events/issues/7 |

## 🔄 2026-12-10 Master Plan Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Tab #4 (`Events`) leads `/event-calendar/` cleanly with a single deduplicated filterable `EventList` fed by Eventus MCP. | [`Project #20`](https://github.com/orgs/Colorado-Startups/projects/20) · [Issues](https://github.com/Colorado-Startups/events/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/communitas`](https://github.com/Colorado-Startups/communitas) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
