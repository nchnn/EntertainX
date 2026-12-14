# EntertainX Class Presentation Script

This script is structured for an oral presentation with visual cues, spoken dialogue, and technical Q&A defense.

---

## Slide 1: Title and High-Level Concept

* **Visual Cue**: Show the EntertainX home interface running in dark mode.
* **Speaking Time**: ~45 seconds

### Spoken Script:
> "Good day everyone. Today I will present EntertainX, a unified desktop entertainment center built with Python and PySide6 Qt.
> 
> The core engineering challenge of this project was simple: how do you deliver a full multi-media application containing movies, high-definition music, and retro and web games without hosting servers, paying for expensive streaming bandwidth, or maintaining backend storage?
> 
> The answer lies in reverse engineering public and semi-public APIs, client emulation, and on-the-fly cryptographic stream decryption. In this presentation, I will walk you through exactly where EntertainX gets its data and how it extracts resources in real time."

---

## Slide 2: Movies & TV Streaming Pipeline

* **Visual Cue**: Show a movie card, clicking play, and stream resolving in the player.
* **Speaking Time**: ~1.5 minutes

### Spoken Script:
> "Let us start with Movies and Television. Our media layer is divided into two distinct responsibilities: metadata discovery and video stream resolution.
> 
> For metadata, search, and posters, we integrate directly with The Movie Database, or TMDB REST API. This gives us official titles, genre tags, and high-resolution posters.
> 
> But TMDB does not host video files. When a user clicks 'Play', our desktop client talks directly to streaming CDNs via two custom resolvers:
> 
> First is our primary resolver, VidRock. When we query VidRock with a TMDB ID, it returns encrypted stream payloads for several CDN mirrors like Nova and Atlas. To extract the actual video URL, we reverse-engineered their client bundle and extracted their encryption scheme. The payload is encrypted using AES-256 in GCM mode. Our Python adapter extracts the 12-byte initialization vector, runs AES-GCM verification, and decrypts the payload into a direct HLS playlist or MP4 link.
> 
> Second is our fallback resolver, VixSrc. For this provider, our client requests embed metadata, extracts an inline JavaScript session object called window.masterPlaylist, and dynamically signs a temporary HLS master playlist URL with security tokens.
> 
> The result: the application never hosts a single gigabyte of video, yet streams full HD adaptive video directly through our PySide6 player."

---

## Slide 3: Music Streaming & Real-Time Decryption

* **Visual Cue**: Show the Music tab playing a song with the live lyrics scrolling.
* **Speaking Time**: ~1.5 minutes

### Spoken Script:
> "Next is the Music module. Our goal here was to provide full-length 320 kilobits-per-second audio alongside real-time time-synced lyrics.
> 
> To achieve this, we reverse engineered JioSaavn's internal mobile API. 
> 
> JioSaavn enforces geo-fencing and blocks desktop scrapers. We bypass this at the HTTP layer by injecting Indian proxy headers, specifically X-Forwarded-For and X-Real-IP, while mimicking an Android mobile user agent.
> 
> When track metadata arrives, the audio URL is not readable text. It is an encrypted string. By inspecting the mobile application's decompiled routines, we discovered that JioSaavn encrypts media URLs using DES in Electronic Codebook or ECB mode, with a hardcoded static key: '38346591'.
> 
> Our adapter decrypts this payload in Python using the Cryptography library. Once decrypted, we inspect the song bitrate. If the API indicates 320 kbps availability, we use a regex pattern to rewrite the CDN URL from standard 160 kbps to the high-quality 320 kbps stream endpoint.
> 
> For synchronized lyrics, we connect to LRCLIB, an open community database. We fetch time-stamped line data and map millisecond markers directly to PySide6 QMediaPlayer signals. As the audio position updates every 50 milliseconds, our UI auto-scrolls and highlights the exact active line."

---

## Slide 4: Browser Games & Multi-Engine Sandboxing

