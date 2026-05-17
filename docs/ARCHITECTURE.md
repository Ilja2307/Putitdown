# Architecture

> Tech stack, module structure, build configuration, dependency injection, and the test strategy summary.
>
> This is the hub document. Every other `docs/` file links back here for test targets, coverage rules, and dependency assumptions.

---

## 1. Stack Decision Summary

| Layer | Choice | Reason |
|-------|--------|--------|
| Language | Kotlin 2.0+ | Required for modern Compose |
| UI | Jetpack Compose + Material 3 | Stated requirement; standard for new Android apps |
| DI | Hilt (via ksp, not kapt) | ksp is 2-3× faster on incremental builds |
| Database | Room 2.6+ | Minimal use, only 2 tables in v1 |
| Preferences | DataStore Preferences (not Proto) | Simpler for the small key-value set we need |
| Async | Kotlin Coroutines + StateFlow | Standard reactive primitives in Compose-era Android |
| Background | ForegroundService + AlarmManager | See `docs/OVERLAY_AND_RELIABILITY.md` |
| Logging | Timber (debug-only, stripped from release) | Idiomatic, ProGuard-friendly |
| Lint | Android Lint + Detekt + custom rules | See §10 below |
| Format | KtFmt (Kotlin Foundation default) | Auto-formatted on save and pre-commit |
| Min SDK | 26 (Android 8.0) | Sub-3% market share below this, not worth the complexity |
| Target/Compile SDK | 35 | Latest stable at time of writing |
| JDK | 17 | Required for AGP 8.x |

---

## 2. Gradle Configuration

### 2.1 `build.gradle.kts` (project root)

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.detekt) apply false
    alias(libs.plugins.ktfmt) apply false
}
```

### 2.2 `gradle/libs.versions.toml`

Single source of truth for versions. Bumped as a separate PR; never inline a version.

```toml
[versions]
agp = "8.5.0"
kotlin = "2.0.20"
ksp = "2.0.20-1.0.25"
hilt = "2.52"
compose-bom = "2024.09.00"
material3 = "1.3.0"
lifecycle = "2.8.4"
room = "2.6.1"
datastore = "1.1.1"
coroutines = "1.8.1"
timber = "5.0.1"
detekt = "1.23.6"
ktfmt = "0.20.1"

junit = "4.13.2"
mockk = "1.13.12"
turbine = "1.1.0"
truth = "1.4.4"

androidx-test = "1.6.1"
espresso = "3.6.1"

[libraries]
androidx-core = { module = "androidx.core:core-ktx", version = "1.13.1" }
androidx-lifecycle-runtime = { module = "androidx.lifecycle:lifecycle-runtime-ktx", version.ref = "lifecycle" }
androidx-lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
androidx-activity-compose = { module = "androidx.activity:activity-compose", version = "1.9.2" }

compose-bom = { module = "androidx.compose:compose-bom", version.ref = "compose-bom" }
compose-ui = { module = "androidx.compose.ui:ui" }
compose-ui-tooling-preview = { module = "androidx.compose.ui:ui-tooling-preview" }
compose-material3 = { module = "androidx.compose.material3:material3", version.ref = "material3" }
compose-ui-tooling = { module = "androidx.compose.ui:ui-tooling" }

hilt = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hilt" }
hilt-navigation-compose = { module = "androidx.hilt:hilt-navigation-compose", version = "1.2.0" }

room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

datastore = { module = "androidx.datastore:datastore-preferences", version.ref = "datastore" }

coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }

timber = { module = "com.jakewharton.timber:timber", version.ref = "timber" }

junit = { module = "junit:junit", version.ref = "junit" }
mockk = { module = "io.mockk:mockk", version.ref = "mockk" }
turbine = { module = "app.cash.turbine:turbine", version.ref = "turbine" }
truth = { module = "com.google.truth:truth", version.ref = "truth" }
coroutines-test = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-test", version.ref = "coroutines" }

