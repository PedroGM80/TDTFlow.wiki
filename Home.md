# 📺 Welcome to TDTFlow

**TDTFlow** is a modern Android application for streaming Spanish free-to-air television (TDT) and radio stations — no subscription, no sign-up required. Built with **Jetpack Compose**, **Clean Architecture**, and **MVI**, it delivers a consistent, fluid experience across every Android form factor.

## Quick Navigation

- **[[Getting Started]]** - How to build, run and test the app
- **[[Features]]** - Complete overview of all features
- **[[Architecture]]** - Deep dive into the app structure and design patterns
- **[[Tech Stack]]** - Technologies and dependencies used
- **[[Development]]** - Guide for developers contributing to the project
- **[[Android Auto & Automotive OS]]** - Special features for car platforms
- **[[Troubleshooting]]** - Common issues and solutions

## Key Features

🎬 **100+ TV Channels** - National, regional, and thematic channels  
📻 **40+ Radio Stations** - Music, news, sports and more  
🎯 **Smart Search & Filtering** - Real-time search and category filtering  
⭐ **Favorites** - Save your favorite channels with DataStore  
🌙 **Multi-Theme Support** - Light, Dark, and System themes  
🌍 **Multilingual** - Spanish, English, and Catalan  
📱 **Multi-Platform** - Phone, Tablet, Android TV, Android Auto, Automotive OS  

## Project Structure

```
TDTFlow/
├── app/              # Presentation Layer (Compose UI, ViewModels)
├── domain/           # Business Logic (UseCases, Domain Models)
├── data/             # Data Layer (Ktor, DataStore, Fallback channels)
└── gradle/           # Gradle configuration
```

## Development Stack

| Category | Technology |
|----------|-----------|
| Language | Kotlin 2.3.20 (K2) |
| UI Framework | Jetpack Compose |
| DI | Hilt |
| Networking | Ktor |
| Media | AndroidX Media3 / ExoPlayer |
| Architecture | Clean Architecture + MVI |

## Getting Help

- Check the [[Troubleshooting]] page for common issues
- Review [[Architecture]] for design patterns
- See [[Development]] for contribution guidelines

---

**Developed with ❤️ for the Android community**