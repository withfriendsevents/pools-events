# Pools Events for Gemini CLI

Find public events by city, date, title or organizer. Check local start times, venue information and cancellations, then open the listing for ticket options. Public searches need no Pools account or API key.

## Install

In a terminal with [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed, run

```sh
gemini extensions install https://github.com/withfriendsevents/pools-events
```

Review the server URL and permissions before confirming. Restart Gemini CLI and use `/mcp` to check that Pools is connected.

## Try it

> Find three upcoming events in Brooklyn. Include local start times and a Pools link for each.

> Is the first event canceled? Show me the public venue details and ticket options.

## What the extension can access

The extension connects to [Pools](https://pools.events/ai/) over HTTPS at `https://pools.events/mcp/public/`. It provides two read-only tools.

- `search_events` sends search filters to Pools and returns public listings.
- `get_event` sends a public event code and returns details about that listing.

Use public search terms. The tools cannot access attendee records, sign in to organizer accounts, change listings, reserve tickets or make purchases. Follow the link to the event for current prices and availability.

[Privacy policy](https://pools.events/privacy/) · [Terms of service](https://pools.events/terms/) · [Support](mailto:hello@pools.events)
