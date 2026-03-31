# ✨ Features

## 📡 Content & Streaming

### TV Channels
- **100+ TDT Channels** covering all major Spanish broadcasters
  - National channels (La 1, La 2, TRECE, 24h, Clan, Teledeporte)
  - Regional channels (TV3, ETB, Canal Sur, Aragón TV, and more)
  - Thematic channels across various genres

### Radio Stations
- **40+ Radio Stations** including:
  - Music: LOS40, Europa FM, Flaix FM, Rock FM
  - News: Cadena SER, COPE
  - And many more!

### Streaming Technology
- **HLS & MP3/AAC streaming** powered by AndroidX Media3 / ExoPlayer
- High-quality audio and video playback
- Adaptive bitrate streaming for optimal performance

### Offline Resilience
- **50+ Hardcoded Fallback Channels** ensure the app works even when the remote source is unreachable
- Automatic fallback when primary streams are unavailable
- Continuous service reliability

## 🧠 Smart Functionality

### Category Filtering
- Filter content by category:
  - General
  - News
  - Sports
  - Kids
  - Entertainment
  - Regional
  - Music
- Quick category switching for easy navigation

### Real-Time Search
- **Instant search** across all channels and stations
- Debounced search to minimize recompositions and improve performance
- Search by channel name, station name, or keywords

### Broken Channel Detection
- **Automatic channel health monitoring** - detects which streams are unplayable
- Visual indicators show channel status
- One-tap retry to re-test problematic channels
- Helps identify and work around service issues

### Persistent Favorites
- **Save your favorite channels** for quick access
- Favorites are stored securely using DataStore
- Restored automatically across app sessions
- Organize your most-watched content

### Persistent Preferences
- **Theme Support**: Light, Dark, or System (follows device settings)
- **Language Support**: Spanish, English, and Catalan
- All preferences backed by DataStore for reliability
- Seamless restoration after app updates

## 🖥 Multi-Platform UI

The app adapts intelligently to different device types and orientations:

### 📱 Phone
- **Portrait & Landscape layouts** optimized for single-hand use
- **Fullscreen player** with intuitive controls
- Swipe gestures for brightness and volume control
- Responsive grid adapts to screen size

### 📰 Tablet
- **Adaptive grid layout** taking advantage of larger screens
- Optimized for landscape use
- Side-by-side content and player
- Master-detail layouts for better navigation

### 📺 Android TV
- **D-pad/remote optimized** interface
- TV Material Design 3 with focus glow effects
- Scale animations for visual feedback
- Leanback launcher integration
- Easy navigation with remote controls

### 🚗 Android Auto
- **MediaLibraryService integration** for seamless car integration
- Full channel and station artwork displayed on car's infotainment system
- Current channel title and category shown
- Steering wheel media controls support
- Steering-wheel optimized MediaSession controls

### 🏎 Automotive OS
- **Native Automotive OS support** with CarAppService
- Full channel list with search capabilities
- **NowPlayingScreen** showing current playback status
- Real-time player state updates
- Car-specific UI following Material guidelines

## 🎨 Design

### Material Design 3
- Modern, clean interface following Google's Material Design 3
- **Dynamic color** on Android 12+ (matches system theme)
- Consistent component styling across the app

### Consistent Artwork
- **Channel logos** loaded via Coil image library
- Universal logo display across all UI surfaces
- **Letter-avatar fallback** when logos are unavailable
- Professional appearance across all screens

### Smooth Transitions
- **Animated content transitions** using AnimatedContent
- **Visibility animations** with AnimatedVisibility
- Fluid visual feedback for all interactions
- Polished user experience throughout

### Multilingual Support
- **Spanish, English, and Catalan** localization
- Seamless language switching
- Proper text handling for each language
- Regional content respect

## 🎥 Media Playback

### Advanced Video Controls
- Play/pause controls with visual feedback
- Seek bar for precise navigation
- Current time and duration display
- Fullscreen mode support

### Audio Features
- Stereo audio playback support
- Volume control integration
- Audio focus handling for proper background behavior

## 🔄 Synchronization & Updates

### Automatic Channel Updates
- Regular updates to channel and station lists
- Ensures you always have the latest available content
- Seamless background updates

### Robust Error Handling
- Graceful fallback when services are unavailable
- Clear error messages to users
- Automatic retry mechanisms

---

**All features work seamlessly across all supported Android versions and devices!**