## What We Deliver This Week - **TODO: ADD DATE**

Four screens, static data, fully themed with TriviaSparks. No state, no navigation, no ViewModel — just real UI that matches the Figma designs and runs on device.

| Screen | Description |
|---|---|
| `HomeScreen` | Welcome, stats, friends, latest quizzes, bottom navigation |
| `CategoryScreen` | Category list with difficulty chips and search bar |
| `QuizDetailScreen` | Quiz info, creator, difficulty selector |
| `QuizScreen` | Question, answer options, countdown timer ring, score |

**GitHub branch:** `feature/week2-compose-screens`  
**PR title:** `Week 2 — HomeScreen, CategoryScreen, QuizDetailScreen, QuizScreen`

---

## Concepts Covered This Week

Everything in this table was discussed in class. The "Applied in" column shows exactly where in the app you will use each concept today.

| Concept | What it means | Applied in |
|---|---|---|
| Declarative UI | Describe *what* the UI looks like, not *how* to change it | Every screen |
| `@Composable` | Marks a function that describes UI | Every composable we write |
| Recomposition | Only composables that read changed state re-run | Understand now — see it in Week 3 |
| Modifier chain | Ordered transformations — size, spacing, appearance, interaction | Every composable |
| `clip` before `background` | Shape must be established before the fill is applied | Avatars, icon containers, cards |
| `Column` | Stack children vertically | `HomeScreen`, `QuizDetailScreen` root layout |
| `Row` | Stack children horizontally | Stat pills, card interiors, chip rows |
| `Box` | Overlap children | Countdown timer ring + number, hero icon |
| `LazyColumn` | Scrollable vertical list — only renders visible items | `HomeScreen`, `CategoryScreen` |
| `LazyRow` | Scrollable horizontal list | Recent Friends row |
| `Spacer(weight(1f))` | Flexible spring — pushes content to opposite ends | Header rows, sticky bottom button |
| `Scaffold` | Screen structure container — handles system insets | Every screen root |
| `innerPadding` | Padding passed by `Scaffold` — always apply it | Every screen |
| `TopAppBar` | Standard title bar | `CategoryScreen`, `QuizScreen` |
| `NavigationBar` | Bottom tab bar | `HomeScreen` |
| `MaterialTheme.colorScheme.*` | M3 colour roles — switch light/dark automatically | Every colour decision |
| `MaterialTheme.dreamscape.*` | Extended tokens — difficulty and category colours | Difficulty chips, icon containers |
| `@Preview` | Renders composables in the IDE without deploying | Every composable gets two previews |

---

## Theme — How Dreamscape Is Applied This Week

The Dreamscape theme was defined in [Page 0 — Project Setup](../00-project-setup) and implemented in `ui/theme/`. This section explains *why* each token was chosen for each element — so you understand the decisions, not just copy the code.

### Screen backgrounds

`HomeScreen`, `QuizDetailScreen`, and `QuizScreen` use the **background token** which is `#F5F3FF` in light mode and `#12101F` (midnight grape) in dark mode. In dark mode, cards rendered on top of this background feel like glowing game tiles — this is the game aesthetic the Dreamscape theme is designed for.

`CategoryScreen` intentionally uses the same background token — the lavender tint (`#F5F3FF`) gives it a soft identity even in light mode.

```kotlin
Scaffold(
    containerColor = MaterialTheme.colorScheme.background  // adapts automatically
) { ... }
```

---

### Cards

All cards across all four screens use the same two tokens — `surface` for the background and `outline` for the border. Consistency here is intentional: the card is always recognisable as a card regardless of which screen it appears on.

```kotlin
Card(
    colors = CardDefaults.cardColors(
        containerColor = MaterialTheme.colorScheme.surface   // white / #1E1B35 dark
    ),
    border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline)  // subtle — not decorative
)
```

The 1dp border matters most in light mode — without it, a white card on the `#F5F3FF` background has no visible edge. In dark mode the contrast between `#1E1B35` and `#12101F` is enough, but the border is still there for visual consistency.

