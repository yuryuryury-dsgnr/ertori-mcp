<p align="center"><img src="logo.png" width="96" height="96" alt="Ertori"></p>

<h1 align="center">Ertori — one MCP server for all your apps and sites</h1>

<p align="center">
Downloads, revenue, traffic and reviews of every app and site you run, in Claude — from App Store Connect, Google Play, GA4, Search Console, RevenueCat, Stripe and more.<br>
<a href="https://ertori.com">ertori.com</a> · <a href="https://ertori.com/mcp-server">Service by service</a> · <a href="https://ertori.com/claude">Claude connector</a>
</p>

---

**Server URL:** `https://ertori.com/mcp` — remote, streamable HTTP, OAuth sign-in, read-only.
**Official MCP Registry:** `com.ertori/ertori`

> This repository describes the hosted service: what it does and how to connect it. It contains no product source code.

Most MCP servers for these services cover one account of one service and want its key in a config file. Ertori is one hosted connector: you connect your sources to Ertori once, and Claude can answer about every app and site you run — "How did my apps do this week?", "Which app lost downloads, and is it conversion or traffic?", "Any new one-star reviews?".

![The Ertori dashboard: every app and site as one row, with its downloads, traffic, conversion, revenue, all-time totals and reviews](screenshots/dashboard.png)
<sub>The dashboard on demo data. Each project is one product: its iOS and Android apps and its website.</sub>

![Claude answering "What happened with Tempo this week?" from Ertori's numbers and reviews](screenshots/claude.png)
<sub>Claude answering from the connector, on demo data.</sub>

## What Claude can read

- **Every app and site for a period** — today, yesterday, the last 7, 30 or 90 days, 12 months or all time — with the change against the period before.
- **Per project:** downloads, store page views and impressions, conversion, revenue and proceeds, MRR, subscriptions and trials, site visitors, views and sessions, search clicks and impressions, daily and monthly active users, all-time totals.
- **Reviews and feedback:** App Store and Google Play reviews with stars, country and version, plus site feedback.
- **Important changes:** sharp drops and spikes, new one- and two-star reviews, sources that stopped updating.

What it doesn't do: it keeps daily totals per app or site, so there are no per-page, per-query or per-country breakdowns, and it can't change anything in your accounts. When you need that depth for one service, that service's own MCP server is the better pick — each [service page](https://ertori.com/mcp-server) says which one.

## Tools

All tools are read-only (`readOnlyHint: true`) and scoped to the signed-in account.

| Tool | What it returns |
|---|---|
| `get_overview` | Every app and site for a period: views, downloads, conversion, revenue, new feedback, with the change against the period before. |
| `get_project` | One project in depth: every metric, split by platform, the last 14 days day by day, its changes, sources and latest feedback. |
| `get_feedback` | App Store and Google Play reviews plus site feedback, filtered by project, stars, status or a word. |
| `get_important_changes` | Sharp drops and spikes, new one- and two-star reviews, sources that stopped updating. |
| `list_sources` | What is connected, when it last updated, and what is still missing. |
| `get_setup_guide` | Step-by-step help to connect another source. Keys are entered on Ertori's pages, never in the chat. |

Prompts: `weekly_review` ("How did all my apps and sites do this week?") and `connect_source`.

## Sources

| Apps | Web analytics | Search | Revenue | Feedback |
|---|---|---|---|---|
| [App Store Connect](https://ertori.com/mcp-server/app-store-connect) | [Google Analytics 4](https://ertori.com/mcp-server/google-analytics) | [Search Console](https://ertori.com/mcp-server/search-console) | [RevenueCat](https://ertori.com/mcp-server/revenuecat) | Cloudflare D1 tables |
| [Google Play Console](https://ertori.com/mcp-server/google-play-console) | [Plausible](https://ertori.com/mcp-server/plausible) | | [Stripe](https://ertori.com/mcp-server/stripe) | Ertori's website widget |
| | [Umami](https://ertori.com/mcp-server/umami) | | [Paddle](https://ertori.com/mcp-server/paddle) | |
| | [Fathom](https://ertori.com/mcp-server/fathom-analytics) | | [Lemon Squeezy](https://ertori.com/mcp-server/lemon-squeezy) | |
| | [PostHog](https://ertori.com/mcp-server/posthog) | | | |
| | [Cloudflare Web Analytics](https://ertori.com/mcp-server/cloudflare-web-analytics) | | | |
| | [Vercel Web Analytics](https://ertori.com/mcp-server/vercel-analytics) | | | |

## Connect

1. **Connect your sources** at [ertori.com](https://ertori.com). Keys are entered on Ertori's own pages and stored encrypted; nothing goes through the AI chat. Claude Code can also connect them for you with one line from the home page.
2. **Add the connector** to your AI app:

**Claude** (claude.ai, Desktop, mobile): Customize → Connectors → Add custom connector → paste `https://ertori.com/mcp` → Add → Connect.

**Claude Code**

```sh
claude mcp add --transport http --scope user ertori https://ertori.com/mcp
```

Then type `/mcp` in Claude Code and sign in.

**Codex**

```sh
codex mcp add ertori --url https://ertori.com/mcp
codex mcp login ertori
```

**Cursor** — `~/.cursor/mcp.json`, then click Connect next to it:

```json
{
  "mcpServers": {
    "ertori": {
      "url": "https://ertori.com/mcp"
    }
  }
}
```

**GitHub Copilot** (VS Code):

```sh
code --add-mcp '{"name":"ertori","type":"http","url":"https://ertori.com/mcp"}'
```

**Antigravity** — MCP servers settings → View raw config, then Authenticate next to Ertori:

```json
{
  "mcpServers": {
    "ertori": {
      "serverUrl": "https://ertori.com/mcp"
    }
  }
}
```

A project-level `.mcp.json` for Claude Code is in this repository too. Claude Code and Codex are tested end to end; Cursor, GitHub Copilot and Antigravity speak the same protocol and are checked at that level.

## Security

- Read-only access to your accounts, with the narrowest role or scope each vendor offers. The one exception: App Store analytics is switched on once with an Admin key, which is used for that request and not kept.
- Keys are encrypted at rest and never pass through the AI chat or a config file.
- The connector signs in with OAuth and only sees your own account.
- [Security](https://ertori.com/security) · [Privacy policy](https://ertori.com/privacy)

## Pricing

Free for 20 projects, with every source and this connector. Past that, $12 a year will add 50 projects; it isn't on sale yet, so for now there's no limit. [Pricing](https://ertori.com/pricing) and [what it costs to run](https://ertori.com/pricing/costs).

## More

- [What is Ertori?](https://ertori.com/about) Price, safety, and what it doesn't do, on one page. Your data is never used to train AI models.
- [Dashboards for indie developers with several apps and sites, compared](https://ertori.com/guides/indie-app-dashboards-compared)
- [App Store and Google Play in one dashboard](https://ertori.com/guides/app-store-and-google-play-in-one-dashboard)
- [All your app and site revenue in one place](https://ertori.com/guides/all-app-revenue-in-one-place)

## Support

hello@ertori.com
