# Svenska steg för steg

An 8‑week beginner Swedish course that installs on your phone like an app. It covers everyday phrases, flashcards, listening, reading and speaking.

**Open the app:** https://mehdidtos.github.io/svenska-app/

## Install on your phone

**iPhone / iPad (Safari)**
1. Open the link above in Safari.
2. Tap the **Share** button.
3. Tap **Add to Home Screen**, then **Add**.

**Android (Chrome)**
1. Open the link above in Chrome.
2. Tap **Install** on the Today screen, or open the ⋮ menu and choose **Install app** / **Add to Home screen**.

**Computer (Chrome or Edge)**: click the install icon at the right end of the address bar.

Once installed it opens full screen, has its own icon, and works offline.

## What's inside

| Tab | What you do |
|---|---|
| Today | Streak, progress through the 8 weeks, daily goals, next task |
| Phrases | ~45 everyday phrases in 6 topics, normal and slow audio |
| Cards | ~70 flashcards in 7 sets, Swedish→English or English→Swedish |
| Listen | Hear Swedish, choose the meaning |
| Read | 3 short texts with audio, translations and questions |
| Speak | Role‑play prompts, tricky sounds, shadowing tips |

## Audio

Audio uses your device's built‑in text‑to‑speech. For a natural Swedish voice:
- **iPhone:** Settings › Accessibility › Spoken Content › Voices › Swedish
- **Android:** Settings › Text‑to‑speech › install Swedish language data

## Your progress

Progress is saved on the device in the browser's local storage. It is not synced between devices.

## Files

- `index.html`: the whole app (HTML, CSS, JS, lesson data)
- `manifest.webmanifest`: app name, icons and colours for installing
- `sw.js`: service worker for offline use
- `icons/icon.svg`: the app icon; the PNG sizes are generated from it when the site deploys
- `.github/workflows/deploy.yml`: builds the icons and publishes the app to GitHub Pages on every push to `main`

To change lessons, edit the `PH` (phrases), `WD` (words), `WEEKS`, `TEXTS`, `SOUNDS` and `RP` (role‑play) arrays in `index.html`. After changing files, bump `VERSION` in `sw.js` so installed apps pick up the update.
