# Access Control

Teleemix relies on Telegram's built-in access control rather than maintaining its own allowlist. This keeps things simple and lets Telegram handle the security layer.

## How it works by default

Only users who know your bot's username can message it. Since Telegram bots are not discoverable by default, keeping your bot token private is the primary security measure.

## Restricting access via @BotFather

You can configure your bot's privacy settings directly through [@BotFather](https://t.me/BotFather):

1. Open Telegram and message @BotFather
2. Send `/mybots`
3. Select your bot
4. Go to **Bot Settings**

### Useful settings

**Group Privacy**
Controls what your bot can see in group chats. By default bots can only see messages that mention them directly. Leave this enabled for privacy.

**Allow Groups**
Disable this if you want the bot to only respond to private messages (recommended for personal use).

**Inline Mode**
Leave disabled unless you specifically want inline functionality.

## Keeping your bot private

The simplest way to restrict access is to never share your bot's username or token publicly. Anyone who can't find your bot can't use it.

If you want to share the bot with family or friends, just share the bot's Telegram username with them directly.

## Admin-level restrictions

Some settings in Teleemix can only be configured by the server admin (via `.env`):

- **`DEEMIX_BITRATE_LOCK=true`** — prevents users from changing download quality
- **`DEEMIX_ARL`** — only the admin can set the initial ARL (users can update it via `/updatearl` if they have access)

## Further reading

- [Telegram Bot documentation — Privacy Mode](https://core.telegram.org/bots/features#privacy-mode)
- [Telegram Bot documentation — Bot Settings](https://core.telegram.org/bots/features#bot-settings)
