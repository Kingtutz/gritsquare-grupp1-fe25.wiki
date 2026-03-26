# Gritsquare — FE25 Group 1

> A garden-themed messageboard where posts come to life as flowers.

Users can log in, write posts that appear as flowers in a shared garden, drag them around, like posts, and watch animated clouds drift by. The app is powered by Firebase Realtime Database for live data syncing and user authentication.

---

## Table of Contents

- [Features](#features)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Team](#team)
- [External Contributions](#external-contributions)
- [Firebase Overview](#firebase-overview)
- [Roadmap](#roadmap)

---

## Features

| Feature | Description | Added by |
|---|---|---|
| Moving clouds | Animated clouds drifting across the garden background | [Charlie](https://github.com/Kingtutz) |
| Spawn animals | Be able to spawn in animated animals the run across the garden background (click on them to make them disapere) | [Charlie](https://github.com/Kingtutz) |
| Cabin Hub | Personal dashboard — view your own posts and liked posts | [David](https://github.com/Davve420)  |
| Firebase integration | Realtime Database + Authentication wired up throughout the app | [Isak](https://github.com/Isakgit24)  |
| Login / Sign-up | Full user authentication flow | [Mohsen](https://github.com/Mohsen-Heidari-123) |
| Message form | Working post submission form | [jackgustafsson](https://github.com/jackgustafsson) *(external)* |
| Profanity filter | Censoring of profane words before posts are saved | [mohammed-alpha91](https://github.com/mohammed-alpha91) *(external)* |
| Terms on entering the site | Added a pop up with tearms you have to accept | [Zarak](https://github.com/syedzarak3238) *(external)* |

---

## Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/gritsquare-grupp1-fe25/your-repo.git

# 2. Open index.html in a browser, or use a local dev server

```

> **Note:** Firebase config lives in `js/firebase/` — make sure environment keys are set before running.

---

## Project Structure

```
/
├── index.html              # Entry point
├── html/sites/             # Sub-pages (login, cabin, etc.)
├── css/                    # Global and component stylesheets
├── js/
│   ├── modules/            # Reusable JS modules
│   ├── rendering/          # DOM rendering logic (flowers, clouds, etc.)
│   └── firebase/           # Firebase init, read/write helpers
└── assets/                 # Images, icons, animations
```

---

## Team

| Name | GitHub |
|---|---|
| Charlie | [Charlie](https://github.com/Kingtutz)  |
| David | [David](https://github.com/Davve420) |
| Isak | [Isak](https://github.com/Isakgit24) |
| Mohsen | [Mohsen](https://github.com/Mohsen-Heidari-123) |

---

## External Contributions

Big thanks to contributors from outside the group:

- **jackgustafsson** — [GitHub](https://github.com/jackgustafsson) — built the working message submission form
- **mohammed-alpha91** — [GitHub](https://github.com/mohammed-alpha91) — added profanity list and censoring logic
- **Zarak** — [GitHub](https://github.com/syedzarak3238) — Added a pop up with tearms you have to accept

---

## Firebase Overview

The app uses **Firebase Realtime Database** for:
- Storing and syncing flower posts in real time
- Reading/writing user data (liked posts, profile info)

Authentication is handled via **Firebase Auth** (email/password).

For a full breakdown of data paths and object shapes, see the [Firebase Data Model](Firebase-Data-Model) wiki page *(coming soon)*.

---

## Roadmap

- [x] Mobile responsive layout
- [x] Be able to respond to posts
- [x] Be able to Like / dislike posts
- [x] Notifications when someone likes your post
- [ ] Seasonal themes (winter garden, autumn garden)
- [ ] Admin panel for moderation

---

*Last updated: March 2026*

