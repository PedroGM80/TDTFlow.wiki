# 👨‍💻 Development Guide

This guide is for developers who want to contribute to TDTFlow or understand the development workflow.

## Setting Up Your Development Environment

### Prerequisites

- **Android Studio** - Ladybug or newer
- **JDK 21** - Download from Oracle or use a package manager
- **Git** - For cloning and version control
- **Android SDK** - Installed with Android Studio

### Clone & Setup

```bash
# Clone the repository
git clone https://github.com/PedroGM80/TDTFlow.git
cd TDTFlow

# Verify JDK 21 is selected
# In Android Studio: File → Project Structure → JDK Location
```

### Initial Build

```bash
# Sync Gradle dependencies
./gradlew sync

# Run all tests
./gradlew test

# Build debug APK
./gradlew assembleDebug

# Install on connected device
./gradlew installDebug
```

## Project Structure

```
TDTFlow/
├── app/                    # Presentation Layer
│   ├── src/main/kotlin/
│   │   ├── ui/
│   │   │   ├── screens/    # Composable screens
│   │   │   └── components/ # Reusable UI components
│   │   ├── viewmodel/      # ViewModels with MVI pattern
│   │   └── MainActivity.kt # App entry point
│   └── src/test/
│
├── domain/                 # Business Logic Layer (Pure Kotlin)
│   ├── src/main/kotlin/
│   │   ├── usecase/        # Business operations
│   │   └── model/          # Domain models
│   └── src/test/
│
├── data/                   # Data Layer
│   ├── src/main/kotlin/
│   │   ├── repository/     # Repository implementations
│   │   ├── remote/         # Network (Ktor)
│   │   ├── local/          # DataStore persistence
│   │   └── fallback/       # Hardcoded fallback data
│   └── src/test/
│
└── gradle/                 # Build scripts
```

## Code Structure & Patterns

### ViewModels with MVI

Every screen has a ViewModel that:
1. Exposes a `StateFlow<UiState>` for UI observation
2. Provides `onIntent()` function for user actions
3. Updates state through UseCase calls

**Example:**

```kotlin
@HiltViewModel
class ChannelViewModel @Inject constructor(
    private val getChannelsUseCase: GetChannelsUseCase
) : ViewModel() {
    
    private val _uiState = MutableStateFlow(ChannelUiState())
    val uiState: StateFlow<ChannelUiState> = _uiState.asStateFlow()
    
    fun onIntent(intent: ChannelIntent) {
        when (intent) {
            is ChannelIntent.LoadChannels -> loadChannels()
            is ChannelIntent.SelectChannel -> selectChannel(intent.channel)
        }
    }
    
    private fun loadChannels() {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            val channels = getChannelsUseCase()
            _uiState.update { it.copy(channels = channels, isLoading = false) }
        }
    }
}
```

### Composable Screens

Use Compose for all UI:

```kotlin
@Composable
fun ChannelsScreen(viewModel: ChannelViewModel = hiltViewModel()) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    
    Column {
        ChannelList(
            channels = state.channels,
            onChannelClick = { channel ->
                viewModel.onIntent(ChannelIntent.SelectChannel(channel))
            }
        )
    }
}
```

### Repository Pattern

Repositories abstract data sources:

```kotlin
interface ChannelRepository {
    suspend fun getChannels(): List<Channel>
    suspend fun searchChannels(query: String): List<Channel>
}

@Singleton
class ChannelRepositoryImpl @Inject constructor(
    private val remoteDataSource: RemoteDataSource,
    private val localDataSource: LocalDataSource
) : ChannelRepository {
    override suspend fun getChannels(): List<Channel> {
        return try {
            remoteDataSource.fetchChannels()
        } catch (e: Exception) {
            localDataSource.getFallbackChannels()
        }
    }
}
```

## Workflow

### Making Changes

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make your changes**:
   - Edit files in the appropriate module
   - Follow the existing code style
   - Add tests for new functionality

3. **Test locally**:
   ```bash
   ./gradlew test                    # Unit tests
   ./gradlew :app:test              # ViewModel tests
   ./gradlew :domain:test           # UseCase tests
   ./gradlew :data:test             # Repository tests
   ```

4. **Run Lint**:
   ```bash
   ./gradlew lint
   ```

