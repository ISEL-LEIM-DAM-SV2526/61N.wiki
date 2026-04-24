Trivia Sparks is a real-time multiplayer quiz app that tests knowledge across dozens of categories, powered by the [Open Trivia Database](https://opentdb.com/) API. Players compete solo or challenge friends in live head-to-head rooms, track progress on a global leaderboard, and keep playing offline thanks to local question caching.

This page is the product reference for the course. Everything about the app — what it does, what it looks like, how the data is structured — lives here.

---

## Figma — Design File

> 🎨 **[Open Figma file — Trivia Sparks Designs](#)**
> *(link will be added when the file is published)*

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

## Screens

### Home Screen
The entry point after login. Shows the user's stats, a quick start button, recent friends, and latest quizzes.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Home Screen](#) *(link coming)*

---

### Category Screen
Lists all available categories fetched from the Open Trivia Database. Includes difficulty filter chips and a live search bar.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Category Screen](#) *(link coming)*

---

### Quiz Detail Screen
Shows the full details of a selected quiz — description, creator, XP reward, and difficulty selector — before the player starts.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Quiz Detail Screen](#) *(link coming)*

---

### Quiz Screen
The active quiz. Displays the question, four answer options, a countdown timer ring, and the running score.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Quiz Screen](#) *(link coming)*

---

### Results Screen
Shown after the last question is answered. Displays the final score, a question review list, and options to retry or go back.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Results Screen](#) *(link coming)*

---

### History Screen
A scrollable list of all completed quizzes stored locally. Works fully offline.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — History Screen](#) *(link coming)*

---

### Leaderboard Screen
Global ranking powered by Firebase Firestore. Updates in real time. Shows the user's own rank highlighted.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Leaderboard Screen](#) *(link coming)*

---

### Login & Register Screens
Email/password and Google Sign-In flows. Session persists across app restarts.

> 📸 *Screenshot placeholder — Login, light mode*

> 📸 *Screenshot placeholder — Register, light mode*

> 🎨 [View in Figma — Auth Screens](#) *(link coming)*

---

### Multiplayer Screens
Create or join a room by code. Both players see the same question at the same time with live score sync.

> 📸 *Screenshot placeholder — Lobby screen*

> 📸 *Screenshot placeholder — Live game screen*

> 🎨 [View in Figma — Multiplayer Screens](#) *(link coming)*

---

### Profile & Settings Screen
Edit the display name, view personal stats, toggle dark mode, and manage the account.

> 📸 *Screenshot placeholder — light mode*

> 📸 *Screenshot placeholder — dark mode*

> 🎨 [View in Figma — Profile Screen](#) *(link coming)*

---

## Design System — Dreamscape

The app uses a custom Material Design 3 theme called **Dreamscape**. All colour, typography, and shape decisions come from this system. The Kotlin implementation lives in `ui/theme/`.

> 🎨 [View full component library in Figma](#) *(link coming)*

---

### Colours

Every colour has a light and a dark value. Components always reference the token name — never a hardcoded hex value.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `background` | `#F5F3FF` | `#12101F` | Screen background |
| `surface` | `#FFFFFF` | `#1E1B35` | Card backgrounds |
| `surface-variant` | `#F0EEFF` | `#252245` | Inner sections, stat pills |
| `primary` | `#8B7FE8` | `#8B7FE8` | Buttons, active states, links |
| `primary-container` | `#D4CFFA` | `#3D3580` | Selected chip background |
| `on-primary` | `#FFFFFF` | `#FFFFFF` | Text on primary buttons |
| `secondary` | `#FF8C69` | `#FF8C69` | XP badges, secondary actions |
| `on-secondary` | `#FFFFFF` | `#FFFFFF` | Text on secondary surfaces |
| `text-primary` | `#1E1642` | `#EDE9FF` | Headings, main text |
| `text-secondary` | `#7B7599` | `#9E9BBF` | Subtitles, captions |
| `border` | `#D8D4F0` | `#3D3860` | Card borders, dividers |
| `error` | `#FF6B8A` | `#FF6B8A` | Errors, hard difficulty |
| `tertiary` | `#6ECFB0` | `#6ECFB0` | Success, easy difficulty |

**Difficulty colours** — same in both modes:

| Difficulty | Colour | Token | Text on light bg |
|---|---|---|---|
| Easy | `#6ECFB0` | `dreamscape.easy` | `#3AAB87` |
| Medium | `#FFD166` | `dreamscape.medium` | `#B8922A` |
| Hard | `#FF6B8A` | `dreamscape.hard` | `#C42050` |

> ⚠️ Medium (`#FFD166`) is yellow — never use white text on it. The contrast fails WCAG AA. Always use the `medium-on-light` value (`#B8922A`) for text on yellow backgrounds in light mode.

---

### Typography

Font family: **Nunito** — rounded, friendly, game-appropriate.

| Token | Size | Weight | Used for |
|---|---|---|---|
| `display-large` | 48sp | ExtraBold | Hero score numbers |
| `display-medium` | 36sp | ExtraBold | Results screen final score |
| `display-small` | 28sp | ExtraBold | Countdown timer number |
| `headline-medium` | 22sp | Bold | Screen titles, quiz titles |
| `headline-small` | 18sp | Bold | Section titles, card headers |
| `title-medium` | 14sp | SemiBold | Card titles, list item names |
| `title-small` | 13sp | SemiBold | Small labels, creator name |
| `body-medium` | 14sp | Regular | Descriptions, body text |
| `body-small` | 12sp | Regular | Subtitles, captions |
| `label-large` | 14sp | Bold | Button text |
| `label-medium` | 12sp | Bold | Chip labels, badges, nav labels |
| `label-small` | 11sp | Bold | UPPERCASE section headings (`letterSpacing 1.5sp`) |

---

### Shapes

| Token | Value | Used for |
|---|---|---|
| `shape-card` | 24dp | Main content cards — game tile feel |
| `shape-button` | 16dp | All buttons, FAB |
| `shape-chip` | 999dp (pill) | Difficulty chips, badges, stat pills |
| `shape-icon-box` | 12dp | Category icon containers |
| `shape-bottom-sheet` | 20dp top only | Bottom sheets, dialogs |
| `shape-avatar` | 999dp (circle) | Profile photos, friend cards |

---

### Category icon colours

Each category has a fixed accent colour used for its icon container background and icon tint.

| Category | Colour | Token |
|---|---|---|
| Science | `#4A90D9` | `dreamscape.categoryScience` |
| Sports | `#FF8C69` | `dreamscape.categorySports` |
| History | `#FFD166` | `dreamscape.categoryHistory` |
| Technology | `#8B7FE8` | `dreamscape.categoryTechnology` |
| Art | `#FF6B8A` | `dreamscape.categoryArt` |
| Music | `#6ECFB0` | `dreamscape.categoryMusic` |
| Film | `#FF9F43` | `dreamscape.categoryFilm` |
| Geography | `#48DBFB` | `dreamscape.categoryGeography` |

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
