Trivia Sparks is a real-time multiplayer quiz app that tests knowledge across dozens of categories, powered by the [Open Trivia Database](https://opentdb.com/) API. Players compete solo or challenge friends in live head-to-head rooms, track progress on a global leaderboard, and keep playing offline thanks to local question caching.

This page is the product reference for the course. Everything about the app — what it does, what it looks like, how the data is structured — lives here.

---

## Figma — Design File

> 🎨 **[Open Figma file — Trivia Sparks Designs](https://www.figma.com/design/JLQCo8SrXd27RnUmIhQ4CS/Trivia-Sparks-Game?node-id=35-1773&t=Tqzagesq6ztbVvp0-1)**

**How to navigate the Figma file:**

| Page | Contents |
|---|---|
| **TODO**  `🎨 Design System`| Colour tokens, typography scale, shape tokens, component library | 
| `🏠 Screens — Light` | All screens in light mode |
| `🌙 Screens — Dark` | All screens in dark mode |
| **TODO**  `📱 Prototype`| Clickable flow connecting all screens | 

---

## Features

### 👤 Authentication
- Register with email and password
- Login with email and password
- Login with Google account via Credential Manager
- Persist login session across app opens
- Logout from the profile screen
- User profile with display name and avatar

### 🏠 Home Screen
- Personalised welcome message with username
- Total score and global ranking display
- Quick Start button to jump straight into a quiz
- Recently played categories horizontal row
- Access to the multiplayer lobby
- Full bottom navigation to all main sections

### 📂 Category Screen
- Full list of available quiz categories
- Each category shows name, icon, and question count
- Filter by difficulty — Easy · Medium · Hard
- Live search bar to filter categories by name
- Categories fetched from the Open Trivia Database API

### 📋 Quiz Detail Screen
- Category name and hero icon
- Total number of questions and XP reward
- About this quiz description
- Creator info card
- Difficulty selector — Easy · Medium · Hard
- Play Solo button
- Play with Friends button

### ❓ Quiz Screen
- Current question number and total (e.g. Question 3 of 10)
- Question text
- Four multiple-choice answer options
- Countdown timer with circular progress indicator
- Correct answer highlighted green after selection
- Wrong answer highlighted red after selection
- All options disabled after one is selected
- Score counter visible throughout the quiz
- Auto-advance to next question when the timer expires

### 🏆 Results Screen
- Final score display
- Total correct and incorrect answers
- Percentage score
- Review of every question with the correct answer shown
- Retry the same quiz
- Return to categories
- Result automatically saved to history

### 📜 History Screen
- List of all previously completed quizzes
- Each entry shows category, score, date, and difficulty
- Sort by date or score
- Fully available offline via local ROOM cache

### 🌐 Leaderboard Screen
- Global ranking of all users by total score
- User's own position highlighted
- Username, avatar, and score per entry
- Powered by Firebase Firestore with real-time updates
- Requires login to view

### 👥 Multiplayer
- Create a game room and receive a shareable room code
- Join any existing room by entering a code
- Both players see the same question simultaneously
- Live score comparison visible during the game
- Real-time sync via Firebase Realtime Database
- Results screen showing both players' final scores
- Rematch option after the game ends

### 💾 Offline Support
- Questions cached locally with ROOM
- Cached questions load automatically when there is no internet
- Full quiz history available without a connection
- Connection status indicator shown when offline

### ⚙️ Profile & Settings
- Edit display name
- View total score and quizzes completed
- View personal best scores per category
- Toggle dark mode / light mode
- Delete account option

---
## Design System — TriviaSparks Design System

All files live in `ui/theme/`. The rule is: **never hardcode a colour, size, or spacing value in a composable.** Always use a token.

Two access points:
```kotlin
MaterialTheme.colorScheme.*    // standard M3 roles
MaterialTheme.triviasparks.*   // extended Dreamscape tokens
```

---

### Colours — `Color.kt`

#### Primary — Soft Violet
The core brand colour. Buttons, active states, links, the "Trivia Sparks" title.

| Token | Hex | Used for |
|---|---|---|
| `Violet400` | `#8B7FE8` | `colorScheme.primary` — standard interactive colour |
| `Violet800` | `#3C3489` | Deep CTA buttons — Start Quiz, Play with Friends, Try Again |

#### Secondary — Coral Peach
XP badges, score pills, the score pill in the quiz top bar.

| Token | Hex | Used for |
|---|---|---|
| `Coral400` | `#FF8C69` | `colorScheme.secondary` |

#### Backgrounds and surfaces

| Token | Hex | Role |
|---|---|---|
| `LavenderMist` | `#F5F3FF` | `colorScheme.background` (light) |
| `MidnightGrape` | `#12101F` | `colorScheme.background` (dark) |
| `SurfaceLight` | `#FFFFFF` | `colorScheme.surface` (light) — cards |
| `SurfaceDark` | `#1E1B35` | `colorScheme.surface` (dark) — cards |

#### Difficulty / Semantic
Three colours that represent difficulty levels and double as semantic feedback colours.

| Difficulty | Base token | `onLight` variant | Container |
|---|---|---|---|
| Easy / Success | `MintGreen` `#6ECFB0` | `MintGreenOnLight` `#3AAB87` | `MintGreenContainer` |
| Medium / Warning | `SunnyYellow` `#FFD166` | `SunnyYellowOnLight` `#B8922A` | `SunnyYellowContainer` |
| Hard / Error | `Strawberry` `#FF6B8A` | `StrawberryOnLight` `#C42050` | `StrawberryContainer` |

Accessed via `MaterialTheme.triviasparks.easy`, `.medium`, `.hard`, `.easyOnLight`, etc.

> ⚠️ **Never use white text on `SunnyYellow`.** It fails WCAG AA contrast. Always use `triviasparks.mediumOnLight` (`#B8922A`) for text on yellow backgrounds in light mode.

#### Category colours
Each category has a fixed accent colour used for icon containers (15% opacity background, 100% icon tint).

| Category | Token | Hex |
|---|---|---|
| Science | `CategoryScience` | `#4A90D9` |
| Sports | `CategorySports` | `#FF8C69` (= Coral400) |
| History | `CategoryHistory` | `#FFD166` (= SunnyYellow) |
| Technology | `CategoryTechnology` | `#8B7FE8` (= Violet400) |
| Art | `CategoryArt` | `#FF6B8A` (= Strawberry) |
| Music | `CategoryMusic` | `#6ECFB0` (= MintGreen) |
| Film | `CategoryFilm` | `#FF9F43` |
| Geography | `CategoryGeography` | `#48DBFB` |

Accessed via `MaterialTheme.triviasparks.categoryScience`, `.categorySports`, etc.

#### Other extended tokens

| Token | Value | Used for |
|---|---|---|
| `triviasparks.scoreNumber` | Violet400 | Large score display numbers |
| `triviasparks.xpColour` | Coral400 | XP reward text and icons |
| `triviasparks.ratingStarColour` | SunnyYellow | Filled star icons on ResultsScreen |

---

### Shapes — `Shape.kt`

```kotlin
MaterialTheme.shapes.extraSmall  // pill — chips, badges, stat pills
MaterialTheme.shapes.medium      // 16dp — buttons, text fields
MaterialTheme.shapes.extraLarge  // 24dp — main cards
```

Named shape objects for `Modifier` calls:

| Object | Value | Used for |
|---|---|---|
| `CardShape` | 24dp | Main cards — quiz tiles, friend cards |
| `ButtonShape` | 16dp | All buttons |
| `ChipShape` | pill | Difficulty chips, badges, stat pills |
| `IconBoxShape` | 12dp | Category icon containers |
| `SearchBarShape` | pill | Search inputs |
| `AvatarShape` | circle | Avatars |
| `BottomSheetShape` | 20dp top / 0dp bottom | `QuizDetailScreen` + `ResultsScreen` card panels |

---

### Typography — `Type.kt`

Font family: **Nunito** (Regular, SemiBold, Bold, ExtraBold).

| Token | Size / Weight | Used for |
|---|---|---|
| `displayMedium` | 36sp ExtraBold | Final score on ResultsScreen |
| `displaySmall` | 28sp ExtraBold | Countdown timer number |
| `headlineLarge` | 28sp Bold | Quiz title on QuizDetailScreen |
| `headlineMedium` | 22sp Bold | Screen titles, "Hello, Alex!" greeting |
| `headlineSmall` | 18sp Bold | Section headers, TopAppBar titles |
| `titleLarge` | 16sp SemiBold | Question text on QuizScreen |
| `titleMedium` | 14sp SemiBold | Card titles, category names |
| `bodyMedium` | 14sp Regular | Descriptions, subtitles |
| `bodySmall` | 12sp Regular | Captions, card subtitles |
| `labelLarge` | 14sp Bold | Button text |
| `labelMedium` | 12sp Bold | Chip labels, nav labels, score badges |
| `labelSmall` | 11sp Bold + 1.5sp spacing | UPPERCASE section headings |

---

### Spacing — `Spacing.kt`

```kotlin
Spacing.screenEdge   // 20dp — horizontal padding on every screen
Spacing.cardPadding  // 16dp — internal card padding
Spacing.cardGap      // 12dp — gap between list cards
Spacing.sectionGap   // 24dp — gap between major sections
```

Base scale: `xs` 4dp · `sm` 8dp · `md` 12dp · `lg` 16dp · `xl` 20dp · `xxl` 24dp

---

### Sizes — `Spacing.kt`

Key values from `ComponentSize` and `IconSize`:

```kotlin
ComponentSize.buttonHeight       // 52dp — standard buttons
ComponentSize.buttonHeightLarge  // 56dp — large CTA buttons
ComponentSize.avatarMedium       // 48dp — top bar avatar
ComponentSize.avatarLarge        // 64dp — friend cards
ComponentSize.timerCircle        // 56dp — quiz countdown ring
ComponentSize.answerBadge        // 36dp — A/B/C/D letter circles
ComponentSize.resultHeroHeight   // 280dp — ResultsScreen hero area
ComponentSize.reviewBadge        // 28dp — check/X on question review items

IconSize.xs   // 16dp — inline icons inside chips
IconSize.sm   // 20dp — button icons
IconSize.md   // 24dp — standard icons
IconSize.lg   // 32dp — large icons, star rating
IconSize.xl   // 40dp — category icon containers
```

---

## Data Models

The core domain models live in `domain/model/`. They are plain Kotlin data classes with no Android or database dependencies.

---

### User

```
User
├── uid: String          — Firebase Auth UID, used as the Firestore document ID
├── displayName: String  — Shown on the home screen and leaderboard
├── email: String
├── avatarUrl: String?   — Remote URL loaded with Coil, null = use initials placeholder
├── totalScore: Int      — Accumulated across all completed quizzes
└── rank: Int            — Calculated server-side from Firestore
```

---

### Category

```
Category
├── id: Int              — Open Trivia Database category ID (9–32)
├── name: String         — Human-readable name, e.g. "Science & Nature"
├── questionCount: Int   — Total questions available in the API for this category
└── iconColour: Color    — Accent colour for the icon container (see category colour table)
```

---

### Question

```
Question
├── id: String                    — Generated locally (API has no stable question ID)
├── text: String                  — HTML-encoded — call toHtmlDecoded() before displaying
├── correctAnswer: String         — HTML-encoded
├── incorrectAnswers: List<String>— Always 3 items for multiple-choice type
├── category: String              — Category name string from the API
└── difficulty: String            — "easy" | "medium" | "hard" — always lowercase
```

---

### Quiz

```
Quiz
├── id: String
├── title: String
├── category: String        — Category name
├── questionCount: Int
├── difficulty: String      — "easy" | "medium" | "hard"
├── xpReward: Int           — Points awarded on completion
├── description: String
├── creatorName: String
└── isNew: Boolean          — True for quizzes added in the last 7 days
```

---

### QuizResult

```
QuizResult
├── id: Long              — ROOM auto-generated primary key
├── categoryName: String
├── score: Int            — Number of correct answers
├── totalQuestions: Int
├── difficulty: String
└── completedAt: Long     — Unix timestamp in milliseconds
```

---

### Friend

```
Friend
├── uid: String
├── displayName: String
├── avatarUrl: String?
└── totalScore: Int
```

---

### MultiplayerRoom

```
MultiplayerRoom
├── code: String              — 6-character shareable room code
├── hostUid: String           — UID of the player who created the room
├── guestUid: String?         — Null until a second player joins
├── currentQuestionIndex: Int — Both players advance together
├── hostScore: Int
├── guestScore: Int
└── state: RoomState          — WAITING | ACTIVE | FINISHED
```

```
RoomState
├── WAITING   — Room created, waiting for guest to join
├── ACTIVE    — Both players in, quiz running
└── FINISHED  — All questions answered, show results
```

---

## Tech Stack

| Layer | Technology | Introduced |
|---|---|---|
| Language | Kotlin 2.0 | Week 1 |
| UI | Jetpack Compose + Material3 | Week 2 |
| Architecture | MVVM + Clean Architecture | Week 5 |
| Navigation | Navigation Compose | Week 4 |
| Dependency Injection | Hilt | Week 10 |
| Local database | ROOM | Week 7 |
| Networking | Retrofit + OkHttp | Week 6 |
| Authentication | Firebase Auth + Google Sign-In | Week 8 |
| Remote database | Firebase Firestore | Week 9 |
| Real-time sync | Firebase Realtime Database | Week 11 |
| Image loading | Coil 3 | Week 2 |
| Testing | JUnit + Turbine + Compose UI Tests | Week 12 |
| API | Open Trivia Database | Week 6 |