* **Visual Cue**: Show the Games catalog grid and launch a game inside the embedded window.
* **Speaking Time**: ~1 minute

### Spoken Script:
> "Our third module is the Games center. Instead of opening an external browser like Chrome or Edge, EntertainX embeds a Chromium-based engine directly into the application window using PySide6's QWebEngineView.
> 
> Where do the games come from? We source our catalog from the Selenite open infrastructure. A single API call to their games catalog index gives us over 920 playable titles with category tags.
> 
> Thumbnail icons are routed through the 1Tube and Selenite CDNs using the 'semag' asset path, which is an industry convention using the word 'games' spelled backwards to bypass content filters.
> 
> What makes this technically compelling is the sheer variety of runtime engines supported inside our Qt WebEngine profile:
> 1. Pure HTML5 and Canvas games like 2048.
> 2. Unity WebGL exports running compiled WebAssembly.
> 3. Classic Flash games emulated using the Ruffle Rust-to-WebAssembly interpreter.
> 4. Retro console titles running through EmulatorJS, which compiles Libretro cores into WebAssembly.
> 
> Because we enable WebGL, hardware acceleration, and persistent LocalStorage, user save files and game states persist across desktop sessions."

---

## Slide 5: Engineering Challenges & Architecture Summary

* **Visual Cue**: Show a technical diagram or architecture summary slide.
* **Speaking Time**: ~1 minute

### Spoken Script:
> "To summarize our architectural takeaways:
> 
> 1. **Zero Infrastructure Cost**: The entire application operates client-side with zero dedicated servers. All content is indexed, resolved, and decrypted on the fly.
> 2. **Multi-Threading Safety**: Cryptographic operations, preflight network calls, and API queries run on background QThread worker pools so the desktop GUI never stutters or drops frames.
> 3. **Defensive Failovers**: Every domain has a fallback hierarchy. If VidRock fails, the player switches to VixSrc. If JioSaavn misses a track, Deezer metadata triggers a cross-catalog resolution ladder.
> 
> EntertainX proves that with proper API reverse engineering, cryptography, and modern Qt UI components, a desktop app can deliver an entertainment ecosystem comparable to commercial platforms at zero hosting cost.
> 
> Thank you, and I am now ready to answer any questions."

---

## Q&A Defense Cheat Sheet (Anticipated Questions & Answers)

### Question 1: "Isn't DES considered an outdated encryption cipher? Why does JioSaavn still use it?"
* **Answer**: "DES is cryptographically obsolete, but legacy content delivery systems frequently prioritize low CPU overhead on older Android devices over high security. Because the media URL itself is not personal user data, JioSaavn uses DES-ECB purely as access obfuscation rather than data privacy."

### Question 2: "Why use AES-GCM for VidRock instead of simpler AES-CBC?"
* **Answer**: "VidRock uses AES-256 in Galois/Counter Mode (GCM). GCM is an authenticated encryption mode that provides both confidentiality and data integrity through an appended 16-byte authentication tag. If any byte of the ciphertext or IV is modified in transit, decryption raises an authentication error immediately."

### Question 3: "How does the desktop app prevent the UI from freezing during stream decryption and network calls?"
* **Answer**: "In PySide6, long-running tasks on the main GUI thread lock up the event loop. We use a worker-thread architecture (`run_async` worker threads) with Qt signals and slots. The GUI requests the stream, displays a loading spinner, and the background thread handles network I/O and cryptographic calculations before emitting the playable URL back to the main thread."

### Question 4: "Why use PySide6 QWebEngineView for games instead of system web browsers?"
* **Answer**: "Spawning external web browsers breaks the desktop application experience and creates external window management issues. `QWebEngineView` embeds a full Chromium runtime inside the Qt widget tree, allowing us to enforce customized security policies, isolate audio, manage memory garbage collection when a game closes, and retain save states in a controlled local directory."
