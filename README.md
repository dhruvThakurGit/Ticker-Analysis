# 📈 Ticker Analysis — Power BI Dashboard

Interactive Power BI dashboard tracking daily closing prices for **Apple, Microsoft, and Google** across key macro and company-specific events over the last 5 years.
<img width="1303" height="649" alt="image" src="https://github.com/user-attachments/assets/33030f28-77d6-4001-8541-bb9fa7665c41" />


---

## Data Source

Pulled live via a **Python (`yfinance`) script embedded in Power Query** — no flat files, no manual exports. Refreshes automatically on open if Python is configured in Power BI Desktop.

## Report Layout

| Visual | Purpose |
|---|---|
| Company Slicer | Single-select toggle across the 3 tickers |
| Date Range Slicer | "Between" filter; default Dec 2021 – Sep 2023 |
| Avg Price Card | Average closing price for selected period |
| MAX Price Card (green) | Peak closing price in selection |
| MIN Price Card (red) | Trough closing price in selection |
| Line Chart | Daily close over time with Year → Quarter → Month → Day drill-down |

---

## Key Events Annotated

| Event | Period |
|---|---|
| Russia–Ukraine war | Feb 2022 |
| Fed rate hikes — NASDAQ −33% | 2022 |
| MSFT $10B OpenAI investment + AI Boom | Jan–Dec 2023 |
| iPhone Launch | Every September |
| Apple Intelligence announced | Jun 2024 |
| Trump election win | Nov 2025 |

---

## Data Model

**Table:** `Last5Years`  
**Key columns:** `Company`, `Trade_Date`, `Close`  
**Measures:** Avg Closing Price · MAX Price · MIN Price · Dynamic Chart Title
