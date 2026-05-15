# Commands Reference

## Quick tip

You don't need to use commands at all — just send a song name or link (Deezer, Spotify, YouTube, Apple Music) directly and Teleemix handles it automatically. Commands are there for convenience.

---

## /start

Shows the welcome message and opens the quick action keyboard.

---

## /help

Shows a full list of commands and how to use the bot.

---

## /menu

Opens the quick action keyboard with buttons for all common actions:

| Button | Action |
|---|---|
| 🔍 Search a track | Search for a song by name |
| 💿 Search an album | Search for an album by name |
| 🔗 From streaming link | Queue from Spotify, YouTube, YouTube Music, or Apple Music |
| 🎵 From Deezer URL | Queue from a Deezer URL |
| 🎤 Voice search | Send a voice note to transcribe and search |
| 🎵 Recognize song | Send a voice recording to identify a song |
| 📊 Check status | Check deemix connection and queue |
| 🧹 Clear queue | Clear completed downloads from the deemix queue |
| ⚙️ Settings | Open your personal settings |
| ℹ️ Help | Show help |

> Voice buttons only appear if the corresponding feature is configured server-side.

---

## /search

Prompts you to type a song or artist name, then shows search results as buttons to pick from.

---

## /album

Prompts you to type an album name, then shows results as buttons.

---

## /dl

Prompts you to send a Deezer URL (track, album, or playlist) and queues it immediately.

---

## /sp

Prompts you to send a link from any supported streaming service. Teleemix resolves it to a Deezer URL and queues it.

**Supported services:**

| Service | Supported types |
|---|---|
| Spotify | Track, album, playlist |
| YouTube / YouTube Music | Video, playlist |
| Apple Music | Song, album, playlist |

- **Spotify tracks and albums** — Teleemix looks up the title and artist, searches Deezer, and shows results to confirm before queuing.
- **Spotify playlists, YouTube, and Apple Music** — Teleemix converts the link directly to a Deezer URL via [Odesli](https://odesli.co/) and queues it immediately.

---

## /clearqueue

Removes all completed downloads from the deemix queue. Downloads that are still pending or in progress are not affected.

---

## /status

Shows the current state of your deemix instance:
- ✅ Deemix is reachable
- ⬇️ Downloading: (number of active downloads)
- ⏳ Pending: (number of queued items)
- ✅ Completed: (number of finished items still in queue)
- 📭 Queue is empty

---

## /settings

Opens your personal settings menu with toggle buttons:

| Setting | Default | Description |
|---|---|---|
| 🔔 Restart notifications | OFF | Get a message when the bot restarts |
| 🎤 Voice search | ON | Enable/disable voice transcription |
| 🎵 Song recognition | ON | Enable/disable song recognition |
| 🎚️ Quality | env default | Cycle download quality (affects all users) |
| 🔑 Update ARL | — | Update your Deezer ARL |

> ⚠️ The download quality setting is shared across all users on the server and resets to the default on container restart.

---

## /register

Registers you to receive a notification when the bot container restarts. Same as toggling "Restart notifications" in /settings.

---

## /updatearl

Prompts you to send your new Deezer ARL. The bot:
1. Immediately re-logs into deemix with the new ARL
2. Updates the ARL in the `.env` file so it persists across restarts

Use this when you get "NotLoggedIn" errors, which means your ARL has expired.

---

## Sending content directly

You can send any of the following without using a command:

| What you send | What happens |
|---|---|
| Song or artist name | Search and show results |
| Deezer track/album/playlist URL | Queued immediately, confirms type ("Album added to queue!") |
| Deezer short link (link.deezer.com) | Resolved and queued |
| Spotify track or album link | Resolved via Spotify, searched on Deezer, results shown to confirm |
| Spotify playlist link | Converted to Deezer playlist via Odesli and queued immediately |
| YouTube or YouTube Music link | Converted to Deezer via Odesli and queued immediately |
| Apple Music link | Converted to Deezer via Odesli and queued immediately |
| Voice note | Asks whether to transcribe or recognize (if features are enabled) |
