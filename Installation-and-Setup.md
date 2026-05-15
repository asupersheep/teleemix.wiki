# Installation & Setup

> ⚠️ **Important:** Teleemix requires deemix to run with `DEEMIX_SINGLE_USER=true`. Without this setting, deemix runs in multi-user mode and Teleemix will receive `NotLoggedIn` errors for every download request. Make sure this is set in your deemix environment before proceeding.

## Prerequisites

- A Linux server with Docker and Docker Compose installed
- A running [deemix](https://github.com/bambanah/deemix) instance
- A Deezer account
- A Telegram account

## Step 1 — Create a Telegram bot

1. Open Telegram and search for [@BotFather](https://t.me/BotFather)
2. Send `/newbot`
3. Follow the prompts — choose a name and username for your bot
4. Copy the token BotFather gives you (looks like `123456789:ABCdef...`)

## Step 2 — Get your Deezer ARL

See the dedicated [Getting Your Deezer ARL](Getting-Your-Deezer-ARL) page for a step-by-step guide.

## Step 3 — Download Teleemix

```bash
git clone https://github.com/asupersheep/teleemix.git
cd teleemix
```

Or just download `docker-compose.yml` and `.env.example` directly.

## Step 3b — Configure deemix for single user mode

Make sure your deemix instance has `DEEMIX_SINGLE_USER=true` set. In your deemix docker-compose or run command:

```yaml
environment:
  - DEEMIX_SINGLE_USER=true
```

Without this, Teleemix will log in successfully but every download request will fail with a `NotLoggedIn` error.

## Step 4 — Configure

```bash
cp .env.example .env
nano .env
```

Fill in at minimum:
- `TELEGRAM_TOKEN` — from BotFather
- `DEEMIX_URL` — URL of your deemix instance (e.g. `http://192.168.1.100:6595`)
- `DEEMIX_ARL` — your Deezer ARL token

See the [Configuration](Configuration) page for all available options.

## Step 5 — Configure volume mounts

Edit `docker-compose.yml` and update the volume paths to match your server:

```yaml
volumes:
  - /path/to/your/docker-compose.yml:/compose/docker-compose.yml
  - /path/to/your/.env:/app/.env
  - /path/to/your/data/users.json:/app/users.json
  - /var/run/docker.sock:/var/run/docker.sock
```

Create the users file before starting:
```bash
touch /path/to/your/data/users.json
```

## Step 6 — Start Teleemix

```bash
docker compose pull
docker compose up -d
```

Check the logs to confirm it started correctly:
```bash
docker logs teleemix --tail 20
```

You should see:
```
INFO  teleemix::deemix > Successfully logged into deemix
INFO  teleemix         > Teleemix bot starting...
```

## Step 7 — Test the bot

Open Telegram, find your bot, and send `/start`. You should receive a welcome message.

Send `/register` to register for restart notifications.

## Updating

```bash
docker compose pull
docker compose up -d
```

## Automatic updates with Watchtower

See the [README](https://github.com/asupersheep/teleemix#automatic-updates-with-watchtower) for Watchtower configuration.
