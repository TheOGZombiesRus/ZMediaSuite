# Network controls

**Settings → Network → Connection lab** models one host with a fresh counter. Choose the service, a simulated response time and normal replies, HTTP 429 or HTTP 503. No provider receives test traffic. Advanced limits require acknowledgement and allow 1–240 shared requests per hour, a per-service cap per host and custom spacing. The active profile counts earlier requests across profiles in this process. Faster settings may lead to throttling, costs or account restrictions. Check your provider terms first. Select **Restore recommended** and save to reset all network limits.

Settings → Network controls automatic metadata searches. Default 10 requests per scan (range 1–30) and 3 per loose file or entire release folder (range 1–3). The smaller remaining budget wins. A MAL miss followed by a TVmaze match and a TVmaze aliases call consumes three. A repeated URL served by the 24-hour cache uses zero. The same label is searched once per provider per scan. Manual searches have no file association and still use the shared limiter.

The application process defaults to 60 outgoing service calls per rolling hour across profiles and spaces starts by at least 250 ms. Catalog traffic also has a persistent profile counter using the selected hourly limit. Service spacing is an additional constraint. The process-wide counter resets on exit. Other computers, copies of the app and users sharing a public IP can consume provider capacity. There is no guaranteed unthrottled speed. The limiter controls requests, not media-transfer bandwidth. It does not govern external browser links, WebRTC, file copies, local playback, operating-system traffic or external model downloads.

| Service | Published guidance and application policy |
|---|---|
| [TVmaze](https://www.tvmaze.com/api) | The API specifies at least 20 calls per 10 seconds per IP, with a possible 429. Allow 650 ms between starts, up to 16 starts in ten seconds. |
| [MyAnimeList](https://myanimelist.net/apiconfig/references/api/v2) | No guaranteed numeric quota verified. Wait two seconds per host. Use your approved client and follow its terms. One-time OAuth token and list requests also count. |
| [TMDB](https://developer.themoviedb.org/docs/rate-limiting) | The legacy 40 per ten seconds rule was retired. The upper bound may change. Use a conservative 350 ms interval. |
| [MyMemory](https://mymemory.translated.net/doc/usagelimits.php) | Anonymous allowance of 5,000 characters per day. Cap at 4,500 per profile per rolling day with two seconds between calls. |
| [Discord](https://docs.discord.com/developers/topics/rate-limits) | The webhook limits are dynamic. Space checks and confirmed sends by 1.1 seconds, honor Retry-After, retry_after and depleted bucket reset headers. No automatic repost. |
| Jellyfin and Emby | Server-specific capacity. One second per host, only on request. Check with the server owner. |
| RSS and Atom | Manual only. At least 15 minutes per subscription and three seconds between feed checks per profile. |

Provider errors can pause that service for longer. Rate-limited requests are not retried automatically. The counters cover metadata and supported service calls. The app does not scan the web for alternative endpoints, rotate keys or change IPs to evade limits. These are local safeguards, not a license to redistribute provider data.
