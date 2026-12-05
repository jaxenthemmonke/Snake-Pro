# 🐍 snake: pro

![Snake: Pro](share.jpg)

**Classic Snake. Modern gameplay.**

![Version](https://img.shields.io/badge/version-2.8-brightgreen) ![HTML5](https://img.shields.io/badge/HTML5-game-orange) ![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow) ![PWA](https://img.shields.io/badge/PWA-ready-purple)

Snake: Pro is a modern reimagining of the classic arcade game, built for mobile and desktop browsers. Chase high scores, chain combos, collect golden apples, customize your snake, and unlock trophies.

No game engine, build process, or package installation required.

## 🎮 Game modes

| Mode | Description |
| --- | --- |
| Classic | Eat apples, grow longer, and avoid walls and your own tail. |
| No Walls | Travel through one edge of the board and emerge on the opposite side. |
| Turbo | Start at a higher speed and accelerate more quickly. |
| Obstacles | Dodge rocks that appear as you collect apples. |

## ✨ Features

- Four game modes with separate personal bests.
- Combo-based scoring with multipliers up to **8×**.
- Timed golden apples worth five times a regular apple's base score.
- Increasing movement speed as you eat.
- 21 snake skins, including animated and patterned designs such as Rainbow, Galaxy, Lava, Zebra, and Mermaid.
- Six color themes: Moss, Ocean, Sunset, Grape, Midnight, and Paper.
- 34 trophies across Skill, Modes, Lifetime, and Secret categories.
- Lifetime statistics for games played, apples collected, golden apples, time played, longest snake, and highest combo.
- Smooth canvas animations, particles, screen shake, glow, and confetti.
- Synthesized sound effects and optional chiptune music with independent volume controls.
- Vibration feedback on supported devices.
- Adjustable board size, starting speed, visual effects, and countdown.
- Installable Progressive Web App (PWA) with offline support after initial caching.
- Hidden Easter eggs and bonus features.

## 🕹️ How to play

Choose a mode and press **Play**. Guide your snake toward apples to grow and earn points. Avoid colliding with your own body, walls (except in No Walls), and solid rocks in Obstacles mode.

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move up | W / Up arrow | Swipe up / Up button |
| Move down | S / Down arrow | Swipe down / Down button |
| Move left | A / Left arrow | Swipe left / Left button |
| Move right | D / Right arrow | Swipe right / Right button |
| Pause / Resume | P / Escape | On-screen pause / resume controls |

### Scoring

- Regular apple: **1 base point**.
- Golden apple: **5 base points**.
- Collect consecutive apples less than 2.6 seconds apart to increase your combo, up to 8×.
- Points earned equal the apple's base value multiplied by the current combo.
- A golden apple spawns after every sixth apple eaten. It lasts 5.6 seconds, or 4.2 seconds in Turbo mode.
- In Obstacles mode, the game attempts to add a rock after every fourth apple eaten.

## 🎨 Customization

Open **Settings** to personalize the game.

| Setting | Options |
| --- | --- |
| Starting speed | Slow, Normal, Fast |
| Board size | Small (14×14), Medium (18×18), Large (24×24) |
| Touch controls | Swipe + pad, Swipe only |
| Visual effects | Off, Low, Full |
| Appearance | Six color themes, 21 skins, checkered board toggle |
| Audio | Sound effects, music, independent volume sliders |
| Other | Player name, vibration, countdown, high score reset |

Settings are saved automatically on the current browser/device.

## 🚀 Running locally

1. Extract the project ZIP or download the repository.
2. Open a terminal in the `snake-pro` directory containing `index.html`.
3. Start a local HTTP server using Python 3:

   ```bash
   python -m http.server 8000
   ```

   On Windows, `py -m http.server 8000` is another option.

4. Open [http://localhost:8000](http://localhost:8000) in your browser.

The game uses plain HTML, CSS, and JavaScript. A local server is recommended over opening the HTML file directly because service workers and some browser APIs require a supported secure context.

### Hosting

Upload the contents of the project directory to a static HTTPS host, such as GitHub Pages. Keep the filenames and asset directories intact. No application server is required for the core game.

### Installing on a phone

- **iPhone / iPad:** Open the hosted game in Safari, tap Share, then Add to Home Screen.
- **Android:** Open the hosted game in a compatible browser and use its Install app or Add to Home screen option, when available.

Once the service worker has successfully cached the core assets, the game can be played offline. Online services still require internet access.

## 🏆 Achievements and leaderboards

Earn trophies by reaching score milestones, collecting golden apples, maintaining combos, mastering different modes, and completing lifetime challenges. Some trophies are secret.

Personal scores and statistics are stored locally. An optional Supabase-powered leaderboard is implemented in the source, with up to 50 entries per mode, but **is disabled in this distribution**.

To enable it, a developer must configure `LB_URL` and `LB_KEY` in `index.html` using a Supabase project URL and public anon/publishable key. The backend must also provide the expected `leaderboard` endpoint and `submit_score` RPC, with appropriate access controls. Backend schema and policies are not included in this archive. Never embed a service-role key in the client. The included client-side scoring is not a cheat-resistant competitive scoring system.

## 🔧 Technical overview

- **HTML5 Canvas:** game board, snake rendering, animation, and visual effects.
- **CSS:** responsive layout, menus, themes, and transitions.
- **Vanilla JavaScript:** game logic, controls, scoring, achievements, and persistence.
- **Web Audio API:** generated sound effects and music.
- **localStorage:** settings, personal bests, statistics, and trophy progress.
- **IndexedDB:** local storage for an additional media-management feature.
- **Service worker and Web App Manifest:** installation and offline caching.
- **Supabase REST API:** optional online leaderboard integration.

Local browser data can be lost if site data is cleared or evicted. The additional media feature uses local storage and an optional interface passcode; stored media and exported backups are not encrypted by the supplied implementation. Do not rely on it for sensitive files.

## 📁 Project structure

```text
snake-pro/
├── index.html              # Main UI, CSS, and JavaScript
├── manifest.webmanifest    # PWA metadata
├── sw.js                   # Service worker and cache handling
├── icon-192.png            # App icon
├── icon-512.png            # App icon
├── apple-touch-icon.png    # iOS home screen icon
├── share.jpg               # Sharing artwork
├── vault.png               # Additional feature artwork
├── fonts/
│   ├── rubik.woff2
│   ├── rubik-mono-one.woff2
│   └── OFL.txt             # Font license
├── splash/                 # iOS launch images
└── README.md               # Project documentation
```

## 📄 Version and licensing

Current source version: **2.8**.

Rubik and Rubik Mono One font assets are accompanied by an OFL license in `fonts/OFL.txt`. No separate license for the game's source code was supplied in the original archive.

---

**Eat. Grow. Survive. Repeat.**
