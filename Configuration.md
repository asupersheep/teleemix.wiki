# Configuration

All configuration is done via environment variables in your `.env` file. Copy `.env.example` to `.env` and fill in your values.

## Required

| Variable | Description |
|---|---|
| `TELEGRAM_TOKEN` | Your Telegram bot token from @BotFather |
| `DEEMIX_URL` | URL of your deemix instance (e.g. `http://192.168.1.100:6595`) |
| `DEEMIX_ARL` | Your Deezer ARL token. See [Getting Your Deezer ARL](Getting-Your-Deezer-ARL) |

## Download Quality

| Variable | Default | Description |
|---|---|---|
| `DEEMIX_BITRATE` | `9` | Default download quality: `9`=FLAC, `3`=MP3 320, `1`=MP3 128 |
| `DEEMIX_BITRATE_LOCK` | `false` | Set to `true` to prevent users from changing quality via /settings |

> ⚠️ Quality changes made via `/settings` in Telegram apply to all users immediately and reset to `DEEMIX_BITRATE` on container restart.

**Deezer account requirements:**
- FLAC (`9`) — requires Deezer HiFi or Premium+
- MP3 320kbps (`3`) — requires Deezer Premium
- MP3 128kbps (`1`) — works with free accounts

## Voice Features (optional)

| Variable | Description |
|---|---|
| `AUDD_API_KEY` | AudD API key for song recognition. Free tier: 100/month. [Sign up](https://audd.io/) |
| `OPENAI_API_KEY` | OpenAI API key for voice transcription (Option 1). [Sign up](https://platform.openai.com/) |
| `WHISPER_URL` | URL of a local Whisper-compatible server (Option 2 or 3) |

Leave voice feature keys empty to disable them. See [Voice Features](Voice-Features) for setup details.

## Docker / Compose

| Variable | Default | Description |
|---|---|---|
| `COMPOSE_FILE` | `/compose/docker-compose.yml` | Path to compose file inside container — do not change |
| `SERVICE_NAME` | `teleemix` | Name of this service in your compose file |
| `ENV_FILE` | `/app/.env` | Path to .env file inside container — do not change |
| `USERS_FILE` | `/app/users.json` | Path to users database inside container — do not change |

## Other

| Variable | Default | Description |
|---|---|---|
| `TZ` | — | Your timezone (e.g. `Europe/Amsterdam`, `America/New_York`) |
| `RUST_LOG` | `info` | Log level: `error`, `warn`, `info`, `debug` |