androidx-test-runner = { module = "androidx.test:runner", version.ref = "androidx-test" }
androidx-test-rules = { module = "androidx.test:rules", version.ref = "androidx-test" }
espresso-core = { module = "androidx.test.espresso:espresso-core", version.ref = "espresso" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
detekt = { id = "io.gitlab.arturbosch.detekt", version.ref = "detekt" }
ktfmt = { id = "com.ncorti.ktfmt.gradle", version.ref = "ktfmt" }
```

### 2.3 `app/build.gradle.kts` essentials

```kotlin
android {
    namespace = "com.putitdown.app"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.putitdown.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
        debug {
            applicationIdSuffix = ".debug"
            isDebuggable = true
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}
```

Notable: `applicationIdSuffix = ".debug"` lets debug and release builds coexist on the same device for QA.

---

## 3. Package Structure

Single-module app for v1. Multi-module is over-engineering at this scale.

```
com.putitdown.app/
├── PutitdownApplication.kt         // Hilt @HiltAndroidApp
├── MainActivity.kt                  // Compose host
│
├── data/                            // Persistence layer
│   ├── room/
│   │   ├── PutitdownDatabase.kt
│   │   ├── TrackedApp.kt            // entity
│   │   ├── TrackedAppDao.kt
│   │   ├── StreakHistoryEntry.kt    // entity
│   │   └── StreakHistoryDao.kt
│   ├── prefs/
│   │   ├── PutitdownPreferences.kt  // typed wrapper around DataStore
│   │   └── Keys.kt                  // PreferencesKey constants
│   └── system/
│       ├── UsageStatsReader.kt      // wraps UsageStatsManager
│       └── PermissionChecker.kt     // wraps Android permission queries
│
├── domain/                          // Pure-logic, no Android imports
│   ├── streak/
│   │   ├── StreakCalculator.kt
│   │   ├── StreakBreakEvent.kt
│   │   └── BackfillEngine.kt
│   ├── milestone/
│   │   └── MilestoneDetector.kt
│   ├── mascot/
│   │   └── MascotStateResolver.kt
│   ├── quote/
│   │   ├── QuoteRepository.kt       // interface
│   │   ├── DefaultQuoteRepository.kt
│   │   ├── Quotes.kt                // in-code constants
│   │   └── QuoteContext.kt
│   ├── forgive/
│   │   └── ForgiveManager.kt
│   └── time/
│       ├── DateProvider.kt          // interface
│       └── SystemDateProvider.kt    // wraps Clock.systemDefaultZone()
│
├── service/
│   ├── PutitdownService.kt          // ForegroundService
│   ├── ForegroundAppDetector.kt
│   ├── AdaptiveTickScheduler.kt
│   └── HeartbeatWriter.kt
│
├── receiver/
│   ├── BootReceiver.kt
│   ├── ScreenStateReceiver.kt
│   ├── WatchdogReceiver.kt
│   ├── MidnightJobReceiver.kt
│   └── ForgiveReceiver.kt
│
├── overlay/
│   ├── OverlayHost.kt               // canonical pattern from docs/OVERLAY_AND_RELIABILITY.md §1.3
│   ├── ReminderOverlay.kt           // Composable
│   ├── BreathingAnimation.kt
│   └── DismissButton.kt
│
├── notification/
│   ├── PersistentNotificationBuilder.kt
│   ├── StreakBreakNotificationBuilder.kt
│   └── NotificationChannelSetup.kt
│
├── ui/
│   ├── theme/
│   │   ├── Theme.kt
│   │   ├── Color.kt
│   │   └── Typography.kt
│   ├── onboarding/
│   │   ├── OnboardingActivity.kt
│   │   ├── OnboardingViewModel.kt
│   │   ├── Step1Welcome.kt
│   │   ├── Step2PickApps.kt
│   │   ├── Step3UsageAccess.kt
│   │   ├── Step4SetLimit.kt
│   │   ├── Step5BundledPermissions.kt
│   │   ├── Step6Done.kt
│   │   └── OemInstructionScreen.kt
│   ├── main/
│   │   ├── MainScreen.kt
│   │   ├── MainViewModel.kt
│   │   └── ForgiveButton.kt
│   ├── settings/
│   │   ├── SettingsScreen.kt
│   │   ├── SettingsViewModel.kt
│   │   ├── DailyLimitSlider.kt      // race-safe pattern
│   │   ├── TrackedAppsList.kt
│   │   └── MascotPickerStub.kt
│   └── trackedapps/
│       ├── TrackedAppsPickerScreen.kt
│       └── TrackedAppsPickerViewModel.kt
│
├── di/
│   ├── AppModule.kt
│   ├── DatabaseModule.kt
│   ├── PreferencesModule.kt
│   ├── DomainModule.kt
│   └── SystemModule.kt
│
└── util/
    ├── Logging.kt                   // Timber wrapper, no-op in release
    └── DurationFormatter.kt         // "1h 12m" formatting per DATE_HANDLING
```

### Layering rule

- `domain/` may import only `kotlin.*`, `kotlinx.coroutines.*`, `java.time.*`. **No Android imports.** This is checked by a custom Lint rule (see §10).
- `data/` and `service/` may import Android APIs.
- `ui/` depends on `domain/` interfaces, not on `data/` implementations directly.

This makes `domain/` 100% unit-testable on the JVM without Robolectric.

---

## 4. Dependency Injection (Hilt)

### 4.1 Application class

```kotlin
@HiltAndroidApp
class PutitdownApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Logging.initialize(BuildConfig.DEBUG)
    }
}
```

### 4.2 Module structure

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    @Provides @Singleton
    fun provideDatabase(@ApplicationContext context: Context): PutitdownDatabase =
        Room.databaseBuilder(context, PutitdownDatabase::class.java, "putitdown.db")
            .fallbackToDestructiveMigration()  // see §5.4
            .build()

    @Provides fun provideTrackedAppDao(db: PutitdownDatabase) = db.trackedAppDao()
    @Provides fun provideStreakHistoryDao(db: PutitdownDatabase) = db.streakHistoryDao()
}

@Module
@InstallIn(SingletonComponent::class)
object PreferencesModule {
    private val Context.dataStore by preferencesDataStore(name = "putitdown_prefs")

    @Provides @Singleton
    fun provideDataStore(@ApplicationContext context: Context): DataStore<Preferences> =
        context.dataStore

    @Provides @Singleton
    fun providePreferences(dataStore: DataStore<Preferences>): PutitdownPreferences =
        PutitdownPreferences(dataStore)
}

@Module
@InstallIn(SingletonComponent::class)
abstract class DomainModule {
    @Binds abstract fun bindQuoteRepository(impl: DefaultQuoteRepository): QuoteRepository
    @Binds abstract fun bindDateProvider(impl: SystemDateProvider): DateProvider
}

@Module
@InstallIn(SingletonComponent::class)
object SystemModule {
    @Provides
    fun provideUsageStatsManager(@ApplicationContext context: Context): UsageStatsManager =
        context.getSystemService(Context.USAGE_STATS_SERVICE) as UsageStatsManager

    @Provides
    fun provideWindowManager(@ApplicationContext context: Context): WindowManager =
        context.getSystemService(Context.WINDOW_SERVICE) as WindowManager

    @Provides
    fun provideNotificationManager(@ApplicationContext context: Context): NotificationManager =
        context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

    @Provides
    fun provideAlarmManager(@ApplicationContext context: Context): AlarmManager =
        context.getSystemService(Context.ALARM_SERVICE) as AlarmManager

    @Provides
    fun provideVibrator(@ApplicationContext context: Context): Vibrator =
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            (context.getSystemService(Context.VIBRATOR_MANAGER_SERVICE) as VibratorManager).defaultVibrator
        } else {
            @Suppress("DEPRECATION")
            context.getSystemService(Context.VIBRATOR_SERVICE) as Vibrator
        }
}
```

