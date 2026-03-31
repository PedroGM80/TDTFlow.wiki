# 🏗 Architecture

TDTFlow follows **Clean Architecture** principles with the **MVI (Model-View-Intent)** pattern. This structure ensures separation of concerns, testability, and maintainability.

## Layered Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│ :app (Presentation Layer)                                   │
│ UI Components (Jetpack Compose) • ViewModels • Hilt Setup  │
├─────────────────────────────────────────────────────────────┤
│ :domain (Business Logic - Pure Kotlin/JVM)                 │
│ UseCases • Domain Models • Repository Interfaces           │
├─────────────────────────────────────────────────────────────┤
│ :data (Data Layer)                                          │
│ Ktor Client • DataStore • Repository Implementations       │
│ Fallback Data • Network & Local Persistence                │
└─────────────────────────────────────────────────────────────┘
```

## Module Breakdown

### :app (Presentation Module)

Responsible for the UI layer and user interaction handling.

**Key Components:**
- **Compose UI Screens** - All user interfaces built with Jetpack Compose
- **ViewModels** - Each screen has a ViewModel managing UI state
- **Hilt Dependency Injection** - Setup and provision of dependencies
- **Car Integration** - Android Auto and Automotive OS services

**Key Files:**
- `ui/screens/` - Individual screen composables
- `viewmodel/TdtViewModel.kt` - Main screen ViewModel with MVI pattern
- `TdtCarScreen.kt` - Android Auto implementation
- `TdtMediaService.kt` - MediaLibraryService for car platforms

### :domain (Business Logic Module)

Pure Kotlin/JVM module with **no Android dependencies**.

**Key Components:**
- **UseCases** - Application business logic
  - `GetChannelsUseCase` - Fetch and filter channels
  - `SearchChannelsUseCase` - Search functionality
  - `ToggleFavoriteUseCase` - Manage favorites
  
- **Domain Models** - Core business objects
  - `Channel` - TV channel representation
  - `RadioStation` - Radio station representation
  - `ChannelCategory` - Channel categorization
  
- **Repository Interfaces** - Contract for data access
  - `ChannelRepository` - Channels and metadata
  - `PreferencesRepository` - User settings

**Benefits:**
- Easy to test (no Android context needed)
- Reusable in other platforms (backend, CLI, etc.)
- Clear business logic separation

### :data (Data Layer)

Implements repositories and manages all data access.

**Key Components:**
- **Ktor HTTP Client** - Network requests for channel lists
- **DataStore Preferences** - Persistent user settings and favorites
- **Repository Implementations**
  - `ChannelRepositoryImpl` - Real channel data
  - `PreferencesRepositoryImpl` - Preferences management
  
- **Fallback Data** - 50+ hardcoded channels for offline resilience
- **Error Handling** - Network failures, retries, fallbacks

**Key Files:**
- `repository/` - Repository implementations
- `remote/` - Ktor API client
- `local/` - DataStore access
- `fallback/` - Hardcoded fallback channels

## MVI Pattern

TDTFlow uses the **Model-View-Intent** pattern for predictable state management.

### How MVI Works

```
User Action → Intent → ViewModel → new State → UI renders
    (click)   (Input)   (Process)    (Output)   (Display)
```

### Example Flow

```kotlin
// 1. User clicks a channel (View)
Button(onClick = { 
    viewModel.onIntent(TdtIntent.SelectChannel(channel))
})

// 2. ViewModel receives Intent
fun onIntent(intent: TdtIntent) {
    when (intent) {
        is TdtIntent.SelectChannel -> selectChannel(intent.channel)
    }
}

// 3. UseCase is executed, new State is created
private fun selectChannel(channel: Channel) {
    viewModel.uiState.update { currentState ->
        currentState.copy(selectedChannel = channel)
    }
}

