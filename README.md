# Updraft

A daily number trivia game. Cast a net, catch the number.

Files:
- `index.html`: the whole game.
- `questions.json`: the questions, five per date.
- `README.md`: this file.

## Put it on GitHub Pages (first time)

You need a free GitHub account. Sign up at https://github.com if you don't have one.

1. Sign in to GitHub. Click the **+** at the top right, then **New repository**.
2. Name it `updraft`. Leave everything else as it is. Choose **Public**.
   - GitHub Pages on a free account only publishes public repositories. Anyone can see the files, including the answers in `questions.json`.
3. Click **Create repository**.
4. On the next page, click the link **uploading an existing file**.
5. Drag `index.html`, `questions.json` and `README.md` onto the page. Wait until all three are listed.
6. Scroll down and click **Commit changes**.
7. Click **Settings** (top of the repository page), then **Pages** in the left menu.
8. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Set **Branch** to `main` and the folder to `/ (root)`. Click **Save**.
9. Wait one or two minutes, then refresh the Pages settings page. A box at the top shows your link, like `https://YOUR-NAME.github.io/updraft/`.
10. Open the link on your computer and your phone to check it works.

## Change the questions later

1. Open the repository on GitHub and click `questions.json`.
2. Click the pencil icon (Edit this file).
3. Make your changes, then click **Commit changes**.
4. The live site updates in a minute or two. If you don't see the change, refresh the page.

If the game says it can't load the questions after an edit, the file probably has a typo, such as a missing comma or quote. Paste the file into https://jsonlint.com to find the line.

## Test on your own computer before uploading

Double-clicking `index.html` won't work, because browsers block a page opened from your disk from reading `questions.json`. Instead:

1. Open Terminal (Mac) and go to the folder: `cd path/to/updraft`
2. Run: `python3 -m http.server 8000`
3. Open http://localhost:8000 in Chrome or Safari.
4. Press Ctrl+C in Terminal to stop.

To play another day's questions without saving anything, add `?date=YYYY-MM-DD` to the address, for example `http://localhost:8000/?date=2026-12-14`.

To reset your own progress while testing, open the browser's developer tools and clear site data, or use a private window.

## Writing questions

Each date needs five questions; they play in the order listed. Every day must have questions, otherwise players see a "No catch today" screen.

- `scoring: "log"` for counts, sizes and distances (the answer must be above 0).
  Points if caught = 100 × (1 − log10(high ÷ low) ÷ 2), minimum 10. A net wider than 100× scores 0.
- `scoring: "linear"` for years, temperatures and percentages. Needs `typical_spread`.
  Points if caught = 100 × (1 − (high − low) ÷ typical_spread ÷ 2), minimum 10. A net wider than 2 × typical_spread scores 0.
  So a net one typical spread wide earns 50 points.
- `slider_min` and `slider_max` set the slider's reach. Don't centre the range on the answer, or the slider gives it away.
- Set `status` to `VERIFIED` only after you have checked the answer against the source.

## How the game works now

- A short rules screen shows before the first question each day.
- Each question has a 30-second timer (`TIME_LIMIT` near the top of the script). When time runs out, the net drops wherever it is. Reloading the page doesn't reset the clock.
- The player drags the net across the sky and pulls its two handles to make it tighter or wider. The Move and Size buttons do the same, and "Type exact numbers" lets them enter the edges directly. Scoring is unchanged.
- Each catch gets a named level: Sky Legend (90+), Thunder Catch (75+), Swift Catch (55+), Steady Catch (35+), Feather Catch (10+), or No Catch. The end screen shows a rating for the whole day and the total points, with no explanation of the scoring.
- All creature art is drawn in the page (SVG and canvas), not system emoji. The copied share text still uses emoji, because shared text can't carry pictures.
- Players grow through eight animals by time spent on question screens: Duck (start), Pigeon (15 min), Parrot (1 h), Flamingo (3 h), Peacock (6 h), Bat (12 h), Owl (24 h), Eagle (50 h). Change them in the `LEVELS` list.

Progress, streak and character level live in the browser only. Safari can clear them after about a week without a visit, and a different browser or device starts fresh.
