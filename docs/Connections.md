# Account connections

Open **Settings → Connections** to launch Discord, Steam or Spotify using the installed app’s current session. If the app is missing, use the website links. Facebook opens in your browser. Opening a service does not give Z Media Suite account access.

## Spotify

Use **Settings → Connections** to open Spotify separately. Spotify playback stays in its own app. Never paste a Spotify token into Z Media Suite. Sign in and listen in Spotify. This shortcut is unofficial.

## MyAnimeList access tokens

- **Processing → Screenshots & text → Import from MyAnimeList** previews up to 500 titles from the selected list. Review before saving.

Use only an access token issued for the selected service. The field clears after submission. Clear your clipboard if you copied the token.

## Authorize MyAnimeList in a browser instead

1. Add your approved MyAnimeList client ID in **Settings → Connections**. Use a public client registered with the callback `http://127.0.0.1:7319/oauth/mal/callback`. Leave port 7319 available.
2. Open **Processing → Screenshots & text → Import from MyAnimeList**, choose a list and select **Sign in with MyAnimeList**. If your browser blocks the new tab, use the authorization link.
3. Approve the request on MyAnimeList, return to the app and read the list. Review the titles before importing.

## Share

- **Share → Social** lets you copy text and open Discord or Steam. To post to a channel you manage, use a dedicated incoming webhook and confirm the message. Keep the webhook private.
- **Share → Media servers** exports NFO or JSON. To search Jellyfin or Emby, enter your server URL and a dedicated revocable API key. Use HTTPS outside localhost.

Never enter account passwords, Discord user tokens or client secrets in the suite. **Full offline mode** disables these connections.
