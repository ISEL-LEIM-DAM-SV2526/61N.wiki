# Week 2 — Jetpack Compose Fundamentals

**Previous:** [Week 1 — Kotlin Essentials](../Week-1) · **Next:** [Week 3 & 4 — State + Navigation](../Week-3-4)

---

## What We Deliver

Five screens, static data, fully themed with the Dreamscape system. No state, no navigation, no ViewModel.

| Screen | What it shows |
|---|---|
| `HomeScreen` | Greeting, stat pills, friends row, quizzes list, bottom nav |
| `CategoryScreen` | Difficulty chips, search bar, category list |
| `QuizDetailScreen` | Quiz info, difficulty selector, Play Solo / Play with Friends |
| `QuizScreen` | Timer ring, question, answer options, score |
| `ResultsScreen` | Score hero, star rating, stats row, question review list |

**Tag:** `v0.1-foundation-ui`

---

## Concepts and How We Apply Them

| Concept | What it means | Where in Trivia Sparks |
|---|---|---|
| Declarative UI | Describe *what* the UI looks like — Compose re-runs the function when state changes | Every screen |
| `@Composable` | Marks a function that describes UI — can only call other composables | Every composable we write |
| Recomposition | Only composables that *read* changed state re-run — not the whole tree | Built now, visible in Week 3 |
| `Modifier` chain | Ordered transformations — order matters, `clip` before `background` | Every composable |
| `Column` / `Row` / `Box` | Stack vertically / horizontally / overlap | Screen roots, card interiors, timer ring |
| `LazyColumn` / `LazyRow` | Scrollable lists — only renders visible items | `HomeScreen`, `CategoryScreen` |
| `Modifier.weight(1f)` | Takes all remaining space after siblings — used to centre or push elements | Top bar title, card text columns |
| `Scaffold` | Provides `innerPadding` for system bars — always apply it | Every screen root |
| `Surface` vs `Card` | `Card` implies tappable. `Surface` is for non-interactive shaped containers | `QuizDetailScreen` card panel |
| `MaterialTheme.colorScheme.*` | M3 colour roles — adapts to light/dark automatically | Every colour decision |
| `MaterialTheme.triviasparks.*` | Extended Dreamscape tokens — difficulty colours, category colours | Difficulty chips, icon containers, results screen |
| `@Preview` | Renders in the IDE without deploying — every composable gets light + dark previews | All files |

