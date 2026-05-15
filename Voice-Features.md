# Voice Features

Teleemix supports two voice-based features:

- **Voice Search** — Send a voice note saying a song or artist name. Teleemix transcribes it and searches Deezer.
- **Song Recognition** — Send a voice recording of a song playing. Teleemix identifies the song using audio fingerprinting and queues it.

Both features are optional. Leave the API keys empty to disable them.

---

## Voice Search (Whisper)

Voice search uses OpenAI's Whisper model to transcribe spoken audio. Three setup options are available.

### Option 1 — OpenAI Remote API (easiest)

Sign up at [platform.openai.com](https://platform.openai.com/) and create an API key.

Add to your `.env`:
```
OPENAI_API_KEY=sk-your-key-here
```

**Cost:** approximately $0.006 per minute of audio. A 5-second voice note costs less than $0.001.

### Option 2 — Local Whisper Server

Point Teleemix to any OpenAI-compatible Whisper server you're already running.

Add to your `.env`:
```
WHISPER_URL=http://your-server:8000/v1/audio/transcriptions
```

Compatible servers include:
- [faster-whisper-server](https://github.com/fedirz/faster-whisper-server)
- [whisper.cpp](https://github.com/ggerganov/whisper.cpp) with server mode
- Any other OpenAI-compatible transcription server

### Option 3 — Built-in Local Whisper (Docker)

Run Whisper as part of the same Docker stack. No API key needed.

**Step 1:** In `docker-compose.yml`, uncomment the `whisper` service block:
```yaml
  whisper:
    image: fedirz/faster-whisper-server:latest-cpu
    container_name: whisper
    restart: unless-stopped
    volumes:
      - whisper-models:/root/.cache/huggingface
    environment:
      - WHISPER__MODEL=small
      - WHISPER__LANGUAGE=auto
    ports:
      - "8000:8000"
```

Also uncomment the volumes section:
```yaml
volumes:
  whisper-models:
```

**Step 2:** Add to your `.env`:
```
WHISPER_URL=http://whisper:8000/v1/audio/transcriptions
```

**Step 3:** Start the whisper service:
```bash
docker compose up -d whisper
docker compose restart teleemix
```

### Changing the Whisper model

The `small` model is recommended — it supports 99 languages including Dutch, English, and Arabic, and offers a good balance of speed and accuracy.

| Model | Size | Speed | Best for |
|---|---|---|---|
| `tiny` | ~75MB | Fastest | Quick tests, English only |
| `base` | ~145MB | Fast | Simple queries |
| `small` | ~460MB | Balanced | **Recommended** — multilingual |
| `medium` | ~1.5GB | Slow | High accuracy |
| `large-v3` | ~3GB | Slowest | Best accuracy, high resource use |

To change the model, update `WHISPER__MODEL` in `docker-compose.yml` and recreate:
```bash
docker compose up -d --force-recreate whisper
```

The model downloads automatically on first start.

---

## Song Recognition (AudD)

Song recognition uses [AudD](https://audd.io/) to identify songs from audio recordings.

### Setup

1. Sign up at [audd.io](https://audd.io/) — free, no payment required
2. Copy your API key from the dashboard
3. Add to your `.env`:
```
AUDD_API_KEY=your-key-here
```

**Free tier:** 100 song recognitions per month, which is plenty for personal use.

### Tips for best results

- Record at least 5-10 seconds of the song
- Hold your phone close to the speaker
- Avoid background noise
- The song must be in AudD's database (mainstream music works best)

---

## Per-user toggles

Users can enable or disable voice features individually via `/settings`:

- **🎤 Voice search** — toggle transcription on/off for your account
- **🎵 Song recognition** — toggle song recognition on/off for your account

If a feature's API key is not configured server-side, the toggle is shown but tapping it explains that the feature is not available.
