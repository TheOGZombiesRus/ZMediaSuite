# Sources and licenses

## Offline data

The compressed title index and example catalog are derived from [manami-project/anime-offline-database, release 2026-27](https://github.com/manami-project/anime-offline-database/releases/tag/2026-27). The source release reports 2026-07-04 and 41,537 entries. It aggregates records from multiple sources, including MyAnimeList, AniDB, AniList and Kitsu. The derived database is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) with individual contents under [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The full terms are in [licenses/anime-offline-database.txt](licenses/anime-offline-database.txt). These terms apply to the data independently of the app code.

The machine-readable derivative is distributed in full in `resources/catalog/anime-index.json.gz` and `resources/catalog/titles.json`. The first is UTF-8 JSON Lines compressed with gzip. Its first record carries upstream metadata. Following arrays contain identifier, primary name, synonyms, type, year, provider identifiers, episode count and airing status. `sorter.extra.build` projects these fields from an upstream JSONL release. The small example table adds language labels, selected spellings, curated examples and local translations. Data is provided without warranty. Names and trademarks belong to their respective owners. No affiliation or endorsement is implied.

## External services

- [Brave Search](https://brave.com/search/api/) is optional for inline links. A user-supplied API key and permission are required. Chiaki and Anime Filler Guide open externally. Movie highlights use the bundled Anime Offline Database median scores.

- [MyAnimeList official API](https://myanimelist.net/apiconfig/references/api/v2) is optional. Its use is subject to the account's API agreement and [site terms](https://myanimelist.net/about/terms_of_use). No API credentials are supplied.
- Additional series data, where chosen, is from [TVmaze](https://www.tvmaze.com/api) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Z Media Suite projects titles, years, aliases and identifiers, maps some regional aliases to languages and links each record to its source. Redistributed adaptations of that material must retain attribution and applicable share-alike terms.
- [MyMemory by Translated](https://mymemory.translated.net/) supplies individual translation suggestions on request under its [terms](https://mymemory.translated.net/terms-and-conditions) and [usage limits](https://mymemory.translated.net/doc/usagelimits.php). No bulk translator or resale of the API is included.
- IMDb search opens the official site. Users can import their own IMDb CSV. No IMDb dataset is distributed. Service links are for convenience and do not imply endorsement. Personal AniDB title files are imported by the user, subject to their authorization. Keep such imports and all live service caches out of public distributions.

- This product uses the TMDB API but is not endorsed or certified by TMDB. The TMDB logo is used for attribution. Regional provider data is supplied by [JustWatch](https://www.justwatch.com/) through [TMDB](https://developer.themoviedb.org/docs/faq). Review commercial licensing, branding and attribution obligations before public release or fundraising.
- Crunchyroll and HIDIVE are external destinations. No streaming license, login, subscription or service media is bundled.

## Software and art

React, React DOM, Scheduler, Lucide React and the Inter font are accompanied by license notices in `licenses/`. The Windows builds include the Python Software Foundation's embeddable CPython 3.13.12 distribution with a local module path adjustment, plus pymediainfo 8.0.0 and the bundled MediaInfo library. Their notices are in `runtime/LICENSE.txt`, `runtime/pymediainfo-8.0.0.dist-info/licenses/LICENSE` and `runtime/pymediainfo/License.html`. FFprobe is included in Full x64 and the optional decoder pack. Header and illustrative sample tiles are AI-generated artwork for this project. Tiles are illustrative placeholders, not official posters.


The Windows builds also contain [psutil](https://github.com/giampaolo/psutil) under its BSD license in `runtime/psutil-7.2.2.dist-info/LICENSE` on x64 and `runtime/psutil-7.0.0.dist-info/LICENSE` on x86. NSIS compiles the per-user installers. External players are optional. Original application code is governed by LICENSE. Third-party content and data retain their own licenses.

## Screenshot recognition and desktop window

- [Tesseract.js](https://github.com/naptha/tesseract.js) and Tesseract.js Core are distributed under Apache 2.0, with notices in licenses/tesseract.js.md and licenses/tesseract-core.txt. The English and Japanese trained data from [Tesseract](https://github.com/tesseract-ocr/tessdata_fast) are included via @tesseract.js-data/eng and @tesseract.js-data/jpn, 4.0.0_best_int. These OCR resources run locally.
- Windows packages contain Microsoft WebView2 SDK 1.0.3351.48 redistributable libraries. See licenses/WebView2-License.txt and licenses/WebView2-Notice.txt in Windows distributions. Windows supplies or separately installs the Evergreen Runtime. External applications remain subject to their publishers’ terms.


## Optional AI

[Ollama](https://ollama.com/) and [Qwen2.5](https://ollama.com/library/qwen2.5) are optional external software and model resources. No model weights or Ollama binaries are bundled. Review the selected model's license and publisher terms before using or redistributing it.

The DanMachi series records in resources/catalog/series-v1.json use the same credited anime-offline-database release, with extra aliases and edition labels. The derived data follows the same ODbL terms.

The community-v1.db derivative includes additional fields and source relationships from the same Anime Offline Database release. The same data terms apply.

## Windows x64 Inspector

The optional FFmpeg pack uses unmodified FFmpeg and FFprobe as separate executables with replaceable shared libraries from [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases), n8.1.4-49-gaa9f7a5289-20261226, LGPLv3. The downloaded ffmpeg-n8.1-latest-win64-lgpl-shared-8.1.zip has SHA-256 80b01360293b119e015f3158e4534f9100e86371ac56b1e013077aa2cea2ded1. See runtime/ffmpeg for the license, GPLv3 text, [upstream FFmpeg source](https://github.com/FFmpeg/FFmpeg/tree/aa9f7a5289) and FFmpeg-Builds build scripts. Run ffmpeg.exe -version for configuration. These tools are separately licensed. Their inclusion does not restrict replacement, modification or reverse engineering for debugging such modifications. No NVIDIA drivers or CUDA Toolkit are distributed.
