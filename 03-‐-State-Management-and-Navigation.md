# 03 & 04 — State Management + Navigation

**Previous:** [02 — Jetpack Compose ‐ Compose Fundamentals](../wiki/02-‐-Jetpack-Compose-‐-Compose-Fundamentals) · **Next:** [05 — ViewModel & StateFlow](../Week-5)

---

## What We Deliver

The app goes from disconnected static screens to a **fully navigable, fully interactive experience**.

| Tag | Deliverable |
|---|---|
| `v0.2-state` | Difficulty chips toggle · search bar filters · timer ticks · answers highlight and switch |
| `v0.3-navigation` | All screens connected · bottom nav works · back stack correct · placeholder screens |

---

## Concepts and How We Apply Them

| Concept | What it means | Where in Trivia Sparks |
|---|---|---|
| `remember` | Survives recomposition — value is preserved across re-runs | `selectedDifficulty`, `searchQuery`, `selectedAnswer`, `timeLeft` |
| `mutableStateOf` | Observable value — composables that read it recompose when it changes | Every state variable this week |
| `mutableIntStateOf` | Optimised version of `mutableStateOf` for `Int` — avoids boxing | `timeLeft`, `correctCount` |
| State hoisting | Move state up to the owner — child composables receive it as a parameter | `DifficultySection` receives state, `CategoryScreen` owns it |
| `derivedStateOf` | Derived value that only recomputes when its inputs change | `filteredCategories` derived from `searchQuery` |
| `LaunchedEffect` | Runs a coroutine scoped to the composable — cancels when it leaves | Countdown timer in `QuizScreen` |
| `SideEffect` | Runs after every recomposition — for observing, not changing state | Recomposition counter in `QuizStateDemo` |
| `NavController` | Manages the back stack and triggers navigation | Created in `MainActivity`, passed to `AppNavGraph` |
| `NavHost` | Declares the navigation graph — all routes and their composables | `AppNavGraph.kt` |
| Composable routes | String-based addresses for each screen | `Routes.kt` |
| Navigation arguments | Typed data passed between screens via the route | `categoryId`, `difficulty` from `QuizDetailScreen` to `QuizScreen` |
| `popBackStack` | Removes the current screen from the back stack | Back arrows, X buttons |
| `navigateTab` | Tab switching without back-stack buildup | Bottom navigation bar |

