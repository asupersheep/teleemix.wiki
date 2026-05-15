# Welcome to the Teleemix Wiki

Teleemix is a Telegram bot written in Rust that lets you request music downloads from your self-hosted [deemix](https://github.com/bambanah/deemix) instance — directly from your phone. Send a Deezer, Spotify, YouTube, YouTube Music, or Apple Music link and Teleemix queues it automatically.

## Wiki Pages

- [Installation & Setup](Installation-and-Setup) — Get Teleemix running on your server
- [Configuration](Configuration) — All environment variables explained
- [Getting Your Deezer ARL](Getting-Your-Deezer-ARL) — Step-by-step guide
- [Voice Features](Voice-Features) — Setting up voice search and song recognition
- [Commands Reference](Commands-Reference) — All bot commands explained
- [Access Control](Access-Control) — Restricting who can use your bot
- [Troubleshooting](Troubleshooting) — Common issues and fixes

## Quick Start

1. Create a Telegram bot via [@BotFather](https://t.me/BotFather)
2. Get your Deezer ARL (see [Getting Your Deezer ARL](Getting-Your-Deezer-ARL))
3. Copy `.env.example` to `.env` and fill in your values
4. Update the volume paths in `docker-compose.yml`
5. Run `docker compose up -d`
6. Message your bot and send `/start`

## Requirements

- Docker + Docker Compose
- A running [deemix](https://github.com/bambanah/deemix) instance
- A Deezer account (free or paid)
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
