# Notes for Claude

- Screens behind a round (results, 📊 stats) can't be reached by URL. To screenshot one, temporarily add a `location.hash === '#demo'` hook that fakes `lastRun` and calls `showScreen(...)` *inside* the main script's IIFE (just before `})();` at the end: top-level names like `lastRun`, `$` aren't visible outside it), then remove it before committing.
