# Daily Steps Dashboard

An interactive dashboard of daily step counts. It reads a Google Sheet **live**: each
time the page opens (and every 10 minutes while it stays open), it fetches the
latest rows. Add a new day to the sheet and the dashboard picks it up. There's no
build step and nothing to redeploy.

It's a single `index.html` file that GitHub Pages can host as it is.

## What it shows

- **Summary cards for each person:** average per day, total, the last 7 days against the previous 7,
  best and lowest day (with dates), % of days at or above the goal, current and longest goal
  streaks, and approximate distance
- **Steps per day** with an adjustable **N-day rolling average** (default 5) and a dashed goal line
- **Weekly averages** (weeks start on Monday) and **monthly averages**
- **Head to head:** days each person won, and the average gap between them (shown when two people are selected)
- **Cumulative steps**, **average by day of week**, and the **distribution** of daily totals
- **Monthly records** (best and lowest day of each month) and a full **data table**, with a CSV download

Controls: date range presets (7d / 30d / 90d / 6m / 1y / All) or custom dates, the
rolling-average window, the daily goal, a show/hide toggle for each person, and Refresh.
Every chart and card follows the selected range.

## 1. Let the page read the sheet

The dashboard runs in visitors' browsers, so the sheet has to be readable without a sign-in.
In Google Sheets:

**Share → General access → "Anyone with the link" → Viewer → Done**

The sheet stays exactly as it is. You (and anyone with edit access) keep adding rows as usual.

> **Privacy:** after this, anyone who has the link can see the sheet. The link is in
> `index.html`, so a public GitHub repo makes it findable. Keep only the step data in that sheet.
> If link sharing is blocked, use **File → Share → Publish to web → (choose the tab) → CSV**
> and paste the resulting link into `CSV_URL` in `index.html`. Published sheets update
> automatically, but Google can take up to about 5 minutes to republish.

## 2. Sheet layout

The page detects the layout automatically. Either of these works:

**Wide** (one column per person):

| Date       | James  | Sam    |
|------------|--------|--------|
| 01/12/2026 | 10,234 | 8,950  |
| 02/12/2026 | 7,812  | 12,004 |

**Long** (one row per person per day):

| Date       | Person | Steps |
|------------|--------|-------|
| 2026-12-01 | James  | 10234 |
| 2026-12-01 | Sam    | 8950  |

- Dates can be `dd/mm/yyyy`, `yyyy-mm-dd`, `1 Dec 2026`, etc. When a date like `03/04/2026`
  could be read either way, it's treated as UK format (change `DATE_ORDER` to switch).
- A title row above the headers is fine. Columns called Total, Average, Notes, Week or Month are ignored.
- A blank cell counts as "not logged" (shown as a gap), **not** as zero.

## 3. Put it on GitHub Pages

1. Create a new repository on GitHub, for example `steps-dashboard`.
2. Upload `index.html` and this `README.md` (**Add file → Upload files**, then commit).
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then
   pick branch `main` and folder `/ (root)`. Click **Save**.
4. After a minute or so the dashboard will be at `https://<your-username>.github.io/steps-dashboard/`.

## Configuration

Edit the `CONFIG` block near the top of the `<script>` in `index.html`:

| Setting | Meaning |
|---|---|
| `SHEET_ID`, `GID` | Which sheet and tab to read (both appear in the sheet's URL) |
| `CSV_URL` | Optional "Publish to web" CSV link. If set, it's used instead of the two settings above |
| `TITLE` | Page heading |
| `DATE_ORDER` | `"DMY"` or `"MDY"`, used for dates that could be read either way |
| `PEOPLE` | Optional list of column names to include |
| `DEFAULT_RANGE`, `DEFAULT_ROLLING`, `DEFAULT_GOAL` | Starting values for the controls |
| `AUTO_REFRESH_MINUTES` | How often an open page re-reads the sheet |

## Testing locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/            (reads the Google Sheet)
# open http://localhost:8000/?demo       (made-up demo data)
# open http://localhost:8000/?csv=my.csv (a local CSV file in the same folder)
```

## How the numbers are calculated

- **Rolling N-day average:** the mean of the days logged in the N calendar days ending on that
  date. Missing days are skipped rather than counted as zero.
- **Weekly and monthly averages:** the mean per logged day. The tooltip shows how many days went into each average.
- **Current goal streak:** consecutive days at or above the goal, counted back from that person's latest entry.
- **Distance:** a rough estimate that assumes 0.76 m per step.