> 📖 Full reference: [Jetpack Compose layouts](https://developer.android.com/jetpack/compose/layouts) · [Modifier docs](https://developer.android.com/jetpack/compose/modifiers)

---

## Theme — TriviaSparks design System Applied This Week

The TriviaSparks design system lives in `ui/theme/`. The rule is: **never hardcode a colour, size, or spacing value in a composable.** Always use a token.

The two entry points in composables:
```kotlin
MaterialTheme.colorScheme.*     // standard M3 roles — primary, surface, outline, etc.
MaterialTheme.triviasparks.*    // extended tokens — easy, medium, hard, categoryScience, etc.
```

### Key decisions in this week's screens

**Cards** — always `surface` background + `outline` border (1dp). Same tokens on every screen so cards are always recognisable.

**Stat pills on HomeScreen** — different tints are intentional. Score = `secondary.copy(0.12f)` (coral, draws the eye). Rank = `surfaceVariant` (neutral). Same tint would flatten the hierarchy.

**Difficulty chips** — three colour values per chip: base colour for border/icon, `onLight` variant for text on white (WCAG AA), container for the fill. Medium (`SunnyYellow`) never gets white text — use `triviasparks.mediumOnLight` (`#B8922A`).

**Category icon containers** — accent colour at 15% for background, 100% for icon. Visual identity per category without the list feeling like a rainbow.

**Results hero** — text and icons use `colorScheme.onPrimary`, not `Color.White`. If primary ever changes, `onPrimary` adapts automatically.

> 📖 Full token reference: [App — Trivia Sparks design system](../App-Trivia-Sparks#design-system--dreamscape)

---

## HomeScreen

> 📸 *Screenshot placeholder — light mode* · 📸 *Screenshot placeholder — dark mode*

**`LazyColumn` as the root** — the whole screen scrolls, so every section is an `item { }` block. The friends row inside is a `LazyRow` (different scroll axis — no crash).

**Custom top bar** — plain `Row` instead of `TopAppBar`. Avatar and bell are fixed size; title uses `weight(1f)` + `TextAlign.Center` to sit between them.

**`clip` before `background`** — avatar images use `Modifier.clip(AvatarShape)` before any background fill. Without it the background paints a rectangle and the clip has nothing to show.

**Static values** — see `TODO(WeekN)` markers in the code. `userName`, `totalScore`, `rank` → Week 8/9. `quizItems` list → Week 6. Bottom nav taps → Week 4.

**Files:** `ui/screens/home/HomeScreen.kt` · `ui/components/` (SectionHeader, InfoPill, AvatarCard, ListItemCard, AppBottomBar)

---

## CategoryScreen

> 📸 *Screenshot placeholder — light mode* · 📸 *Screenshot placeholder — dark mode*

**Sticky Start Quiz button** — `Scaffold` → `Column` → `LazyColumn(weight(1f))` + `Button`. The button always stays visible because it sits outside the scroll.

**Non-list content inside `LazyColumn`** — difficulty chips and search bar live above the list but must be inside the `LazyColumn` to avoid the nested scroll crash. They use `item { }` blocks.

**`key = { it.id }` on `items()`** — without a stable key, list updates cause visual glitches. Always provide one.

**Search bar** — `OutlinedTextField` with `value = ""` and `onValueChange = { }` this week. Looks and focuses correctly. In Week 3 adding `remember { mutableStateOf("") }` makes it live.

**Static values** — `selectedDifficulty` hardcoded `"Easy"` → Week 3. Search filtering → Week 3. Category taps → Week 4.

**Files:** `ui/screens/category/CategoryScreen.kt` · `ui/components/DifficultyChip.kt`

---

## QuizDetailScreen

> 📸 *Screenshot placeholder — light mode* · 📸 *Screenshot placeholder — dark mode*

**Hero overlap** — `QuizDetailHero` is a fixed-height `Box` with the illustration. `QuizDetailCard` sits in a `Column` below it and uses `Modifier.offset(y = -20.dp)` to slide up over the hero bottom. Never use negative `padding` — Compose throws `IllegalArgumentException`.

**`Surface` not `Card`** — the white card panel is not tappable. `Card` implies interaction. `Surface` with `BottomSheetShape` (top corners 20dp only, bottom 0dp) is the correct choice.

**`BottomSheetShape`** — defined in `Shape.kt`. Top corners 20dp, bottom corners 0dp — flush with screen edge.

**Static values** — `selectedDifficulty` hardcoded → Week 3. Back button, Play Solo → Week 4. Play with Friends → Week 11.

**Files:** `ui/screens/quizDetail/QuizDetailScreen.kt`

---

## QuizScreen

> 📸 *Screenshot placeholder — light mode* · 📸 *Screenshot placeholder — dark mode*

**`AnimatedTimerRing`** — `Canvas`-based ring with four simultaneous animations: arc sweep (`animateFloatAsState`), colour shift coral → yellow → red (`animateColorAsState`), pulse at ≤20% time (`rememberInfiniteTransition`), number crossfade (`AnimatedContent`). All animations are wired now — they fire the moment `timeLeft` connects to real state in Week 3.

**`AnswerOptionCard`** — four animated states driven by `isSelected`, `isCorrect`, `hasAnswered`. Border, background, badge colour all transition simultaneously in 300ms. Already wired — fires when `selectedAnswer` connects in Week 3.

**No bottom navigation** — `Scaffold` omits `bottomBar`. The player should focus on the question.

**Static values** — `timeLeft` hardcoded → Week 3. `selectedAnswer` hardcoded → Week 3. Question data → Week 4. Score/counter → Week 5.

**Files:** `ui/screens/quiz/QuizScreen.kt` · `ui/components/AnimatedTimerRing.kt` · `ui/components/AnswerOptionCard.kt`

---

## ResultsScreen

> 📸 *Screenshot placeholder — light mode* · 📸 *Screenshot placeholder — dark mode*

**Hero overlap** — same pattern as `QuizDetailScreen`. `ResultsHero` is fixed height (`ComponentSize.resultHeroHeight`). `ResultsCard` uses `Modifier.offset(y = -Spacing.xl)` to overlap.

**Star rating** — computed from `scorePercentage`: ≥80% = 3 stars, ≥50% = 2 stars, <50% = 1 star. Filled stars use `triviasparks.ratingStarColour`. Empty stars use `onPrimary.copy(alpha = 0.40f)`.

**`StatBox`** — shared component in `ui/components/`. Colour always provided by caller (same philosophy as `InfoPill`). Used here for Correct/Wrong/Time and will appear again on ProfileScreen.

**Question review items** — correct answers shown in `colorScheme.tertiary` (mint). Wrong: user's answer in `error` (coral), correct answer below in `tertiary`. Semantic colour use — no extra label needed.

**Static values** — all data is from mock this week → Week 5 (`QuizViewModel` result). Navigation (close/try again) → Week 4.

**Files:** `ui/screens/results/ResultsScreen.kt` · `ui/components/StatBox.kt`

---

## Shared Components Created This Week

All live in `ui/components/` — used across more than one screen.

| Component | Used in | What it does |
|---|---|---|
| `AppBottomBar` | `HomeScreen` | 4-tab `NavigationBar` |
| `SectionHeader` | `HomeScreen` | Title left + "See all" right |
| `InfoPill` | `HomeScreen`, `QuizDetailScreen` | Icon + label on a coloured pill background |
| `AvatarCard` | `HomeScreen` | Circular avatar + name + subtitle — used in `LazyRow` |
| `ListItemCard` | `HomeScreen`, `CategoryScreen` | Icon container left + title/subtitle |
| `DifficultyChip` | `CategoryScreen`, `QuizDetailScreen` | Square chip with semantic difficulty colour |
| `AnimatedTimerRing` | `QuizScreen` | Canvas countdown ring with 4 simultaneous animations |
| `AnswerOptionCard` | `QuizScreen` | Animated answer option with 4 visual states |
| `StatBox` | `ResultsScreen` | Coloured stat box — icon circle + value + label |

---

## Checklist

- [ ] All five screens run without crashing in the emulator
- [ ] Light and dark mode verified on every screen — use the `@Preview` panel
- [ ] Every composable has a light and a dark `@Preview`
- [ ] No hardcoded hex colours — only `colorScheme.*` or `triviasparks.*`
- [ ] No hardcoded `dp` values — only tokens from `Spacing`, `ComponentSize`, `IconSize`
- [ ] `Scaffold` is the root of every screen and `innerPadding` is applied
- [ ] Shared components are in `ui/components/` — not duplicated inside screen files
- [ ] PR open and tagged `v0.1-foundation-ui`

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Content hidden behind system bars | Apply `innerPadding` from `Scaffold` — never ignore it |
| `LazyColumn` crash inside scrollable `Column` | Use `item { }` inside `LazyColumn` for non-list sections |
| `clip` after `background` | `clip()` must come before `background()` in the modifier chain |
| Negative `Modifier.padding` | Use `Modifier.offset()` — `padding` throws on negative values |
| `Color.White` hardcoded | Use `colorScheme.onPrimary` on primary backgrounds |
| White text on Medium difficulty chip | Use `triviasparks.mediumOnLight` (`#B8922A`) — yellow fails WCAG AA |
| `weight(1f)` not working | Only works inside `Row` or `Column` — not inside `Box` |
| `Card` for a non-tappable container | Use `Surface` — `Card` implies the element is interactive |
| No `key` in `items()` | Add `key = { it.id }` — prevents visual glitches on list updates |

---

## Presentations

| # | Topic | Link |
|---|---|---|
| 1 | Declarative UI | [w2-p1-declarative-ui](../presentations/w2-p1-declarative-ui) |
| 2 | How Compose Works | [w2-p2-how-compose-works](../presentations/w2-p2-how-compose-works) |
| 3 | Modifiers | [w2-p3-modifiers](../presentations/w2-p3-modifiers) |
| 3b | Core UI Components | [w2-p3b-ui-components](../presentations/w2-p3b-ui-components) |
| 4 | Layouts | [w2-p4-layouts](../presentations/w2-p4-layouts) |
| 5 | Material3, Theme & Scaffold | [w2-p5-material3-theme-scaffold](../presentations/w2-p5-material3-theme-scaffold) |
| 6 | `@Preview` & Tooling | [w2-p6-preview-tooling](../presentations/w2-p6-preview-tooling) |

---

## References

- [Jetpack Compose basics codelab](https://developer.android.com/codelabs/jetpack-compose-basics)
- [Compose layout documentation](https://developer.android.com/jetpack/compose/layouts)
- [Modifier documentation](https://developer.android.com/jetpack/compose/modifiers)
- [Material3 for Compose](https://developer.android.com/jetpack/compose/designsystems/material3)
- [Scaffold documentation](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary#Scaffold)
- [Lazy layouts](https://developer.android.com/jetpack/compose/lists)
- [@Preview documentation](https://developer.android.com/jetpack/compose/tooling/previews)
