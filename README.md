# Boomdoku

A colourful logic puzzle for Android. Plant exactly one bomb in every row, column and colour region, and never let two bombs touch, not even diagonally.

![Boomdoku store preview](docs/store-preview.png)

## Download

**[Boomdoku 1.0.0 (APK)](boomdoku-1.0.0.apk)** for Android 8.0 or newer.

1. Download the APK on your phone.
2. Open it. If Android asks, allow installs from this source for your browser or file manager.
3. Install and play. No account or sign-up is needed.

## How to play

- Every row, every column and every colour region holds exactly one bomb.
- Bombs can never touch each other, not even diagonally.
- Tap a tile to mark it with a cross, double-tap to plant a bomb.
- A bomb in the wrong place costs a life, so think before you plant.
- Every board has exactly one solution that you can reach by reasoning alone. No guessing is needed.

## Features

- Endless levels on boards that grow from 5×5 to 9×9, with a hard level every five stages and an expert level every tenth stage from level 30
- A new daily puzzle every day, with bonus coins and a day streak
- A global leaderboard
- Lightbulb hints that rule out tiles, and a flame power-up that plants the next bomb
- Collectable profile avatars
- 400 sayings and proverbs, one before every level
- Works offline
- English, Turkish, Spanish and German

The game is free to play and contains ads and optional in-app purchases.

## Screenshots

| Board | How to play | Level complete |
| :---: | :---: | :---: |
| ![Board](docs/screenshots/board.png) | ![How to play](docs/screenshots/how-to-play.png) | ![Level complete](docs/screenshots/level-complete.png) |
| **Daily quest** | **Leaderboard** | **Loading screen** |
| ![Daily quest](docs/screenshots/daily-quest.png) | ![Leaderboard](docs/screenshots/leaderboard.png) | ![Loading screen](docs/screenshots/loading.png) |

## Under the hood

| Part | Technology |
| --- | --- |
| Game and UI | React 19, TypeScript, Vite |
| Android app | Capacitor 9 |
| Board generator | Seeded generator with a logic solver that accepts only boards with a single solution reachable by deduction |
| Leaderboard | Cloudflare Worker with a D1 database |
| Tests | Vitest for the engine and the game economy |

The source code is not published in this repository. It only contains the README and the Android build.

## About

Made by [Asil Simsek](https://github.com/Asil-Simsek) at A-U Games ([augamestudios.com](https://augamestudios.com)).
