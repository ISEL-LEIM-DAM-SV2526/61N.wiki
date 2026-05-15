This page is your reference for the entire course. Bookmark it.
Everything here applies from Week X to Week Y — the structure does not change, it only fills in.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Android Studio | Ladybug 2024.2.1 or later | [Download](https://developer.android.com/studio) |
| JDK | 17 | Bundled with Android Studio |
| Kotlin | 2.0+ | Configured via Gradle |
| Min SDK | API 24 (Android 7.0) | Covers ~95% of active devices |
| Target SDK | API 35 | Latest stable |
| Emulator | Pixel 6 API 35 recommended | Or a physical device |

> If you already have Android Studio installed, check **Help → About** for the version. Anything below Hedgehog (2023.3.1) needs an update.

---

## Architecture — Why Clean Architecture + MVVM

Google recommends **Clean Architecture** for Android apps because it separates concerns into layers with a clear dependency rule: **outer layers depend on inner layers, never the reverse**.

```
┌─────────────────────────────────────────┐
│           Presentation Layer            │  ← Jetpack Compose UI + ViewModel
│         (MVVM pattern here)             │     depends on Domain
├─────────────────────────────────────────┤
│             Domain Layer                │  ← Business logic, pure Kotlin
│      (the heart of the app)             │     no Android dependencies
├─────────────────────────────────────────┤
│              Data Layer                 │  ← ROOM, Retrofit, Firebase
│    (databases, APIs, remote sources)    │     depends on Domain interfaces
└─────────────────────────────────────────┘
```

**Why this matters for Trivia Sparks:**

- **Testable** — Domain and Data layers contain no Compose or Android UI code, so they can be unit tested without an emulator (Week 12)
- **Replaceable** — swapping the data source (e.g. Open Trivia API → a different API) requires changes only in the Data layer, nothing in the UI
- **Scalable** — each layer has a single responsibility; adding a feature means adding to the right layer without touching the others

**The MVVM pattern lives inside the Presentation layer:**

```
Compose UI  →  observes  →  ViewModel  →  calls  →  Repository (Domain interface)
    ↑                            |
    └──── emits StateFlow ───────┘
```

The UI never talks to the Repository directly. The ViewModel never imports Compose. This is the pattern we implement starting in **[Week 5 — ViewModel & StateFlow](../Week-5)**.

> 📖 If you want to read ahead: [Guide to app architecture — Android Developers](https://developer.android.com/topic/architecture)

---

## Project Structure

The full folder tree, as it will look at the end of the course.
Folders are created progressively — Week 1 starts with only `ui/theme/` and `domain/model/`.

```
app/
└── src/
    │
    ├── main/                              ← Production code
    │   └── java/com/yourname/triviasparks/
    │       │
    │       ├── data/                      ← Data layer
    │       │   ├── local/                 ← ROOM database
    │       │   │   ├── dao/               ← Data Access Objects (@Dao interfaces)
    │       │   │   ├── entity/            ← ROOM entities (@Entity data classes)
    │       │   │   └── database/          ← RoomDatabase subclass
    │       │   ├── remote/                ← Retrofit (Open Trivia Database API)
    │       │   │   ├── api/               ← Retrofit service interface
    │       │   │   └── dto/               ← API response data classes (DTOs)
    │       │   ├── firebase/              ← Firebase Firestore + Realtime Database
    │       │   └── repository/            ← Repository implementations
    │       │
    │       ├── domain/                    ← Domain layer — pure Kotlin, no Android
    │       │   ├── model/                 ← Domain models (Question, Category, Quiz, User)
    │       │   ├── repository/            ← Repository interfaces (contracts)
    │       │   └── usecase/               ← Use cases (optional, add if logic is complex)
    │       │
    │       ├── ui/                        ← Presentation layer
    │       │   ├── screens/               ← One sub-package per screen
    │       │   │   ├── auth/              ← LoginScreen, RegisterScreen
    │       │   │   ├── home/              ← HomeScreen
    │       │   │   ├── category/          ← CategoryScreen
    │       │   │   ├── quizdetail/        ← QuizDetailScreen
    │       │   │   ├── quiz/              ← QuizScreen
    │       │   │   ├── results/           ← ResultsScreen
    │       │   │   ├── history/           ← HistoryScreen
    │       │   │   ├── leaderboard/       ← LeaderboardScreen
    │       │   │   ├── multiplayer/       ← MultiplayerLobbyScreen, MultiplayerGameScreen
    │       │   │   └── profile/           ← ProfileScreen, SettingsScreen
    │       │   ├── components/            ← Shared reusable composables (SectionHeader,
    │       │   │                             DifficultyChip, CategoryIconBox, StatPill…)
    │       │   ├── navigation/            ← NavGraph, Routes, NavController setup
    │       │   └── theme/                 ← Color.kt, Type.kt, Shape.kt,
    │       │                                 Theme.kt, Spacing.kt, DreamscapeTokens.kt
    │       │
    │       ├── mock/                      ← Sample data for @Preview and mock ViewModels ONLY
    │       │   └── SampleData.kt          ← Hardcoded instances of domain models
    │       │                                 Used in @Preview and ViewModel mock init — never in production
    │       │                                 Deleted screen by screen as API calls replace them (Week 6+)
    │       │
    │       ├── di/                        ← Hilt modules (introduced Week 10)
    │       │   ├── NetworkModule.kt       ← Provides Retrofit, OkHttp
    │       │   ├── DatabaseModule.kt      ← Provides ROOM database and DAOs
    │       │   └── FirebaseModule.kt      ← Provides FirebaseAuth, Firestore, RTDB
    │       │
    │       └── MainActivity.kt            ← Single activity, hosts the NavHost
    │
    ├── test/                              ← Unit tests (run on JVM, no emulator needed)
    │   └── java/com/yourname/triviasparks/
    │       ├── fake/                      ← Fake implementations of domain repository
    │       │   ├── FakeQuestionRepository.kt   ← Returns hardcoded questions, no network
    │       │   ├── FakeCategoryRepository.kt
    │       │   └── FakeAuthRepository.kt
    │       └── viewmodel/                 ← ViewModel unit tests
    │           ├── QuizViewModelTest.kt
    │           ├── CategoryViewModelTest.kt
    │           └── HomeViewModelTest.kt
    │
    └── androidTest/                       ← UI tests (run on emulator or device)
        └── java/com/yourname/triviasparks/
            ├── fake/                      ← Fake data for UI test scenarios
            │   └── UiTestData.kt          ← Predefined screen states for UI tests
            └── screens/                   ← Compose UI tests per screen
                ├── QuizScreenTest.kt
                └── CategoryScreenTest.kt
```

### One file, one responsibility

Every screen package follows the same structure. It starts minimal in Week 2 and fills in by Week 5.

**Week 2 — static UI:**
```
ui/screens/home/
└── HomeScreen.kt          ← composable only, all data as default parameters
```

**Week 5 — full MVVM:**
```
ui/screens/home/
├── HomeScreen.kt          ← pure UI layer — owns zero state
├── HomeViewModel.kt       ← StateFlow, coroutines, business logic
└── HomeUiState.kt         ← sealed class: Loading / Content / Error
```

**Week 5 — screen with one-time navigation events (QuizScreen only):**
```
ui/screens/quiz/game/
├── QuizScreen.kt          ← pure UI layer
├── QuizViewModel.kt       ← timer, scoring, emits NavigateToResults
├── QuizUiState.kt         ← sealed: Loading / Active / Finished
└── QuizEvent.kt           ← sealed: NavigateToResults — SharedFlow events
```

**The naming rule:**

| File | Visibility | What it contains |
|---|---|---|
| `*Screen.kt` | `public` | One public composable. Calls `viewModel()`. Delegates to private `*ContentScreen()`. |
| `*ContentScreen()` | `private` | Stateless inner composable. Receives `state: *UiState.Content` and lambdas only. |
| `*LoadingScreen()` | `private` | Spinner or skeleton — shown while `is UiState.Loading`. |
| `*ViewModel.kt` | `public` | Exposes `uiState: StateFlow<*UiState>`. Private `_uiState: MutableStateFlow`. |
| `*UiState.kt` | `public` | Sealed class. Always has at least `Loading`, `Content`, `Error`. |
| `*Event.kt` | `public` | Only for screens that navigate programmatically. `SharedFlow` — never `StateFlow`. |

Shared composables used on more than one screen go in `ui/components/`, never inside a screen package.

---

### Screen anatomy — the five-layer pattern

Every `*Screen.kt` file follows this exact structure after Week 5:

```kotlin
// 1. PUBLIC ENTRY POINT — called by AppNavGraph
@Composable
fun HomeScreen(
    viewModel: HomeViewModel = viewModel(),   // injected by Compose, survives rotation
    selectedRoute: String    = "home",        // driven by NavController
    onStartQuiz: () -> Unit  = {},            // navigation callbacks — never NavController
    ...
) {
    // 2. COLLECT STATE — one line
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // 3. COLLECT EVENTS — only when the screen has navigation events
    LaunchedEffect(Unit) {
        viewModel.events.collect { event ->
            when (event) {
                is QuizEvent.NavigateToResults -> onFinish(...)
            }
        }
    }

    // 4. ROUTE TO UI — sealed class forces all states handled
    when (val state = uiState) {
        is HomeUiState.Loading  -> HomeLoadingScreen()
        is HomeUiState.Error    -> HomeLoadingScreen()   // TODO(Week 6): real error screen
        is HomeUiState.Content  -> HomeContentScreen(state = state, ...)
    }
}

// 5. STATELESS CONTENT — private, receives everything as parameters
@Composable
private fun HomeContentScreen(
    state: HomeUiState.Content,
    onStartQuiz: () -> Unit,
    ...
) { ... }
```

---

## Dependencies

The project uses the **Gradle Version Catalog** (`libs.versions.toml`) — a single file in `gradle/` that declares every version and library alias. The `build.gradle.kts` files reference aliases instead of hardcoded strings. This means version updates happen in one place.

```
gradle/
└── libs.versions.toml     ← all versions and library aliases live here
app/
└── build.gradle.kts       ← references aliases via libs.*
```

> **Rule:** never hardcode a version string in `build.gradle.kts`. If a library is not in the catalog yet, add it there first.

---

### gradle/libs.versions.toml

```toml
[versions]
# ── Core ──────────────────────────────────────────────────────────────────
agp                     = "8.7.3"
kotlin                  = "2.0.21"
ksp                     = "2.0.21-1.0.28"
coreKtx                 = "1.15.0"

# ── Compose ────────────────────────────────────────────────────────────────
# Single version controls the entire Compose library family via the BOM
composeBom              = "2024.10.00"
activityCompose         = "1.9.3"

# ── Lifecycle & ViewModel ──────────────────────────────────────────────────
lifecycle               = "2.8.7"

# ── Navigation ─────────────────────────────────────────────────────────────
navigation              = "2.8.4"            # Week 4

# ── Coroutines ─────────────────────────────────────────────────────────────
coroutines              = "1.9.0"            # Week 6

# ── Network ────────────────────────────────────────────────────────────────
retrofit                = "2.11.0"           # Week 6
okhttp                  = "4.12.0"           # Week 6

# ── ROOM ───────────────────────────────────────────────────────────────────
room                    = "2.6.1"            # Week 7

# ── Hilt ───────────────────────────────────────────────────────────────────
hilt                    = "2.52"             # Week 10
hiltNavCompose          = "1.2.0"            # Week 10

# ── Firebase ───────────────────────────────────────────────────────────────
# Single version controls the entire Firebase family via the BOM
firebaseBom             = "33.6.0"           # Weeks 8–11

# ── Image loading ──────────────────────────────────────────────────────────
coil                    = "3.0.4"

# ── DataStore ──────────────────────────────────────────────────────────────
datastore               = "1.1.1"            # Week 12

# ── Testing ────────────────────────────────────────────────────────────────
junit                   = "4.13.2"           # Week 12
junitExt                = "1.2.1"
espresso                = "3.6.1"
turbine                 = "1.2.0"            # Week 12 — Flow testing
mockk                   = "1.13.13"          # Week 12 — mocking

[libraries]
# ── Core ──────────────────────────────────────────────────────────────────
androidx-core-ktx       = { group = "androidx.core",     name = "core-ktx",      version.ref = "coreKtx" }

# ── Compose BOM ────────────────────────────────────────────────────────────
# Import the BOM, then declare all Compose libraries WITHOUT a version.ref —
# the BOM resolves the version automatically.
androidx-compose-bom            = { group = "androidx.compose",      name = "compose-bom",          version.ref = "composeBom" }
androidx-compose-ui             = { group = "androidx.compose.ui",   name = "ui" }
androidx-compose-ui-graphics    = { group = "androidx.compose.ui",   name = "ui-graphics" }
androidx-compose-ui-tooling     = { group = "androidx.compose.ui",   name = "ui-tooling" }
androidx-compose-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-compose-material3      = { group = "androidx.compose.material3", name = "material3" }
androidx-compose-material-icons = { group = "androidx.compose.material", name = "material-icons-extended" }
androidx-activity-compose       = { group = "androidx.activity",     name = "activity-compose",     version.ref = "activityCompose" }

# ── Lifecycle & ViewModel ──────────────────────────────────────────────────
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }
androidx-lifecycle-runtime-ktx       = { group = "androidx.lifecycle", name = "lifecycle-runtime-ktx",       version.ref = "lifecycle" }
androidx-lifecycle-runtime-compose   = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose",   version.ref = "lifecycle" }

# ── Navigation ─────────────────────────────────────────────────────────────
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigation" }

# ── Coroutines ─────────────────────────────────────────────────────────────
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }

# ── Network ────────────────────────────────────────────────────────────────
retrofit                    = { group = "com.squareup.retrofit2", name = "retrofit",              version.ref = "retrofit" }
retrofit-gson               = { group = "com.squareup.retrofit2", name = "converter-gson",        version.ref = "retrofit" }
okhttp-logging              = { group = "com.squareup.okhttp3",   name = "logging-interceptor",   version.ref = "okhttp" }

# ── ROOM ───────────────────────────────────────────────────────────────────
androidx-room-runtime       = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
androidx-room-ktx           = { group = "androidx.room", name = "room-ktx",     version.ref = "room" }
androidx-room-compiler      = { group = "androidx.room", name = "room-compiler", version.ref = "room" }  # ksp

# ── Hilt ───────────────────────────────────────────────────────────────────
hilt-android                = { group = "com.google.dagger",  name = "hilt-android",          version.ref = "hilt" }
hilt-compiler               = { group = "com.google.dagger",  name = "hilt-android-compiler",  version.ref = "hilt" }  # ksp
hilt-navigation-compose     = { group = "androidx.hilt",      name = "hilt-navigation-compose", version.ref = "hiltNavCompose" }

# ── Firebase BOM ───────────────────────────────────────────────────────────
# Same pattern as Compose BOM — import the BOM, libraries have no version.ref
firebase-bom                = { group = "com.google.firebase", name = "firebase-bom",           version.ref = "firebaseBom" }
firebase-auth               = { group = "com.google.firebase", name = "firebase-auth-ktx" }
firebase-firestore           = { group = "com.google.firebase", name = "firebase-firestore-ktx" }
firebase-database            = { group = "com.google.firebase", name = "firebase-database-ktx" }

# ── Image loading ──────────────────────────────────────────────────────────
coil-compose                = { group = "io.coil-kt.coil3", name = "coil-compose",        version.ref = "coil" }
coil-network-okhttp         = { group = "io.coil-kt.coil3", name = "coil-network-okhttp", version.ref = "coil" }

# ── DataStore ──────────────────────────────────────────────────────────────
androidx-datastore          = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastore" }

# ── Testing ────────────────────────────────────────────────────────────────
junit                               = { group = "junit",                       name = "junit",                          version.ref = "junit" }
androidx-junit                      = { group = "androidx.test.ext",           name = "junit",                          version.ref = "junitExt" }
androidx-espresso-core              = { group = "androidx.test.espresso",      name = "espresso-core",                  version.ref = "espresso" }
kotlinx-coroutines-test             = { group = "org.jetbrains.kotlinx",       name = "kotlinx-coroutines-test",        version.ref = "coroutines" }
turbine                             = { group = "app.cash.turbine",            name = "turbine",                        version.ref = "turbine" }
mockk                               = { group = "io.mockk",                    name = "mockk",                          version.ref = "mockk" }
androidx-compose-ui-test-junit4     = { group = "androidx.compose.ui",         name = "ui-test-junit4" }
androidx-compose-ui-test-manifest   = { group = "androidx.compose.ui",         name = "ui-test-manifest" }

[plugins]
android-application     = { id = "com.android.application",                version.ref = "agp" }
android-library         = { id = "com.android.library",                    version.ref = "agp" }
kotlin-android          = { id = "org.jetbrains.kotlin.android",            version.ref = "kotlin" }
kotlin-compose          = { id = "org.jetbrains.kotlin.plugin.compose",     version.ref = "kotlin" }
ksp                     = { id = "com.google.devtools.ksp",                 version.ref = "ksp" }
hilt                    = { id = "com.google.dagger.hilt.android",          version.ref = "hilt" }
google-services         = { id = "com.google.gms.google-services",          version = "4.4.2" }
```

---

### app/build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.ksp)               // ROOM + Hilt annotation processing
    alias(libs.plugins.hilt)              // Week 10
    alias(libs.plugins.google.services)   // Week 8
}

android {
    compileSdk = 35
    namespace  = "com.yourname.triviasparks"

    defaultConfig {
        applicationId = "com.yourname.triviasparks"
        minSdk        = 24
        targetSdk     = 35
        versionCode   = 1
        versionName   = "1.0.0"
    }

    buildFeatures { compose = true }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}

dependencies {

    // ── Compose BOM ───────────────────────────────────────────────────────
    val composeBom = platform(libs.androidx.compose.bom)
    implementation(composeBom)
    androidTestImplementation(composeBom)

    implementation(libs.androidx.compose.ui)
    implementation(libs.androidx.compose.ui.graphics)
    implementation(libs.androidx.compose.ui.tooling.preview)
    implementation(libs.androidx.compose.material3)
    implementation(libs.androidx.compose.material.icons)
    implementation(libs.androidx.activity.compose)
    debugImplementation(libs.androidx.compose.ui.tooling)

    // ── Core ──────────────────────────────────────────────────────────────
    implementation(libs.androidx.core.ktx)

    // ── Lifecycle & ViewModel ─────────────────────────────────────────────
    implementation(libs.androidx.lifecycle.viewmodel.compose)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.lifecycle.runtime.compose)

    // ── Navigation ────────────────────────────────────────────────────────
    // Week 4
    implementation(libs.androidx.navigation.compose)

    // ── Coroutines ────────────────────────────────────────────────────────
    // Week 6
    implementation(libs.kotlinx.coroutines.android)

    // ── Retrofit — Open Trivia Database API ──────────────────────────────
    // Week 6
    implementation(libs.retrofit)
    implementation(libs.retrofit.gson)
    implementation(libs.okhttp.logging)

    // ── ROOM — local database ─────────────────────────────────────────────
    // Week 7
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)

    // ── Hilt — dependency injection ───────────────────────────────────────
    // Week 10
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
    implementation(libs.hilt.navigation.compose)

    // ── Firebase BOM ──────────────────────────────────────────────────────
    // Weeks 8–11
    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)
    implementation(libs.firebase.firestore)
    implementation(libs.firebase.database)

    // ── Image loading — Coil ──────────────────────────────────────────────
    implementation(libs.coil.compose)
    implementation(libs.coil.network.okhttp)

    // ── DataStore — dark mode preference ─────────────────────────────────
    // Week 12
    implementation(libs.androidx.datastore)

    // ── Testing ───────────────────────────────────────────────────────────
    // Week 12
    testImplementation(libs.junit)
    testImplementation(libs.kotlinx.coroutines.test)
    testImplementation(libs.turbine)
    testImplementation(libs.mockk)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    androidTestImplementation(libs.androidx.compose.ui.test.junit4)
    debugImplementation(libs.androidx.compose.ui.test.manifest)
}
```

> **Why two BOMs?**
> The Compose BOM and the Firebase BOM each manage a family of libraries. Using a BOM means you specify one version number and all related libraries stay compatible. Never mix BOM-managed libraries with manually pinned versions — they will conflict.
>
> **Why Version Catalog?**
> Hardcoded strings like `"androidx.compose.ui:ui:1.7.4"` scattered across multiple `build.gradle.kts` files means a version bump requires a find-and-replace across the whole project. With the catalog, you change one line in `libs.versions.toml` and every module picks it up instantly. It also gives autocomplete in Android Studio for `libs.*` aliases.

---

## KDoc Guidelines

KDoc is Kotlin's documentation format. It powers Android Studio's quick-look tooltips (hover over any symbol) and can generate HTML documentation. Write it as you code — not at the end.

### Rules

| What | KDoc required? | Format |
|---|---|---|
| `public` class, function, property | Yes | Full `/** */` block |
| `internal` class, function, property | Yes | Full `/** */` block |
| `private` function inside a file | No | Inline `//` comment if the logic is non-obvious |
| `@Composable` function (any visibility) | Yes | Full block — parameters are the public contract |
| `data class` fields | No block needed | Inline `//` per field |
| `sealed class` + each subclass | Yes | Block on the sealed class, one-liner on each subclass |
| Test functions | No | The function name should be self-documenting |

