# HabitQuest

A Kotlin + Jetpack Compose habit tracker that blends **Habitica**-style
gamification with **HabitBox**-style one-tap tracking:

- **RPG character**: level up, gain XP and gold, take HP damage when you
  miss a daily habit. Streaks give a reward multiplier (1.25x at 7 days,
  1.5x at 30, 2x at 100), and leveling up fully heals you.
- **One-tap check-ins**: tap the circle next to a habit to mark it done
  for today; tap again to undo. No forms, no friction.
- **Calendar heatmap**: a GitHub-style contribution grid on each habit's
  detail page, showing the last 20 weeks of activity at a glance.
- **Stats & charts**: current streak, best streak, total completions,
  and a 7-day bar chart, drawn with plain Compose `Canvas` (no external
  chart library).
- **Privacy-focused & offline**: everything is stored locally in a Room
  (SQLite) database — no network calls, no accounts, no analytics.

## Project structure

```
app/src/main/java/com/habitquest/tracker/
├── data/            Room entities, DAOs, database, converters
├── gamification/     XP curve, leveling, streak multipliers, HP damage
├── repository/       Bridges data + gamification (check-in logic, daily penalty pass)
├── viewmodel/         HabitViewModel exposing StateFlow to the UI
└── ui/
    ├── theme/         Material3 color scheme, typography
    ├── components/    CharacterCard, HeatmapCalendar, WeeklyBarChart
    ├── screens/        HomeScreen, AddEditHabitScreen, HabitDetailScreen
    └── navigation/     NavGraph (Home → Add / Detail)
```

## How the gamification works

Each habit has a difficulty (Trivial/Easy/Medium/Hard), which sets:

| Difficulty | XP  | Gold | HP damage if a daily is missed |
|-----------|-----|------|---------------------------------|
| Trivial   | 5   | 1    | 2                                |
| Easy      | 10  | 3    | 5                                |
| Medium    | 20  | 6    | 10                               |
| Hard      | 35  | 10   | 18                               |

Completing a habit awards XP/gold (scaled by your current streak).
Filling the XP bar levels you up, restores full HP, and raises max HP.
Every app launch, any **daily** habit not completed the day before
resets its streak and costs the character HP — matching Habitica's
"your character takes damage when you fall behind" mechanic, but kept
local and simple (no separate combat/quest system).

## Building it

1. Open the `HabitQuest/` folder in Android Studio (Koala or newer).
2. Let Gradle sync — it will pull Compose, Room, and Navigation via the
   dependencies already declared in `app/build.gradle.kts`.
3. Run on an emulator or device (minSdk 24 / Android 7.0+).

No API keys or backend setup needed — it's fully local.

## Extending it

Some natural next steps if you want to keep building:
- Weekly/custom-day habits (the `HabitFrequency.WEEKLY` enum value is
  there, but the penalty pass currently only checks `DAILY` habits).
- Habit categories/tags, reminders via `AlarmManager` or WorkManager.
- Avatar customization spent with the gold you earn.
- Export/import (e.g. JSON) since there's no cloud sync by design.
