---
name: overfast-api
description: Fetch Overwatch data (heroes, abilities, hero win/pick/ban rates, maps, game modes, player profiles, ranks and career stats) from the OverFast API. Use when answering a question about Overwatch heroes, maps or a player, or when writing code that calls overfast-api.tekrop.fr or a self-hosted OverFast instance.
---

# OverFast API

Read-only JSON API over Blizzard's Overwatch pages. Every endpoint is a `GET`, without authentication.

Base URL: `https://overfast-api.tekrop.fr`. Use the user's own URL instead if they self-host.

## Pick an endpoint

| Need | Endpoint |
|---|---|
| Hero list, filter by `role` or `gamemode` | `/heroes` |
| One hero: abilities, perks, hitpoints, story, stadium powers | `/heroes/{hero_key}` |
| Hero pickrate and winrate, plus banrate in competitive | `/heroes/stats?platform=&gamemode=&region=` (all three required) |
| Roles | `/roles` |
| Game modes | `/gamemodes` |
| Maps, filter by `gamemode` | `/maps` |
| Find a player | `/players?name=` |
| Player rank, endorsement, avatar | `/players/{player_id}/summary` |
| Player winrate, KDA, damage, healing: overall, per role, per hero | `/players/{player_id}/stats/summary` |
| Detailed player stats per hero | `/players/{player_id}/stats/career?gamemode=` (required) |
| Same, with display labels | `/players/{player_id}/stats?gamemode=` (required) |

- `platform`: `pc`, `console`
- `gamemode` for player and hero stats: `quickplay`, `competitive`. `/heroes` takes `quickplay` or `stadium` instead, and `/maps` takes a key from `/gamemodes`.
- `region`: `europe`, `americas`, `asia`
- `/heroes/stats` also takes `role`, `map`, `competitive_division` and `order_by` (for example `winrate:desc`)
- `/stats/career` and `/stats` also take `platform` and `hero` (a hero key, or `all-heroes` for the totals). Without `platform`, they return PC data only when the player has both, while `/stats/summary` merges the two.
- `/heroes`, `/heroes/{hero_key}` and `/roles` take a `locale`, for example `fr-fr`

Avoid `/players/{player_id}`: it returns every statistic at once and can exceed 250 KB. Use `/summary` or `/stats/summary`, and add `hero` to `/stats/career` when only one hero matters.

Hero and map keys are lowercase slugs such as `junker-queen`. Get them from `/heroes` and `/maps` rather than guessing. An invalid key returns a 422 that lists the accepted values.

## Find a player

1. With a full BattleTag, replace `#` with `-` (`TeKrop#2217` becomes `TeKrop-2217`) and call the player endpoints directly. Letter case matters.
2. With only a username, call `/players?name=TeKrop` and copy `player_id` from the result into the path as is. It is a long Blizzard ID containing `%7C`, not a BattleTag.
3. If several players match, ask the user which one, or ask for the full BattleTag. Do not pick one silently.
4. The search matches the exact name, including letter case, and only returns public profiles. An empty result does not prove that the player does not exist.

A `null` or empty (`{}`) rank or stats section means the profile is private or has no data for that filter. Say so instead of reporting zeros.

## Read the values

- Durations are in seconds.
- Percentages are plain numbers: `53.7` means 53.7%.
- Keys ending in `_avg_per_10_min` are averages per 10 minutes.
- In a rank, a lower `tier` is better: `silver` 1 is above `silver` 4.
- `last_updated_at` is a Unix timestamp in seconds.

## Handle errors

| Status | What to do |
|---|---|
| 400 on `/heroes/stats` | The map does not exist in that gamemode, or `order_by=banrate` was used outside competitive. Read `error` and change the filter. |
| 404 on a player | Check the spelling and letter case, then search by name. Do not retry before `retry_after` seconds, which can be hours. It is at the top level of the body or inside `error`. |
| 422 | Fix the parameter named in `detail`. |
| 429 | The rate limit was reached. The public instance allows 30 requests per second and 10 simultaneous connections per IP. Wait for the `Retry-After` header. |
| 503 | Blizzard is rate limiting the API. Wait for the `Retry-After` header. |
| 500, 502, 504 | The API or Blizzard failed. Retry once later, then tell the user. |

Responses are cached. Polling faster than the `Cache-Control` `max-age` returns the same data. In code, cache responses and send requests one after the other rather than in large parallel batches.

## Go further

The full contract is at `/openapi.json`. It is about 180 KB, so extract the part you need instead of loading it whole:

```shell
curl -s https://overfast-api.tekrop.fr/openapi.json -o openapi.json
jq '.paths["/heroes/stats"].get.parameters' openapi.json     # parameters of an endpoint
jq '.components.schemas.CompetitiveDivisionFilter.enum' openapi.json  # values behind a $ref
jq -r '.info.description' openapi.json                       # current rate limits
```
