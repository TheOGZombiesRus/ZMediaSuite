# Account connections

Open **Settings → Connections** and select a service. Discord, Steam, Facebook and streaming sites use your normal browser. Sign in on the provider’s site. You can reuse that session when you open a link. Your account and watch history stay with the service.

## Import a MyAnimeList list

1. Add your approved MyAnimeList client ID in **Settings → Connections**. Use a public client registered with the callback `http://127.0.0.1:7319/oauth/mal/callback`. Leave port 7319 available.
2. Open **Import & export**, choose a list and select **Sign in with MyAnimeList**. If your browser blocks the new tab, use the authorization link.
3. Approve the request on MyAnimeList, return to the app and read the list. Review the titles before importing.

## Share

- **Share → Social** lets you copy text for Discord. To post to a channel you manage, use a dedicated incoming webhook and confirm the message. Keep the webhook private.
- **Share → Media servers** exports NFO or JSON. To search Jellyfin or Emby, enter your server URL and a dedicated revocable API key. Use HTTPS outside localhost.

Never enter account passwords or user tokens in the suite. **Full offline mode** disables these connections.
