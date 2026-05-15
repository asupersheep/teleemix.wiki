# Troubleshooting

## Bot doesn't respond

**Check if the container is running:**
```bash
docker ps | grep teleemix
```

**Check the logs:**
```bash
docker logs teleemix --tail 30
```

**Common causes:**
- Wrong `TELEGRAM_TOKEN` in `.env`
- Container failed to start (check logs for errors)
- Network issue between container and Telegram API

---

## "NotLoggedIn" errors when downloading

**First check — is `DEEMIX_SINGLE_USER=true` set on your deemix instance?**

This is the most common cause. Without it, deemix runs in multi-user mode and rejects all API requests from Teleemix. Add this to your deemix environment:

```yaml
environment:
  - DEEMIX_SINGLE_USER=true
```

Restart deemix after adding it.

**If DEEMIX_SINGLE_USER is already set** — your Deezer ARL has expired.

Your Deezer ARL has expired. Get a new one and send `/updatearl` to the bot, or update it manually in your `.env` and restart the container.

See [Getting Your Deezer ARL](Getting-Your-Deezer-ARL) for instructions.

---

## Downloads queue but nothing downloads

**Check deemix logs:**
```bash
docker logs deemix --tail 30
```

**Common causes:**
- ARL expired (see above)
- Download bitrate too high for your Deezer subscription (try lowering quality in `/settings`)
- Disk space full on the download volume
- deemix container not running

---

## Wrong song downloaded / poor search results

- Try being more specific with the search query (include artist name)
- Use a Deezer or Spotify link directly instead of searching by name
- Some songs may not be available in your country on Deezer

---

## Spotify links don't work

Teleemix resolves Spotify links by scraping the Spotify embed page — no API key required. If this stops working it may be because Spotify changed their embed page structure.

**Workaround:** Search for the song manually using `/search` or send the Deezer link directly.

---

## Voice search not working

**Check that the feature is configured:**
```bash
docker exec teleemix env | grep -E "OPENAI|WHISPER"
```

**Check that the user has it enabled:**
Send `/settings` and verify Voice search shows ON.

**Check the logs after sending a voice note:**
```bash
docker logs teleemix --tail 20
```

**Common causes:**
- Invalid OpenAI API key
- Whisper server not reachable (if using local option)
- Voice note too short (speak for at least 2-3 seconds)

---

## Song recognition not working

**Check that AudD is configured:**
```bash
docker exec teleemix env | grep AUDD
```

**Common causes:**
- Invalid AudD API key
- Free tier limit reached (100/month)
- Song not in AudD's database
- Recording too short or too noisy (try 5-10 seconds of clear audio)

---

## /updatearl says "could not update .env file"

The `.env` file is not mounted into the container. Make sure your `docker-compose.yml` has:
```yaml
volumes:
  - /path/to/your/.env:/app/.env
```

And that the `ENV_FILE=/app/.env` variable is set in your `.env`.

---

## Container keeps restarting

```bash
docker logs teleemix --tail 50
```

**Common causes:**
- `TELEGRAM_TOKEN` is missing or invalid
- `DEEMIX_URL` is not reachable from the container
- Syntax error in `.env` file

---

## Settings reset after container restart

This is expected behaviour. The download quality (`/settings` → Quality) is stored in memory and resets to `DEEMIX_BITRATE` from `.env` on restart. All other settings (restart notifications, voice toggles) are stored in `users.json` and persist across restarts.

---

## Getting more help

- Open an issue on [GitHub](https://github.com/asupersheep/teleemix/issues)
- Check existing issues for similar problems
- Include your docker logs when reporting bugs
