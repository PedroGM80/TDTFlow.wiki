# 🔧 Troubleshooting

This page helps you resolve common issues when building, running, or developing TDTFlow.

## Build & Gradle Issues

### Issue: Gradle Sync Fails

**Error message:** 
```
Could not find com.android.tools.build:gradle:X.X.X
```

**Solutions:**

1. **Check Gradle Plugin Version**
   - File → Project Structure → Project
   - Ensure Android Gradle Plugin (AGP) version matches your Android Studio version
   - Ladybug requires AGP 9.0+

2. **Clear Gradle Cache**
   ```bash
   ./gradlew clean
   ./gradlew sync
   ```

3. **Update Android Studio**
   - Help → Check for updates
   - Download latest version (Ladybug or newer)

### Issue: JDK 21 Not Found

**Error message:**
```
Could not find JDK 21 at location...
```

**Solutions:**

1. **Verify JDK Installation**
   ```bash
   java -version  # Should show Java 21.x
   ```

2. **Set JDK in Android Studio**
   - File → Project Structure → SDK Location
   - Under JDK location, set path to JDK 21
   - On Windows: `C:\Program Files\Android\Android Studio\jbr`
   - On Mac: `/Applications/Android Studio.app/Contents/jbr`
   - On Linux: Check your installation path

3. **Download JDK 21** (if not installed)
   - https://www.oracle.com/java/technologies/downloads/#java21
   - Or use a package manager:
   ```bash
   # macOS
   brew install openjdk@21
   
   # Ubuntu/Debian
   sudo apt install openjdk-21-jdk
   ```

### Issue: Dependency Resolution Fails

**Error message:**
```
Failed to resolve: androidx.compose.ui:ui:X.X.X
```

**Solutions:**

1. **Check Internet Connection**
   - Ensure stable internet connection
   - Some libraries need to download from Maven Central

2. **Clear Maven Cache**
   ```bash
   rm -rf ~/.m2/repository/  # Linux/Mac
   # On Windows: Delete %USERPROFILE%\.m2\repository
   ```

3. **Add Maven Repositories**
   - File → Project Structure → Project
   - Ensure Google and Maven Central repositories are configured

4. **Use Gradle with Offline Mode OFF**
   - File → Settings → Gradle
   - Uncheck "Offline mode"

## Compilation Issues

### Issue: "Type mismatch" or "Unresolved reference"

**Solutions:**

1. **Invalidate Caches**
   - File → Invalidate Caches → Just Invalidate
   - Restart Android Studio

2. **Clean & Rebuild**
   ```bash
   ./gradlew clean
   ./gradlew build
   ```

3. **Check Kotlin Version**
   - The project uses Kotlin 2.3.20 with K2 compiler
   - Ensure your IDE plugin is up to date

### Issue: Duplicate Class Error

**Error message:**
```
Duplicate class [class name] found in modules...
```

**Solutions:**

1. **Check Dependencies**
   ```bash
   ./gradlew app:dependencies
   ```
   Look for duplicate transitive dependencies

2. **Exclude Duplicate Dependency**
   ```gradle
   implementation('com.library:artifact:version') {
       exclude group: 'com.conflicting.group', module: 'conflicting-module'
   }
   ```

3. **Update Library Versions**
   - Ensure all AndroidX libraries are compatible versions
   - Use BOM (Bill of Materials) for consistent versions

## Runtime Issues

### Issue: App Crashes on Startup

**Solutions:**

1. **Check Logcat**
   ```bash
   adb logcat | grep "TDTFlow"
   ```
   Look for exception stack traces

2. **Common Causes:**
   - Missing manifest declarations
   - Hilt initialization issues
   - DataStore access problems

3. **Fix Hilt Issues**
   - Ensure `@HiltAndroidApp` annotates Application class
   - Verify all @Inject constructors are in modules
   - Run `./gradlew clean` and rebuild

### Issue: "Unable to load Hilt component"

**Solutions:**

1. **Rebuild Project**
   ```bash
   ./gradlew clean
   ./gradlew assembleDebug
   ```

2. **Check MainActivity**
   - Must extend `ComponentActivity` or use Hilt injection
   - Verify `@AndroidEntryPoint` annotation

3. **Clean Build Directory**
   ```bash
   rm -rf build/  # In all modules
   ```

### Issue: Channels Not Loading

**Error:** Empty channel list or loading spinner stuck

**Solutions:**

1. **Check Network Connection**
   - Verify device has internet access
   - Test with WiFi and mobile data

2. **Verify Remote Source**
   - The app fetches channels from a remote source
   - If remote is down, fallback channels should appear
   - Check logcat for network errors

3. **Check Fallback Channels**
   ```bash
   adb logcat | grep "fallback"
   ```
   - Verify fallback channels are being loaded

4. **Clear App Data**
   ```bash
   adb shell pm clear com.example.tdtflow
   ```

### Issue: Videos/Audio Won't Play

**Solutions:**

1. **Check Media3/ExoPlayer Logs**
   ```bash
   adb logcat | grep -i "exoplayer\|media3"
   ```

2. **Verify Stream URLs**
   - Some channels may have valid URLs that don't stream
   - The broken channel detection will mark these
   - Try different channels to verify playback works

3. **Check Media Permissions**
   - App requires INTERNET permission
   - Verify manifest includes: `<uses-permission android:name="android.permission.INTERNET" />`

4. **Test with Fallback Channels**
   - Fallback channels have verified working URLs
   - If fallback works, remote source may be unstable

## Testing Issues

