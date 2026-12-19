# 🌐 Imanathul Reyyan | Data Analytics Portfolio

🔗 Live site: **https://imanathulreyyan.github.io**

A single-page portfolio for **Imanathul Reyyan**, a BSc Applied Data Analytics student at the University of Colombo. It presents the data analytics projects I have completed, with the question, the key finding and a link to the full project repository for each one.

## ✨ What the site shows

- 📁 **Projects:** 19 of 19 planned projects are complete (5 Excel, 4 SQL, 5 Power BI, 5 Combined). Each card shows the headline result, the main findings, the tools used and a link to its GitHub repository.
- 📈 **Progress:** a one-square-per-project chart, a progress bar and a breakdown by tool (Excel, SQL, Power BI, Combined).
- 🧭 **Method:** the four steps every project follows: clean, analyse, visualise, recommend.
- 🎓 **Skills, education and contact details.**

## ✅ Completed projects

| # | Project | Headline result | Repository |
|---|---------|-----------------|------------|
| 1 | Global Superstore Sales & Profit Analysis | Discounts above 20% cost about $815K in profit | [excel-superstore-sales-analysis](https://github.com/imanathulreyyan/excel-superstore-sales-analysis) |
| 2 | Telco Customer Churn Analysis | 26.5% of 7,043 customers churned | [excel-telco-churn-analysis](https://github.com/imanathulreyyan/excel-telco-churn-analysis) |
| 3 | Netflix Content Library Analysis | 8,804 titles cleaned and analysed | [excel-netflix-content-analysis](https://github.com/imanathulreyyan/excel-netflix-content-analysis) |
| 4 | HR Employee Attrition Analysis | 30.5% attrition with overtime, versus 10.4% without | [excel-hr-attrition-analysis](https://github.com/imanathulreyyan/excel-hr-attrition-analysis) |
| 5 | Spotify Most Streamed Songs Analysis | 8.6x more streams for songs on the most playlists | [excel-spotify-streams-analysis](https://github.com/imanathulreyyan/excel-spotify-streams-analysis) |
| 6 | Chinook Music Store Revenue Analysis | 35.5% of revenue comes from Rock | [sql-chinook-revenue-analysis](https://github.com/imanathulreyyan/sql-chinook-revenue-analysis) |
| 7 | Sakila DVD Rental Analysis | 51.2% of returned rentals came back late | [sql-sakila-dvd-rental-analysis](https://github.com/imanathulreyyan/sql-sakila-dvd-rental-analysis) |
| 8 | Northwind Trading Analysis | The top 25% of customers earn 67.4% of revenue | [sql-northwind-trading-analysis](https://github.com/imanathulreyyan/sql-northwind-trading-analysis) |
| 9 | Olist E-commerce Delivery Analysis | Late orders are 8.1% of deliveries but 37.6% of 1-star reviews | [sql-olist-ecommerce-delivery-analysis](https://github.com/imanathulreyyan/sql-olist-ecommerce-delivery-analysis) |
| 10 | AdventureWorks Sales Dashboard | Revenue up 211% in Jan-Jun 2022 versus Jan-Jun 2021 | [powerbi-adventureworks-sales-dashboard](https://github.com/imanathulreyyan/powerbi-adventureworks-sales-dashboard) |
| 11 | COVID-19 Global Tracker | 775.7M cases across 231 countries; 2022 holds 54.7% of all cases | [powerbi-covid-19-global-tracker](https://github.com/imanathulreyyan/powerbi-covid-19-global-tracker) |
| 12 | 120 Years of Olympic History | 43.9% of all medals went to just five nations (USA, Russia, Germany, UK, France) | [powerbi-olympics-120-years-analysis](https://github.com/imanathulreyyan/powerbi-olympics-120-years-analysis) |
| 13 | Airbnb New York Market Analysis | Median nightly price of $150 in Manhattan against $65 in the Bronx | [powerbi-airbnb-nyc-market-analysis](https://github.com/imanathulreyyan/powerbi-airbnb-nyc-market-analysis) |
| 14 | Sri Lanka Tourism Analysis | India emerged as Sri Lanka’s largest tourism source market, contributing 20.8% of total arrivals, while December–March accounted for 46.2% of annual tourist arrivals. | [powerbi-srilanka-tourism-analysis](https://github.com/imanathulreyyan/powerbi-airbnb-nyc-market-analysis)
| 15 | Online Retail Customer Segmentation (RFM) | 25.8% of customers (Champions) bring 67.7% of revenue | [excel-sql-powerbi-online-retail-rfm](https://github.com/imanathulreyyan/excel-sql-powerbi-online-retail-rfm) |
| 16 | Bank Marketing Campaign Analysis | Retired customers aged 65+ say yes 47.2% of the time, against 11.27% overall | [excel-sql-powerbi-bank-marketing-campaign-analysis](https://github.com/imanathulreyyan/excel-sql-powerbi-bank-marketing-campaign-analysis) |
| 17 | Walmart Weekly Sales Analysis | Thanksgiving sales are 41.3% above a normal week, and the unflagged week before Christmas is 68.5% above | [excel-sql-powerbi-bank-walmart-weekly-sales-analysis](https://github.com/imanathulreyyan/excel-sql-powerbi-bank-walmart-weekly-sales-analysis) |
| 18 | Zomato Bangalore Restaurants Analysis | Restaurants with table booking rate 0.54 stars higher (4.11 against 3.58) | [excel-sql-powerbi-zomato-restaurant-ratings-analysis](https://github.com/imanathulreyyan/excel-sql-powerbi-zomato-restaurant-ratings-analysis) |
| 19 | World Happiness Report Analysis | Income recorded the strongest correlation with happiness at 0.78, followed by social support at 0.72. | [excel-sql-powerbi-world-happiness-report-analysis](https://github.com/imanathulreyyan/excel-sql-powerbi-world-happiness-report-analysis)) |

📋 Every project includes a data check or cleaning log and a README with findings and limitations. Excel projects add an interactive dashboard; SQL projects add a commented `queries.sql` file; Power BI projects add the `.pbix` file and dashboard pages; the Combined projects use all three.

## 🛠️ Tech

HTML, CSS and vanilla JavaScript in a single `index.html` file. No frameworks, no build step and no dependencies. Fonts (Sora and Plus Jakarta Sans) load from Google Fonts.

🎨 Features: dark and light theme, responsive layout, project filters, animated counters and a typing headline, keyboard-accessible controls, reduced-motion support, and SEO and Open Graph tags.

## 🗂️ Repository structure

```
index.html   the whole site (HTML, CSS and JavaScript)
README.md    this file
```

## ✏️ Update a project

Open `index.html`, find the `window.PROJECTS` list and edit the entry. To mark a project as finished, change `status` to `"completed"` and fill in these fields:

```js
{
  no: 5, status: "completed", category: "Excel",
  title: "Project title",
  metric: { value: "00%", label: "what the number means" },
  summary: "One sentence on the question and the data.",
  findings: ["Finding one", "Finding two", "Finding three"],
  tools: ["Excel", "PivotTables"],
  repo: "https://github.com/imanathulreyyan/repository-name"
}
```

Commit the change and GitHub Pages updates the site within a minute or two.

## ▶️ Run locally

Open `index.html` in any browser. Nothing else is needed.

## 🚀 Deploy

The repository is named `imanathulreyyan.github.io`, so GitHub Pages serves it at the address above. In **Settings > Pages**, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.

## 📬 Contact

- 📧 Email: imanareyyan@gmail.com
- 💼 LinkedIn: https://www.linkedin.com/in/imanathul-reyyan
- 🐙 GitHub: https://github.com/imanathulreyyan