---

### Stat pills — two different tints

The two stat pills on the HomeScreen use different background tints deliberately:

```kotlin
// Score pill — coral wash — draws the eye first (score = primary motivation)
pillColor = MaterialTheme.colorScheme.secondary.copy(alpha = 0.12f)

// Rank pill — lavender wash — neutral secondary information
pillColor = MaterialTheme.colorScheme.surfaceVariant
```

Using the same tint for both would flatten the hierarchy. The coral tint signals "this is your score — the most important number on screen".

---

### Difficulty chips — three values per chip

Each difficulty chip uses three colour values. The text value changes between light and dark mode because the background contrast is different.

```kotlin
// Easy — light mode
background : MaterialTheme.dreamscape.easy.copy(alpha = 0.15f)
border     : MaterialTheme.dreamscape.easy
text       : MaterialTheme.dreamscape.easyOnLight  // #3AAB87 — darker for white bg contrast

// Easy — dark mode (same component, different token resolves)
text       : MaterialTheme.dreamscape.easy         // #6ECFB0 full brightness — dark bg is enough
```

> ⚠️ **Medium difficulty — never use white text.** `#FFD166` yellow on white fails WCAG AA contrast. Always use `dreamscape.mediumOnLight` (`#B8922A`) in light mode.

---

### Category icon containers

Every icon container uses the category's accent colour at two opacities — 15% for the container background, 100% for the icon. This creates visual identity per category without the list feeling like a random rainbow.

```kotlin
Box(
    modifier = Modifier.background(
        color = iconTint.copy(alpha = 0.15f),  // washed background
        shape = IconBoxShape
    )
) {
    Icon(tint = iconTint)  // full colour icon on top
}
```

---

### Typography applied to screens

| Screen element | Token | Reason |
|---|---|---|
| "Hello, Alex!" greeting | `headlineMedium` Bold | Largest text — sets the welcome tone |
| "Trivia Sparks" top bar | `headlineSmall` Bold | Brand — slightly smaller than content titles |
| Section labels ("RECENT FRIENDS") | `headlineSmall` Bold | Separates major sections |
| "See all" links | `bodyMedium` | Low emphasis — supporting action |
| Quiz title | `headlineMedium` Bold | Hero content on detail screen |
| Card title | `titleMedium` SemiBold | Readable list item title |
| Card subtitle | `bodySmall` | Secondary info — visually subordinate |
| Difficulty chip label | `labelMedium` Bold | Compact, legible, game-feel |
| "DIFFICULTY" section heading | `labelSmall` Bold + `letterSpacing 1.5sp` | UPPERCASE section label pattern |
| Score pill | `titleMedium` Bold | Prominent but not hero-sized |
| Question text | `titleLarge` SemiBold | Readable at a glance during a timed quiz |
| Countdown number | `displaySmall` ExtraBold | Hero number — must be instant to read |

---

## HomeScreen

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

### What this screen shows

The app's main entry point after login. Shows who is playing, their stats, a quick start button, recent friends, and the latest available quizzes.

### Concepts applied here

**`LazyColumn` as the root**
The whole screen scrolls — every section is an `item { }` block inside a `LazyColumn`. The friends row inside is a `LazyRow`. This is the correct structure: no `verticalScroll` on a `Column`, and no nested `LazyColumn`.

```kotlin
LazyColumn(contentPadding = innerPadding) {
    item { HomeTopBar(...) }
    item { HomeGreeting(...) }
    item { StatPillsRow(...) }
    item { StartQuizButton(...) }
    item { SectionHeader("Recent Friends", ...) }
    item { FriendsRow(...) }       // LazyRow inside — fine, different scroll direction
    item { SectionHeader("Latest Quizzes", ...) }
    item { QuizListCard(...) }
    item { QuizListCard(...) }
}
```

> 📖 [Layouts presentation](../presentations/w2-p4-layouts)