### Issue: Unit Tests Fail

**Error message:**
```
FAILED - java.lang.AssertionError
```

**Solutions:**

1. **Run Tests with Verbose Output**
   ```bash
   ./gradlew test --info
   ```

2. **Run Specific Test**
   ```bash
   ./gradlew :domain:test --tests "com.example.tdtflow.*ChannelTest"
   ```

3. **Check Test Dependencies**
   - Verify JUnit, Turbine, Mockk are included
   - See [[Tech Stack]] for versions

### Issue: Compose UI Tests Fail

**Solutions:**

1. **Use Test Harness**
   ```bash
   ./gradlew :app:connectedAndroidTest
   ```

2. **Check AndroidTestRunner**
   - Ensure test runner is set to AndroidX
   - File → Settings → Run Configurations

## Device/Emulator Issues

### Issue: "Device offline" or "No devices found"

**Solutions:**

1. **Check USB Connection**
   ```bash
   adb devices
   ```
   Should list your device

2. **Enable USB Debugging**
   - Settings → Developer Options → USB Debugging
   - Tap "Build number" 7 times to enable Developer Options

3. **Accept USB Authorization**
   - Device may show confirmation dialog
   - Tap "Allow" to authorize computer

4. **Reinstall ADB Drivers**
   - Disconnect device
   - File → Settings → Android SDK → SDK Tools
   - Reinstall "Android SDK Platform-Tools"
   - Reconnect device

### Issue: Emulator Very Slow

**Solutions:**

1. **Enable Hardware Acceleration**
   - File → Settings → AVD Manager
   - Edit emulator → Show Advanced Settings
   - Graphics: Set to "Automatic" or "Hardware"

2. **Use x86/x86_64 Architecture**
   - Don't use armeabi-v7a or arm64-v8a (slow)
   - Use Google Play emulator (fast)

3. **Allocate More Resources**
   - RAM: 4GB minimum (8GB recommended)
   - CPU Cores: 4 or more
   - Disk: 8GB minimum

### Issue: App Crashes on Device

**Solutions:**

1. **Check Device API Level**
   - Settings → About phone → Android version
   - TDTFlow requires Android 7.0 (API 24) or higher

2. **View Crash Details**
   ```bash
   adb logcat | tail -50
   ```

3. **Capture Crash Logs**
   ```bash
   adb logcat > crash.log  # Start capturing
   # Run app, trigger crash
   # Stop with Ctrl+C
   ```

## Android Auto Issues

### Issue: Android Auto Not Showing

**Solutions:**

1. **Verify MediaLibraryService**
   - Check AndroidManifest.xml includes:
   ```xml
   <service
       android:name=".car.TdtMediaService"
       android:exported="true">
       <intent-filter>
           <action android:name="android.media.browse.MediaBrowserService" />
       </intent-filter>
   </service>
   ```

2. **Enable Developer Mode (Android Auto)**
   - Android Auto app → Settings → About → Tap "Build number" 7 times
   - Developer options should appear

3. **Use Desktop Head Unit (DHU)**
   ```bash
   $ANDROID_HOME/extras/google/auto/desktop-head-unit
   ```

4. **Check MediaSession**
   - Ensure MediaSession is created and active
   - Logcat should show "MediaBrowser connected"

## Performance Issues

### Issue: App Laggy/Janky

**Solutions:**

1. **Check for Recomposition Issues**
   - Enable Compose Layout Inspector
   - Tools → Layout Inspector → Compose
   - Look for excessive recompositions

2. **Profile with Android Profiler**
   - Run → Profile
   - Record CPU, Memory, Network
   - Check for bottlenecks

3. **Reduce Image Load Count**
   - Coil caches images (memory + disk)
   - First load may be slow
   - Subsequent loads should be cached

### Issue: High Memory Usage

**Solutions:**

1. **Check for Memory Leaks**
   ```bash
   ./gradlew :app:leakcanaryInstrumentedTest
   ```

2. **Profile Memory**
   - Profiler → Memory tab
   - Take heap dump
   - Look for retained objects

3. **Clear Cache**
   ```bash
   ./gradlew clean
   ```

## IDE Issues

### Issue: Android Studio Slow/Freezing

**Solutions:**

1. **Increase Memory**
   - Help → Edit Custom VM Options
   - Increase `-Xmx` to 4g or 8g:
   ```
   -Xmx8g
   ```

2. **Disable Unnecessary Plugins**
   - File → Settings → Plugins
   - Disable unused plugins
   - Restart IDE

3. **Clear Caches**
   - File → Invalidate Caches → Just Invalidate
   - Restart

## Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `Cannot find symbol` | Missing import | Alt+Enter to import |
| `Package does not exist` | Module not built | Rebuild project |
| `Execution failed for task` | Gradle error | Run `./gradlew clean` |
| `Resource not found` | Missing resource | Check res/ directories |
| `ClassNotFoundException` | Hilt not initialized | Add @HiltAndroidApp |

## Getting Help

If you can't find a solution:

1. **Check GitHub Issues**
   - https://github.com/PedroGM80/TDTFlow/issues
   - Search for similar issues

2. **Review the Code**
   - Read relevant source files
   - Check comments and docstrings

3. **Consult Documentation**
   - Review [[Architecture]] and [[Development]]
   - Check Android official docs

4. **Create an Issue**
   - Include:
     - Error message
     - Steps to reproduce
     - Android version & device
     - Android Studio version
     - Logcat output

---

**Most issues have simple solutions. Take time to read error messages carefully!** ✅