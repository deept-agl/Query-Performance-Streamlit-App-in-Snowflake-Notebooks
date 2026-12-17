# Snowflake Query Performance Dashboard: Streamlit inside a Snowflake Notebook

**Find your slowest Snowflake queries in a few clicks. An interactive Streamlit app that runs inside a Snowflake Notebook, reads `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY`, and shows the top N longest-running queries with a histogram, a box plot and summary stats.** Based on the Snowflake Quickstart *Automated Query Performance Insights with Streamlit*.

![Interactive controls](interactive%20output%20controls.png)

---

## What this project does

- Pick a **timeframe** (day, week or month), **how many** top queries to show, and filter by **SQL command** (SELECT, SHOW, DESCRIBE...).
- The notebook queries `ACCOUNT_USAGE.QUERY_HISTORY` with Snowpark and ranks queries by execution time and partitions scanned.
- It shows a histogram of execution times, a box plot of the spread, the raw rows and summary statistics, built with Altair, pandas and NumPy.

![Performance plots](Performance%20plots.png)

## Architecture

```mermaid
flowchart LR
    QH[("SNOWFLAKE.ACCOUNT_USAGE<br/>QUERY_HISTORY")] -->|Snowpark session.sql| DF["pandas DataFrame"]
    W["Streamlit widgets<br/>timeframe · top N · command"] --> DF
    DF --> H["Histogram (Altair)"]
    DF --> B["Box plot (Altair)"]
    DF --> T["Raw data + stats"]
    subgraph NB["Snowflake Notebook"]
        W; DF; H; B; T
    end
```

## Prerequisites

- A Snowflake account and a role that can read `SNOWFLAKE.ACCOUNT_USAGE` (for example `ACCOUNTADMIN`, or a role granted `IMPORTED PRIVILEGES` on the `SNOWFLAKE` database).
- Snowflake Notebooks with the `streamlit`, `pandas`, `numpy` and `altair` packages (all available in the notebook's package picker).
- Some query history. On a new account, run a few queries first. `ACCOUNT_USAGE` can lag by up to about 45 minutes.

## Setup and run

```bash
git clone https://github.com/deept-agl/Query-Performance-Streamlit-App-in-Snowflake-Notebooks.git
```

1. In Snowsight, go to **Projects > Notebooks > Import .ipynb file** and pick `STREAMLIT_APP.ipynb`.
2. Choose a database, schema and warehouse for the notebook (any you own; the notebook only reads `ACCOUNT_USAGE`).
3. Add `streamlit`, `altair`, `pandas` and `numpy` from **Packages** if they aren't there yet.
4. **Run all.** The first SQL cell shows the raw query list, and the Streamlit cells render the controls and charts in the notebook.

No secrets or config: it uses the notebook's active session.

## Expected output

A "Top n longest-running queries" section with three controls, then the histogram, the box plot and a table of the slowest queries with their text, execution time and partitions scanned.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Object 'SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY' does not exist or not authorized` | Use `ACCOUNTADMIN` or grant `IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE` to your role. |
| Charts are empty | No queries in the chosen timeframe yet, or `ACCOUNT_USAGE` hasn't caught up. Pick "month" or wait a bit. |
| `ModuleNotFoundError: altair` | Add the package in the notebook's Packages menu. |

## Cleanup

Delete the notebook in Snowsight. Nothing else is created.

## Credits

Built by following the Snowflake Quickstart [Automated Query Performance Insights with Streamlit](https://quickstarts.snowflake.com/guide/automated-query-performance-insights-with-streamlit/).
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
