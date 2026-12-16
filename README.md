# Google Ads Transparency & Winning Ads Spy — Remote MCP Server + n8n Workflow

> **Disclaimer:** Independent competitive-intelligence connector by AdPulse Labs; not affiliated with, endorsed by, or sponsored by Google LLC.

Connect **Claude Desktop, Claude Code, Cursor, Windsurf, or `n8n`** directly to a live, browser-free **Google Ads Transparency Center Winning Ads Spy** hosted on Apify Standby (`streamable-http` MCP).

- **Apify Store Actor:** https://apify.com/adpulse-labs/google-ads-transparency-winning-spy
- **Live Remote MCP Endpoint:** `https://adpulse-labs-1--google-ads-transparency-winning-spy.apify.actor/mcp`

---

## What Makes This Different From Generic Ad Scrapers?

1. **Server-Side Winning Ads Filter (`minActiveDays: 30`) — `$0` Charge on Dead Test Ads:** Filters out 1-day failed test creatives on the server so you only extract and pay for profitable long-running campaigns.
2. **Incremental Competitor Monitoring (`onlyNewAds: true` / `excludeCreativeIds`):** Remembers previously delivered `creative_id`s across weekly `n8n` runs and skips already-seen ads at **`$0`**.
3. **Deep `GetCreativeById` + Lossless Archived Search Copy (No Blurry OCR):** Recovers exact Search ad headlines & copy (even on archived HTML Search ads), unlisted/public YouTube ad video links, platform breakdowns (`SEARCH`, `YOUTUBE`, `SHOPPING`, `MAPS`, `PLAY`), disclosed impression counts (EU DSA, Türkiye, Brazil), audience targeting signals, and A/B variation counts in ~1–2 seconds.
4. **Executive Strategy Cheat-Sheet (`WINNING_REPORT` & `WINNING_SUMMARY`):** Auto-generates per-competitor channel mix and Top 5 Benchmark Winning Creatives.

---

## 1-Minute Setup for Claude Desktop / Cursor / Windsurf (MCP)

1. Grab your Apify API Token from [Apify Console -> Settings -> Integrations](https://console.apify.com/settings/integrations) (includes `$5/month` free platform credit to test).
2. Add the remote MCP server to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "google-ads-winning-spy": {
      "url": "https://adpulse-labs-1--google-ads-transparency-winning-spy.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

### Example Prompts to Try in Claude / Cursor
- *"Use `search_google_ads` on `monday.com` and `clickup.com` in `DE` with `minActiveDays=60`. Compare their format mix, impression reach, and top 5 winning ad headlines."*
- *"Find all active YouTube `VIDEO` ads for `shopify.com` in `US` running longer than 30 days (`onlyRecentlyActiveDays=14`) and give me the YouTube watch links and hook angles."*

---

## Available MCP Tools

| Tool Name | Description |
| :--- | :--- |
| `search_google_ads` | Search competitor ads by domain (`temu.com`), Advertiser ID (`AR...`), or brand (`Nike`). Filter by `minActiveDays`, `onlyRecentlyActiveDays`, `adFormat` (`ALL`/`TEXT`/`IMAGE`/`VIDEO`), `region`, `excludeCreativeIds`, and return enriched copy, YouTube URLs, platform reach, and `summary`. |
| `resolve_google_advertiser` | Resolve a brand or company name into verified Google Ads Transparency Advertiser IDs (`AR...`) and domains. |

---

## Free `n8n` Weekly Competitor Winning Ads -> Slack Workflow

Import [`n8n_weekly_competitor_winning_ads_monitor.json`](./n8n_weekly_competitor_winning_ads_monitor.json) directly into `n8n` (**Workflows -> Import from File**) to get an automated Monday 09:00 AM Slack digest whenever a competitor scales a newly discovered 30+ day Winning Ad.