**Custom top bar — `Row` not `TopAppBar`**
The home screen has a unique structure — avatar left, brand title centred, bell right. `TopAppBar` would impose the wrong spacing so we use a plain `Row` with `weight(1f)` on the title to push it to the centre.

```kotlin
Row(verticalAlignment = Alignment.CenterVertically) {
    Image(...)                                     // fixed 48dp
    Text(modifier = Modifier.weight(1f),           // fills remaining space — centres the text
         textAlign = TextAlign.Center,
         color = MaterialTheme.colorScheme.primary)
    IconButton(...) { Icon(...) }                  // fixed 48dp
}
```

> 📖 [Modifiers presentation](../presentations/w2-p3-modifiers)

**`clip` before `background` on friend avatars**

```kotlin
Image(
    modifier = Modifier
        .size(64.dp)
        .clip(AvatarShape)   // ← establish the shape FIRST
                             // background would paint a rectangle without this
)
```

> 📖 [Modifiers presentation](../presentations/w2-p3-modifiers)

### Files created

```
ui/screens/home/
└── HomeScreen.kt       ← HomeTopBar, HomeGreeting, StatPillsRow,
                           StartQuizButton, SectionHeader,
                           FriendsRow, FriendCard, QuizListCard,
                           HomeBottomBar
ui/preview/
└── SampleData.kt       ← sampleFriends, sampleQuizzes
```

### What is static this week

| Element | Static value | Becomes live in |
|---|---|---|
| `userName` | `"Alex"` | Week 8 — Firebase Auth |
| `totalScore`, `rank` | `"2,450"`, `"#12"` | Week 9 — Firestore |
| `friends` list | `SampleData.sampleFriends` | Week 9 — Firestore |
| `quizzes` list | `SampleData.sampleQuizzes` | Week 6 — Open Trivia API |
| Bottom nav taps | Does nothing | Week 4 — `NavController` |

---

## CategoryScreen

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

### What this screen shows

A scrollable list of all available quiz categories. Players filter by difficulty and search by name before selecting a category.

### Concepts applied here

**`LazyColumn` with `item { }` for non-list content**
The difficulty chips and search bar live above the category list — but they must be inside the `LazyColumn` to avoid the nested scroll crash. The `item { }` composable is how non-list content joins the scroll.

```kotlin
LazyColumn {
    item { DifficultySelector(...) }    // not a list item — but part of the scroll
    item { CategorySearchBar(...) }
    items(
        items = categories,
        key   = { it.id }               // stable key — always provide this
    ) { category ->
        CategoryRow(category = category)
    }
}
```

> 📖 [Layouts presentation](../presentations/w2-p4-layouts)

**`Row` with `weight(1f)` inside `CategoryRow`**

```kotlin
Row(modifier = Modifier.fillMaxWidth().padding(16.dp)) {
    CategoryIconBox(tint = iconTint)      // fixed 40dp
    Spacer(Modifier.width(14.dp))
    Text(
        text     = category.name,
        modifier = Modifier.weight(1f),   // fills all remaining space
        maxLines = 1,                     // never breaks to two lines
        overflow = TextOverflow.Ellipsis  // "Technology & Compu…" if too long
    )
    QuestionCountBadge(count = category.questionCount)  // fixed size
}
```

**Static `OutlinedTextField`**
The search bar is already the real component — `OutlinedTextField` with `value = ""` and `onValueChange = { }`. It looks and focuses correctly. In Week 3, adding `remember { mutableStateOf("") }` makes it live.

```kotlin
OutlinedTextField(
    value         = "",          // ← becomes mutableStateOf("") in Week 3
    onValueChange = { },         // ← becomes { query = it } in Week 3
    placeholder   = { Text("Search categories...") },
    shape         = SearchBarShape
)
```

> 📖 [Week 3 — State Management](../Week-3)

**Difficulty chips — hardcoded selection**
`isSelected = difficulty == selectedDifficulty` where `selectedDifficulty = "Easy"` is a parameter with a hardcoded default. The chip renders the correct visual state. The tap does nothing yet.

