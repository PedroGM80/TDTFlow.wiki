# 🏗 Architecture

TDTFlow follows **Clean Architecture** principles with the **MVI (Model-View-Intent)** pattern. This structure ensures separation of concerns, testability, and maintainability across phone, tablet, and Android TV form factors.

## Layered Architecture Overview

```
┌──────────────────────────────────────────────────────────────────┐
│ :app  (Presentation)                                             │
│ Jetpack Compose · ViewModels (MVI) · Hilt · PlaybackService      │
├──────────────────────────────────────────────────────────────────┤
│ :domain  (Business Logic — pure Kotlin/JVM, javax.inject)        │
│ UseCases · Domain Models · Repository interfaces · FilterLogic   │
├──────────────────────────────────────────────────────────────────┤
│ :data  (Data Layer)                                              │
│ Ktor · RepositoryImpl · ChannelMapper · Room · DataStore         │
└──────────────────────────────────────────────────────────────────┘
```

## Module Breakdown

### `:app` (Presentation)

The Android module responsible for the UI and user interaction.

**Key components**

- Compose UI screens (mobile, TV, favourites, options)
- ViewModels following the MVI pattern
- Hilt dependency injection setup
- `PlaybackService` (Media3 `MediaSessionService`)
- `TdtPlayer` / `PlayerController` wrapping ExoPlayer and CastPlayer
- Typed `Route` sealed class for Compose Navigation type-safety

**Key files**

```
app/src/main/java/.../
├── MainActivity.kt          # Phone entry point
├── TvActivity.kt            # TV entry point (auto-launched)
├── di/                      # Hilt AppModule
├── navigation/              # Routes (typed), AppNavGraph
├── player/                  # TdtPlayer, PlayerController, PlayerState
├── service/                 # PlaybackService (MediaSessionService)
└── ui/
    ├── components/          # Shared composables
    ├── favorites/
    ├── mobile/              # PortraitLayout, LandscapeFullscreenPlayer, …
    ├── options/             # ThemeSection, LanguageSection, BufferSection, …
    └── tv/                  # TvChannelBrowser, TvCategorySelector, …
```

### `:domain` (Business Logic)

Pure Kotlin/JVM module with **no Android dependencies** (only `javax.inject`).

**Key components**

- **UseCases** — `GetChannelsUseCase`, `AddFavoriteUseCase`, `RemoveFavoriteUseCase`, `GetNowPlayingUseCase`, …
- **Domain Models** — `Channel`, `ChannelCategory`
- **Repository interfaces** — `ChannelRepository`, `FavoritesRepository`, `EpgRepository`
- **Trackers** — `BrokenChannelTracker` interface
- **`ChannelFilterLogic`** — Filter + search algorithm shared by mobile and TV ViewModels

**Benefits**

- Easy to test (no Android context required)
- Reusable across UI surfaces (mobile / TV)
- Clear business-logic separation

### `:data` (Data Layer)

Implements repositories and manages all data access.

**Key components**

- **Ktor HTTP client** for the remote API
- `ChannelMapper` + `MapperConstants` translating DTOs to domain models
- **Room** database (`ChannelDao`, `ChannelEntity`) for caching
- **DataStore Preferences** for user settings, favourites and player buffer mode
- **Repository implementations** — `ChannelRepositoryImpl`, `FavoritesRepositoryImpl`, `MockEpgRepositoryImpl`
- **FallbackChannels** — 100+ hardcoded TV + radio entries used when the API is unreachable
- `BrokenChannelTrackerImpl`

**Key files**

```
data/src/main/java/.../
├── di/                      # NetworkModule (Hilt)
├── remote/                  # Ktor client, TdtApi, ChannelMapper, MapperConstants
├── local/                   # Room database, ChannelDao, ChannelEntity
├── repository/              # ChannelRepositoryImpl, FavoritesRepositoryImpl,
│                            # MockEpgRepositoryImpl
├── fallback/                # FallbackChannels (100+ hardcoded)
├── BrokenChannelTrackerImpl
└── OptionsDataStore         # DataStore-backed preferences
```

## MVI Pattern

Each ViewModel exposes a **single `StateFlow<UiState>`** and processes user actions through `onIntent()`:

```kotlin
viewModel.onIntent(TdtIntent.SelectChannel(channel))
viewModel.onIntent(TdtIntent.FilterByCategory(ChannelCategory.SPORTS))
viewModel.onIntent(TdtIntent.Search("cope"))
viewModel.onIntent(TdtIntent.ToggleShowBrokenChannels)
```

State is composed reactively from multiple source flows using `combine`:

```kotlin
// Channels + category + search + brokenUrls + playerState → single TdtUiState
combine(filteredChannels, playerController.currentChannel, selectedCategory, ...) { ... }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), TdtUiState())
```

### How MVI Works

```
User Action → Intent → ViewModel → new State → UI renders
(click)       (Input)   (Process)   (Output)    (Display)
```

### Available Intents (excerpt)

- `SelectChannel(channel)` — Select a channel to play
- `FilterByCategory(category)` — Filter by content category
- `Search(query)` — Search for channels / stations
- `ToggleFavorite(channelId)` — Add / remove from favourites
- `ToggleShowBrokenChannels` — Show or hide broken channels
- `RevalidateChannels` — Re-test all channels marked broken
- `SetTheme(theme)` / `SetLanguage(language)` / `SetBufferMode(mode)` — Persistent preferences

