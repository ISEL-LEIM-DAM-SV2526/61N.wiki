**Previous:** [Week 5 — MVVM + ViewModel](../Week-5) · **Next:** [Week 7 — ROOM + Offline Support](../Week-7)

---

## What We Deliver

Mock data replaced with real questions from the [Open Trivia Database API](https://opentdb.com/). The architecture introduced last week means **no screen composable changes** — only the ViewModels and a new repository layer.

| Tag | Deliverable |
|---|---|
| `v0.5-api` | Live categories and questions from Open Trivia DB · Loading and error states visible in the app |

**New files this week:**

| File | What it does |
|---|---|
| `TriviaApiService.kt` | Retrofit interface — declares the API endpoints |
| `TriviaApiClient.kt` | Retrofit + OkHttp setup — base URL, converters, logging |
| `TriviaApiResponse.kt` | Data classes matching the API JSON structure |
| `QuizRepository.kt` | Single source of truth — fetches from API, maps to domain models |
| `Category.kt` (domain) | Clean domain model — no API/JSON details |
| `Question.kt` (domain) | Clean domain model — HTML-decoded text |

---

## Concepts and How We Apply Them

| Concept | What it means | Where in Trivia Sparks |
|---|---|---|
| Retrofit | Type-safe HTTP client — turn an interface into API calls | `TriviaApiService` |
| `@GET`, `@Query` | Declare HTTP method and query parameters as annotations | `fetchCategories()`, `fetchQuestions()` |
| `suspend fun` in Retrofit | Retrofit supports coroutines — no callbacks needed | All `TriviaApiService` functions |
| OkHttp | HTTP client used by Retrofit — handles connections, headers, logging | `TriviaApiClient` |
| `HttpLoggingInterceptor` | Logs request/response bodies in debug builds | `TriviaApiClient` — debug only |
| Repository pattern | Single source of truth between ViewModel and data source | `QuizRepository` |
| Domain model separation | API response ≠ domain model — mapping happens in repository | `TriviaApiResponse` → `Category` / `Question` |
| HTML decoding | Open Trivia API returns HTML-encoded strings | `String.htmlDecoded()` extension |
| Error handling | Network can fail — sealed `Result` wraps success and failure | `QuizRepository` returns `Result<T>` |
| `Loading / Content / Error` | UiState pattern from Week 5 now shows real loading and errors | All ViewModels updated |

> 📖 [Retrofit documentation](https://square.github.io/retrofit/) · [OkHttp docs](https://square.github.io/okhttp/) · [Open Trivia DB API](https://opentdb.com/api_config.php)

---

## Open Trivia Database API

Base URL: `https://opentdb.com/`

Two endpoints used this week:

**Categories:**
```
GET https://opentdb.com/api_category.php
```

**Questions:**
```
GET https://opentdb.com/api.php?amount=10&category=17&difficulty=easy&type=multiple
```

| Parameter | Values | Used by |
|---|---|---|
| `amount` | 1–50 | `QuizViewModel` — 10 questions per session |
| `category` | Integer ID (9–32) | `QuizDetailViewModel` passes `categoryId` |
| `difficulty` | `easy`, `medium`, `hard` | Player's selected difficulty — always lowercase |
| `type` | `multiple` | Fixed — we only use multiple choice |

**Response codes:** `0` = success, `1` = no results, `2` = invalid parameters, `5` = rate limit (wait 5s).

> ⚠️ **HTML encoding:** The API encodes special characters — `&amp;`, `&#039;`, `&quot;`. Always call `.htmlDecoded()` before displaying any text.

---

## Architecture — What Changes

```
Before Week 6                    After Week 6
─────────────────────────────────────────────────────
ViewModel                        ViewModel
  └── mock data inline             └── QuizRepository
                                         └── TriviaApiService (Retrofit)
                                               └── opentdb.com
```

The ViewModel never calls Retrofit directly — it calls the repository. The repository calls Retrofit and maps the response. This separation means in Week 7 the repository can check the ROOM cache before hitting the network, and neither the ViewModel nor the screen needs to change.

---

## Repository Pattern

```kotlin
class QuizRepository(
    private val api: TriviaApiService   // injected — TODO(Week 10): Hilt
) {
    // Returns domain model — never leaks API types to ViewModel
    suspend fun fetchCategories(): Result<List<Category>> = runCatching {
        val response = api.fetchCategories()
        response.triviaCategories.map { it.toDomain() }
    }

    suspend fun fetchQuestions(
        categoryId: Int,
        difficulty: String,
        amount: Int = 10
    ): Result<List<Question>> = runCatching {
        val response = api.fetchQuestions(amount, categoryId, difficulty)
        if (response.responseCode != 0) error("API error: ${response.responseCode}")
        response.results.map { it.toDomain() }
    }
}
```

`Result<T>` wraps either a successful value or an exception. The ViewModel handles it with `onSuccess` / `onFailure` — the UI shows content or an error state. No network details ever reach the composable.

---

## CategoryScreen + CategoryViewModel

`CategoryViewModel.loadCategories()` replaces `sampleCategories` with a real API call:

```kotlin
private fun loadCategories() {
    viewModelScope.launch {
        _uiState.value = CategoryUiState.Loading
        repository.fetchCategories()
            .onSuccess { categories ->
                _uiState.value = CategoryUiState.Content(
                    allCategories      = categories,
                    filteredCategories = categories,
                    selectedDifficulty = "Easy",
                    searchQuery        = ""
                )
            }
            .onFailure { error ->
                _uiState.value = CategoryUiState.Error(
                    error.message ?: "Failed to load categories"
                )
            }
    }
}
```

The `CategoryScreen` composable does not change — it already handles `Loading`, `Content`, and `Error` states.

---

## QuizDetailScreen + QuizDetailViewModel

`QuizDetailViewModel` already reads `categoryId` from `SavedStateHandle`. Now it uses it:

```kotlin
private fun loadQuizDetail() {
    viewModelScope.launch {
        _uiState.value = QuizDetailUiState.Loading
        // categoryId is already available from SavedStateHandle
        repository.fetchQuizDetail(categoryId)
            .onSuccess { quiz ->
                _uiState.value = QuizDetailUiState.Content(
                    quiz               = quiz,
                    selectedDifficulty = quiz.difficulty
                )
            }
            .onFailure {
                _uiState.value = QuizDetailUiState.Error("Failed to load quiz")
            }
    }
}
```

---

## QuizViewModel

`QuizViewModel` fetches real questions using `categoryId` and `difficulty` from `SavedStateHandle`:

```kotlin
class QuizViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val repository: QuizRepository          // TODO(Week 10): Hilt
) : ViewModel() {

    private val categoryId: Int    = savedStateHandle["categoryId"] ?: 0
    private val difficulty: String = savedStateHandle["difficulty"] ?: "easy"

    init {
        loadQuestions()
    }

    private fun loadQuestions() {
        viewModelScope.launch {
            repository.fetchQuestions(categoryId, difficulty)
                .onSuccess { questions ->
                    // replace buildMockQuestions() — starts the quiz
                    startQuestion(index = 0, questions = questions)
                }
                .onFailure {
                    // TODO: emit error event
                }
        }
    }
}
```

`buildMockQuestions()` is deleted this week.

---

## HTML Decoding

The API returns strings like `&quot;Nursery of Stars&quot;` and `isn&#039;t`. Always decode before display:

```kotlin
// Extension on String — in utils/ package
fun String.htmlDecoded(): String =
    HtmlCompat.fromHtml(this, HtmlCompat.FROM_HTML_MODE_LEGACY).toString()

// Used in the repository mapping
fun ApiQuestion.toDomain() = Question(
    text          = text.htmlDecoded(),          // ← always decode
    correctAnswer = correctAnswer.htmlDecoded(),
    answers       = (incorrectAnswers + correctAnswer)
                        .map { it.htmlDecoded() }
                        .shuffled()
)
```

> ⚠️ Never display raw API text in the UI. Every `question.text` and `answer.text` must be decoded.

---

## Error Handling

The `Error` state in each screen now shows a real message and a retry button:

```kotlin
is CategoryUiState.Error -> ErrorScreen(
    message = state.message,
    onRetry = { viewModel.retry() }
)
```

`viewModel.retry()` re-triggers `loadCategories()` / `loadQuestions()`.

---

## Checklist

- [ ] Categories load from the Open Trivia Database API
- [ ] Loading indicator shows while the API call is in flight
- [ ] Error state shows with a retry button if the network fails
- [ ] Quiz questions are real questions from the selected category and difficulty
- [ ] All question text and answer text is HTML-decoded before display
- [ ] `buildMockQuestions()` is deleted from `QuizViewModel`
- [ ] `sampleCategories` mock is no longer used in production code
- [ ] API response classes live in `data/remote/` — domain classes in `domain/model/`
- [ ] PRs merged and tagged `v0.5-api`

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Displaying raw API text | Always call `.htmlDecoded()` in the repository mapping |
| Calling Retrofit directly in a ViewModel | Always go through the repository |
| Leaking `ApiQuestion` to the ViewModel | Map to domain `Question` in the repository — ViewModel never sees API types |
| Network call on main thread | `suspend fun` in Retrofit runs on `Dispatchers.IO` automatically |
| Not handling `responseCode != 0` | Code `1` means no results — show error, don't crash |
| `HttpLoggingInterceptor` in release builds | Check `BuildConfig.DEBUG` before adding the interceptor |
| Missing `INTERNET` permission in `AndroidManifest.xml` | Add `<uses-permission android:name="android.permission.INTERNET" />` |

---

## Presentations

| # | Topic | Link |
|---|---|---|
| 1 | REST APIs and HTTP | [w6-p1-rest](../presentations/w6-p1-rest) |
| 2 | Retrofit + OkHttp setup | [w6-p2-retrofit](../presentations/w6-p2-retrofit) |
| 3 | Repository pattern | [w6-p3-repository](../presentations/w6-p3-repository) |
| 4 | Coroutines + Retrofit | [w6-p4-coroutines-retrofit](../presentations/w6-p4-coroutines-retrofit) |
| 5 | Error handling | [w6-p5-error-handling](../presentations/w6-p5-error-handling) |

---

## References

- [Retrofit documentation](https://square.github.io/retrofit/)
- [OkHttp documentation](https://square.github.io/okhttp/)
- [Open Trivia Database API](https://opentdb.com/api_config.php)
- [Kotlin coroutines with Retrofit](https://developer.android.com/kotlin/coroutines)
- [Android app architecture — data layer](https://developer.android.com/topic/architecture/data-layer)
- [HtmlCompat](https://developer.android.com/reference/androidx/core/text/HtmlCompat)
