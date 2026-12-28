# Garmin MCP server — Sport Adviser

[![mcptry](https://mcptry.com/badge/uk.org.tunnel/personal-sport-mcp)](https://mcptry.com/servers/uk.org.tunnel/personal-sport-mcp) <a href="https://serverdex.io/server/uk-org-tunnel-personal-sport-mcp?utm_source=badge"><picture><source media="(prefers-color-scheme: dark)" srcset="https://serverdex.io/brand/badge.svg"><img src="https://serverdex.io/brand/badge-light.svg" alt="Sport Adviser — listed on Serverdex" width="123" height="40"></picture></a> [![Sport Adviser MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/uk.org.tunnel/personal-sport-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/uk.org.tunnel/personal-sport-mcp) [![M8ven Score](https://m8ven.ai/badge/mcp/yurievyuri/garmin-mcp-server)](https://m8ven.ai/mcp/yurievyuri/garmin-mcp-server?s=readme)

<a href="https://mcprush.com/to/personal-sport-mcp?ref=badge"><img width="380" height="200" src="https://mcprush.com/badge/personal-sport-mcp/card.svg" alt="Sport Adviser MCP server" /></a>

**A hosted MCP server for Garmin Connect data.** Connect Claude, ChatGPT, Gemini, Grok or any assistant that supports MCP to your workouts, sleep and recovery — and let it send workouts to your Garmin watch. Nothing to install.

- **Website:** https://sportadviser.co.uk/en
- **MCP endpoint:** `https://sportadviser.co.uk/mcp` (Streamable HTTP, OAuth sign-in). The previous address, `https://tunnel.org.uk/mcp`, keeps working for connections made before the move.
- **Official MCP Registry:** `uk.org.tunnel/personal-sport-mcp`
- **Guides (11 languages):** https://sportadviser.co.uk/en/guides
- **Price:** free for now

> This repository is a listing, not the source code: the server is a hosted service. Questions and feedback go through the website.

## What your assistant can do

- **Read:** workouts (by lap and data stream), sleep, HRV, stress, Body Battery, training readiness, VO2max, weekly and monthly load, records, goals, weight and blood pressure.
- **Plan:** build a workout that takes today's recovery into account, show it to you first, and put it on your Garmin calendar once you agree — the watch picks it up at its next sync. Strength sessions come with exercise animations on the watch.
- **Review:** compare a planned workout with what you did, write up a session, and test your hunches about your training against the data.
- **Record:** log weight or blood pressure into Garmin.
- **Remember:** injuries, preferences and agreements between conversations — visible to you and erasable.

Ask things like *"How well have I recovered? Build today's workout to match"*, *"What was my load this week compared with last week?"* or *"Schedule a 20-minute strength session for tomorrow"*.

![Connecting Claude to the MCP server](images/02-connect-mcp-claude.png)

## How to connect

1. **Sign up** at [sportadviser.co.uk](https://sportadviser.co.uk/en).
2. **Connect Garmin** — with your Garmin login (read and write: workouts to the watch, measurements) or with a personal Garmin API key (read-only).
3. **Add the MCP server to your assistant:** paste `https://sportadviser.co.uk/mcp` as a custom connector in Claude, ChatGPT, Gemini or Grok and sign in. Step-by-step guides: [Claude](https://sportadviser.co.uk/en/guides/connect-claude), [ChatGPT, Gemini and Grok](https://sportadviser.co.uk/en/guides/connect-chatgpt-gemini-grok).
4. **Ask away.**

![A day's sleep, HRV and recovery in the portal](images/07-day-view.png)

## Hosted or self-hosted?

There are many open-source Garmin MCP servers you can run yourself — a good choice if you are a developer or want everything on your own machine. A hosted server trades that control for no install, OAuth sign-in, use from phone and web clients, and workouts written to the watch. A fair comparison: https://sportadviser.co.uk/en/garmin-mcp-hosted-vs-self-hosted

## Your data

Traffic goes over HTTPS; your Garmin password (if you choose to save it), keys and conversations are stored encrypted; other users see nothing; nothing is sold or used for ads; you can disconnect Garmin with one button and have your account deleted on request. Details: https://sportadviser.co.uk/en (section "How we handle your data") and the [privacy policy](https://sportadviser.co.uk/privacy).

---

Sport Adviser is an independent service. It is not affiliated with or endorsed by Garmin, Anthropic, OpenAI, Google or xAI; their names are trademarks of their owners.

## License

The text and images in this repository are licensed under [CC BY 4.0](LICENSE). The hosted service itself is not open source; this repository describes it.
