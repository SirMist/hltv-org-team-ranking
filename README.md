[Hltv Org Team Ranking](https://apify.com/paco_nassa/hltv-org-team-ranking?fpr=data)

# HLTV Team Ranking Scraper

Scrape official Counter-Strike 2 (CS2) team rankings from [HLTV.org](https://www.hltv.org) - the world's leading CS2 esports platform.

## Features

- **Current Rankings** - Get the latest official team rankings
- **Historical Rankings** - Access rankings from any date since 2015
- **Country Filter** - Filter rankings by country (e.g., Brazilian teams only)
- **Rate Limiting** - Built-in request delays to respect HLTV's servers

## Use Cases

- **Betting Analytics** - Track team rankings for prediction models
- **Fantasy Esports** - Build fantasy league apps with real ranking data
- **Content Creation** - Power esports news sites and Discord bots
- **Data Analysis** - Research team performance trends over time
- **Scouting Tools** - Monitor rising teams and roster changes

## Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `year` | number | Year for historical rankings (2015-2030) |
| `month` | string | Month name (e.g., "january", "december") |
| `day` | number | Day of month (1-31) |
| `country` | string | Filter by country (e.g., "Brazil", "Denmark") |
| `maxTeams` | number | Limit results (default: 30) |
| `requestDelay` | number | Delay in ms between requests (default: 1000) |

## Output Example

```
{
  "place": 1,
  "team": {
    "name": "Team Vitality",
    "id": 9565
  },
  "points": 1000,
  "change": 0,
  "isNew": false
}
```

## Output Fields

| Field | Description |
| --- | --- |
| `place` | Current ranking position |
| `team.name` | Team name |
| `team.id` | HLTV team ID (for linking to profiles) |
| `points` | Ranking points |
| `change` | Position change from previous week (+/-) |
| `isNew` | Whether team is new to the ranking |

## Examples

### Get Current Top 10

```
{
  "maxTeams": 10
}
```

### Get Brazilian Teams Only

```
{
  "country": "Brazil",
  "maxTeams": 20
}
```

### Get Historical Ranking (January 2024)

```
{
  "year": 2024,
  "month": "january",
  "day": 15,
  "maxTeams": 30
}
```

## Rate Limiting

HLTV has Cloudflare protection. To avoid being blocked:

- Use the default `requestDelay` of 1000ms
- Don't run too many concurrent actors
- For bulk historical data, run actors sequentially with delays

## Integrations

Export data directly to:

- Google Sheets
- Webhooks
- JSON/CSV/Excel files
- Connect via API to your apps

## Related Actors

Part of the HLTV Actor Suite:

- HLTV Match Results & Live Scores (coming soon)
- HLTV Player Statistics (coming soon)
- HLTV Tournament Data (coming soon)

## Support

- Report issues on the actor's GitHub repository
- For HLTV data questions, refer to [HLTV.org](https://www.hltv.org)

## Legal

This actor is for educational and personal use. Respect HLTV's terms of service and rate limits. The actor maintainer is not affiliated with HLTV.org.