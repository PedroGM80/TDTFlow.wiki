# 🔧 Troubleshooting

This page helps you resolve common issues when building, running, or developing TDTFlow.

## Build & Gradle Issues

### Issue: Gradle Sync Fails

**Error message**

```
Could not find com.android.tools.build:gradle:X.X.X
```

**Solutions**

1. **Check Gradle Plugin Version**
   - File → Project Structure → Project
   - The project requires **Android Gradle Plugin 9.2.0** with **Gradle 9**
   - Android Studio Ladybug (or newer) is required

2. **Clear Gradle Cache**
   ```bash
   ./gradlew clean
   ./gradlew --refresh-dependencies
   ```

3. **Update Android Studio**
   - Help → Check for updates
   - Download the latest version (Ladybug or newer)

### Issue: JDK 21 Not Found

**Error message**

```
Could not find JDK 21 at location...
```

**Solutions**

1. **Verify JDK installation**
   ```bash
   java -version  # Should show Java 21.x
   ```

2. **Set JDK in Android Studio**
   - File → Project Structure → SDK Location → JDK location
   - macOS: `/Applications/Android Studio.app/Contents/jbr`
   - Linux: `/opt/android-studio/jbr`
   - Windows: `C:\Program Files\Android\Android Studio\jbr`

3. **Install JDK 21 (if missing)**
   ```bash
   # macOS
   brew install openjdk@21

   # Ubuntu / Debian
   sudo apt install openjdk-21-jdk
   ```

### Issue: Dependency Resolution Fails

**Solutions**

1. Check your internet connection
2. Make sure **Offline mode** is disabled in Settings → Gradle
3. Clear the local Gradle cache:
   ```bash
   rm -rf ~/.gradle/caches/
   ```
4. Verify Google and Maven Central repositories are configured in `settings.gradle.kts`

## Compilation Issues

### Issue: "Type mismatch" or "Unresolved reference"

**Solutions**

1. **Invalidate caches** — File → Invalidate Caches → Just Invalidate, then restart Android Studio
2. **Clean & rebuild**
   ```bash
   ./gradlew clean
   ./gradlew assembleDebug
   ```
3. **Check Kotlin version** — The project uses Kotlin **2.3.20** with the **K2** compiler; ensure your IDE Kotlin plugin is up to date

### Issue: Duplicate Class Error

**Solutions**

1. Inspect dependencies:
   ```bash
   ./gradlew :app:dependencies
   ```
2. Exclude the conflicting transitive dependency in the relevant `build.gradle.kts`
3. Make sure all AndroidX libraries are aligned — the project uses the Compose **BOM** to keep versions consistent

## Runtime Issues

### Issue: App Crashes on Startup

**Solutions**

1. Inspect Logcat:
   ```bash
   adb logcat | grep TDTFlow
   ```
2. Common causes:
   - Missing manifest declarations
   - Hilt initialization issues — check `@HiltAndroidApp` on the `Application` class and `@AndroidEntryPoint` on activities
   - DataStore access problems

### Issue: "Unable to load Hilt component"

**Solutions**

1. Rebuild the project:
   ```bash
   ./gradlew clean
   ./gradlew assembleDebug
   ```
2. Verify `@AndroidEntryPoint` is present on `MainActivity` and `TvActivity`
3. Verify every `@Inject` constructor parameter is provided by a module

### Issue: Channels Not Loading

**Symptoms**: empty channel list or loading spinner stuck.

**Solutions**

1. **Check network connection** — try Wi-Fi and mobile data
2. **Verify remote source** — if the remote API is down the app falls back to the hardcoded list; check Logcat for network errors
3. **Inspect fallback channels**
   ```bash
   adb logcat | grep -i fallback
   ```
4. **Clear app data**
   ```bash
   adb shell pm clear <package-name>
   ```

### Issue: Videos / Audio Won't Play

**Solutions**

1. **Check Media3 / ExoPlayer logs**
   ```bash
   adb logcat | grep -i "exoplayer\|media3"
   ```