### 4.3 ViewModel injection

```kotlin
@HiltViewModel
class MainViewModel @Inject constructor(
    private val streakCalculator: StreakCalculator,
    private val quoteRepo: QuoteRepository,
    private val mascotResolver: MascotStateResolver,
    private val prefs: PutitdownPreferences
) : ViewModel() {
    // ...
}
```

### 4.4 Service injection

```kotlin
@AndroidEntryPoint
class PutitdownService : Service() {
    @Inject lateinit var detector: ForegroundAppDetector
    @Inject lateinit var heartbeatWriter: HeartbeatWriter
    // ...
}
```

---

## 5. Persistence

### 5.1 Room schema

Only two entities. Schema is the source of truth; no `@AutoMigration` for v1 since destructive-migration is acceptable (see §5.4).

```kotlin
@Database(
    entities = [TrackedApp::class, StreakHistoryEntry::class],
    version = 1,
    exportSchema = true
)
abstract class PutitdownDatabase : RoomDatabase() {
    abstract fun trackedAppDao(): TrackedAppDao
    abstract fun streakHistoryDao(): StreakHistoryDao
}

@Entity(tableName = "tracked_apps")
data class TrackedApp(
    @PrimaryKey val packageName: String,
    val appLabel: String,
    val enabled: Boolean,
    val addedAt: Long
)

// StreakHistoryEntry defined in docs/STREAK_AND_FORGIVE.md §2.1
```