## Radio Detection

Streams are classified at the data layer using a multi-layer heuristic:

```kotlin
// 1. Ambit name (e.g. "Musicales", "Populares")
val isRadioAmbit  = ambitName.contains("Music", ignoreCase = true) || ...

// 2. Channel name patterns
val isRadioName   = name.contains("Radio", ignoreCase = true) || name == "LOS40" || ...

// 3. Stream format
val isRadioFormat = format == "aac" || format == "mp3"

// 4. Manual override from repository (highest priority)
val finalIsRadio  = isRadioManual ?: (isRadioAmbit || isRadioName || isRadioFormat)
```

## Background Playback

```
User selects channel
  → PlayerController.selectChannel(channel)
  → TdtPlayer.play(url, channelName, channelLogo, isRadio)
  → ExoPlayer.setMediaSource() + prepare() (skipped when Cast is active)
  → context.startService(PlaybackService)
  → MediaSession wraps the active player (ExoPlayer or CastPlayer)
  → System notification with channel name + controls
  → Audio continues when the app is backgrounded
```

## Google Cast

```
User taps Cast button
  → CastPlayer created with TdtMediaItemConverter
  → onCastSessionAvailable → TdtPlayer.sessionPlayer = castPlayer
  → PlaybackService.switchPlayer(castPlayer)
  → MediaSession.player switched to CastPlayer
  → TdtPlayer.isCastActive = true; CastPlayer listener attached

User selects channel (Cast active)
  → TdtPlayer.play() routes MediaItem to CastPlayer only
  → TdtMediaItemConverter.toMediaQueueItem():
       STREAM_TYPE_LIVE + UNKNOWN_DURATION (live edge, no DVR freeze)
       MIME type from mediaItem (HLS → application/x-mpegurl,
                                 MP3 → audio/mpeg, AAC → audio/aac)
       MEDIA_TYPE_MOVIE / MUSIC_TRACK metadata for correct TV UI

Cast session ends
  → TdtPlayer.sessionPlayer = null → isCastActive = false
  → PlaybackService.switchPlayer(exoPlayer) restores local playback
  → ExoPlayer.setMediaItem(lastCastItem) using custom dataSourceFactory
       (correct User-Agent, timeouts, cross-protocol redirects)
```

## Data Flow

### Fetching Channels

```
1. UI calls:        viewModel.onIntent(TdtIntent.LoadChannels)
2. ViewModel calls: getChannelsUseCase()
3. UseCase calls:   channelRepository.getChannels()
4. Repository:      parallel fetch from Ktor + Room cache
5. Merge:           remote + cached + manual overrides (radio flag)
6. If remote fails: fallback to hardcoded channels
7. UseCase returns: List<Channel>
8. ViewModel:       updates uiState
9. UI:              observes StateFlow, recomposes
```

### Saving Favourites

```
1. UI calls:        viewModel.onIntent(TdtIntent.ToggleFavorite(channelId))
2. UseCase calls:   favoritesRepository.toggleFavorite(channelId)
3. DataStore:       persists favourite to device storage
4. Repository emits updated favourites set
5. ViewModel:       updates uiState
6. UI:              updates favourite indicator
```

## Dependency Injection with Hilt

```kotlin
@HiltViewModel
class TdtViewModel @Inject constructor(
    private val getChannelsUseCase: GetChannelsUseCase,
    private val playerController: PlayerController,
    private val favoritesRepository: FavoritesRepository
) : ViewModel()
```

**Hilt modules**

- `AppModule` — application-wide bindings
- `NetworkModule` — Ktor client, JSON, API
- Repository / UseCase bindings via `@Binds` and `@Provides`

## Testing Strategy

Each layer is covered by tests:

| Module        | Test files                                                                                                    | Highlights                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `:app` (unit) | `TdtViewModelTest`, `ChannelFilterLogicTest`, `OptionsMenuViewModelTest`, `FavoritesViewModelTest`            | MVI intent handling, reactive state, filter combinations         |
| `:app` (UI)   | `MobileScreenTest`, `FavoritesScreenTest`, `OptionsMenuScreenTest`                                            | Compose integration with locale-safe `getString()` assertions    |
| `:domain`     | `GetChannelsUseCaseTest`, `AddFavoriteUseCaseTest`, `RemoveFavoriteUseCaseTest`, `ChannelTest`                | UseCase contracts                                                |
| `:data`       | `ChannelRepositoryImplTest`, `ChannelMapperTest`, `FavoritesRepositoryImplTest`, `ChannelCacheTest`, …        | Parallel fetch, radio classification, deduplication, fallback    |

Shared **test fixtures** (`FakeChannelsRepository`, `FakeFavoritesRepository`, `FakeBrokenChannelTracker`, `TestChannels`) live in a shared `testFixtures` source set, eliminating duplication between unit and instrumented tests.

## Summary

- **Clean Architecture** keeps concerns separated
- **MVI pattern** provides predictable state management
- **Hilt** enables type-safe dependency injection
- **Media3 + Cast** powers local and remote playback through a unified `PlayerController`
- **Offline-first** through hardcoded fallback channels and Room caching
- **Multi-form-factor** via a single domain + data layer shared by mobile and TV UIs
