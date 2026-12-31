# Garmin MCP server and health diary — Sport Adviser

[![mcptry](https://mcptry.com/badge/uk.org.tunnel/personal-sport-mcp)](https://mcptry.com/servers/uk.org.tunnel/personal-sport-mcp) <a href="https://serverdex.io/server/uk-org-tunnel-personal-sport-mcp?utm_source=badge"><picture><source media="(prefers-color-scheme: dark)" srcset="https://serverdex.io/brand/badge.svg"><img src="https://serverdex.io/brand/badge-light.svg" alt="Sport Adviser — listed on Serverdex" width="123" height="40"></picture></a> [![Sport Adviser MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/uk.org.tunnel/personal-sport-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/uk.org.tunnel/personal-sport-mcp) [![M8ven Score](https://m8ven.ai/badge/mcp/yurievyuri/garmin-mcp-server)](https://m8ven.ai/mcp/yurievyuri/garmin-mcp-server?s=readme) [![Sport Adviser MCP on mcprush](https://mcprush.com/badge/personal-sport-mcp/score.svg?theme=light)](https://mcprush.com/to/personal-sport-mcp?ref=badge)

Sport Adviser is a hosted MCP server that lets Claude, ChatGPT and other assistants read your Garmin data and send workouts to your watch. It is also a health diary that works without a watch: how you feel, medicines, blood pressure, weight and other figures.

```
https://sportadviser.co.uk/mcp
```

**[Sign up](https://sportadviser.co.uk/register)** (free for now) · [Website](https://sportadviser.co.uk/en) · [Guides in 11 languages](https://sportadviser.co.uk/en/guides)

<img src="images/charts-in-chat.png" alt="A chart inside an assistant's chat: HRV, resting heart rate and sleep score week by week, with a Together / Separately switch. Example figures." width="760">

> This repository describes a hosted service. It holds no source code.

## What you can do

### Ask about your Garmin data

Workouts by lap and data stream, sleep, HRV, stress, Body Battery, training readiness, VO2max, weekly and monthly load, records and goals. Some assistants draw [charts in the chat](https://sportadviser.co.uk/en/guides/garmin-charts-in-ai-chat).

### Put workouts on your watch

The assistant can build a workout around your recent sleep and load and put it on your Garmin calendar; the watch picks it up at its next sync. It can also search Garmin's ready-made workouts. It is told to show you a workout and wait for your yes, but the server does not check that: with Claude's “Always allow” it can write without asking. Writing to Garmin needs a Garmin login.

<img src="images/training-calendar.png" alt="The training calendar with planned, done and missed sessions. Example figures." width="640">

### Keep a health diary, with or without a watch

Note what bothers you and how strong it is, medicines you take and blood pressure. Save a sheet for your doctor as a PDF. If an entry advises easy training or none, you are asked before a hard workout goes on today or tomorrow. The diary is not a medical device. [How it works](https://sportadviser.co.uk/en/guides/health-diary).

<img src="images/doctor-sheet.png" alt="The sheet for a doctor: average home blood pressure, a pressure chart, symptoms by day and standing medicines on one page. Example figures." width="560">

### Record figures from any device

Weight, body fat, sleep, resting heart rate, overnight HRV, steps, blood oxygen (SpO2) and temperature, from any watch, scale or app. You or your assistant type them in; there is no direct connection to Apple Health or Health Connect. The assistant shows what it will save first.

<img src="images/save-figures.png" alt="A card in the chat asking “Save these figures?”: weight 71.4 kg, with Save, Change and Don't save. Example figures." width="390">

### Coach athletes (beta)

An athlete chooses what each coach sees and can end the link at any time. A coach can look, and if allowed, plan workouts, group athletes into squads and set one workout for a squad. [Coach mode](https://sportadviser.co.uk/en/guides/coach-mode).

<img src="images/coach-access.png" alt="The athlete chooses what a coach may know about how they feel: nothing, only that they are unwell, or also what it is and how strong." width="390">

### Three ways in

| Way | What it is | Guide |
|---|---|---|
| Website | Pages for your data and diary, and a built-in assistant | [Site assistant](https://sportadviser.co.uk/en/guides/telegram-bot-and-site-assistant) |
| Telegram | A [bot](https://t.me/sportadviser_bot) and a small app with the diary | [Telegram](https://sportadviser.co.uk/en/guides/why-telegram) |
| Your assistant's chat | MCP tools; an assistant that shows MCP Apps also draws the diary and charts | [Getting started](https://sportadviser.co.uk/en/guides/getting-started) |

<img src="images/diary-in-chat.png" alt="The health diary drawn inside an assistant's chat: three questions about how the day went, and an open knee injury. Example figures." width="390">

## Things to ask

- “How well have I recovered? Suggest today's session to match.”
- “What was my load this week compared with last week?”
- “My knee hurts, about 4 out of 10, since this morning. Write it in my diary.”
- “Record my weight, 71.4 kg. Show me what you will save first.”

More in [docs/examples.md](docs/examples.md). Every tool is listed in [docs/tools.md](docs/tools.md), and recent changes in [CHANGELOG.md](CHANGELOG.md).

## Connect

First [sign up](https://sportadviser.co.uk/register). Then connect Garmin, or start the diary without it. There are two ways to connect Garmin ([details](https://sportadviser.co.uk/en/guides/getting-started)):

| | Garmin email and password | Garmin Personal API key |
|---|---|---|
| Reading | Yes | Yes (training readiness and training status are not refreshed) |
| Workouts and measurements written to Garmin | Yes | No |

### Claude, web or desktop app

1. Open **Customize**, then **Connectors**.
2. Click **+ Add** and choose **Add custom connector**.
3. Enter a name, paste `https://sportadviser.co.uk/mcp` and click **Continue**.
4. Keep the sign-in settings, click **Continue**, then **Add**.
5. Sign in to Sport Adviser and approve access.
6. In a chat, turn the connector on through **+**, then **Connectors**.

[Guide, with the mobile app](https://sportadviser.co.uk/en/guides/connect-claude).

### ChatGPT

1. Open `chatgpt.com/plugins` in a browser.
2. Click **+**, then **Add custom MCP server**.
3. Enter a name and paste the address.
4. Keep **OAuth**, tick **I understand and want to continue** and click **Create as a plugin**.
5. Sign in to Sport Adviser and approve access.

Whether you see “Plugins” depends on your ChatGPT plan and workspace.

### Gemini, Grok and others

Gemini, Grok, Groq and Qwen have their own steps in [the guide](https://sportadviser.co.uk/en/guides/connect-chatgpt-gemini-grok). Google limits Gemini's custom apps to the US, adults, personal accounts and English. Any other client that supports remote MCP servers needs the same address: Streamable HTTP with OAuth.

The older address `https://tunnel.org.uk/mcp` still works for connections made before the move. Name in the official MCP Registry: `uk.org.tunnel/personal-sport-mcp`.

## Hosted or self-hosted?

There are open-source Garmin MCP servers you can run on your own computer. Choose one if you want to read the code or keep your Garmin login at home. A hosted server means nothing to install, and use from a phone or a web client. See [hosted or self-hosted](https://sportadviser.co.uk/en/guides/garmin-mcp-hosted-vs-self-hosted) and [Garmin AI connectors compared](https://sportadviser.co.uk/en/guides/garmin-ai-connectors-compared), which also says when another service suits you better.

## Limits

- Signing in with your Garmin email and password is **not officially supported by Garmin**, and Garmin may restrict that sign-in or your account. A Personal API key only reads.
- The source code is closed, and this is a small independent service.
- It is not a doctor, and answers from an assistant can be wrong. If something feels serious, call your local emergency number.
- Free for now. If you add your own AI key, its provider charges you.
- The built-in assistant has a daily limit of 100 calls and 1,500,000 tokens per person (UTC), unless you use your own key.
- You need to be at least 16, or older where your country says so.

## Your data

Traffic goes over HTTPS. Your Garmin password (only if you choose to keep it), Garmin key, AI key, conversations and memory notes are stored encrypted. An administrator can read conversations with the built-in assistant and the request log to investigate an error. What your own assistant receives is handled under its provider's terms. Nothing is sold or used for ads. You can disconnect Garmin with one button, withdraw consent to health data and delete that data yourself, and ask for the whole account to be deleted. More: [Is it safe?](https://sportadviser.co.uk/en/guides/is-it-safe) · [Privacy policy](https://sportadviser.co.uk/privacy) · [Terms](https://sportadviser.co.uk/terms)

## Languages

[English](https://sportadviser.co.uk/en) · [Deutsch](https://sportadviser.co.uk/de) · [Français](https://sportadviser.co.uk/fr) · [Español](https://sportadviser.co.uk/es) · [Italiano](https://sportadviser.co.uk/it) · [Português](https://sportadviser.co.uk/pt) · [Nederlands](https://sportadviser.co.uk/nl) · [Türkçe](https://sportadviser.co.uk/tr) · [Polski](https://sportadviser.co.uk/pl) · [Українська](https://sportadviser.co.uk/uk) · [Русский](https://sportadviser.co.uk/ru)

## Worth reading

- [Garmin AI connectors compared: prices and what you hand over](https://sportadviser.co.uk/en/guides/garmin-ai-connectors-compared)
- [Is it safe to give an AI my Garmin data?](https://sportadviser.co.uk/en/guides/is-it-safe)
- [Garmin says ready, but you feel awful: should you train?](https://sportadviser.co.uk/en/guides/garmin-training-readiness-high-feel-awful)
- [Garmin HRV status Unbalanced: what it means](https://sportadviser.co.uk/en/guides/garmin-hrv-status-unbalanced)
- [Blood pressure diary: what to record for your doctor](https://sportadviser.co.uk/en/guides/blood-pressure-symptom-diary)
- [Headache diary: what to record for your doctor](https://sportadviser.co.uk/en/guides/headache-diary-what-to-record)
- [Can ChatGPT or Claude keep track of your weight?](https://sportadviser.co.uk/en/guides/can-chatgpt-claude-track-weight)

## Who makes it

One developer in London. Questions and feedback: [the support page](https://sportadviser.co.uk/en/support).

[Threads](https://www.threads.com/@yuriev.yuri) · [Strava](https://www.strava.com/athletes/20720330) · [Garmin Connect](https://connect.garmin.com/app/profile/8c73c66c-476a-4b95-bec6-3a8e2b8ab9e9)

---

Sport Adviser is an independent service. It is not affiliated with or endorsed by Garmin, Anthropic, OpenAI, Google or xAI; their names are trademarks of their owners.

## Licence

The text and images in this repository are licensed under [CC BY 4.0](LICENSE). The hosted service itself is not open source.
