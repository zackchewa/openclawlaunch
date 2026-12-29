# OpenClaw Launch

Managed hosting for open-source AI agents. Pick OpenClaw, Hermes Agent or a coding harness, click deploy, and it is live in about 30 seconds.

[openclawlaunch.com](https://openclawlaunch.com) · [Pricing](https://openclawlaunch.com/pricing) · [Changelog](https://openclawlaunch.com/changelog) · [中文](https://openclawlaunch.com/zh)

---

## What it is

Self-hosting an agent means a VPS or a spare Mac, Docker, ports and firewall rules, config files, TLS certificates and health checks, usually 2 to 6 hours before the first message. OpenClaw Launch does all of that for you. Each agent gets its own sandboxed cloud machine, and you run everything from the browser. A 30-minute free trial needs no card.

## Pick a runtime

| Runtime | What it is |
|---|---|
| [OpenClaw](https://github.com/openclaw/openclaw) | The original open-source agent framework (MIT) and the largest community. The safe default. |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | By Nous Research, built around memory that lasts across sessions. Several bots can share one instance. |
| Coding harness | Not a chat bot: a cloud dev box with eight coding agents (Claude Code, Codex, OpenCode, Aider, Pi, OpenClaude, DeepSeek Harness and Zero). Pick the agent and its model side by side, with prices, then drive it from a browser terminal, from Quick Chat or from its own Telegram bot. It can use Live Browser and test phones, and code and logins survive a reset. |

All three run on the same plans and infrastructure. You choose at deploy time.

## Where you talk to it

| Channel | OpenClaw | Hermes |
|---|---|---|
| Web chat in the dashboard (works on phones) | ✓ | ✓ |
| Telegram | ✓ | ✓ |
| Discord | ✓ | ✓ |
| WhatsApp | ✓ | ✓ |
| WeChat | ✓ | ✓ |
| Feishu / Lark | ✓ | ✓ |
| Slack | — | ✓ |
| OpenClaw app for iPhone and Android | ✓ | — |
| Hermes Desktop and Hermes Mobile apps | — | ✓ |
| Chat widget on your own website | ✓ | ✓ |

You can ask the bot itself to connect a chat app or show its pairing QR code. You also choose who may talk to it: on WhatsApp only you, an allowlist or anyone, and in Telegram groups it can stay quiet until someone @mentions it.

The website chat widget is set up in the dashboard: choose which sites may use it, its title, greeting and colour, and a daily cap on visitor messages. Visitors chat apart from your own conversations, and the bot answers them with its tools turned off.

On WhatsApp, a Hermes bot can link with a phone-number code instead of a QR code. On your personal number it never replies to what you type to your contacts yourself. It can also listen to up to 20 WhatsApp groups without ever posting there, saving the messages, photos and documents (PDF, Word, Excel and more) so it can answer questions about them later.

## Features

### Its own computer

- Full terminal with root inside the bot's own container, plus SSH and Tailscale access.
- File manager: browse, upload, download and edit every file, including folders.
- Live Browser: watch the agent browse in real time and take over for a login or a 2FA tap, then hand control back. A phone mode types like a mobile browser.
- Browser IP: send the bot's browser through your own proxy, then test it to see the IP address and location sites will see.
- Live Desktop: a full Linux desktop with browser, terminal and files in a browser tab.
- Connect up to five of your own computers, plus an Android phone, and the bot can work on them and copy files between them. It can also see the screen and use the mouse and keyboard, and tap, swipe and type on an Android phone plugged into one of those computers, but only after you switch that on and confirm on the computer itself.
- Host static and dynamic websites with automatic HTTPS and custom domains, and show yours off in the public websites gallery if you like.
- Build Android APKs, iOS previews and Expo apps. On paid plans the bot tries a new Android app on a test phone first and sends you screenshots.
- Edit the bot's config and instructions in the browser, with one-click rollback and one-click version updates. When a new Hermes version is out, an Upgrade button on the card requests it, and it is done within 24 hours with nothing lost.
- Large files come back as secure, time-limited download links.

### Apps, tools and skills

- 1,000+ app integrations (Gmail, GitHub, Google Drive, Calendar and Sheets, Slack, Notion, Outlook, Canva and more), connected by OAuth or just by asking the bot.
- Thousands of community skills, security-vetted, installable on one bot or synced to all of them.
- A catalog of 100+ open-source tools and connectors installable in a click: n8n, Ollama, ComfyUI, Playwright, Crawl4AI, SearXNG, yt-dlp, Mem0 and more.
- A Hermes plugin catalog: browse it, then install or remove plugins bot by bot.
- Long-term memory tools, voice-note transcription (pick the model, or turn it off) and real-time web search, with your own search key (Tavily, and more on Hermes) if you prefer.
- A catalog of Chinese apps (高德, 12306, 飞书, 企查查 and more) for Chinese-language users.
- Use your bot inside ChatGPT or Claude as a custom connector, with its own tools, memory and files. You can also trigger it from a webhook.

### Bot teams

- Give each bot one job. Bots hand tasks to each other and bring you one answer.
- Dozens of ready-made crew bots to add in a click, or ask a bot to create a teammate.
- Group chat in the dashboard: as many bots as you like in one conversation, each with a role and one lead. They see what the others said, hand work to each other and report back, and you can drop files and images in.
- A Telegram Team wizard puts several bots in one group, where they @mention each other.
- Sub-bots on both runtimes, each with its own model, memory and skills, and optionally its own Telegram bot. Change a sub-bot's model or delete it from the chat list.
- Bot access: choose which bots can read each other, pair by pair, and whether a pair shares keys.

### Dashboard

- Quick Chat: every bot and coding agent in one chat window, one click to switch, with a messenger-style list on phones. Name each bot, and get starter prompts right after deploy.
- Web chat with slash commands, file, image, PDF and spreadsheet uploads, live tool progress, and inline images and video. Keep several conversations with one bot, and right-click a message to copy it, reply to it or edit and resend it. When a bot stops mid-task to ask for a key or a choice, you answer right in the chat.
- Interactive views in Hermes chat: charts, drawings and small games, not just text. Ask for changes right below a view and switch between its versions, copy its code, or share it as a read-only link that expires when you choose.
- Scheduled tasks in your own timezone: tell the bot in chat what to do and when, and see the result of every run in History, including jobs the bot scheduled for itself.
- Ask OpenClaw, the built-in setup and repair assistant, from the bot card or with `/openclaw` in Telegram. Hermes bots open their native Hermes dashboard from the card with no second password.
- Real-time logs and health monitoring; sleeping bots wake up automatically.
- Automatic daily backups, plus one-click export and import of the whole bot.
- Templates to start from, and a searchable guides library.

### Images, video and voice

- Image generation and editing with several providers, including your ChatGPT plan. Click an image in chat, outline one spot, type the change, and only that area is redrawn.
- Video: narrated explainer videos in English or Chinese, plus AI video generation.
- Music generation and text-to-speech.

## Models

GPT, Claude, Gemini, Grok, DeepSeek, Kimi, GLM, MiniMax, Qwen and more, switchable at any time without redeploying, including mid-chat with `/model`. The picker also browses the full OpenRouter catalog. Three ways to pay for them:

- Included AI credits on every paid plan, top-ups when you need more, and free models.
- Bring your own key from more than 20 providers: OpenAI, Anthropic, Google, xAI, Meta AI, OpenRouter, OpenCode Zen and Go, Nous Portal, DeepSeek, Moonshot, Groq, Ollama Cloud, the free Agnes gateway and others, or any OpenAI-compatible endpoint. Already run Hermes somewhere else? A Hermes bot can use it as its model.
- Use an existing ChatGPT subscription instead of per-token API billing.

The dashboard shows how much included AI each model has used, with its live per-token rate. The current list and prices are on [openclawlaunch.com/models](https://openclawlaunch.com/models).

## Pricing

| Plan | Price | Machine | AI credits |
|---|---|---|---|
| Free trial | $0 for 30 minutes, no card | Web chat and chat apps, free models, up to 2 trial agents | Free tokens |
| Lite | $3 first month, then $6/mo ($60/yr) | 1 vCPU, 2 GB RAM, 10 GB, 1 instance | $1/mo |
| Pro | $20/mo ($200/yr) | 2 vCPU, 4 GB RAM, 40 GB, up to 3 instances | $10/mo |

OpenClaw and Hermes cost the same. Need more? Add extra bots, storage, CPU and RAM from the dashboard. Monthly plans cancel anytime; annual plans have a 30-day refund. Refer a friend and earn $1 in AI credits when they subscribe. Full details: [pricing](https://openclawlaunch.com/pricing).

## Developer API and CLI

Every account gets a REST API (`/api/v1`), the `openclawlaunch` CLI and scoped API keys. Manage bots, sub-bots, channels, files, knowledge bases, export and import, SSH and signed webhooks from code, and read each bot's included-AI usage; create coding workspaces (optionally on an isolated gVisor kernel) and run an agent from a single prompt with its output streamed back.

## Build & Resell

Sell agents under your own brand. [Build & Resell](https://openclawlaunch.com/resell) is prepaid by the hour and includes:

- a ready-made storefront at `yourname.openclawlaunch.app`, launched from one guided screen (you can start without a model key), with customer sign-in and password reset;
- the same API, CLI and keys, scoped to your customers' bots, including sub-bots;
- customers who can bring their own model keys, connect their own chat apps and app integrations (Gmail, Calendar, Notion and more), and open Live Browser and logs;
- skills and plugins you choose to offer your customers, and the website chat widget on their bots;
- bot permissions: decide what resold bots may do on their own (allow, ask first or block, down to each connected tool) and approve requests from your storefront;
- Hermes bots that customers can sign in to their own ChatGPT plan;
- moving a customer between Lite and Pro, or to a bigger machine with extra disk, without rebuilding their bot, and a starter credit with your first key.

## Security

- One isolated container per bot, with its own network and resource and disk limits.
- API keys encrypted at rest (AES-256-GCM), TLS everywhere, and two-factor sign-in.
- Your data is never used for training. Logins are handed off in the Live Browser, or through a one-time link into a Hermes bot's secure vault, never typed into chat.

More on the [security page](https://openclawlaunch.com/security).

## Quick start

1. Go to [openclawlaunch.com](https://openclawlaunch.com).
2. Pick a runtime, a model and a chat platform.
3. Click Deploy. Your agent is live in about 30 seconds.

## Guides

- [Install OpenClaw](https://openclawlaunch.com/guides/install-openclaw): managed vs. DIY
- [OpenClaw AI agent guide](https://openclawlaunch.com/guides/openclaw-agent)
- [Hermes hosting](https://openclawlaunch.com/hermes-hosting) · [Hermes vs. OpenClaw](https://openclawlaunch.com/compare/hermes-agent)
- [Manual](https://openclawlaunch.com/guides/manual) · [All guides](https://openclawlaunch.com/guides)
- [Models & pricing](https://openclawlaunch.com/models) · [API providers](https://openclawlaunch.com/api-providers) · [Tools](https://openclawlaunch.com/tools) · [Integrations](https://openclawlaunch.com/integrations)
- [Changelog](https://openclawlaunch.com/changelog) · [News](https://openclawlaunch.com/news)

## Related

- [awesome-china-mcp](https://github.com/zackchewa/awesome-china-mcp): a curated index of MCP servers for Chinese apps such as 高德, 12306, 飞书 and 企查查.

## Support

Email [support@openclawlaunch.com](mailto:support@openclawlaunch.com) or use the live chat on the site.
