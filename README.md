# Letter Friends

A small learning web app for an LKG child: English letters, Hindi letters (स्वर and all व्यंजन), numbers 1–50 and first words, all with pictures and voice.

**Games:** Cards (say it), Point (tap what you hear), Picture / Count, What comes next (numbers), Recall (teach, wait 10 min, check), and Results.

Answers are saved only in the browser on each device. Nothing is sent anywhere. Use "Save as CSV" in Results to share progress.

## Use it
Open the site in Chrome on Android or a tablet, tap ⋮ → **Add to Home screen**. It works offline after the first visit.

## Deploy
Plain static files, no build. Netlify publishes the repo root (see `netlify.toml`).

When you change `index.html`, also bump `VERSION` in `sw.js` (e.g. `lf-v3`) so installed copies pick up the update.