---

### `@Composable` function

Parameters are the composable's contract — document all of them. `modifier` always goes last and always has the same description.

```kotlin
/**
 * Displays a tappable category row card with an icon, name, and question count badge.
 *
 * Used in [CategoryScreen] inside a [LazyColumn].
 *
 * @param category  The category data to display.
 * @param onClick   Called when the user taps anywhere on the card.
 * @param modifier  Applied to the outermost [Card] element.
 */
@Composable
fun CategoryCard(
    category: Category,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) { ... }


/**
 * Pill-shaped chip that shows a difficulty level with its semantic colour.
 *
 * Colour follows the Dreamscape theme tokens:
 * Easy → mint green, Medium → sunny yellow, Hard → strawberry red.
 *
 * @param difficulty  One of "easy", "medium", or "hard" (case-insensitive).
 *                    Falls back to [MaterialTheme.colorScheme.outline] for unknown values.
 * @param isSelected  When true applies the filled background and coloured border.
 *                    When false renders as a transparent outlined pill.
 * @param onClick     Called when the user taps the chip.
 * @param modifier    Applied to the outermost layout element.
 */
@Composable
fun DifficultyChip(
    difficulty: String,
    isSelected: Boolean,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) { ... }
```

---

### `public` class

Document what the class represents and any important constraints or relationships.

