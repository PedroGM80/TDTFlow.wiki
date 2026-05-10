# 👨‍💻 Development Guide

This guide is for developers who want to contribute to TDTFlow or understand the development workflow.

## Setting Up Your Development Environment

### Prerequisites

- **Android Studio** — Ladybug or newer
- **JDK 21** — required by Gradle 9 / Android Gradle Plugin 9.2
- **Git** — for cloning and version control
- **Android SDK** — installed with Android Studio

### Clone & Setup

```bash
git clone https://github.com/PedroGM80/TDTFlow.git
cd TDTFlow

# Verify JDK 21 is selected:
# Android Studio → File → Project Structure → SDK Location
```

### Initial Build

```bash
./gradlew clean
./gradlew test               # All unit tests
./gradlew assembleDebug      # Build debug APK
./gradlew installDebug       # Install on connected device
```

## Project Structure

```
TDTFlow/
├── app/                                # Presentation Layer
│   └── src/
│       ├── main/java/.../
│       │   ├── MainActivity.kt          # Phone entry point
│       │   ├── TvActivity.kt            # TV entry point (auto-launched)
│       │   ├── di/                      # Hilt AppModule
│       │   ├── navigation/              # Routes (typed), AppNavGraph
│       │   ├── player/                  # TdtPlayer, PlayerController, PlayerState
│       │   ├── service/                 # PlaybackService (MediaSessionService)
│       │   └── ui/
│       │       ├── components/          # ChannelCard, VideoPlayer, …
│       │       ├── favorites/
│       │       ├── mobile/              # MobileScreen + Portrait/Landscape layouts
│       │       ├── options/             # OptionsMenuScreen + sections
│       │       └── tv/                  # TvScreen + TV components
│       └── testFixtures/java/...        # Shared fakes for unit + instrumented tests
│
├── domain/                              # Pure Kotlin business logic
│   └── src/main/java/.../
│       ├── model/                       # Channel, ChannelCategory
│       ├── repository/                  # Repository interfaces
│       ├── usecase/                     # GetChannels, AddFavorite, GetNowPlaying …
│       ├── tracker/                     # BrokenChannelTracker interface
│       └── ChannelFilterLogic
│
└── data/                                # Data layer
    └── src/main/java/.../
        ├── di/                          # NetworkModule (Hilt)
        ├── remote/                      # Ktor client, TdtApi, ChannelMapper, MapperConstants
        ├── local/                       # Room database, ChannelDao, ChannelEntity
        ├── repository/                  # ChannelRepositoryImpl, FavoritesRepositoryImpl,
        │                                # MockEpgRepositoryImpl
        ├── fallback/                    # FallbackChannels (100+ hardcoded)
        ├── BrokenChannelTrackerImpl
        └── OptionsDataStore             # DataStore-backed preferences
```

## Code Structure & Patterns

### ViewModels with MVI

Every screen has a ViewModel that:

- Exposes a `StateFlow<UiState>` observed by Compose UI
- Provides an `onIntent()` function for user actions
- Composes state from multiple flows using `combine` + `stateIn(WhileSubscribed(5_000))`
- Updates state through UseCase calls

```kotlin
@HiltViewModel
class TdtViewModel @Inject constructor(
    private val getChannelsUseCase: GetChannelsUseCase,
    private val playerController: PlayerController,
    private val favoritesRepository: FavoritesRepository
) : ViewModel() {

    val uiState: StateFlow<TdtUiState> = combine(
        filteredChannels,
        playerController.currentChannel,
        selectedCategory,
        searchQuery,
        brokenUrls
    ) { channels, current, category, query, broken ->
        TdtUiState(/* … */)
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), TdtUiState())

    fun onIntent(intent: TdtIntent) {
        when (intent) {
            is TdtIntent.SelectChannel    -> playerController.selectChannel(intent.channel)
            is TdtIntent.FilterByCategory -> selectedCategory.value = intent.category
            is TdtIntent.Search           -> searchQuery.value = intent.query
            is TdtIntent.ToggleFavorite   -> toggleFavorite(intent.channelId)
            else                          -> /* … */
        }
    }
}
```

### Composable Screens

Use Compose for all UI and a **typed `Route` sealed class** for navigation:

```kotlin
@Composable
fun MobileScreen(viewModel: TdtViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    PortraitLayout(
        state = state,
        onIntent = viewModel::onIntent
    )
}
```

### Repository Pattern

Repositories abstract data sources and live in `:data`. The contract is defined in `:domain`:

```kotlin
// :domain
interface ChannelRepository {
    suspend fun getChannels(): List<Channel>
    fun observeChannels(): Flow<List<Channel>>
}

// :data
@Singleton
class ChannelRepositoryImpl @Inject constructor(
    private val api: TdtApi,
    private val dao: ChannelDao,
    private val fallback: FallbackChannels,
    private val mapper: ChannelMapper
) : ChannelRepository {
    override suspend fun getChannels(): List<Channel> = try {
        mapper.merge(remote = api.fetch(), cached = dao.getAll())
    } catch (e: Exception) {
        fallback.channels
    }
}
```