> 📖 [State documentation](https://developer.android.com/jetpack/compose/state) · [Navigation documentation](https://developer.android.com/jetpack/compose/navigation)

---

## Part 1 — State

The animations in `QuizScreen` were built in Week 2. **This week they fire.** One `LaunchedEffect` and one `mutableStateOf` is all it takes — all four timer animations and all four answer animations start working simultaneously.

---

### Theme — What Changes This Week

No new tokens or colours. State changes reveal animations already built into the Dreamscape theme:

- `animateColorAsState` on `AnswerOptionCard` fires the moment `selectedAnswer` gets a value
- `AnimatedTimerRing` colour shift and pulse fire the moment `timeLeft` decrements
- Difficulty chip border and tint animate the moment `selectedDifficulty` changes

**The lesson:** build the animation infrastructure early, connect the state when the concept is taught.

---

### CategoryScreen — Difficulty Chips + Live Search

**Files changed:** `ui/screens/category/CategoryScreen.kt`

Three state values are added. `selectedDifficulty` and `searchQuery` are plain `mutableStateOf`. `filteredCategories` is derived — it only recomputes when `searchQuery` changes.

```kotlin
var selectedDifficulty by remember { mutableStateOf("Easy") }
var searchQuery        by remember { mutableStateOf("") }

// derivedStateOf — only recomputes when searchQuery changes.
// Without it, the filter runs on every recomposition regardless of cause.
val filteredCategories by remember {
    derivedStateOf {
        if (searchQuery.isBlank()) categories
        else categories.filter { it.name.contains(searchQuery, ignoreCase = true) }
    }
}
```

`DifficultySection` is now stateless — it receives `selectedDifficulty` and `onDifficultySelected`. It does not own state. This is **state hoisting**.

```kotlin
DifficultySection(
    selectedDifficulty   = selectedDifficulty,
    onDifficultySelected = { selectedDifficulty = it }   // update from child
)
```

`AppSearchBar` now receives real parameters:

```kotlin
AppSearchBar(
    value         = searchQuery,
    onValueChange = { searchQuery = it },
    placeholder   = "Search categories..."
)
```

**`LazyColumn` now uses `filteredCategories`**, not `categories`. The list updates automatically as the player types.

**What is still static:**

| Element | Becomes live |
|---|---|
| `categories` list | Week 6 — Open Trivia Database API |
| `onCategoryClick` | Week 4 — navigate to `QuizDetailScreen` |

---

### QuizDetailScreen — Difficulty Selection

**Files changed:** `ui/screens/quiz/detail/QuizDetailScreen.kt`

`selectedDifficulty` moves from a hardcoded parameter to real state. The `remember(quiz.id)` key resets the selection if a different quiz is shown — without the key, the old selection would persist.

```kotlin
// remember(quiz.id) — resets to quiz.difficulty when quiz changes
var selectedDifficulty by remember(quiz.id) { mutableStateOf(quiz.difficulty) }
```

`onPlaySolo` signature changes — it now receives the difficulty the player selected:

```kotlin
onPlaySolo: (difficulty: String) -> Unit

// Called as:
onPlaySolo = { onPlaySolo(selectedDifficulty) }
```

This means the nav graph receives the exact difficulty the player picked, not the hardcoded default.

**What is still static:**

| Element | Becomes live |
|---|---|
| `quiz` data | Week 4 — nav args |
| `onPlaySolo` | Week 4 — navigate to `QuizScreen` |

---

### QuizScreen — Timer + Answer Switching

**Files changed:** `ui/screens/quiz/game/QuizGameScreen.kt`

Two state values drive everything. `selectedAnswer` updates freely on every tap — answers are **switchable while the timer runs**. `isAnswerLocked` becomes `true` only at lock time.

```kotlin
var selectedAnswer by remember { mutableStateOf<String?>(null) }
var isAnswerLocked  by remember { mutableStateOf(false) }
var timeLeft        by remember { mutableIntStateOf(totalTime) }
```

**Why two variables and not one?**
Using `selectedAnswer != null` as `hasAnswered` would lock the answer the moment the player taps — no switching. The separate `isAnswerLocked` flag only flips once, letting the player change their mind freely until the timer runs out.

**The countdown timer:**

```kotlin
LaunchedEffect(key1 = questionNumber) {
    timeLeft       = totalTime
    selectedAnswer = null
    isAnswerLocked = false
    while (timeLeft > 0) {
        delay(1000L)   // suspend — never blocks the main thread
        timeLeft--
    }
    // Timer expired — lock the answer
    isAnswerLocked = true
    if (selectedAnswer == correctAnswer) correctCount++
}
```

`key1 = questionNumber` — the effect restarts automatically when the question changes, resetting all state. Never use `Timer` — it runs on a background thread and crashes when touching Compose state.

**Lock on Next Question tap:**

```kotlin
// Guard prevents double-counting if timer fires at the same moment
if (!isAnswerLocked) {
    isAnswerLocked = true
    if (selectedAnswer == correctAnswer) correctCount++
}
onNextQuestion()
```

**`hasAnswered = isAnswerLocked`** — not `selectedAnswer != null`. This is what allows switching.

**What is still static:**

| Element | Becomes live |
|---|---|
| `correctAnswer` / `questionText` / `answers` | Week 4 — nav args |
| `questionNumber` / `totalQuestions` | Week 5 — `QuizViewModel` |
| `QuizScreen → ResultsScreen` | Week 5 — `QuizViewModel` knows last question |

---

### Teaching Tool — QuizStateDemo

**File:** `classes/week3/QuizStateDemo.kt` — not production code, never shipped.

A `STATE INSPECTOR` panel wraps the real quiz components, making the invisible visible:

| What you see | What it teaches |
|---|---|
| `selectedAnswer` updates on tap | `mutableStateOf` drives recomposition |
| Switch between answers freely | `isAnswerLocked` separate from `selectedAnswer` |
| `recompositions` increments every tick AND every tap | `SideEffect` + recomposition scope |
| `effectStatus` flips RUNNING → COMPLETED | `LaunchedEffect` lifecycle |
| Reset button restarts the timer | `key1` restart behaviour |

```kotlin
// SideEffect runs after every successful recomposition
// It is not a state change — it observes without causing more recomposition
SideEffect { recomposeCount++ }
```

---

## Part 2 — Navigation

All screens exist. All screens are interactive. Now they connect to each other.

---

### File structure

```
ui/navigation/
├── Routes.kt           ← all route constants + builder functions
├── AppNavGraph.kt      ← NavHost + all composable() destinations
└── NavExtensions.kt    ← navigateTab() extension function

ui/screens/placeholder/
└── PlaceholderScreen.kt  ← themed "coming soon" screen with AppBottomBar
```

---

### Routes.kt — no magic strings

```kotlin
object Routes {
    const val HOME        = "home"
    const val CATEGORY    = "category"
    const val QUIZ_DETAIL = "quiz_detail/{categoryId}"
    const val QUIZ        = "quiz/{categoryId}/{difficulty}"
    const val RESULTS     = "results/{categoryId}/{difficulty}/{score}/{correct}/{wrong}/{time}"
    // ...

    fun quizDetail(categoryId: Int) = "quiz_detail/$categoryId"
    fun quiz(categoryId: Int, difficulty: String) = "quiz/$categoryId/$difficulty"
    fun results(categoryId: Int, difficulty: String, score: Int,
                correct: Int, wrong: Int, time: Int) = "results/$categoryId/$difficulty/$score/$correct/$wrong/$time"
}
```

Route builder functions prevent magic strings at call sites. Never write `"quiz_detail/17"` directly.

---

### NavExtensions.kt — tab switching

```kotlin
fun NavController.navigateTab(route: String) {
    navigate(route) {
        popUpTo(Routes.HOME) { saveState = true }  // no back-stack buildup
        launchSingleTop = true                      // no duplicate destinations
        restoreState    = true                      // restore tab state on return
    }
}
```

Without these three options, pressing back from a tab navigates to the previous tab instead of exiting the app.

---

### AppNavGraph — screens never see NavController

```kotlin
// Screens receive lambdas — not NavController
composable(Routes.HOME) {
    HomeScreen(
        onStartQuiz   = { navController.navigate(Routes.CATEGORY) },
        onNavSelected = { route -> navController.navigateTab(route) },
        selectedRoute = currentRoute   // from currentBackStackEntryAsState()
    )
}

composable(Routes.QUIZ_DETAIL, arguments = ...) { backStackEntry ->
    val categoryId = backStackEntry.arguments?.getInt("categoryId") ?: 0
    QuizDetailScreen(
        onPlaySolo = { difficulty ->
            navController.navigate(Routes.quiz(categoryId, difficulty))
        }
    )
}
```

`currentBackStackEntryAsState()` reads the active destination reactively — it drives `selectedRoute` in `HomeScreen` so the correct bottom nav tab is always highlighted.

---

### MainActivity — one change

```kotlin
// Before (Week 2)
setContent {
    TriviaSparksTheme { HomeScreen() }  // static, no navigation
}

// After (Week 4)
setContent {
    TriviaSparksTheme {
        val navController = rememberNavController()
        AppNavGraph(navController = navController)  // full navigation
    }
}
```

---

### PlaceholderScreen — bottom nav works on every tab

Each unbuilt tab shows a themed screen with the `AppBottomBar` — the player is never stuck.

```kotlin
composable(Routes.LEADERBOARD) {
    PlaceholderScreen(
        title         = "Leaderboard",
        description   = "See how you rank against players worldwide.",
        comingIn      = "Week 9",
        iconRes       = R.drawable.ic_trophy,
        selectedRoute = Routes.LEADERBOARD,     // correct tab highlighted
        onNavSelected = { route -> navController.navigateTab(route) }
    )
}
```

Replaced screen by screen — Week 7 (History), Week 8 (Profile), Week 9 (Leaderboard).

---

### Back stack behaviour

| Action | Result |
|---|---|
| Tap Start Quiz | `HOME → CATEGORY` |
| Tap a category row | `CATEGORY → QUIZ_DETAIL` |
| Tap back arrow | pops current screen |
| Tap Play Solo | `QUIZ_DETAIL → QUIZ/{id}/{difficulty}` |
| Tap X on Quiz | pops back to `CATEGORY` (not just one step) |
| Tap close on Results | navigates to `HOME`, clears quiz stack |
| Tap Try Again | pops Results, pushes fresh Quiz with same args |
| Switch bottom tabs | `popUpTo(HOME)` — no buildup |

---

## Checklist

- [ ] Difficulty chips toggle on `CategoryScreen` and `QuizDetailScreen`
- [ ] Search bar filters the category list in real time
- [ ] Timer ticks — ring colour shifts coral → yellow → red
- [ ] Tapping an answer highlights it; tapping another switches the selection
- [ ] Timer expiry locks the answer and reveals correct/wrong highlight
- [ ] Next Question is disabled until an answer is selected
- [ ] Tapping Start Quiz navigates to `CategoryScreen`
- [ ] Tapping a category row navigates to `QuizDetailScreen`
- [ ] Play Solo navigates to `QuizScreen` with the selected difficulty
- [ ] Back arrows and X buttons work correctly
- [ ] Bottom nav switches tabs without rebuilding the back stack
- [ ] Placeholder screens show on Leaderboard, History, Profile tabs
- [ ] PRs merged and tagged `v0.2-state` and `v0.3-navigation`

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| State inside `DifficultyChip` instead of hoisted | Hoist to the parent — chip only receives `isSelected` |
| `Timer` instead of `LaunchedEffect` | `Timer` runs on a background thread — always use `LaunchedEffect` + `delay` |
| Missing `key1` on `LaunchedEffect` | Without `key1 = questionNumber`, the timer never resets between questions |
| `selectedAnswer != null` as `hasAnswered` | Locks on first tap — use separate `isAnswerLocked` to allow switching |
| `navigate()` without `popUpTo` on bottom tabs | Back stack grows infinitely — use `navigateTab()` extension |
| Passing `NavController` into a composable | Composables become untestable — pass lambda callbacks instead |
| Magic route strings at call sites | Always use `Routes.*` constants and builder functions |
| `negative padding` for hero overlap | Use `Modifier.offset()` — `padding` throws `IllegalArgumentException` on negative values |

---

## Presentations

| # | Topic | Link |
|---|---|---|
| 1 | State — `remember`, `mutableStateOf`, hoisting | [w3-p1-state](../presentations/w3-p1-state) |
| 2 | Compose lifecycle — `LaunchedEffect`, `SideEffect` | [w3-p2-lifecycle](../presentations/w3-p2-lifecycle) |
| 3 | `derivedStateOf` and derived state | [w3-p3-derived-state](../presentations/w3-p3-derived-state) |
| 4 | Navigation — `NavHost`, routes, arguments | [w4-p1-navigation](../presentations/w4-p1-navigation) |
| 5 | Back stack — `popUpTo`, `launchSingleTop`, `restoreState` | [w4-p2-backstack](../presentations/w4-p2-backstack) |

---

## References

- [State and Jetpack Compose](https://developer.android.com/jetpack/compose/state)
- [Side effects in Compose](https://developer.android.com/jetpack/compose/side-effects)
- [Navigation Compose documentation](https://developer.android.com/jetpack/compose/navigation)
- [Navigating with arguments](https://developer.android.com/jetpack/compose/navigation#nav-with-args)
- [Bottom navigation best practices](https://developer.android.com/jetpack/compose/navigation#bottom-nav)
- [State hoisting](https://developer.android.com/jetpack/compose/state-hoisting)
- [derivedStateOf](https://developer.android.com/jetpack/compose/side-effects#derivedstateof)
