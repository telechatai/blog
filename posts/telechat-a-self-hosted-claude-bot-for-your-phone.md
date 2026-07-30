---
title: "Telechat: A Self-Hosted Claude Bot for Your Phone"
description: "Telechat is a self-hosted Claude AI bot for Telegram, WhatsApp, and Slack. Its Desktop Bridge lets you remote-control Claude Code sessions from your phone with push notifications and tool-call approval."
date: "2026-07-30T13:03:53+00:00"
tags: ["ai", "claude", "telegram", "developertools", "selfhosted", "chatbot", "productivity"]
image: "https://herald.aiknol.com/telechat-cover.png"
---

You're deep in a Claude Code session, refactoring a payment module, and your laptop is at your desk. You're grabbing coffee. Your phone buzzes: "Claude wants to run `rm -rf dist/ && npm run build`. Approve?"

You tap **Yes** from Telegram. The build runs. You walk back to a green terminal.

That's Telechat.

## What It Is

Telechat is a self-hosted bot that puts Claude AI on Telegram, WhatsApp, Slack, and a browser-based web chat — all from a single process. No webhook server, no public URL, no cloud relay. One `npm install -g telechat && telechat init` and you're running.

It works in two modes. **CLI mode** piggybacks on your existing Claude subscription — completely free. **API mode** uses your Anthropic API key and unlocks Docker deployments for always-on servers.

## The Killer Feature: Claude Desktop Bridge

Most AI chat bots stop at Q&A. Telechat connects to your local Claude Code and Claude Desktop sessions and becomes their remote control.

What the bridge does:

- **Push notifications** — Claude is stuck waiting for input, or it wants to run a destructive command. You get a Telegram message with the context, not a silent terminal.
- **Reply injection** — type a response from your phone and it lands in the live session. You can steer a coding agent from the bus.
- **Tool-call gating** — optionally require phone approval before Claude executes any tool. Every `bash`, `write`, `edit` goes through you first.

This isn't a toy. It's the difference between babysitting a terminal and trusting an agent to work while you're away from your desk.

## Smart Model Routing

Not every question needs Opus. Telechat automatically picks the right model — Haiku for quick facts, Sonnet for code review, Opus for complex architecture questions. You get fast answers when speed matters and deep reasoning when it counts, without manually switching models.

## Persistent Memory and Sessions

Telechat remembers. Per-user memories are stored with full-text search (FTS5), so you can say "remember that the deploy key is in vault" and weeks later ask "where's the deploy key?" and get the answer.

Conversations are organized into sessions you can create, switch, pin, archive, and fork. Start a planning session, fork it into an implementation session, keep both.

## Everything Else

A sampling of what's built in:

- **Coding agent** — `/code` and `/project` commands for end-to-end dev tasks with a two-agent planning system
- **Knowledge base** — upload documents and search them in conversation
- **Media generation** — TTS, images, music, video, web page fetching, photo analysis
- **Cost tracking** — daily and monthly spend limits with alerts, per-user rate limiting
- **Health monitoring** — circuit breakers, auto-recovery watchdog, health endpoints for uptime checks

## Install in 60 Seconds

```bash
# npm (recommended)
npm install -g telechat
telechat init

# pip
pip install telechatai

# Docker (API mode)
docker run -e ANTHROPIC_API_KEY=sk-... telechat
```

The `init` command walks you through setup interactively — Telegram bot token, optional WhatsApp/Slack credentials, Claude mode selection. You're chatting with Claude from your phone in under a minute.

## Self-Hosted Means Private

Your conversations never touch a third-party server. The bot runs on your machine (or your VPS), talks directly to Anthropic's API or your local Claude install, and stores everything in a local SQLite database. No analytics, no telemetry, no data collection.

## Who It's For

Telechat is for developers who already use Claude and want it everywhere. If you SSH into servers from your phone, review PRs on the train, or want to check on a long-running agent without opening your laptop — this is the tool.

The Claude Desktop Bridge in particular is for anyone running Claude Code sessions that take minutes, not seconds. Let the agent work. Get a ping when it needs you.

---

**Website:** [telechat.fyi](https://telechat.fyi?utm_source=git&utm_medium=owned&utm_campaign=telechat&utm_content=telechat-a-self-hosted-claude-bot-for-your-phone)  
**GitHub:** [github.com/telechatai/telechat](https://github.com/telechatai/telechat)  
**npm:** `npm install -g telechat`  
**PyPI:** `pip install telechatai`  
**License:** MIT