## Workflow

### Making Changes

1. Create a feature branch
   ```bash
   git checkout -b feature/my-feature
   ```
2. Make your changes following the existing code style
3. Add tests for any new functionality
4. Run the full test suite:
   ```bash
   ./gradlew :app:test
   ./gradlew :domain:test
   ./gradlew :data:test
   ./gradlew :app:connectedAndroidTest
   ```
5. Run Lint:
   ```bash
   ./gradlew lint
   ```
6. Build and install:
   ```bash
   ./gradlew assembleDebug installDebug
   ```
7. Commit & push:
   ```bash
   git commit -m "feat: description of changes"
   git push origin feature/my-feature
   ```
8. Open a Pull Request, link related issues, and wait for CI checks

### CI / CD Pipeline (GitHub Actions)

On every push / PR:

1. **Lint** — Codacy SARIF + Android Lint
2. **Unit tests** + **JaCoCo** coverage upload
3. **Release AAB** with keystore signing (`master` / `develop` / tags only)

All checks must pass before merging.

## Testing Guidelines

### Unit Testing — `:domain` & `:data`

Pure Kotlin tests for UseCases, mappers, and repositories:

```kotlin
@Test
fun `radio detection prefers manual override`() = runTest {
    val dto = channelDto(format = "hls", isRadioManual = true)
    val channel = ChannelMapper.toDomain(dto)
    assertTrue(channel.isRadio)
}
```

### ViewModel Testing — `:app` (unit)

Use **Turbine** + **Coroutines Test** to verify state emissions:

```kotlin
@Test
fun `selecting a category filters the channel list`() = runTest {
    val vm = TdtViewModel(fakeGetChannels, fakePlayerController, fakeFavorites)

    vm.uiState.test {
        awaitItem() // initial
        vm.onIntent(TdtIntent.FilterByCategory(ChannelCategory.SPORTS))
        assertEquals(ChannelCategory.SPORTS, awaitItem().selectedCategory)
    }
}
```

### Compose UI Testing — `:app` (instrumented)

```kotlin
@Test
fun mobileScreen_displaysChannelGrid() {
    composeTestRule.setContent { MobileScreen(viewModel = fakeViewModel) }

    composeTestRule
        .onNodeWithText("La 1")
        .assertIsDisplayed()
        .performClick()
}
```

Reusable **test fakes** (`FakeChannelsRepository`, `FakeFavoritesRepository`,
`FakeBrokenChannelTracker`) and **fixtures** (`TestChannels`) live in the shared
`testFixtures` source set to eliminate duplication between unit and instrumented tests.

## Code Style

### Naming Conventions

- **Classes / Interfaces** — PascalCase (`ChannelViewModel`, `ChannelRepository`)
- **Functions / Variables** — camelCase (`getChannels()`, `selectedChannel`)
- **Constants** — UPPER_SNAKE_CASE (`DEFAULT_TIMEOUT`)

### Kotlin Best Practices

- Prefer `val` over `var`
- Use extension functions for small utilities
- Use **data classes** for models and **sealed classes** for restricted hierarchies
- Use coroutines + Flow instead of threads or callbacks

### Compose Best Practices

- Split large composables into smaller, focused ones
- Hoist state; pass lambdas instead of callback objects
- Use `remember` and `derivedStateOf` correctly
- Use stable keys in `LazyColumn` / `LazyGrid`

## Debugging

### Logcat

```bash
adb logcat | grep TDTFlow
adb logcat *:E       # errors only
```

### Player

```bash
adb logcat | grep -i "exoplayer\|media3\|cast"
```

### DataStore

```bash
adb shell run-as <package> cat files/datastore/preferences.pb
```

## Common Tasks

### Add a New Feature

1. Create a UseCase in `:domain`
2. Implement / extend a Repository in `:data`
3. Add UI screen + ViewModel in `:app`
4. Add an `Intent` and update `onIntent()` handling
5. Write tests at each layer

### Add a New Dependency

1. Update `gradle/libs.versions.toml`
2. Reference the alias in the relevant `build.gradle.kts`
3. Sync Gradle, run tests

### Fix a Bug

1. Write a failing test that reproduces the bug
2. Fix the code
3. Verify the test passes and re-run the full suite
4. Open a PR with a clear description and link the issue

## Resources

- [[Architecture]] — Architecture deep dive
- [[Features]] — Complete feature list
- [[Troubleshooting]] — Common issues & solutions

## Getting Help

- Check existing GitHub issues
- Review recent pull requests for examples
- Open a new issue with reproduction steps and `adb logcat` output

Happy coding! 🚀
