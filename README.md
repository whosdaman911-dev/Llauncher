# iOS Lite Launcher (Android)

A native, low-memory Android Home Screen Launcher (`CATEGORY_HOME`) in Kotlin with an iOS-inspired layout.

## Low-Memory Architecture
- **No heavy UI frameworks**: Uses native Android Views + `RecyclerView` + `ViewPager2` with `offscreenPageLimit = 1`.
- **Bounded Icon Cache**: `AppRepository` downsamples app icons to 96x96px inside a 4 MB `LruCache` and automatically evicts on `onTrimMemory`.
- **Single-thread PackageManager queries**: Loads installed launchable apps off the main thread.
- **R8 Shrinking Enabled**: Release builds strip unused code and resources.

## How to Build & Run
1. Open the unzipped folder in **Android Studio** (Ladybug or newer).
2. Let Gradle sync, then click **Run** on a physical Android device or emulator (API 26+).
3. Press the Android **Home** button and select **iOS Lite Launcher** as your default Home app.