```kotlin
/**
 * ViewModel for [QuizScreen].
 *
 * Owns the quiz session state — current question index, score, and countdown timer.
 * Exposes [uiState] as a [StateFlow] that the UI observes.
 *
 * Questions are loaded via [QuestionRepository] which is injected by Hilt.
 * The timer is started automatically when [loadQuestions] succeeds and cancelled
 * when the ViewModel is cleared.
 *
 * @see QuizUiState
 * @see QuestionRepository
 */
@HiltViewModel
class QuizViewModel @Inject constructor(
    private val questionRepository: QuestionRepository
) : ViewModel() { ... }
```

---

### `internal` class

`internal` means visible within the module but not outside it. Document it the same as `public` — other files in the project will use it.

```kotlin
/**
 * Retrofit service interface for the [Open Trivia Database API](https://opentdb.com).
 *
 * Internal to the data layer — outside layers interact with [QuestionRepository],
 * not this interface directly.
 *
 * All responses contain HTML-encoded strings.
 * Use [String.toHtmlDecoded] before passing values to the domain layer.
 */
internal interface TriviaApiService {

    /**
     * Fetches a list of trivia questions.
     *
     * @param amount    Number of questions to return. Must be between 1 and 50.
     * @param category  Open Trivia Database category ID. Null returns any category.
     * @param difficulty  "easy", "medium", or "hard". Null returns any difficulty.
     * @param type      Always pass "multiple" for Trivia Sparks (4-option questions).
     */
    @GET("api.php")
    suspend fun getQuestions(
        @Query("amount")     amount: Int,
        @Query("category")   category: Int?,
        @Query("difficulty") difficulty: String?,
        @Query("type")       type: String = "multiple"
    ): TriviaResponse
}
```