5. **Build Debug APK**:
   ```bash
   ./gradlew assembleDebug
   ./gradlew installDebug
   ```

6. **Test on Device**:
   - Verify features work correctly
   - Check for crashes in Logcat
   - Test different screen sizes

7. **Commit & Push**:
   ```bash
   git add .
   git commit -m "feat: description of changes"
   git push origin feature/my-feature
   ```

8. **Create Pull Request**:
   - Describe your changes
   - Link relevant issues
   - Wait for CI checks to pass

### CI/CD Pipeline

On every push, GitHub Actions runs:
1. **Lint** - Code style checks
2. **Tests** - Unit tests in all modules
3. **Build** - Debug APK compilation

All checks must pass before merging.

## Testing Guidelines

### Unit Testing

Test UseCases and Repositories (domain & data layers):

```kotlin
@Test
fun testSearchChannels() {
    val channels = listOf(
        Channel("1", "La 1", "tvnacional"),
        Channel("2", "Test Channel", "test")
    )
    
    val useCase = SearchChannelsUseCase(mockRepository)
    val result = useCase("test")
    
    assertEquals(1, result.size)
    assertEquals("Test Channel", result[0].name)
}
```

### ViewModel Testing

Test state emissions and intents:

```kotlin
@Test
fun testSelectChannel() = runTest {
    val viewModel = ChannelViewModel(mockUseCase)
    
    viewModel.onIntent(ChannelIntent.SelectChannel(channel))
    
    viewModel.uiState.test {
        assertEquals(channel, awaitItem().selectedChannel)
    }
}
```

### UI Testing

Test Compose layouts and interactions (manual or automated):

```kotlin
@Test
fun testChannelListDisplays() {
    composeTestRule.setContent {
        ChannelsScreen(viewModel)
    }
    
    composeTestRule
        .onNodeWithText("La 1")
        .assertIsDisplayed()
        .performClick()
}
```

## Code Style

### Naming Conventions

- **Classes/Interfaces**: PascalCase
  - `class ChannelViewModel`
  - `interface ChannelRepository`

- **Functions/Variables**: camelCase
  - `fun getChannels()`
  - `val selectedChannel: Channel`

- **Constants**: UPPER_SNAKE_CASE
  - `const val DEFAULT_TIMEOUT = 5000`

### Kotlin Best Practices

- Use val over var when possible
- Use extension functions for utility operations
- Use data classes for models
- Use sealed classes for restricted hierarchies
- Avoid null pointers with nullable types
- Use coroutines instead of threads

### Compose Best Practices

- Split large composables into smaller pieces
- Use remember for state
- Pass lambdas instead of callbacks when possible
- Use Modifiers correctly (chain them)
- Key parameters when in lists

## Debugging

### Using Logcat

```bash
# View all logs
adb logcat

# Filter by app
adb logcat | grep "TDTFlow"

# Filter by log level
adb logcat *:E  # Only errors
```

### Android Studio Debugger

1. Set breakpoints in code (click on line number)
2. Run app in debug mode: Run → Debug 'app'
3. Logcat shows breakpoint hits
4. Use step over, step into, step out to navigate
5. Inspect variables in Variables tab

### Database Inspector

```bash
# View DataStore contents
adb shell
run-as com.example.tdtflow
cat /data/data/com.example.tdtflow/files/datastore/preferences.pb
```

## Common Tasks

### Add a New Feature

1. Create UseCase in domain module
2. Create Repository in data module
3. Implement UI Screen in app module
4. Add ViewModel with MVI pattern
5. Add tests at each layer
6. Update navigation if needed

### Add a New Dependency

1. Update `build.gradle.kts`
2. Sync Gradle in Android Studio
3. Run tests to ensure compatibility

### Fix a Bug

1. Create a test that reproduces the bug
2. Fix the code
3. Verify the test passes
4. Run full test suite
5. Create PR with bug fix

## Resources

- [[Architecture]] - Architecture deep dive
- [[Features]] - Complete feature list
- [[Troubleshooting]] - Common issues & solutions

## Getting Help

- Check existing issues on GitHub
- Review pull requests for examples
- Ask questions in GitHub Discussions
- Review the code comments

---

**Happy coding! 🚀**