> 📖 [Week 3 — State Management](../Week-3)

### Files created

```
ui/screens/category/
└── CategoryScreen.kt   ← DifficultySelector, DifficultyChip,
                           CategorySearchBar, CategoryList,
                           CategoryRow, CategoryIconBox,
                           QuestionCountBadge
```

### What is static this week

| Element | Static value | Becomes live in |
|---|---|---|
| `categories` list | `SampleData.sampleCategories` | Week 6 — Open Trivia API |
| Difficulty selection | `"Easy"` hardcoded | Week 3 — `mutableStateOf` |
| Search filtering | Always shows full list | Week 3 — `derivedStateOf` |
| Category row tap | Does nothing | Week 4 — `NavController.navigate()` |

---

## QuizDetailScreen

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

### What this screen shows

The detail page for a selected quiz — title, category, question count, XP reward, description, creator, and difficulty selector. The player picks a difficulty and taps Play Solo or Play with Friends.

### Concepts applied here

**`Box` for the hero icon**
The hero icon is centred horizontally in its area. A `Box` with `contentAlignment = Alignment.Center` handles this without any manual offset math.

```kotlin
Box(
    modifier         = Modifier.fillMaxWidth().padding(vertical = 24.dp),
    contentAlignment = Alignment.Center
) {
    Box(
        modifier = Modifier
            .size(100.dp)
            .background(colorScheme.surface, CircleShape)
            .border(2.dp, colorScheme.outline, CircleShape),
        contentAlignment = Alignment.Center
    ) {
        Icon(modifier = Modifier.size(52.dp), tint = colorScheme.primary)
    }
}
```

> 📖 [Layouts presentation](../presentations/w2-p4-layouts)

**`Surface` for the card panel — not `Card`**
The bottom card panel is not tappable. `Card` implies an interactive element. `Surface` is the correct composable for a non-interactive shaped container.

```kotlin
Surface(
    shape = BottomSheetShape,   // 20dp top corners only
    color = MaterialTheme.colorScheme.surface
) {
    Column(modifier = Modifier.padding(horizontal = 24.dp, vertical = 28.dp)) {
        ...
    }
}
```

> 📖 [UI Components presentation](../presentations/w2-p3b-ui-components)

**`Modifier.verticalScroll` on the outer `Column`**
The detail content is taller than most phone screens, especially with the hero area above the card. The wrapping `Column` gets `Modifier.verticalScroll(rememberScrollState())`.

**XP pill — `secondary` colour**
The XP pill uses the `secondary` (coral) colour intentionally — XP is a reward signal, warm and energetic, which is exactly what coral communicates.

```kotlin
// XP pill
Box(
    modifier = Modifier
        .background(colorScheme.secondary.copy(0.15f), ChipShape)
        .border(1.dp, colorScheme.secondary.copy(0.4f), ChipShape)
) {
    Icon(tint = colorScheme.secondary)
    Text("250 XP", color = colorScheme.secondary, fontWeight = FontWeight.Bold)
}
```

### Files created

```
ui/screens/quizdetail/
└── QuizDetailScreen.kt ← BackButton, HeroIconSection,
                           DetailCardPanel, QuizInfoPills,
                           QuizAboutSection, CreatorCard,
                           QuizDetailDifficultySelector
```

### What is static this week

| Element | Static value | Becomes live in |
|---|---|---|
| `quiz` data | `SampleData.quizDetail` | Week 4 — nav argument |
| Back button | Does nothing | Week 4 — `navController.popBackStack()` |
| Difficulty selection | `"Medium"` hardcoded | Week 3 — `mutableStateOf` |
| Play Solo button | Does nothing | Week 4 — navigates to `QuizScreen` |
| Play with Friends | Does nothing | Week 11 — Multiplayer |

---

## QuizScreen

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

### What this screen shows

The active quiz. One question at a time, four answer options, a countdown timer ring, and the running score. Today we build the complete structure and visual states — the interaction and real timer come in Week 3.