---

### `data class`

One KDoc block on the class. Fields get inline `//` comments — no individual `@param` per field (it creates too much noise on models with many fields).

```kotlin
/**
 * A single trivia question in the domain layer.
 *
 * This is the model used throughout the app — it is mapped from [TriviaQuestionDto]
 * in the data layer before being passed to the UI.
 *
 * Note: [text] and [correctAnswer] arrive HTML-encoded from the API.
 * Always call [String.toHtmlDecoded] before displaying them.
 */
data class Question(
    val id: String,                       // Generated locally — the API has no stable ID
    val text: String,                     // HTML-encoded. Decode before displaying.
    val correctAnswer: String,            // HTML-encoded. Decode before displaying.
    val incorrectAnswers: List<String>,   // Always 3 items for multiple-choice type
    val category: String,                 // Human-readable category name from the API
    val difficulty: String                // "easy" | "medium" | "hard" — always lowercase
)


/**
 * Represents one entry in the user's completed quiz history.
 * Stored locally in ROOM via [QuizResultEntity].
 */
data class QuizResult(
    val id: Long,               // ROOM auto-generated primary key
    val categoryName: String,
    val score: Int,             // Number of correct answers
    val totalQuestions: Int,
    val difficulty: String,
    val completedAt: Long       // Unix timestamp in milliseconds
)
```

