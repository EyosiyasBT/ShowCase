<p align="center">
  <img src="images/icon.png" alt="SpotR app icon" width="120" />
</p>

# SpotR - a simple, fast gym log
**SpotR** is an Android workout tracker built for the gym. You log each set as you train, then see how you are progressing and which muscles you are neglecting. There is no account, no ads and no analytics: everything is stored in a local database on your phone.

*Status: being prepared for Google Play. The screenshots below use made-up data.*

<p align="center">
  <img src="images/home.png" alt="Home" width="180" />
  <img src="images/stats-overview.png" alt="Stats, Overview" width="180" />
  <img src="images/stats-strength.png" alt="Stats, Strength" width="180" />
  <img src="images/stats-body.png" alt="Stats, Body" width="180" />
  <img src="images/progress.png" alt="Progress" width="180" />
</p>

---

### 🔑 Features
- **Fast logging**: add exercises with reps and weight (or time and distance) per set, with superset mode and notes for place, training partner, equipment and more.
- **Rest timer**: one countdown with presets and an alert when it ends.
- **Never lose a workout**: an unfinished session and its timer are restored if the app is closed.
- **Stats**: pick a range (all time, 1 year, 90 days, 30 days, 7 days) and switch between three sections. Overview has streaks and personal bests, Strength has best lifts with an estimated one-rep max, and Body has a muscle map showing what is under-trained.
- **Progress**: every exercise with its history, personal record and charts.
- **PR and YR badges** while you log, for beating your all-time best or your best of the past year.
- **Your data is yours**: export the whole log to a tab-separated file and import it again to restore a backup or move phones.

---

### 🛠️ Tech Stack
- **Language**: TypeScript
- **Framework**: React Native with Expo (New Architecture), Android
- **Storage**: local SQLite, no server and no network permission
- **Tests**: Jest, plus checks on a real Android emulator before each release

---

### 🔒 Privacy
[Privacy policy](privacy-policy.md)
