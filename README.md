# ISC2 CC Study — Farath

A self-contained static study website for the ISC2 Certified in Cybersecurity (CC) exam on **31 December 2026, 11:00am Asia/Singapore**.

## What's inside

- **Dashboard** — exam countdown, overall mastery, flashcards due, quiz best score, per-domain progress
- **Learn** — 23 chapters grouped by the 5 CC domains, each with original key points, a "must memorize" line, a common trap, and a timestamp link into the video
- **Flashcards** — 90 cards with simple spaced repetition (due cards first), domain filter and shuffle
- **Quiz** — 65 multiple-choice questions with explanations; instant-feedback mode (10 questions) and timed mock mode (25 questions, 30 minutes), score by domain, missed-question review
- **Memorize tables** — ports/protocols, access models, BC vs DR, incident response phases, control types/categories, confusable pairs, CIA + AAA
- **8-day cram plan** — 23–30 Dec, travel-friendly, full mock on 29 Dec, light review on 30 Dec
- **Cheat sheet** — printable one-stop summary (Print / Save PDF)
- Search across notes and cards, dark/light toggle, keyboard shortcuts (`1`–`7` tabs, `Space` flip, `K` know, `L` still learning)

Progress is stored in the browser's `localStorage` on each device — no account, no tracking, no external assets.

## Run locally

Open `index.html` in any browser. That's it — single file, inline CSS/JS.

## Host on GitHub Pages

1. Create a new GitHub repository (e.g. `cc-exam-study`).
2. Upload `index.html`, `README.md` and `.nojekyll` to the repo root.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your site appears at `https://<username>.github.io/cc-exam-study/` within a minute or two.

## Credits & disclaimer

Unofficial study aid with original explanations, structured around the chapters of
[ISC2 CC Full Course (2026): Pass the Exam in One Video — CertCrush](https://www.youtube.com/watch?v=DAqGgQyUP54).
Always check the official [ISC2 CC exam outline](https://www.isc2.org/certifications/cc) — it wins over any video or notes, including these.