---

### `sealed class`

Document the sealed class itself (what it represents and where it is observed), then a one-liner on each subclass.

```kotlin
/**
 * Represents every possible state of [QuizScreen].
 *
 * Emitted by [QuizViewModel.uiState] as a [StateFlow].
 * The screen uses a `when` expression to render the correct content for each state.
 */
sealed class QuizUiState {

    /** Questions are being fetched — show a full-screen loading indicator. */
    object Loading : QuizUiState()

    /**
     * Questions loaded — the quiz is active.
     *
     * @param questions      Full list for the session. Never empty.
     * @param currentIndex   Zero-based index of the question currently displayed.
     * @param score          Number of correct answers so far.
     * @param timeLeft       Seconds remaining on the current question's countdown.
     * @param selectedAnswer The answer the user tapped, or null if not yet answered.
     */
    data class Active(
        val questions: List<Question>,
        val currentIndex: Int,
        val score: Int,
        val timeLeft: Int,
        val selectedAnswer: String?
    ) : QuizUiState()

    /** All questions answered — navigate to [ResultsScreen]. */
    data class Finished(val score: Int, val totalQuestions: Int) : QuizUiState()

    /** Network or parse error — show an error message with a retry button. */
    data class Error(val message: String) : QuizUiState()
}
```

---

