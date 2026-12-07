# Internal Stakeholder Satisfaction Survey Dashboard

A static web dashboard for the Q4 2024 Internal Stakeholder Satisfaction Survey, hosted on GitHub Pages.
It needs no server, no build step and no external libraries.

## What's inside

```
survey-dashboard/
├── index.html                  # the dashboard (HTML + CSS + JavaScript)
├── data/
│   └── survey-data.js          # survey data (names removed)
└── scripts/
    └── convert_workbook.py     # rebuilds data/survey-data.js from a new workbook
```

The dashboard shows:
- Summary figures: responses, average score, share of answers that agree, response rate
- A chart for each statement (disagree / neutral / agree), which you can filter by department
- The average score for each department, and response rates
- A department × statement grid
- Safety resources and ease-of-use ratings for each system
- Staff suggestions, grouped by theme

## Publish on GitHub Pages

1. Create a new repository on GitHub, for example `survey-dashboard`.
2. Upload every file and folder in this one, keeping the same structure (**Add file → Upload files**, then drag the whole folder's contents in).
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and click **Save**.
4. After about a minute the dashboard is live at `https://YOUR-USERNAME.github.io/survey-dashboard/`.

You can also open `index.html` straight from your computer to preview it.

## Update for a new survey round

```bash
pip install pandas openpyxl
python scripts/convert_workbook.py "INTERNAL STAKEHOLDER SATISFACTION SURVEY - Q1 2025.xlsx" --title "Internal Stakeholder Satisfaction Survey · Q1 2025"
```

Then commit the new `data/survey-data.js`.

- The script expects the same sheet names as the Q4 2024 workbook: `Form Responses Original`, `RESPONSE RATE` and `Analysis (Matrix)`.
- **Names are never written to the data file.**
- Suggestions keep their theme and English translation when the text matches one already in the data file. New suggestions are marked `"Uncategorised"`. Open `data/survey-data.js` and set `"theme"`, plus `"english"` for Malay replies, by hand.
- Replies like "No comment", "Nil" or "Tiada" are left out automatically. If any other non-suggestions slip through, delete them from the file.

## Privacy ⚠️

**A GitHub Pages site on a free account is public.** Anyone who has the link can see it, and anyone can read `data/survey-data.js`, including the written suggestions and each response's department.
Small departments (1–2 people) can make answers identifiable. For internal-only access, either:
- use a **private repository with GitHub Pages access control**, which requires GitHub Enterprise Cloud, or
- host the files on your organisation's intranet instead. They work on any web server.

## Notes on the data

- **Scores** are 1–5. Agree means 4–5, Neutral 3, Disagree 1–2.
- **Score % column:** the workbook's Score % divides totals by 90, but the maximum is 50. This dashboard uses the average out of 5 instead.
- **Response rate** figures come from the workbook's Response Rate sheet as recorded. Some of its counts differ from the response sheet.