### Concepts applied here

**`Box` for the countdown timer**
The timer is a circular progress ring with the remaining seconds centred on top. A `Box` stacks the `CircularProgressIndicator` (back) and `Text` (front).

```kotlin
Box(
    modifier         = Modifier.size(ComponentSize.timerCircle),  // 56dp
    contentAlignment = Alignment.Center
) {
    CircularProgressIndicator(
        progress   = { timeLeft / 30f },   // today this is hardcoded — Week 3 it ticks
        modifier   = Modifier.fillMaxSize(),
        color      = when {
            timeLeft > 15 -> MaterialTheme.dreamscape.easy    // green — safe
            timeLeft > 5  -> MaterialTheme.dreamscape.medium  // yellow — hurry
            else          -> MaterialTheme.dreamscape.hard    // red — danger
        },
        trackColor = MaterialTheme.colorScheme.surfaceVariant
    )
    Text(
        text       = "$timeLeft",
        style      = MaterialTheme.typography.displaySmall,
        fontWeight = FontWeight.ExtraBold
    )
}
```

The colour change at different time thresholds communicates urgency without any text — green means safe, yellow means hurry, red means danger. This is semantic colour use, not decoration.

> 📖 [Layouts presentation](../presentations/w2-p4-layouts)  
> The timer ticking: [Week 3 — State Management](../Week-3)

**Answer option cards — visual states**
Each answer option is a `Card` with one of three visual states: default (unselected), correct (mint green), or wrong (strawberry red). Today the state is hardcoded — in Week 3 it comes from the user's tap.

```kotlin
// Correct — hardcoded for visual demonstration today
Card(
    colors = CardDefaults.cardColors(
        containerColor = MaterialTheme.dreamscape.easy.copy(alpha = 0.2f)
    ),
    border = BorderStroke(2.dp, MaterialTheme.dreamscape.easy)
)

// Unselected / wrong — neutral
Card(
    colors = CardDefaults.cardColors(containerColor = MaterialTheme.colorScheme.surface),
    border = BorderStroke(1.dp, MaterialTheme.colorScheme.outline)
)
```

> The `selectedAnswer` state: [Week 3 — State Management](../Week-3)

**`TopAppBar` with score pill and timer in `actions`**
The quiz screen uses a standard `TopAppBar`. The score pill and timer circle both go in the `actions` slot — this is the correct M3 placement for dynamic content in the top bar.

```kotlin
TopAppBar(
    title   = { Text("Question 3 of 10") },
    actions = {
        ScorePill(score = 80)
        CountdownTimer(timeLeft = 18)
    }
)
```

**No `bottomBar` on `Scaffold`**
The quiz screen intentionally removes the bottom navigation — the player should focus on the question. `Scaffold` simply omits the `bottomBar` parameter.

> 📖 [Material3, Theme & Scaffold presentation](../presentations/w2-p5-material3-theme-scaffold)

**`SectionHeader` composable for question counter**
"Question 3 of 10" follows the same structure as other section labels but is centred in the `TopAppBar` title slot. The `titleMedium` token keeps it readable without competing with the question text below.

### Files created

```
ui/screens/quiz/
└── QuizScreen.kt       ← QuizTopBar, QuizQuestion, AnswerOption,
                           CountdownTimer, ScorePill
```

### What is static this week

| Element | Static value | Becomes live in |
|---|---|---|
| `timeLeft` | `18` hardcoded | Week 3 — `LaunchedEffect` ticking every second |
| `selectedAnswer` | `null` — first option hardcoded green for demo | Week 3 — `mutableStateOf<String?>` |
| Correct answer highlight | Always option A | Week 3 — compares tap to `question.correctAnswer` |
| `question` | `SampleData.sampleQuestion` | Week 4 — passed via nav args |
| "Question 3 of 10" | Hardcoded strings | Week 5 — `QuizViewModel.currentIndex` |
| Auto-advance on timer expiry | Does nothing | Week 3 — `LaunchedEffect` |

