**Previous:** [Week 3 & 4 — State + Navigation](../Week-3-4) · **Next:** [Week 6 — REST API + Retrofit](../Week-6)

---

## What We Deliver

Every screen gets a `ViewModel`. All state moves out of composables. The app now survives rotation without losing the timer, the selected difficulty, or the search query.

| Tag | Deliverable |
|---|---|
| `v0.4-mvvm` | All four screens driven by ViewModels · `QuizScreen → ResultsScreen` navigation wired |

**New files this week:**

| File | What it does |
|---|---|
| `HomeUiState.kt` | `Loading / Content / Error` |
| `HomeViewModel.kt` | Owns mock user data, friends, quiz list |
| `CategoryUiState.kt` | `Loading / Content / Error` — includes `filteredCategories` |
| `CategoryViewModel.kt` | Owns difficulty, search query, filtered list |
| `QuizDetailUiState.kt` | `Loading / Content / Error` |
| `QuizDetailViewModel.kt` | Reads `categoryId` from `SavedStateHandle`, owns `selectedDifficulty` |
| `QuizUiState.kt` | `Loading / Active / Finished` |
| `QuizEvent.kt` | `NavigateToResults` — one-time navigation event |
| `QuizViewModel.kt` | Owns timer, answer selection, score, navigation event |

---

## Concepts and How We Apply Them

| Concept | What it means | Where in Trivia Sparks |
|---|---|---|
| `ViewModel` | Survives configuration changes — rotation, fold, dark mode toggle | All four screens |
| `StateFlow` | Observable stream — latest value always available, replays on collect | All ViewModels expose `uiState: StateFlow<*>` |
| `MutableStateFlow` | Private write side — `_uiState`. Public read: `uiState = _uiState.asStateFlow()` | All ViewModels |
| `SharedFlow` | One-time events — not replayed on resubscription | `QuizViewModel.events` → `NavigateToResults` |
| `collectAsStateWithLifecycle` | Pauses collection in background — saves battery | Every screen collects `uiState` |
| Sealed class `UiState` | `Loading / Content / Error` — compiler enforces all cases handled | All four `*UiState.kt` files |
| Unidirectional Data Flow | State flows down, events flow up — screen never mutates state directly | Every screen calls ViewModel functions |
| `SavedStateHandle` | Nav args available in ViewModel — no need to pass from composable | `QuizDetailViewModel` reads `categoryId` |
| `viewModelScope` | Coroutine scope tied to ViewModel lifecycle — auto-cancelled on `onCleared()` | Timer job in `QuizViewModel` |
| Pure UI layer | Screen owns zero state — reads `uiState`, calls ViewModel functions | All four screens this week |

