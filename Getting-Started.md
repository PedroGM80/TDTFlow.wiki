# 🚀 Getting Started

## Prerequisites

Before you can build and run TDTFlow, make sure you have the following installed:

- **Android Studio** — Ladybug or newer
- **JDK 21** — Required by Gradle 9 / Android Gradle Plugin 9
- **Android device or emulator** — API 24 or higher
- **(Optional) Android TV emulator** — to test the TV UI
- **(Optional) Chromecast device** — to test Google Cast

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PedroGM80/TDTFlow.git
cd TDTFlow
```

### 2. Build the Debug APK

```bash
./gradlew assembleDebug
```

This compiles the app in debug mode — useful for testing and development.

### 3. Install on Device / Emulator

```bash
./gradlew installDebug
```

Automatically builds and installs the app on your connected device or running emulator.

### 4. Run the Tests

```bash
./gradlew :app:test                # ViewModel, filter logic, options
./gradlew :domain:test             # UseCases
./gradlew :data:test               # Repository, mapper, cache, merge
./gradlew :app:connectedAndroidTest  # Compose UI tests (device / emulator)
./gradlew jacocoTestReport         # Aggregate JaCoCo XML + HTML report
./gradlew lint                     # Android Lint + Codacy analysis
```

## Project Structure

The TDTFlow project is organised into three main modules following Clean Architecture:

```
TDTFlow/
├── app/      # Presentation layer (Compose UI, ViewModels, Hilt, PlaybackService)
├── domain/   # Business logic (Pure Kotlin · UseCases · Domain Models · Repository interfaces)
├── data/     # Data layer (Ktor · Room · DataStore · ChannelMapper · FallbackChannels)
└── gradle/   # Gradle configuration and build scripts
```

### Module Responsibilities

- **`:app`** — UI layer with Compose, ViewModels, Hilt setup, navigation, player and `PlaybackService`
- **`:domain`** — Pure Kotlin business logic with no Android dependencies
- **`:data`** — Data sources, network requests (Ktor), local persistence (Room + DataStore), fallback data

## Running the App

After installing, the app appears in your launcher. You can:

- **Launch from Android Studio** — Run → Select device → Run `app`
- **Launch from device** — Find _TDTFlow_ in your app drawer
- **Test on Android TV** — Connect an Android TV device or start an Android TV emulator (API 24+). The app **automatically launches `TvActivity`** when `UI_MODE_TYPE_TELEVISION` is detected.

### Testing Google Cast

1. Connect your test device and a Chromecast (or Cast-compatible Smart TV) to the **same Wi-Fi network**.
2. Open the app and start playing any channel.
3. Tap the **Cast button** in the player header.
4. Select the target receiver — playback is routed to the Cast session.

## Development Workflow

### Making Changes

1. Edit files in the appropriate module (`app`, `domain`, or `data`)
2. Run unit tests: `./gradlew test`
3. Build and install: `./gradlew installDebug`
4. Use Android Studio's Logcat to inspect runtime behaviour

### Common Gradle Commands

| Command                                | Purpose                                |
| -------------------------------------- | -------------------------------------- |
| `./gradlew assembleDebug`              | Build debug APK                        |
| `./gradlew installDebug`               | Build and install on device            |
| `./gradlew test`                       | Run all unit tests                     |
| `./gradlew :app:connectedAndroidTest`  | Run Compose UI tests on device         |
| `./gradlew jacocoTestReport`           | Aggregate coverage report              |
| `./gradlew lint`                       | Run Android Lint + Codacy SARIF        |
| `./gradlew clean`                      | Clean build artifacts                  |

## CI / CD

The GitHub Actions pipeline runs on every push / pull request:

1. **Lint** (Codacy SARIF + Android Lint)
2. **Unit tests** + JaCoCo coverage upload
3. **Release AAB** with keystore signing (master / develop / tag builds only)

## Quick Troubleshooting

- **Gradle sync errors?** — Check that JDK 21 is selected in Android Studio (File → Project Structure → SDK Location).
- **Build fails?** — Try `./gradlew clean` followed by `./gradlew assembleDebug`.
- **Install fails?** — Ensure USB debugging is enabled and the device is connected.
- **App opens on phone but not TV?** — Confirm the device reports `UI_MODE_TYPE_TELEVISION`; otherwise the phone UI is launched.

See [[Troubleshooting]] for an in-depth issue list.

## Next Steps

- Explore the [[Architecture]] guide to understand the codebase structure
- Check [[Development]] for contribution guidelines
- Review [[Features]] for the comprehensive feature list