---

## Shared Components Created This Week

These composables live in `ui/components/` — they are used across more than one screen.

| Component | Used in | Description |
|---|---|---|
| `SectionHeader` | `HomeScreen` | Title left + "See all" link right |
| `DifficultyChip` | `CategoryScreen`, `QuizDetailScreen` | Pill chip with semantic colour per difficulty |
| `CategoryIconBox` | `CategoryScreen`, `HomeScreen` | 40dp icon container with 15% opacity background |
| `QuizBottomBar` | `HomeScreen` | 4-tab `NavigationBar` |
| `StatPill` | `HomeScreen` | Rounded pill with icon and label |

---

## Checklist Before Next Week

- [ ] All four screens run without crashing
- [ ] Light mode and dark mode verified — use the `@Preview` panel
- [ ] Every composable has a light and a dark `@Preview`
- [ ] Zero hardcoded hex colours — only `colorScheme.*` or `dreamscape.*`
- [ ] `Scaffold` is the root of every screen and `innerPadding` is applied
- [ ] `SampleData.kt` is in `ui/preview/` — not inside a screen package
- [ ] Shared components are in `ui/components/` — not duplicated across screen packages
- [ ] PR open on GitHub with screenshots attached

---

## Common Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Ignoring `innerPadding` | Content hides behind top/bottom bars | `Modifier.padding(innerPadding)` or `contentPadding = innerPadding` |
| `LazyColumn` inside scrollable `Column` | App crashes | Use `item { }` inside `LazyColumn` for non-list content |
| `clip` after `background` | Avatar / card doesn't clip to shape | `clip()` must come before `background()` |
| No `key` in `items()` | Visual glitches on list updates | Add `key = { it.id }` to every `items()` call |
| Hardcoded `Color.White` on cards | Card invisible in dark mode | Use `MaterialTheme.colorScheme.surface` |
| White text on Medium chip | Unreadable — fails contrast | Use `dreamscape.mediumOnLight` (`#B8922A`) |
| No `maxLines` on `Text` in a card | Long names break card layout | `maxLines = 1` + `overflow = TextOverflow.Ellipsis` |
| `weight(1f)` inside `Box` | Does nothing — no warning | `weight()` only works inside `Row` or `Column` |
| `Card` for non-tappable panel | Misleads — cards imply interaction | Use `Surface` for non-interactive containers |

---

## Presentations Used in Class

| # | Topic | Link |
|---|---|---|
| 1 | Declarative UI | [w2-p1-declarative-ui](../presentations/w2-p1-declarative-ui) |
| 2 | How Compose Works | [w2-p2-how-compose-works](../presentations/w2-p2-how-compose-works) |
| 3 | Modifiers | [w2-p3-modifiers](../presentations/w2-p3-modifiers) |
| 3b | Core UI Components | [w2-p3b-ui-components](../presentations/w2-p3b-ui-components) |
| 4 | Layouts | [w2-p4-layouts](../presentations/w2-p4-layouts) |
| 5 | Material3, Theme & Scaffold | [w2-p5-material3-theme-scaffold](../presentations/w2-p5-material3-theme-scaffold) |
| 6 | @Preview & Tooling | [w2-p6-preview-tooling](../presentations/w2-p6-preview-tooling) |

---

## References

- [Jetpack Compose basics codelab](https://developer.android.com/codelabs/jetpack-compose-basics)
- [Compose layout documentation](https://developer.android.com/jetpack/compose/layouts)
- [Modifier documentation](https://developer.android.com/jetpack/compose/modifiers)
- [Material3 for Compose](https://developer.android.com/jetpack/compose/designsystems/material3)
- [Scaffold documentation](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#Scaffold)
- [Lazy layouts](https://developer.android.com/jetpack/compose/lists)
- [@Preview documentation](https://developer.android.com/jetpack/compose/tooling/previews)
- [Compose tooling](https://developer.android.com/jetpack/compose/tooling)
