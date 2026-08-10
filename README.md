# 📊 Google Analytics Dashboard

An Excel-based analytics dashboard that turns raw Google Analytics session data (Feb–May) into an interactive, visual summary of site traffic — top countries, top referral sources, bounce rates, and monthly trends.

![Uploading Dashboard.png…]()


---

## 📁 Workbook Structure

| Sheet | Purpose |
|---|---|
| **Raw Data** | Source dataset — 10,000 individual visit records exported from Google Analytics |
| **Headline Pivots** | Month-wise PivotTable summarizing visits, visitors, bounces, and bounce rate |
| **Country Pivot** | Top 10 countries by visitor volume, with monthly sparkline trend data |
| **Source Pivot** | Top 10 traffic sources (referrers) by visitor volume, with monthly sparkline trend data |
| **Dashboard** | Final visual report combining KPIs, ranked bar charts, and trend sparklines |

---

## 🗂️ Data Dictionary (Raw Data)

Each row represents an aggregated visit record with the following fields:

- **visitor type** — `New Visitor` / `Returning Visitor`
- **visit count** — number of visits in that record
- **source** — referral source (e.g. `(direct)`, `google`, `bing`, specific domains)
- **country** — visitor's country (`(not set)` where unavailable)
- **date** — date of the visit
- **visitors** — number of unique visitors
- **new visits** — count of new visitor sessions
- **percent new visits** — % of sessions that were new visitors
- **bounces** — number of single-page (bounced) sessions
- **entrance bounce rate** — bounce rate for entrance pages
- **time on site / avg time on site** — session duration metrics (seconds)

---

## 📈 Key Metrics (Feb–May)

| Metric | Value |
|---|---|
| Total Visits | 3,617 |
| Total Visitors | 7,005 |
| Total Bounces | 3,933 |
| Overall Bounce Rate | **56.1%** |

**Monthly breakdown (visitors / bounce rate):**

| Month | Visitors | Bounce Rate |
|---|---|---|
| Feb | 1,602 | 58.0% |
| Mar | 2,084 | 54.9% |
| Apr | 1,616 | 56.1% |
| May | 1,703 | 56.0% |

---

## 🌍 Top Insights

**Top 5 countries by visitors:** United States (1,900), India (740), United Kingdom (434), Australia (395), Netherlands (313)

**Top 5 traffic sources:** `(direct)` (5,015 — 71.6% of all traffic), `google` (414), `blog.kissmetrics.com` (273), `gatipoftheday.com` (239), `disqus.com` (204)

---

## 🎨 Dashboard Features

- **Headline KPI cards** — Total Visits, Unique Visitors, Total Bounces, Bounce Rate
- **Ranked bar charts** — Top 10 Countries and Top 10 Traffic Sources with in-cell data bars showing % share
- **Sparkline trends** — month-over-month mini-trend line for each top country/source
- All values are driven by **PivotTables** connected to the Raw Data sheet, so the dashboard updates automatically when source data is refreshed

---

## 🛠️ Tech Used

- Microsoft Excel (`.xlsx`)
- PivotTables & PivotCharts
- Excel Sparklines (in-cell trend charts)
- Conditional formatting (data bars for % share)

---

## 🚀 Getting Started

1. Open `Google_Analytics_Dashboard.xlsx` in Microsoft Excel.
2. View the **Dashboard** sheet for the full visual summary.
3. To update with new data, add records to **Raw Data**, then refresh all PivotTables (`Data → Refresh All`).
4. Explore **Headline Pivots**, **Country Pivot**, and **Source Pivot** sheets to see the underlying calculations behind each dashboard element.

---

## ⚠️ Notes

- `Raw Data` should be treated as read-only source data.
- Dashboard figures reflect the **Feb–May** reporting period only.
- Sparklines and slicers are native Excel features — some third-party viewers may not render them; open in Excel for full fidelity.

---

## 📱 LinkedIn-Ready Summary

> 📊 Just built a Google Analytics dashboard in Excel analyzing 4 months of site traffic!
>
> Key takeaways: 7,005 total visitors, 56.1% average bounce rate, and direct traffic dominating at 71.6% of all sessions. The US, India, and UK led as top visitor countries, while Google search drove the largest share of non-direct traffic.
>
> Built with PivotTables, sparklines, and dynamic data bars for a fully interactive, auto-updating report. #GoogleAnalytics #DataAnalytics #Excel #Dashboard
