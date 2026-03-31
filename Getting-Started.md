# 🚀 Getting Started

## Prerequisites

Before you can build and run TDTFlow, make sure you have the following installed:

- **Android Studio** - Ladybug or newer
- **JDK 21** - Required by Gradle 9
- **Android Device / Emulator** - API 24 or higher

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/pedrogm/tdtflow.git
cd tdtflow
```

### 2. Build the Debug APK

```bash
./gradlew assembleDebug
```

This will compile the app in debug mode, useful for testing and development.

### 3. Install on Device/Emulator

```bash
./gradlew installDebug
```

This command will automatically build and install the app on your connected device or running emulator.

### 4. Run All Tests

```bash
./gradlew test
```

This runs all unit tests in the project to ensure everything is working correctly.

## Project Structure

The TDTFlow project is organized into three main modules following **Clean Architecture**:

```
TDTFlow/
├── app/           # Presentation layer (Jetpack Compose UI, ViewModels, Hilt config)
├── domain/        # Business logic (UseCases, Domain Models, Repository interfaces)
├── data/          # Data layer (Ktor client, DataStore, Repository implementations, Fallback data)
└── gradle/        # Gradle configuration and build scripts
```

### Module Responsibilities

- **:app** - UI Layer with Compose, ViewModels, dependency injection setup
- **:domain** - Pure Kotlin business logic with no Android dependencies
- **:data** - Data sources, network requests, local persistence

## Running the App

After installing, the app will appear in your launcher. You can:

1. **Launch from Android Studio** - Run → Select device → Run 'app'
2. **Launch from Device** - Find TDTFlow in your app drawer
3. **Test on Emulator** - AVD Manager → Create device (API 24+) → Run

## Development Workflow

### Making Changes

1. Edit files in the appropriate module (app, domain, or data)
2. Run unit tests: `./gradlew test`
3. Build and test: `./gradlew installDebug`
4. Use Android Studio's **Logcat** to debug and view logs

### Common Gradle Commands

| Command | Purpose |
|---------|---------|
| `./gradlew assembleDebug` | Build debug APK |
| `./gradlew installDebug` | Build and install on device |
| `./gradlew test` | Run all unit tests |
| `./gradlew lint` | Run static code analysis |
| `./gradlew clean` | Clean build artifacts |

## Testing Android Auto

To test the Android Auto integration:

1. Enable **Developer options** in the Android Auto phone app
2. Connect your phone via USB to your computer
3. Launch the **Desktop Head Unit (DHU)** from Android Studio or manually:

```bash
$ANDROID_HOME/extras/google/auto/desktop-head-unit
```

The DHU will connect to your device and let you interact with the app in a car environment.

## Troubleshooting

- **Gradle sync errors?** - Check that JDK 21 is set in Android Studio (File → Project Structure → SDK Location)
- **Build fails?** - Try `./gradlew clean` followed by `./gradlew assembleDebug`
- **Install fails?** - Ensure developer mode is enabled on your device and it's connected via USB

See [[Troubleshooting]] for more common issues.

## Next Steps

- Explore the [[Architecture]] guide to understand the codebase structure
- Check [[Development]] for contribution guidelines
- Review [[Features]] for a comprehensive feature list