### What NOT to write

```kotlin
// ✗ Restates the function name — zero information added
/**
 * Gets the score.
 */
fun getScore(): Int = score


// ✗ Documents the implementation (the HOW), not the contract (the WHAT)
/**
 * Iterates over the questions list, checks each item's difficulty field against
 * the input string using equals(), and returns a new list of matching items.
 */
fun filterByDifficulty(difficulty: String): List<Question>

// ✓ Documents the contract — what it does, edge cases, what callers can rely on
/**
 * Returns questions matching [difficulty].
 * Returns an empty list when no questions match — never throws.
 */
fun filterByDifficulty(difficulty: String): List<Question>


// ✗ @param that restates the parameter name
/**
 * Loads quiz questions.
 * @param categoryId The category ID.
 * @param difficulty The difficulty.
 */
suspend fun loadQuestions(categoryId: Int, difficulty: String)

// ✓ @param that adds information the name alone doesn't give
/**
 * Fetches questions for [categoryId] from the remote API and caches them locally.
 * Emits [QuizUiState.Loading] immediately, then [QuizUiState.Active] or [QuizUiState.Error].
 *
 * @param categoryId  Open Trivia Database category ID (9–32). See [Category.id].
 * @param difficulty  "easy", "medium", or "hard". Passed directly to the API — do not localise.
 */
suspend fun loadQuestions(categoryId: Int, difficulty: String)


// ✗ KDoc on a private helper — this is internal noise
/**
 * Formats the score as a string.
 */
private fun formatScore(score: Int): String = "$score pts"

// ✓ Inline comment only — and only when the logic is non-obvious
private fun formatScore(score: Int): String = "$score pts"  // displayed in the top bar pill
```

