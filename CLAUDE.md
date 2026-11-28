# CatTalk

Talking-character toy for the user's **young children** (played on the parents' phone or an
old tablet). You speak → the character listens → repeats it in a funny voice. Private family
use only — never published to stores, nothing paid.

## Decisions (2026-11-28)
- **Offline**: installable web app (PWA). `sw.js` caches everything; after the first visit it
  works in airplane mode. **Bump `VERSION` in sw.js on every change** or phones keep the old copy.
- **No buttons, no exit**: kids must not be able to "break" it. Interaction = only
  - tap the sleeping character once → wakes up (this tap is required to unlock mic + audio),
  - talk → it auto-detects speech, then repeats,
  - swipe left/right → next character (remembered in localStorage).
  Exiting is blocked with the OS kid-lock: Android *App pinning*, iOS *Guided Access*.
- **Voice**: the speaker's own voice sped up / pitched (playbackRate per character). No AI, no network.
- **Characters** (all original drawings, inline SVG in `index.html`): Mushuk (cat), Kuchuk (dog),
  Bola (boy), Qizcha (girl), Mashina (car), Nonvoy (Uzbek non-bread hero with doppi —
  our own stand-in for Anpanman; don't copy Anpanman or any existing character).
- UI text in Uzbek, almost none on screen (name flashes after a swipe).

## Files
- `index.html` — whole app (characters, swipe, voice detection, playback, mouth animation).
  `?c=N` opens character N (testing).
- `sw.js`, `manifest.webmanifest`, `icon-*.png` — offline/install. `tools/icon.html` → icons via
  headless Chrome (min window width ≈500px, so screenshot narrower sizes look shifted).

## Voice tuning knobs (top of the audio section)
`PRE_ROLL`, `END_SILENCE` (pause that ends a sentence), `MAX_LEN`, `MIN_VOICED`, threshold
`max(0.015, floor*3.5)`. Each character's `rate` = how squeaky.

Live: https://usmanjohn.github.io/cattalk/ (GitHub Pages, public repo, deploys on push to main).

Registered in the HQ: `~/Projects/quarter/PROJECTS.md` — update status/next step there.
Tone: casual, friendly ("bro").
