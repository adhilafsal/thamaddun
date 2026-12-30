# Islamic History Quiz (`thamaddun`)

A self-contained, static web application featuring **500 multiple-choice questions** on Islamic History with instant client-side grading and a detailed post-submission answer review.

## Features

- **500 Multiple-Choice Questions** with shuffled question and option order per attempt.
- **Auto-Save & Resume** using the browser's `localStorage` (enter the same admission number to continue an unfinished attempt).
- **Mark for Review & Question Navigator** to track answered and flagged questions.
- **Post-Submission Answer Review** showing:
  - Total **Correct**, **Incorrect**, and **Unanswered** counts (clickable to filter).
  - Highlighted options and a summary line for every question indicating your choice and the correct answer.
  - Filter tabs (`All`, `Correct`, `Incorrect`, `Unanswered`), keyword/number search, pagination (50/page) or **Show all**, and **Print review**.
- **CSV Export** and local results tracking via the Teacher dashboard view (stored per browser/device).

> **Note:** This is a purely static site with no backend database. Student attempts and results are saved locally in each visitor's browser via `localStorage`.

## Project Structure

```text
.
├── index.html      # Complete quiz application (HTML, CSS, data, and JS)
├── favicon.svg     # Site icon
├── vercel.json     # Vercel static deployment & security headers config
├── .gitignore      # Git ignore rules
└── README.md       # Project documentation
```

## Run Locally

Open `index.html` directly in a browser, or run a local static server:

```bash
python -m http.server 8080 --bind 127.0.0.1
```

Then visit <http://127.0.0.1:8080/>.

## Deploy to Vercel

1. Push these changes to GitHub (`origin/main`).
2. Go to [vercel.com/new](https://vercel.com/new) and import `adhilafsal/thamaddun`.
3. Leave the settings at static defaults:
   - **Framework Preset:** `Other`
   - **Build Command:** *(leave empty)*
   - **Output Directory:** `.` (or leave default)
4. Click **Deploy**.
