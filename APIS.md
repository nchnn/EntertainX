# EntertainX APIs and Streaming Sources

Overview of all external APIs, data endpoints, and streaming backends used in EntertainX.

---

## 1. Movies & TV Shows

### Active Implementation
* **The Movie Database (TMDB) API**
  * Base URL: `https://api.themoviedb.org/3`
  * Assets: `https://image.tmdb.org/t/p`
  * Purpose: Primary catalog metadata, genre indexing, trending lists, search queries, and backdrop/poster artwork.
  * Auth: Requires TMDB v3 API Key in `.env`.
* **VidRock API (Main 1 Server)**
  * Endpoints: `https://vidrock.to/api/movie/{id}` and `https://vidrock.to/api/tv/{id}/{s}/{e}`
  * Mirror: `https://vidrock.net/api/`
  * Purpose: Primary direct video stream resolver. Returns encrypted CDN payloads (Nova, Atlas, Orion, etc.).
  * Decryption: AES-256-GCM using standard 12-byte IV and 16-byte authentication tag.
* **VixSrc API (Main 2 Server)**
  * Endpoints: `https://vixsrc.to/api/movie/{id}` and `https://vixsrc.to/api/tv/{id}/{s}/{e}`
  * Purpose: Secondary direct stream resolver. Returns signed HLS master playlists supporting adaptive bitrates and multi-track audio.

### Documented Fallbacks & Secondary Sources
* **1Flex Embed Registry**: `https://api.viduki.net/embed_providers?site=1flex` (aggregates embed server templates).
* **Videasy / VidSrc**: `https://player.videasy.ws` and `https://data.vidsrc.sh` (WebAssembly-based ChaCha20 encrypted streams).
* **WatchFree Catalog**: `https://watchfree.win/api/search` and `https://watchfree.win/api/movies/popular`.
* **Torrent Fallbacks**: Stremio-compatible scrapers (`torrentio.strem.fun`, `comet.feels.legal`).
* **Subtitles**: `https://sub.vdrk.site`.

---

## 2. Music & Audio

### Active Implementation
* **JioSaavn API**
  * Base URL: `https://www.jiosaavn.com/api.php`
  * Purpose: Primary music catalogue search, track details, and full audio streaming.
  * Decryption: DES in ECB mode (`38346591` key) to decrypt `encrypted_media_url` tokens into direct CDN links (320 kbps and 160 kbps AAC).
* **Deezer Public API**
  * Base URL: `https://api.deezer.com`
  * Purpose: Secondary search fallback, album and single releases carousel, and artist profile metadata (banner, audience metrics).
  * Auth: Keyless public REST API.
* **LRCLIB API**
  * Base URL: `https://lrclib.net/api`
  * Endpoints: `/get` (exact match) and `/search` (fuzzy match).
  * Purpose: Synchronized lyrics engine providing millisecond-accurate `[mm:ss.xx]` line timings.
  * Auth: Keyless open API.

### Documented Fallbacks & Audio Ladders
* **Monochrome Tracks**: `https://tracks.monochrome.st` (keyless direct 24-bit / 96 kHz lossless FLAC streaming).
* **Tidal Community Proxies**: Hi-Fi community relays (`api.monochrome.tf`, QQDL / Lucida instances) for 16-bit / 44.1 kHz FLAC.
* **YouTube Music (InnerTube)**: Opus and AAC fallback streams via `yt-dlp` / `ytmusicapi`.
* **Karaoke / Syllable Sync**: `https://lrc.red` (Apple Music TTML syllable timestamps by ISRC) and `https://lyrics-api.boidu.dev` (BetterLyrics).

---

## 3. Browser Games

### Active Implementation
* **Selenite Games Catalog**
  * Endpoint: `GET https://selenite.cc/resources/games.json`
  * Purpose: Metadata catalog of 920+ playable games, genre tags, and directory identifiers.
  * Auth: Keyless, open CORS.
* **Selenite Game Runtimes**
  * Base URL: `https://selenite.cc/resources/semag/{directory}/index.html`
  * Purpose: Embedded runtime bundles loaded inside in-app `QWebEngineView`. Supports HTML5 canvas, Unity WebGL, Flash (Ruffle WASM), and retro console emulators (EmulatorJS).
* **Game Thumbnail CDNs**
  * Primary Mirror (1Tube): `https://www.1tube.org/games/semag/{directory}/{image}`
  * Upstream Source (Selenite): `https://selenite.cc/resources/semag/{directory}/{image}`