> 📖 [ViewModel documentation](https://developer.android.com/topic/libraries/architecture/viewmodel) · [StateFlow docs](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)

---

## The Core Pattern

Every screen in the app now follows this structure. Learn it once, apply it everywhere.

```
ViewModel                          Screen
─────────                          ──────
_uiState: MutableStateFlow  ──►   val state by viewModel.uiState
                                       .collectAsStateWithLifecycle()
_events: MutableSharedFlow  ──►   LaunchedEffect(Unit) {
                                       viewModel.events.collect { ... }
                                   }
                            ◄──   viewModel.someAction()  ← user tap
```

**`StateFlow` for state, `SharedFlow` for events — why two?**

`StateFlow` always replays its latest value to new collectors. If navigation were in `StateFlow`, rotating the phone would re-navigate. `SharedFlow` fires once and is gone — safe for navigation events.

---

## Why ViewModel Survives Rotation

```
remember { mutableStateOf(...) }     ← destroyed on rotation → state resets
ViewModel                            ← survives rotation → state preserved
```

Before Week 5, rotating the phone mid-quiz reset the timer and cleared the selected answer. The `ViewModel` is owned by the `ViewModelStore`, which is retained across configuration changes. `remember` is owned by the composition, which is destroyed and recreated on rotation.

---

## HomeScreen

**Files changed:** `ui/screens/home/HomeScreen.kt`
**New files:** `HomeUiState.kt`, `HomeViewModel.kt`

`HomeScreen` previously had all mock data as default parameter values. Those are gone — the screen now reads from `HomeViewModel.uiState`.

```kotlin
@Composable
fun HomeScreen(viewModel: HomeViewModel = viewModel(), ...) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    when (val state = uiState) {
        is HomeUiState.Loading  -> HomeLoadingScreen()
        is HomeUiState.Error    -> HomeLoadingScreen()   // TODO(Week 6)
        is HomeUiState.Content  -> HomeContentScreen(state = state, ...)
    }
}
```

`HomeContentScreen` is a private stateless composable — it receives `state: HomeUiState.Content` and renders it. All data (`state.userName`, `state.friends`, `state.quizItems`) comes from the ViewModel.

**What is still mock and when it becomes live:**

| Element | Becomes live |
|---|---|
| `userName`, `totalScore`, `rank` | Week 8 — Firebase Auth + Firestore |
| `friends` list | Week 9 — Firestore |
| `quizItems` | Week 6 — Open Trivia Database API |

---

## CategoryScreen

**Files changed:** `ui/screens/category/CategoryScreen.kt`
**New files:** `CategoryUiState.kt`, `CategoryViewModel.kt`

The `remember { mutableStateOf("Easy") }`, `remember { mutableStateOf("") }`, and `derivedStateOf` blocks are gone from the composable. They now live in `CategoryViewModel`.

**The filtering moves to the ViewModel:**
```kotlin
// Before — inside composable
val filteredCategories by remember {
    derivedStateOf { ... }   // survives recomposition, not rotation
}

// After — inside ViewModel
fun onSearchQuery(query: String) {
    _uiState.update { state ->
        state.copy(
            searchQuery        = query,
            filteredCategories = filter(state.allCategories, query)
        )
    }
}
```

The composable calls `viewModel.selectDifficulty(it)` and `viewModel.onSearchQuery(it)` — it never owns the values.

**What is still mock and when it becomes live:**

| Element | Becomes live |
|---|---|
| `categories` list | Week 6 — Open Trivia Database API |

---

## QuizDetailScreen

**Files changed:** `ui/screens/quizDetail/QuizDetailScreen.kt`
**New files:** `QuizDetailUiState.kt`, `QuizDetailViewModel.kt`

The `remember(quiz.id) { mutableStateOf(quiz.difficulty) }` is gone. The key insight this week: `QuizDetailViewModel` reads `categoryId` from `SavedStateHandle` without the composable passing it.

```kotlin
class QuizDetailViewModel(
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    // Navigation Compose automatically populates this from quiz_detail/{categoryId}
    private val categoryId: Int = savedStateHandle["categoryId"] ?: 0
    ...
}
```

**Why `SavedStateHandle` and not a constructor parameter?**
Navigation arguments are part of the back stack entry. `SavedStateHandle` gives the ViewModel direct access — and it also survives process death, not just rotation. The composable never needs to pass the ID explicitly.

**What is still mock and when it becomes live:**

| Element | Becomes live |
|---|---|
| `quiz` data | Week 6 — `QuizRepository.fetchQuizDetail(categoryId)` |

---

## QuizScreen

**Files changed:** `ui/screens/quiz/game/QuizScreen.kt`
**New files:** `QuizUiState.kt`, `QuizEvent.kt`, `QuizViewModel.kt`

`QuizScreen` is the most complete example of the MVVM pattern this week. The screen went from 60+ lines of state management to three lines:

```kotlin
val uiState by viewModel.uiState.collectAsStateWithLifecycle()

// One-time event — collects once, never replays on rotation
LaunchedEffect(Unit) {
    viewModel.events.collect { event ->
        when (event) {
            is QuizEvent.NavigateToResults -> onFinish(
                event.score, event.correctCount, event.wrongCount, event.timeSeconds
            )
        }
    }
}

when (val state = uiState) {
    is QuizUiState.Loading  -> QuizLoadingScreen()
    is QuizUiState.Active   -> QuizActiveScreen(state, ...)
    is QuizUiState.Finished -> QuizLoadingScreen()  // brief — event fires immediately
}
```

**`QuizViewModel` — what it owns:**
- Timer coroutine (`timerJob: Job?`) — cancelled on question change and `onCleared()`
- `currentIndex`, `score`, `correctCount`
- Answer locking logic — `lockAnswer()` called by both timer and button tap
- 800ms delay before advancing — player sees the result highlight

**`QuizScreen → ResultsScreen` is now wired.** `AppNavGraph` receives `onFinish` from the screen and calls `Routes.results(...)`. This was the `TODO(Week 5)` that has been blocking the full quiz flow.

---

## Previews After the ViewModel Migration

Previews that previously passed data directly now need the inner stateless composable:

```kotlin
// Before — called the screen directly with default params
@Preview
fun QuizScreenPreview() {
    QuizScreen()  // used hardcoded defaults
}

// After — call the stateless inner composable with hardcoded state
@Preview
fun QuizScreenActivePreview() {
    QuizActiveScreen(
        state = QuizUiState.Active(
            questionNumber = 2, totalQuestions = 5,
            questionText = "What particle has no electric charge?",
            ...
        ),
        onClose = {}, onAnswer = {}, onNext = {}
    )
}
```

This is actually better — each preview tests a specific state. Before, all previews looked identical.

---

## Checklist

- [ ] All four screens show a loading indicator on first launch
- [ ] Rotating the phone mid-quiz does not reset the timer
- [ ] Rotating on `CategoryScreen` preserves the selected difficulty and search text
- [ ] Rotating on `QuizDetailScreen` preserves the selected difficulty chip
- [ ] `QuizScreen` navigates to `ResultsScreen` after the last question
- [ ] PRs merged and tagged `v0.4-mvvm`

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Passing `NavController` into `ViewModel` | Expose `SharedFlow<Event>`, collect in composable |
| `collectAsState()` instead of `collectAsStateWithLifecycle()` | Always use `WithLifecycle` — pauses collection in background |
| State in `remember` that should survive rotation | Move to ViewModel — `remember` dies on rotation |
| `viewModelScope.launch` without cancelling a running `Job` | Store the `Job` reference and call `cancel()` before launching a new one |
| Double-counting when timer and button fire simultaneously | Guard with `if (!isAnswerLocked)` before modifying state |
| Mutable `StateFlow` exposed publicly | Always expose `asStateFlow()` — never `MutableStateFlow` |

---

## Presentations

| # | Topic | Link |
|---|---|---|
| 1 | ViewModel — why and what it survives | [w5-p1-viewmodel](../presentations/w5-p1-viewmodel) |
| 2 | StateFlow + SharedFlow | [w5-p2-flows](../presentations/w5-p2-flows) |
| 3 | Sealed class UiState pattern | [w5-p3-uistate](../presentations/w5-p3-uistate) |
| 4 | Unidirectional Data Flow | [w5-p4-udf](../presentations/w5-p4-udf) |

---

## References

- [ViewModel overview](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [StateFlow and SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)
- [collectAsStateWithLifecycle](https://developer.android.com/reference/kotlin/androidx/lifecycle/compose/package-summary)
- [SavedStateHandle](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate)
- [UI layer architecture](https://developer.android.com/topic/architecture/ui-layer)
- [ViewModel scoping](https://developer.android.com/topic/libraries/architecture/viewmodel#lifecycle)