`exportSchema = true` writes `app/schemas/com.putitdown.app.data.room.PutitdownDatabase/1.json` to the repo, committed.

### 5.2 DataStore key inventory

All keys live in one file for grep-ability:

```kotlin
// data/prefs/Keys.kt
object Keys {
    // Onboarding
    val onboardingStep = intPreferencesKey("onboarding_step")
    val onboardingCompleted = booleanPreferencesKey("onboarding_completed")
    val onboardingCompletedAtEpochMs = longPreferencesKey("onboarding_completed_at_epoch_ms")
    val day0TutorialShown = booleanPreferencesKey("day0_tutorial_shown")
    val lockscreenHintShown = booleanPreferencesKey("lockscreen_hint_shown")

    // Settings
    val dailyLimitMinutes = intPreferencesKey("daily_limit_minutes")
    val reminderFrequency = stringPreferencesKey("reminder_frequency")
    val selectedMascotId = stringPreferencesKey("selected_mascot_id")

    // Streak
    val currentStreak = intPreferencesKey("current_streak")
    val personalBestStreak = intPreferencesKey("personal_best_streak")
    val lastBreakAtEpochMs = longPreferencesKey("last_break_at_epoch_ms")
    val lastBrokenStreakValue = intPreferencesKey("last_broken_streak_value")
    val lastMidnightProcessedDate = stringPreferencesKey("last_midnight_processed_date")
    val forgiveUsedAtEpochMs = longPreferencesKey("forgive_used_at_epoch_ms")

    // Milestones
    val milestone50FiredForDate = stringPreferencesKey("milestone_50_fired_for_date")
    val milestone80FiredForDate = stringPreferencesKey("milestone_80_fired_for_date")
    val milestone100FiredForDate = stringPreferencesKey("milestone_100_fired_for_date")

    // Anti-cheat
    val clockManipulationDetectedAt = longPreferencesKey("clock_manipulation_detected_at")
    val streakUpdatesPausedUntil = longPreferencesKey("streak_updates_paused_until")

    // Service health
    val heartbeatLastTickEpochMs = longPreferencesKey("heartbeat_last_tick_epoch_ms")
    val killDetectedCount = intPreferencesKey("kill_detected_count")

    // Mascot per-day choice
    val mascotOverLimitChoiceForDate = stringPreferencesKey("mascot_over_limit_choice_for_date")

    // Quotes
    val last3QuoteSlugs = stringPreferencesKey("last_3_quote_slugs")  // JSON array as String
}
```

The `last3QuoteSlugs` is stored as a JSON string (`"[\"slug1\",\"slug2\"]"`) to keep DataStore Preferences simple. Parsed via the `PutitdownPreferences` wrapper.

### 5.3 Preferences wrapper

