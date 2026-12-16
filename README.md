# 📈 Tesla & GameStop Stock and Revenue Analysis

## 📌 Project Overview
In this data science project, I extracted, cleaned, and visualized historical stock market data and quarterly revenue for **Tesla (TSLA)** and **GameStop (GME)**. Using Python's financial APIs and web-scraping libraries, I built comparative time-series visualizations to examine how historical share prices correlate with company revenue growth.

- **Tools & Libraries:** Python, `yfinance`, `BeautifulSoup`, `requests`, `pandas`, `Matplotlib`
- **Deliverable:** Interactive Jupyter Notebook with embedded data tables and dual-axis time-series plots

---

## 🛠️ Methodology & Workflow

1. **Stock Data Extraction (`yfinance`):**
   - Connected to the Yahoo Finance API via `yf.Ticker()` to pull maximum historical daily trading data (`Open`, `High`, `Low`, `Close`, `Volume`, `Dividends`, `Stock Splits`) for **TSLA** (from June 2010) and **GME** (from February 2002).
2. **Web Scraping & Data Cleaning (`requests` + `BeautifulSoup`):**
   - Scraped historical quarterly revenue HTML tables for both companies.
   - Parsed table rows into `pandas` DataFrames and cleaned currency strings using regex (`str.replace(',|\$', "", regex=True)`) while filtering out null or empty records.
3. **Data Visualization (`Matplotlib`):**
   - Built a reusable `make_graph()` plotting function generating stacked dual-panel time-series charts comparing **Historical Share Price ($US)** against **Historical Quarterly Revenue ($US Millions)** through mid-2021.

---

## 🔍 Key Takeaways
- **Tesla (TSLA):** Quarterly revenue grew steadily from **$27M (Q2 2009)** to over **$10B+ by 2021**, closely preceding a dramatic surge in share price between 2020 and 2021.
- **GameStop (GME):** Showed strong seasonal Q4 holiday revenue spikes between 2008 and 2016 followed by gradual revenue contraction, contrasted against the extreme retail-driven share price spike in early 2021.

---

## 📂 Repository Files
- `Extracting_and_Visualizing_Stock_Data.ipynb` — Complete Jupyter Notebook containing all extraction scripts, cleaned dataframes, and Matplotlib visualizations *(click to view rendered code and charts directly on GitHub)*
