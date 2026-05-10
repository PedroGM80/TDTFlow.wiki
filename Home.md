# 📺 Welcome to TDTFlow

**TDTFlow** is a production-quality Android application for streaming Spanish free-to-air television (TDT) and radio stations — **no account, no subscription**. Built with **Jetpack Compose**, **Clean Architecture**, and the **MVI pattern**, it delivers a native, fluid experience on every Android form factor: phone, tablet, and Android TV.

## Quick Navigation

- [[Getting Started|Getting-Started]] — How to build, run and test the app
- [[Features]] — Complete overview of all features
- [[Architecture]] — Deep dive into the app structure and design patterns
- [[Development]] — Guide for developers contributing to the project
- [[Troubleshooting]] — Common issues and solutions

## Key Features

- 🎬 **100+ TDT TV channels** — National (La 1, La 2, 24h, Clan, Teledeporte, TRECE), regional (TV3, ETB, Canal Sur, Aragón TV, IB3…) and thematic
- 📻 **50+ radio stations** — Cadena SER, COPE, RNE, Onda Cero, LOS40, Rock FM, Kiss FM, Europa FM, Cadena Dial, Radio Marca, and more
- ▶️ **HLS & MP3/AAC streaming** via AndroidX Media3 / ExoPlayer
- 🔊 **Background playback** with `PlaybackService` (Media3 `MediaSessionService`) and persistent media notification
- 📡 **Google Cast** — stream to Chromecast and Cast-compatible Smart TVs (Sony Bravia, etc.) via Media3 Cast
- 🪟 **Picture-in-Picture** — phone playback continues in a floating window when you leave the app
- 🛡 **Offline resilience** — 50+ hardcoded fallback channels (TV + radio) when the remote API is unreachable
- 🔍 **Real-time search** with 300 ms debounce and **8 category filters**
- 📺 **Now Playing** — current programme title via EPG integration on the player overlay
- ⚠️ **Broken channel detection** — auto-marking after 8-second buffering timeout or playback error
- ⭐ **Persistent favourites** — DataStore-backed, with JSON import / export via Storage Access Framework
- 🎨 **Material 3 + dynamic colour** (Monet on Android 12+), TV Material 3 on Android TV
- 🌍 **Multilingual** — Spanish (default), English, Catalan + System language
- 📱 **Multi-Platform** — Phone (portrait + landscape), Tablet, Android TV
- ♿ **Accessibility** — TalkBack-friendly with semantic content descriptions

## Project Structure

```
TDTFlow/
├── app/      # Presentation layer (Compose UI, ViewModels, Hilt, PlaybackService)
├── domain/   # Business logic (Pure Kotlin · UseCases · Domain Models · Repository interfaces)
├── data/     # Data layer (Ktor · Room · DataStore · ChannelMapper · FallbackChannels)
└── gradle/   # Gradle configuration
```

## Development Stack

| Category      | Technology                              |
| ------------- | --------------------------------------- |
| Language      | Kotlin 2.3.20 (K2 compiler)             |
| Build         | Android Gradle Plugin 9.2.0             |
| UI            | Jetpack Compose + Material 3 BOM        |
| TV UI         | TV Material 3                           |
| DI            | Hilt / javax.inject                     |
| Media         | AndroidX Media3 / ExoPlayer 1.10.0      |
| Cast          | Media3 Cast + MediaRouter               |
| Networking    | Ktor (client + serialization)           |
| Image loading | Coil                                    |
| Persistence   | Room + DataStore Preferences            |
| Architecture  | Clean Architecture + MVI                |
| Min / Target  | API 24 / 35                             |

## Getting Help

- Check the [[Troubleshooting]] page for common issues
- Review [[Architecture]] for design patterns and module breakdown
- See [[Development]] for contribution guidelines

---

_Developed with ❤️ for the Android community_
