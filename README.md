## Morse Trainer PWA

Learn Morse code by ear. The app plays a character as a 700 Hz tone, and you pick that character from the grid. It runs in the browser, installs as a Progressive Web App, and works offline once it has loaded.

![GUI](screenshot.png)

### How to play

- Tap a key or press **Replay** to hear the first character. Browsers don't play sound until you interact with the page.
- Pick the character you heard, from the grid or by typing it. A right answer scores and moves on. A wrong answer counts against your accuracy, resets your streak, and leaves the round open for another try.
- **Mode** chooses letters (A–Z), digits (0–9) or both.
- On screens 700 px wide or more the keys are laid out as a QWERTY keyboard, with the number row on top. Narrower screens show them in a grid, A–Z then 0–9.
- **Show patterns** writes each character's dots and dashes under it.
- **Skip** moves to a new character. **Reset stats** clears the score, streak and accuracy.

Keyboard: type a character to guess it, press **Space** to replay, and press **Enter** to skip.

### Files

| File | Description |
|------|-------------|
| `index.html` | The page and its layout |
| `app.js` | The game: Morse table, rounds and scoring, Web Audio tone, oscilloscope and controls |
| `style.css` | The stylesheet |
| `manifest.json` | The web app manifest, for installing the app |
| `sw.js` | The service worker, which caches the app for offline use |
| `icons/` | App icons, 192 and 512 px |
| `screenshot.png` | The screenshot above |
| `LICENSE` | The MIT License |

### Run

Service workers only run on a secure origin, so serve the folder over HTTPS, or from `localhost` while developing:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765. Opening `index.html` straight from disk loads the game, but it won't install or work offline.

The page loads its two typefaces from Google Fonts. The service worker keeps a copy after the first visit, so the typefaces are there offline too.

When you change a cached file, bump `CACHE` in `sw.js` so returning visitors get the new version.

### License

MIT. See [LICENSE](LICENSE).
