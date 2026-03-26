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
| Moving clouds | Animated clouds drifting across the garden background<br>![Clouds animation](img/gifs/clouds.gif) | [Charlie](https://github.com/Kingtutz) |
| Spawn animals | Be able to spawn in animated animals the run across the garden background (click on them to make them disapere)<br>![spawnanimals](img/gifs/spawnanimals.gif) | [Charlie](https://github.com/Kingtutz) |
| Cabin Hub | Personal dashboard — view your own posts and liked posts<br>![cabinhub](img/gifs/cabinhub.gif) | [David](https://github.com/Davve420)  |
| Firebase integration | Realtime Database + Authentication wired up throughout the app <br>![Firebase setup](img/img/firebase.png) | [Isak](https://github.com/Isakgit24)  |
| Login / Sign-up | Full user authentication flow<br>![Login](img/gifs/login.gif) | [Mohsen](https://github.com/Mohsen-Heidari-123) |
| Video ad | video add when posting a message!<br>![Post With video ad](img/gifs/ad.gif) | [jackgustafsson](https://github.com/jackgustafsson) *(external)* |
| Message form | Working post submission form<br>![Post With video ad](img/gifs/post.gif) | [jackgustafsson](https://github.com/jackgustafsson) *(external)* |
| Profanity filter | Censoring of profane words before posts are saved<br>![Filter](img/gifs/profanity.gif) | [mohammed-alpha91](https://github.com/mohammed-alpha91) *(external)* |
| Terms on entering the site | Added a pop up with tearms you have to accept<br>![Terms](img/img/terms.png)  | [Zarak](https://github.com/syedzarak3238) *(external)* |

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
## Firebase Structure

```
/
├── messages/     # A group of messages that are saved under ids
│   └── id/            # New id for every post!
│       ├── dislikes/       # Amount of dislikes on the message as a number
│       ├── likes/          # Amount of likes on the message  as a number
│       ├── message/        # The message as a string
│       ├── name/           # The name of the person posting the message
│       └── replies/        # A new group of ids containig the repiles
│           └── id/                 # New id for every reply
│               ├── dislikes/           # dislikes for the reply (Not in use yet)
│               ├── likes/              # like for the reply (Not in use yet)
│               ├── name/               # The name of the replient as a string 
│               └── message/            # The message as a string
└── users/         # A group of all the users
   └── username/       # Firebase init, read/write helpers
       ├── admin/              # A boolean to see if the user is an admin 
       ├── lastSeen/           # The time the user wa last logged in 
       ├── online/             # A boolea to see if the user is logged in
       ├── password/           # The users password
       ├── disliked-posts/     # A new group of ids containig the repiles the user have disliked
       │   └── id/                   # An id of the posts the user have disliked with a boolan state of true if disliked
       │
       └── liked-posts/        # A new group of ids containig the messages the user have liked
           └── id/                   # An id of the posts the usser have liked with a boolan state of true if liked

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

