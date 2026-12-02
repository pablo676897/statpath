# StatPath

Duolingo-style app for the IMC Krems course **Statistics and Probability in Computer Science** (Chapters 1–8, OpenIntro based, R/RStudio): 5 units, 23 lessons, 138 questions, plus 3 timed practice tests (59 exam-style questions). XP, streaks, infinite hearts, a daily goal and mistake review. Installable as a PWA and works offline.

**Open the app:** https://pablo676897.github.io/statpath/

## What's inside

- **Learn**: theory cards with formulas, R code, a diagram ("Picture it") and a video link for every topic, then questions with step-by-step worked solutions. Wrong answers come back until you get them right.
- **Practice**: fix your mistakes, mixed review, the 3 practice tests (90 min each, results and full review at the end) and the 2-page [R cheat sheet](materials/Stats_R_Cheat_Sheet.pdf).
- **Dark mode**: tap 🌙 in the top bar, or choose Light / Dark / Auto in Profile → Appearance.
- **Profile**: stats, unit progress, test scores, and a progress code to move your progress to another device.

Number questions have a 🧮 **calculator** (keypad plus R functions like `pnorm`, `qnorm`, `pt`, `qt`, `dbinom`, `pbinom`, `dpois` with `lower.tail = FALSE`). Number answers accept `0.25`, `0,25`, `1/4` or `25%`. All numeric answers were computed by code (Python/SciPy), not typed by hand.

## Install on your phone

- **Android (Chrome):** open the link → menu ⋮ → *Install app*.
- **iPhone (Safari):** open the link → Share → *Add to Home Screen*.

## Use offline without installing

Click **Code → Download ZIP**, unzip, and open `index.html` in your browser. (Math formulas need an internet connection the first time.)

## Notes

- Progress is saved in the browser on each device (localStorage), so phone and PC keep separate progress. Use **Profile → Copy progress code** to move it.
- After changing files, bump `CACHE` in `sw.js` (e.g. `statpath-v2`) so installed apps pick up the update.
