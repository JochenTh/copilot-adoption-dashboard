# Copilot Adoption Dashboard

An interactive portfolio demo showing how to track Microsoft 365 Copilot adoption across Sourcing, Finance, and Digital Operations. The data is synthetic and covers 80 eligible users over ten weeks in 2026.

## Run locally

Download the repository and open `index.html` in your browser. The demo has no dependencies or build step. Select a team and a week to explore the KPIs. Open **View weekly data** for the underlying weekly totals or download the [sample CSV](sample-activity.csv).

## KPI definitions

| KPI | Calculation |
| --- | --- |
| Active users | Distinct eligible users with at least one recorded interaction in the selected week. |
| Weekly adoption | Active users divided by eligible users in the selected week. |
| Returning users | Share of the previous week's active users who are also active in the selected week. The first week has no previous-week result. |
| Interactions per active user | Sum of recorded interactions from eligible users divided by active users in the selected week. |

## Data and measurement

The CSV has one row per user and week. It contains the week start date, a synthetic user ID, one team, eligibility, and the number of recorded interactions. The demo uses a fixed cohort. The same CSV is embedded in the HTML so the demo runs from a local file. If you update the dataset, update both copies together.

A pilot could pair these adoption metrics with timed samples of specific tasks and a review of output quality to measure business impact.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**. Select **Deploy from a branch**, then **main** and **/(root)**. Save and open the site URL once GitHub publishes it.