2. **Verify stream URLs** — broken streams are auto-marked after the 8-second buffering timeout; retry individual channels from the UI
3. **Check permissions** — `AndroidManifest.xml` must declare:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   ```
4. **Try a fallback channel** — fallback channels have verified working URLs

### Issue: Google Cast Not Working

**Solutions**

1. **Same network** — phone and Chromecast / Smart TV must be on the **same Wi-Fi**
2. **Cast button missing** — make sure Google Play Services is installed and up to date
3. **Verify Cast logs**
   ```bash
   adb logcat | grep -i "cast\|MediaRouter"
   ```
4. **Live stream freezes on TV** — confirmed by `TdtMediaItemConverter` using `STREAM_TYPE_LIVE` + `UNKNOWN_DURATION`; if you forked the converter, keep these flags
5. **Wrong MIME type** — verify the converter sets `application/x-mpegurl` for HLS, `audio/mpeg` for MP3 and `audio/aac` for AAC

### Issue: Picture-in-Picture Not Working

**Solutions**

1. Confirm the device supports PiP (Android 8.0+)
2. Verify the PiP button is visible in the player header
3. Some launchers / OEM ROMs disable PiP — check the system Picture-in-Picture settings

## Testing Issues

### Issue: Unit Tests Fail

**Solutions**

1. Run with verbose output:
   ```bash
   ./gradlew test --info
   ```
2. Run a specific test:
   ```bash
   ./gradlew :domain:test --tests "*ChannelTest"
   ```
3. Ensure JUnit 4, Turbine, Coroutines Test and the Compose UI Test dependencies are present

### Issue: Compose UI Tests Fail

**Solutions**

1. Use the instrumented test runner:
   ```bash
   ./gradlew :app:connectedAndroidTest
   ```
2. Some assertions rely on locale-aware `getString()` — match the device locale or use the shared `testFixtures` helpers
3. Confirm the AndroidJUnitRunner is configured in `build.gradle.kts`

## Device / Emulator Issues

### Issue: "Device offline" or "No devices found"

**Solutions**

1. Check the USB connection:
   ```bash
   adb devices
   ```
2. Enable **Developer options** and **USB debugging** on the device (tap "Build number" 7 times)
3. Accept the USB authorization prompt on the device
4. Reinstall ADB platform tools if necessary

### Issue: Emulator Very Slow

**Solutions**

1. Enable hardware acceleration in the AVD Manager (Graphics → Automatic / Hardware)
2. Use **x86_64** system images (avoid ARM images on x86 hosts)
3. Allocate at least 4 GB of RAM and 4 CPU cores to the emulator

### Issue: App Crashes on Device

**Solutions**

1. Check device API level — TDTFlow requires **Android 7.0 (API 24)** or higher
2. Capture crash logs:
   ```bash
   adb logcat > crash.log
   ```
3. If Crashlytics is configured, check the Firebase console for the stack trace

## Performance Issues

### Issue: App Laggy / Janky

**Solutions**

1. Check for excessive recomposition with the **Compose Layout Inspector** (Tools → Layout Inspector → Compose)
2. Profile with the Android Profiler (Run → Profile)
3. Try a less aggressive **player buffer mode** in the options menu (Fast / Balanced / Stable)

### Issue: High Memory Usage

**Solutions**

1. Take a heap dump from the Memory Profiler and look for retained objects
2. Confirm `PlaybackService` is stopped when playback ends (the foreground notification should only persist while playing)
3. Clear Coil's image cache from the options menu if needed

## IDE Issues

### Issue: Android Studio Slow / Freezing

**Solutions**

1. Increase memory (Help → Edit Custom VM Options): `-Xmx8g`
2. Disable unused plugins (File → Settings → Plugins)
3. File → Invalidate Caches → Just Invalidate

## Common Error Messages

| Error                            | Cause                  | Solution                          |
| -------------------------------- | ---------------------- | --------------------------------- |
| `Cannot find symbol`             | Missing import         | `Alt+Enter` to auto-import        |
| `Package does not exist`         | Module not built       | Rebuild project                   |
| `Execution failed for task`      | Gradle error           | `./gradlew clean`                 |
| `Resource not found`             | Missing resource       | Check `res/` directories          |
| `ClassNotFoundException`         | Hilt not initialized   | Add `@HiltAndroidApp`             |

## Getting Help

If you can't find a solution:

1. **Search GitHub issues** — https://github.com/PedroGM80/TDTFlow/issues
2. **Read the code** — most modules are small and well-documented
3. **Open a new issue** with:
   - Error message
   - Steps to reproduce
   - Android version & device model
   - Android Studio version
   - Relevant Logcat output

Most issues have simple solutions — take time to read error messages carefully. ✅
