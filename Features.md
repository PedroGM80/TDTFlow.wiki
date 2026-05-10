# ✨ Features

## 📡 Content & Streaming

### TV Channels

- **100+ TDT channels** covering all major Spanish broadcasters
- **National**: La 1, La 2, 24h, Clan, Teledeporte, TRECE
- **Regional**: TV3, ETB, Canal Sur, Aragón TV, IB3, and more
- **Thematic** channels across multiple genres

### Radio Stations

- **50+ radio stations** including:
  - **Music**: LOS40, Europa FM, Flaix FM, Rock FM, Kiss FM, Cadena Dial
  - **News & Talk**: Cadena SER, COPE, RNE, Onda Cero
  - **Sports**: Radio Marca
  - Regional Catalan and Andalusian stations
  - And many more!

### Streaming Technology

- **HLS** (TV) and **MP3 / AAC** (radio) playback powered by AndroidX **Media3 / ExoPlayer**
- Custom HTTP timeouts and cross-protocol redirect support
- High-quality, adaptive bitrate streaming

### Background Playback

- `PlaybackService` based on Media3 `MediaSessionService`
- Audio keeps playing when the app is minimised or the screen is off
- Persistent media notification with playback controls
- Full MediaSession integration

### Google Cast

- Stream to **Chromecast** and Cast-compatible Smart TVs (e.g. Sony Bravia) via **Media3 Cast** + `TdtMediaItemConverter`
- `STREAM_TYPE_LIVE` with correct MIME types for HLS / MP3 / AAC
- `UNKNOWN_DURATION` for unbounded live streams (no DVR freeze)
- Full channel-switch / seek / pause routing to the active Cast session
- Seamless ExoPlayer resume on Cast disconnect

### Picture-in-Picture

- Phone playback continues in a floating window when leaving the app
- Available from the player header

### Offline Resilience

- **50+ hardcoded fallback channels** (TV + radio) automatically used when the remote API is unreachable
- Ensures continuous service reliability without depending on a single source

## 🧠 Smart Functionality

### Category Filtering

8 category filters:

- General
- News
- Sports
- Kids
- Entertainment
- Regional
- Music
- Other

Quick chip-based category switching across all UI surfaces.

### Radio / TV Visual Separator

Channels are automatically classified as radio (by stream format, ambit name, or channel name) and displayed in a clearly separated section within each mixed-content category.

### Real-Time Search

- Instant search across all channels and stations
- **300 ms debounce** to minimise recompositions and improve performance
- Search by channel name or keyword

### Now Playing

- Current programme title displayed via EPG integration on the player overlay

### Broken Channel Detection

- Automatic marking after an **8-second buffering timeout** or a playback error
- Counter shown in the UI
- One-tap retry for individual channels
- Revalidate-all action from the options menu

### Persistent Favourites

- Stored in DataStore, restored across sessions
- Dedicated favourites screen
- **JSON import / export** via Android Storage Access Framework for easy backup and sharing

### Persistent Preferences

All settings backed by **DataStore Preferences**:

- **Theme**: Light / Dark / System
- **Language**: ES / EN / CA / System
- **Player buffer mode**: Fast / Balanced / Stable
- Show / hide broken channels toggle

## 🖥 Multi-Platform UI

The app adapts intelligently to different device types and orientations:

| Form factor                      | Layout                                                                                                                                          |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Phone portrait**               | TopAppBar · search · category chips · adaptive grid · player overlay                                                                            |
| **Phone landscape (playing)**    | Fullscreen immersive player · Aspect-ratio fit (no cropping) · Brightness/Volume gestures · Audio visualizer overlay for radio · PiP in header  |
| **Phone landscape (browsing)**   | Fullscreen channel grid · Minimalist tap-to-reveal overlay with transparency                                                                    |
| **Tablet**                       | Scaled portrait / landscape layout identical to phone                                                                                           |
| **Android TV**                   | TV Material 3 · Adaptive grid with centered cards · Focus glow · Scale animations                                                               |

- **Edge-to-edge** rendering via `enableEdgeToEdge()`; Scaffold padding adjusts automatically via window insets
- **Options panel** accessible on every form factor: theme, language, broken-channel toggle, revalidate action, player buffer mode

## 🎨 Design & Accessibility

### Material Design 3

- Modern, clean interface following Material 3
- **Dynamic colour (Monet)** on Android 12+
- Consistent component styling across the app

### Animations

- `AnimatedContent` with fade between Loading / Error / Empty / Grid states on all screens
- Press-scale animation on every channel card for tactile feedback

### Accessibility

- **TalkBack support** — `ChannelCard` uses `semantics(mergeDescendants = true)` with an explicit `contentDescription` announcing channel name, live status, and favourite state
- **Favourites badge** — circular background turns soft red when a channel is saved, ensuring the heart icon is always visible regardless of background colour

### Imagery

- Channel logos loaded via **Coil**
- Category-icon fallback when no logo is available

### Multilingual

- **Spanish** (default), **English**, **Catalan**, plus System default
- Declared in `locales_config.xml` for the Android 13+ system language picker

## 🎥 Media Playback

- Play / pause with visual feedback
- Aspect-ratio fit for TV streams (no cropping)
- Audio-focus handling for proper background behaviour
- Audio visualizer overlay for radio channels (landscape)
- Three player buffer modes (Fast / Balanced / Stable)

## 🔄 Synchronisation & Updates

- Parallel fetch + merge of remote and local data
- Automatic radio classification at the data layer
- Deduplication and fallback integrity guaranteed by unit tests
- Graceful fallback when remote services are unavailable

---

All features work seamlessly across all supported Android versions (API 24+) and form factors.
