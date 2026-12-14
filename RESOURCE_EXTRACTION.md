# Technical Resource Extraction and API Architecture Guide

This document explains where EntertainX acquires its media resources and how it extracts, decrypts, and streams content across Movies & TV, Music, and Games.

---

## 1. Movies & TV Shows Module

### A. Metadata and Catalog
* **Source**: The Movie Database (TMDB) REST API (`https://api.themoviedb.org/3`).
* **Acquisition Method**:
  * Utilizes a standard TMDB v3 API key configured in `.env`.
  * Queries endpoints such as `/trending/all/day`, `/movie/{id}`, `/tv/{id}`, and `/search/multi` to retrieve titles, overviews, release dates, genre IDs, and artwork paths.
  * Image assets are resolved via TMDB CDN (`https://image.tmdb.org/t/p/{size}{path}`).

### B. Video Stream Decryption & Extraction
The application stores zero video files locally. Instead, it extracts direct, playable HLS (`.m3u8`) and MP4 video streams from third-party streaming CDNs.

#### 1. VidRock Resolver (Main 1 Server)
* **Source**: VidRock CDN clusters (`https://vidrock.to` and mirror `https://vidrock.net`).
* **Extraction Flow**:
  1. The client issues a `GET` request to `https://vidrock.to/api/movie/{tmdb_id}` (or `https://vidrock.to/api/tv/{tmdb_id}/{season}/{episode}`).
  2. Required headers include `Referer: https://vidrock.to/` and `Origin: https://vidrock.to`.
  3. The API responds with a JSON map of CDN servers (e.g., Nova, Atlas, Orion, Lyra) where each stream URL is a Base64URL-encoded ciphertext string.
* **Decryption Process**:
  * Cipher: **AES-256-GCM**.
  * Secret Key: `7f3e9c2a8b5d1f4e6a9c3b7d2e5f8a1c4b6d9e2f5a8c1b4d7e9f2a5c8b1d4e7f` (extracted from the compiled frontend script `vidrock.to/assets/index-*.js`).
  * Payload Structure:
    * First 12 bytes: Initialization Vector (IV / nonce).
    * Middle bytes: Ciphertext.
    * Final 16 bytes: GCM authentication tag.
  * Decryption yields a direct `.m3u8` or `.mp4` stream link.
  * HLS links are preflighted with an HTTP GET request to verify `#EXTM3U` validity before playback begins.

#### 2. VixSrc Resolver (Main 2 Server)
* **Source**: VixSrc media network (`https://vixsrc.to`).
* **Extraction Flow**:
  1. Requests metadata via `GET https://vixsrc.to/api/movie/{tmdb_id}` with headers spoofing a browser `User-Agent` and matching `Referer`.
  2. The endpoint returns a relative embed path containing initial video tokens:
     ```json
     { "src": "/embed/{video_id}?token={token}&expires={expires}&lang=en&skin=vixsrc" }
     ```
  3. The app fetches the embed HTML page (`https://vixsrc.to{src}`) and uses regex to extract the inline script object:
     ```javascript
     window.masterPlaylist = {
       params: { 'token': '...', 'expires': '...', 'asn': '' },
       url: 'https://vixsrc.to/playlist/{video_id}'
     };
     ```
  4. It constructs the signed master playlist URL:
     `{url}?token={token}&expires={expires}`
  5. The resulting HLS playlist URL supports multi-bitrate adaptive streaming and multi-language audio tracks.

---

## 2. Music & Audio Module

### A. Audio Stream Extraction (JioSaavn Reverse Engineering)
* **Source**: JioSaavn internal mobile API (`https://www.jiosaavn.com/api.php`) and content delivery servers (`https://aac.saavncdn.com`).
* **Acquisition Method**:
  1. **Mobile Endpoint Emulation**: Calls `api.php` with parameters mimicking an Android device (`__call=search.getResults`, `ctx=android`, `api_version=4`, `_format=json`).
  2. **Geo-Restriction Bypass**: Requests include Indian proxy headers (`X-Forwarded-For: 49.36.0.1` and `X-Real-IP: 49.36.0.1`) to prevent CDN bitrate throttling outside India.
  3. **DES Cipher Decryption**:
     * Each track object contains an `encrypted_media_url` field.
     * Cipher: **DES** in **ECB mode** with PKCS5 padding.
     * Hardcoded Secret Key: `38346591` (UTF-8 bytes).
     * Decrypting this string returns a base CDN link (typically default 96 kbps or 160 kbps).
  4. **320 kbps Bitrate Rewriting**:
     * If the API metadata flags `320kbps: "true"`, the application applies a regex substitution:
       `_(48|96|160|320)\.(mp4|aac|mp3)` -> `_320.\2`
     * This rewrites the CDN URL to fetch the full 320 kbps high-bitrate AAC file directly.

### B. Catalog Discovery and Artist Profiles
* **Source**: Deezer Public API (`https://api.deezer.com`).
* **Acquisition Method**:
  * Unauthenticated, keyless REST queries (`/search/album`, `/search/artist`, `/search?q=`).
  * Used as a supplementary discovery engine to retrieve high-resolution album artwork, artist banners, follower counts, and global chart trends.
  * When a user selects a Deezer search item, EntertainX automatically queries JioSaavn in the background using the track name and artist to resolve a direct 320 kbps stream.

### C. Synchronized Lyrics Engine
* **Source**: LRCLIB API (`https://lrclib.net/api`).
* **Acquisition Method**:
  * Queries `https://lrclib.net/api/search` and `https://lrclib.net/api/get` with track title, artist name, and duration.
  * Parses standard LRC timestamp strings (`[mm:ss.xx]`) into integer milliseconds.
  * Connects to PySide6 `QMediaPlayer.positionChanged` signals to dynamically highlight and auto-scroll lyrics in sync with playback.

---

## 3. Browser Games Module

### A. Catalog and Metadata Index
* **Source**: Selenite game repository (`https://selenite.cc/resources/games.json`).
* **Acquisition Method**:
  * A single unauthenticated GET request fetches a catalog of over 920 games.
  * Each entry includes the game title, asset directory slug, image filename, and genre/engine tags (`unity`, `flash`, `emulator`, `action`, etc.).

### B. Thumbnail Artwork CDNs
* **Primary Source**: 1Tube mirror CDN (`https://www.1tube.org/games/semag/{directory}/{image}`).
* **Upstream Source**: Selenite CDN (`https://selenite.cc/resources/semag/{directory}/{image}`).
* **Nomenclature**: The asset path uses `semag` (the word "games" reversed), a web filter evasion convention preserved across mirror networks.

### C. Game Runtimes and Desktop Playback
* **Source**: Selenite embedded runtime bundles (`https://selenite.cc/resources/semag/{directory}/index.html`).
* **Acquisition & Execution**:
  * Games are executed directly inside the desktop window using PySide6 `QWebEngineView` (Chromium web engine).
  * WebEngine capabilities enabled: WebGL, hardware-accelerated 2D canvas, WebAssembly (WASM), Gamepad API, and LocalStorage for saving game progress.
  * Supported runtime formats:
    * **HTML5 Canvas / JS**: Pure browser games (e.g., 2048, Geometry Dash WebDash).
    * **Unity WebGL**: Compiled `.wasm` and `.data` packages loaded via UnityLoader.
    * **Ruffle WASM**: Adobe Flash emulation compiling SWF assets in real-time.
    * **EmulatorJS**: Libretro emulator cores (GBA, SNES, NES, N64) running inside WebAssembly.