// 4. UI observes StateFlow and recomposes
val state by viewModel.uiState.collectAsStateWithLifecycle()
ChannelPlayer(state.selectedChannel)
```

### Available Intents

- **SelectChannel(channel)** - Select a channel to play
- **SelectRadioStation(station)** - Select a radio station
- **FilterByCategory(category)** - Filter by content category
- **Search(query)** - Search for channels/stations
- **ToggleFavorite(channelId)** - Add/remove from favorites
- **ToggleTheme(theme)** - Change theme setting
- **SetLanguage(language)** - Change language
- **RetryBrokenChannel(channelId)** - Retry a failed channel

## State Management

Each ViewModel exposes a single `StateFlow<UiState>`:

```kotlin
data class TdtUiState(
    val allChannels: List<Channel> = emptyList(),
    val selectedChannel: Channel? = null,
    val filteredChannels: List<Channel> = emptyList(),
    val favorites: Set<String> = emptySet(),
    val searchQuery: String = "",
    val selectedCategory: ChannelCategory? = null,
    val theme: Theme = Theme.SYSTEM,
    val language: Language = Language.ES,
    val isLoading: Boolean = false,
    val error: String? = null
)
```

The UI observes this state using `collectAsStateWithLifecycle()` and automatically recomposes when state changes.

## Dependency Injection with Hilt

Hilt provides automatic dependency injection:

```kotlin
@HiltViewModel
class TdtViewModel @Inject constructor(
    private val getChannelsUseCase: GetChannelsUseCase,
    private val preferencesRepository: PreferencesRepository
) : ViewModel() {
    // ViewModel implementation
}
```

**Hilt Modules:**
- `RepositoryModule` - Provides repository implementations
- `UseCaseModule` - Provides UseCase instances
- `ClientModule` - Provides Ktor client
- `DataStoreModule` - Provides DataStore

## Data Flow

### Fetching Channels

```
1. UI calls: viewModel.onIntent(TdtIntent.LoadChannels)
2. ViewModel calls: getChannelsUseCase.invoke()
3. UseCase calls: channelRepository.getChannels()
4. Repository tries: ktor HTTP request
5. If fails → Returns: fallback hardcoded channels
6. UseCase returns: List<Channel>
7. ViewModel updates: uiState with new channels
8. UI observes: new state and recomposes
```

### Saving Favorites

```
1. UI calls: viewModel.onIntent(TdtIntent.ToggleFavorite(channelId))
2. ViewModel calls: toggleFavoriteUseCase.invoke(channelId)
3. UseCase calls: preferencesRepository.toggleFavorite(channelId)
4. Repository: Updates DataStore
5. DataStore persists: Favorite to device storage
6. Repository emits: Updated favorites set
7. ViewModel updates: uiState
8. UI observes: new favorites and updates indicators
```

## Media Playback Architecture

The `TdtPlayer` singleton manages media playback across all platforms:

```
TdtPlayer (singleton ExoPlayer instance)
├── Phone UI → Compose PlayerView
├── TV UI → Compose TV PlayerView
├── Android Auto → TdtMediaService (MediaLibrarySession)
├── Automotive OS → TdtCarScreen (CarAppService)
└── Notifications → MediaSession controls
```

**Key Points:**
- Single ExoPlayer instance prevents memory leaks
- MediaSession bridges player to car platforms
- Car platforms use MediaLibraryService and CarAppService
- Notifications show current playback with controls

## Testing Strategy

Each layer has testable components:

### Domain Layer (Unit Tests)
- Pure Kotlin, easy to test
- No mocks needed for simple logic

```kotlin
@Test
fun testSearchChannels() {
    val channels = listOf(channel1, channel2)
    val result = searchUseCase.invoke("test")
    assertEquals(1, result.size)
}
```

### Data Layer (Unit Tests)
- Test repository implementations
- Mock network calls
- Test fallback logic

### Presentation Layer (UI Tests)
- ViewModel tests with Turbine
- Verify state emission on intents
- Test UI interactions

## Summary

- **Clean Architecture** keeps concerns separated
- **MVI Pattern** provides predictable state management
- **Dependency Injection** via Hilt ensures flexibility
- **Single Responsibility** makes code maintainable
- **Testability** at all layers
- **Offline First** with fallback data
- **Multi-platform** via shared business logic