```kotlin
@Singleton
class PutitdownPreferences @Inject constructor(
    private val store: DataStore<Preferences>
) {
    val onboardingCompleted: Flow<Boolean> = store.data.map { it[Keys.onboardingCompleted] ?: false }

    suspend fun setOnboardingCompleted(value: Boolean) {
        store.edit { it[Keys.onboardingCompleted] = value }
    }

    // ... similar pairs for every key
    // Synchronous readers for service tick paths:
    suspend fun readCurrentStreakBlocking(): Int =
        store.data.first()[Keys.currentStreak] ?: 0
}
```

Pattern: every key has a `Flow` getter (for UI observation) and a suspend setter (for writes). Synchronous-reads via `.first()` only inside coroutines, never on UI thread.

### 5.4 Migration policy

```kotlin
.fallbackToDestructiveMigration()
```

For v1, schema breaking changes wipe the DB. User loses `tracked_apps` and `streak_history`. DataStore preserved (it's not Room).

Rationale: in v1.x small updates, no schema change is needed. For v1.1 (English add-on, language column on quotes — but quotes are in-code, not in Room), no Room migration. For v2.0 (premium features, schema additions), proper migrations get written then. Destructive migration is a safety net, not a strategy.

### 5.5 Backup configuration

Manifest:

```xml
<application
    android:allowBackup="false"
    android:fullBackupContent="false"
    android:dataExtractionRules="@xml/data_extraction_rules">
```

`res/xml/data_extraction_rules.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="root" />
        <exclude domain="database" />
        <exclude domain="sharedpref" />
        <exclude domain="file" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="root" />
        <exclude domain="database" />
        <exclude domain="sharedpref" />
        <exclude domain="file" />
    </device-transfer>
</data-extraction-rules>
```

Privacy posture: no data ever syncs to Google's servers, even via Auto Backup.

---

## 6. Reactive Data Flow

Standard MVVM + Compose:

```
[UsageStatsManager / DataStore / Room]
            ↓ Flow
       [Repository]
            ↓ Flow
       [ViewModel] → exposes StateFlow<UiState>
            ↓ collectAsStateWithLifecycle
       [Composable] (Compose recomposes on change)
```

Service writes preferences; ViewModels observe the same preferences. No event bus, no shared singleton state outside of DataStore/Room.

Composables always use `collectAsStateWithLifecycle()` (not `collectAsState()`) — the former respects lifecycle for battery savings.

---

## 7. Build Variants

- **debug**: `applicationIdSuffix = ".debug"`, debuggable, Timber logging enabled, can coexist with release on device.
- **release**: ProGuard enabled, no logging, signed for Play Store.

No `staging` flavor in v1. If we add networking later (we won't), we'd consider it.

### 7.1 ProGuard rules

Putitdown is small enough that ProGuard's risk of breaking Compose reflection is the main concern. Standard Kotlin + Compose + Hilt + Room consumer rules are included by default with their respective dependencies. Project-specific `proguard-rules.pro` likely needs:

```
# Keep BroadcastReceivers referenced from manifest
-keep class com.putitdown.app.receiver.** { *; }

# Keep Service referenced from manifest
-keep class com.putitdown.app.service.PutitdownService { *; }
```

These are added as bugs surface during release-mode QA, not preemptively.

---

## 8. Logging

```kotlin
// util/Logging.kt
object Logging {
    fun initialize(isDebug: Boolean) {
        if (isDebug) {
            Timber.plant(Timber.DebugTree())
        }
        // In release, no tree is planted. All Timber.d/i/w/e calls become no-ops.
    }
}
```

Usage in code:

```kotlin
Timber.d("Service tick: today=%dms, limit=%dmin", todayMs, limitMin)
Timber.w("Heartbeat stale by %dms", stalenessMs)
```

Never log sensitive data (none in this app, but the rule stands). Never use `Log.d` directly; always Timber.

---

## 9. Error Handling

### 9.1 Coroutine exception handling

Every `viewModelScope.launch` block has a `CoroutineExceptionHandler` or surrounding try/catch. Default supervisor scope plus per-launch try/catch is the convention.

```kotlin
private val exceptionHandler = CoroutineExceptionHandler { _, e ->
    Timber.e(e, "ViewModel coroutine failed")
}

fun saveSettings() {
    viewModelScope.launch(exceptionHandler) {
        // ...
    }
}
```

### 9.2 Service exception handling

The foreground service must not crash on a single tick failure. Wrap each tick:

```kotlin
fun tick() {
    try {
        detector.tick()
        heartbeatWriter.write()
        milestoneDetector.check()
        notificationBuilder.refresh()
    } catch (e: Exception) {
        Timber.e(e, "Service tick failed")
        // Continue running; next tick may succeed.
    }
}
```

The service should never `stopSelf()` on a transient error. Only stop on:
- User-initiated uninstall (handled by system, not us).
- Onboarding incomplete state detected (revert to onboarding).

### 9.3 Database corruption

`fallbackToDestructiveMigration()` handles schema corruption. For row-level corruption (rare), Room throws at query time; we catch and log, allowing the service to operate with empty results. The user might see "Today: 0m" briefly until the next query succeeds.

---

## 10. Automated Quality Gates

### 10.1 Android Lint

`./gradlew lintRelease` runs on every CI build. Severity: errors fail the build.

Custom lint rules (in `lint-checks/` directory, separate Gradle subproject):

| Rule ID | Checks | Why |
|---------|--------|-----|
| `PutitdownNoInternetPermission` | Manifest must not contain `android.permission.INTERNET` | Privacy posture |
| `PutitdownNoNetworkLibs` | No imports from `retrofit2`, `okhttp3`, `ktor`, `apollographql` | Privacy posture |
| `PutitdownDomainNoAndroid` | Files under `domain/` cannot import `android.*` or `androidx.*` | Layering rule |
| `PutitdownNoCalendar` | No imports of `java.util.Calendar`, `java.util.Date`, `java.text.SimpleDateFormat` | Date handling rule |
| `PutitdownNoLogD` | No usages of `android.util.Log.d/i/w/e/v` — must use Timber | Logging consistency |

If implementation finds that writing custom Lint rules is too time-expensive for v1 timeline, fall back: regex-based pre-commit hook (`scripts/pre-commit-gate.sh`) catches these as text patterns. See `PROJECT_PLAN.md` Task 0 setup.

### 10.2 Detekt

`./gradlew detekt` enforces complexity and style rules. Configuration `config/detekt/detekt.yml` based on default with these overrides:

- `MaxLineLength: 120`
- `LongMethod: threshold 60`
- `ComplexCondition: threshold 4`
- `TooManyFunctions: ignoreDeprecated = true, thresholdInClasses 20`

### 10.3 KtFmt

`./gradlew ktfmtCheck` verifies formatting on CI. `./gradlew ktfmtFormat` autofixes locally.

Pre-commit hook (set up in Task 0) runs `ktfmtFormat` + Detekt + custom Lint pre-commit-gate. Fast: should complete <10s on typical PR.

---

## 11. Test Strategy

Two layers, very different in scope and timing.

### 11.1 Per-task automated tests (Claude Code, every implementation task)

For each implementation task, Claude Code:

1. Implements the code change.
2. Writes JVM unit tests for the new logic (specified per domain in the relevant `docs/` file).
3. Runs `scripts/validate.sh` — build, lint, formatting, unit tests, coverage report.
4. If pass → commits → next task.
5. If fail → fixes → re-runs validate.sh → repeat.

Claude Code does **not** run anything that requires a physical Android device, an emulator, or a screen to render to. All per-task tests are **JVM unit tests** with mocked Android APIs.

The required unit tests per domain are listed in each `docs/` file's "Test Requirements" section. Per `docs/DATE_HANDLING.md` and similar, all of them are JVM-pure-logic tests.

Coverage targets (signals only, not hard gates):

| Package | Target |
|---------|--------|
| `domain/` (pure logic) | 75% |
| `data/` | 60% |
| `service/` | 60% |
| `overlay/` | 50% |
| `ui/` | not measured for v1 |
| **Overall** | **~65%** |

### 11.2 Final QA phase (the user, once, at end of project)

After all implementation tasks are complete, the project enters its final phase: Task 14 in `PROJECT_PLAN.md`. This is the **only** time anyone touches a real device.

In Task 14:

1. User builds release APK locally.
2. User installs on personal Android device.
3. User walks through `docs/MANUAL_QA_CHECKLIST.md` (created during Task 14 itself, derived from `CONCEPT.md` §14 success criteria).
4. Bugs found → reported back to Claude Code → Claude Code implements fixes → user re-tests.
5. When checklist passes → ship.

Manual QA checks include things like:

- Battery drain over 2h (per `docs/PERFORMANCE_BUDGET.md` §2.2)
- Cold-start timing on a real device
- Overlay rendering across mascot states
- Permission grant flows end-to-end
- OEM hostile-device behavior (if user owns such a device)
- A11y font scale, dark mode (per `docs/ACCESSIBILITY.md` §3)
- All 14+ success criteria from `CONCEPT.md` §14

None of these run during per-task implementation. Claude Code does not attempt them.

### 11.3 What Claude Code does when a doc mentions device-only verification

If a `docs/` file mentions a manual check (e.g., "verified manually on real device"), that is **information for Task 14**, not a step Claude Code performs now. Claude Code implements the corresponding code so that the manual check is *possible* later, but does not run the check.

Example: `docs/OVERLAY_AND_RELIABILITY.md` §1.2 specifies "100 show/dismiss cycles, heap delta < 2 MB" as a spike acceptance criterion. Claude Code's job is to write the `OverlayHost` class and a `SpikeActivity` harness. The 100-cycle heap test runs only when the user has an emulator open in Task 1, not during the implementation commit.

### 11.4 Validation gate

`scripts/validate.sh` runs after every implementation change. Contents in §12. If it passes → safe to commit. If it fails → fix first. This is the only gate Claude Code enforces per-task.

---

## 12. CI / Validation Script

`scripts/validate.sh` runs locally and on CI. Same script, same expectations:

```bash
#!/usr/bin/env bash
set -e

echo "▶ Formatting check..."
./gradlew ktfmtCheck

echo "▶ Detekt static analysis..."
./gradlew detekt

echo "▶ Lint (custom + Android)..."
./gradlew lintRelease

echo "▶ Unit tests..."
./gradlew testReleaseUnitTest

echo "▶ Build release APK..."
./gradlew assembleRelease

echo "✓ All checks passed."
```

Used as a gate before any commit. Claude Code runs this between tasks per the workflow defined in `CLAUDE.md`.

---

## 13. Source-Control & Branching

- `main` branch is always shippable.
- Per-task branches: `task/01-overlay-spike`, `task/02-onboarding`, etc.
- Commits are squashed at merge; commit message format: `task NN: brief description`.

No protected branch rules enforced for v1 (single-developer + Claude Code workflow). Will add when team grows.

---

## 14. Forbidden Patterns

```kotlin
// ❌ Do not import android.* from domain/
// Reason: layering rule; breaks unit testability.
// Enforced: PutitdownDomainNoAndroid lint rule.

// ❌ Do not use ProcessLifecycleOwner or similar app-wide singletons
//   for state that crosses service ↔ UI boundary.
// Reason: hidden coupling, race conditions. Use DataStore as the bridge.

// ❌ Do not call .first() on a Flow inside a Composable.
// Reason: blocks composition. Use collectAsStateWithLifecycle.

// ❌ Do not register receivers in the manifest for ACTION_SCREEN_ON / ACTION_USER_PRESENT.
// Reason: Android 7+ ignores manifest-registered. Register at runtime.

// ❌ Do not use kapt for any annotation processor; always ksp.
// Reason: kapt is 2-3× slower on incremental builds; ksp supports the same processors.

// ❌ Do not edit files in app/schemas/ manually.
// Reason: auto-generated by Room exportSchema. Edit triggers schema mismatch.

// ❌ Do not depend on any third-party network library (Retrofit, OkHttp, Ktor, Apollo).
// Reason: privacy posture; enforced by PutitdownNoNetworkLibs lint rule.
```