---

## Git Workflow

### Branch naming

```
feature/week2-home-screen
feature/week3-quiz-state
fix/category-list-overflow
refactor/week5-viewmodel
```

Format: `type/weekN-short-description`
Types: `feature` · `fix` · `refactor` · `docs`

### Commit message format

```
feat(home): add stat pills row with score and rank

fix(category): prevent LazyColumn crash inside scrollable Column

refactor(quiz): move score logic to QuizViewModel
```

Format: `type(scope): short description in present tense`
Types: `feat` · `fix` · `refactor` · `docs` · `test` · `chore`

> This is the [Conventional Commits](https://www.conventionalcommits.org/) standard. It is used by most open-source Android projects and is expected in professional teams.

### Weekly submission

1. Create a branch from `main`: `git checkout -b feature/weekN-deliverable`
2. Commit your work with meaningful messages as you go
3. Push the branch: `git push origin feature/weekN-deliverable`
4. Open a Pull Request targeting `main`
5. PR title: `Week N — Deliverable name` (e.g. `Week 2 — HomeScreen, CategoryScreen, QuizDetailScreen`)
6. Add a screenshot of the running screen in the PR description

> Never commit directly to `main`.

### .gitignore — what to never commit

The default Android `.gitignore` covers most cases. Make sure these are always ignored:

```
google-services.json     # contains Firebase project credentials
local.properties         # contains your local SDK path
*.keystore               # signing keys
.env                     # any local environment variables
```

---

## References

These are standard resources — no explanation needed, just links for when you need them.

- [Kotlin documentation](https://kotlinlang.org/docs/home.html)
- [Jetpack Compose documentation](https://developer.android.com/jetpack/compose/documentation)
- [Material Design 3](https://m3.material.io/)
- [Guide to app architecture](https://developer.android.com/topic/architecture)
- [Firebase documentation](https://firebase.google.com/docs)
- [Open Trivia Database API](https://opentdb.com/api_config.php)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [KDoc syntax reference](https://kotlinlang.org/docs/kotlin-doc.html)
