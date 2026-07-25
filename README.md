# andre-portfolio-content

**Content only** for the live portfolio site. This repo does not run a website by itself.

The app that reads this content and serves the site is:
[andre-portfolio-cms](https://github.com/Andre-Weissmann/andre-portfolio-cms)

**Live site:** [andre-weissmann-my-data-portfolio.pplx.app](https://andre-weissmann-my-data-portfolio.pplx.app)

## What's in this repo

| Path | Purpose |
|---|---|
| `projects.json` | Project cards shown on the site (titles, summaries, tools, findings, links) |
| `about.json` | Bio, skills, and about-section copy |
| `Bike_Sales_Dashboard.xlsx` | Excel source for the Bike Sales project |
| `DataProfessionals_Survey.pbix` | Power BI source for the Data Professional Survey project |

## Projects currently listed in `projects.json`

1. Nashville Housing Data Cleaning (SQL) -- scripts also in [sql-data-projects](https://github.com/Andre-Weissmann/sql-data-projects)
2. BMI and Waist-to-Hip Ratio Calculator (Python) -- script also in [python-data-projects](https://github.com/Andre-Weissmann/python-data-projects)
3. Data Professional Survey Dashboard (Power BI)
4. Airbnb Seattle 2016 Analysis (Tableau)
5. Bike Sales Dashboard (Excel)

## How the two portfolio repos fit together

```
andre-portfolio-content   -->  data, JSON, .xlsx, .pbix
andre-portfolio-cms       -->  Express + public site + admin CMS that serves it
```

If you want to change copy or project metadata, edit this repo.
If you want to change layout, API, or admin behavior, edit `andre-portfolio-cms`.

## Author

**Andre Weissmann** · Chicago · Data analyst
