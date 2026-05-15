# Getting Your Deezer ARL

The ARL (Application Request Link) is a long-lived authentication token from Deezer that Teleemix uses to log into your account and download music.

## What is the ARL?

The ARL is a cookie stored in your browser when you log into Deezer. It is approximately 190 characters long and typically lasts several months before expiring.

## How to get your ARL

### Method 1 — Browser Network tab (recommended)

1. Open [deezer.com](https://deezer.com) in your browser and log in
2. Open Developer Tools:
   - Chrome/Edge: Press `F12` or `Ctrl+Shift+I`
   - Firefox: Press `F12` or `Ctrl+Shift+I`
   - Safari: Enable developer menu in settings, then `Cmd+Option+I`
3. Go to the **Network** tab
4. Refresh the page (`F5`)
5. Click on any request to `deezer.com` in the list
6. In the right panel, look for **Request Headers**
7. Find the `Cookie:` header
8. Copy the value between `arl=` and the next `;`

### Method 2 — External guide

Follow this step-by-step guide with screenshots: [How to Get Your Deezer ARL](https://www.dumpmedia.com/deezplus/deezer-arl.html)

## Adding the ARL to Teleemix

### On first setup

Add it to your `.env` file:
```
DEEMIX_ARL=your_arl_here
```

### When it expires

Send `/updatearl` to the bot in Telegram. It will prompt you to send the new ARL, then:
1. Immediately re-logs into deemix with the new ARL
2. Updates the ARL in your `.env` file so it persists across restarts

## Troubleshooting

**"NotLoggedIn" errors** — your ARL has expired. Get a new one and use `/updatearl`.

**ARL looks too short** — make sure you copied the full value. It should be around 190 characters. The Network tab method is the most reliable way to get the complete token.

**ARL rejected** — make sure you're logged into the correct Deezer account and that your subscription is active.
