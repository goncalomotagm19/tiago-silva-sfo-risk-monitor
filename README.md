# Tiago Silva Single Family Office — Daily Risk & Red Line Surveillance

Automated daily portfolio surveillance engine (**Deliverable 4 / Appendix C**) monitoring the **€10,000,000** defensive Core-Satellite mandate executed on Interactive Brokers Paper Trading (`DUR392190`, scaled **1 : 10** = €1,000,000).

> **Disclaimer:** Personal & educational proof-of-work project in Private Wealth Management. The client, capital, and figures are fictional and illustrative; nothing herein constitutes financial, legal, or tax advice.

---

## Live Portfolio Telemetry (`2026-12-22` · `LIVE_API_YFINANCE`)

| Metric | Demo Account (`1:10`) | Mandate Equivalent (`€10M`) | IPS Benchmark / Rule |
| :--- | :---: | :---: | :--- |
| **Net Asset Value (NAV)** | **€1,019,294.01** | **€10,192,940.14** | Initial: €1,000,000 / €10,000,000 (`+1.93%`) |
| **High-Water Mark (HWM)** | €1,031,190.11 | €10,311,901.10 | Cash-flow adjusted peak |
| **Peak-to-Trough Drawdown** | **`-1.15%`** | **`-1.15%`** | **Red Line Cap: −15.0%** (Headroom: `+13.85 pp`) |
| **Cash Balances (Zero Margin)** | `EUR +€50,081.47` · `USD +$22,355.03` | `EUR +€500,815` · `USD +$223,550` | Status: **`PASS`** (Zero Leverage / Shorting) |
| **FX Exposure (`EUR/USD = 1.0692`)** | `EUR/Gold 53.0%` · `USD 47.0%` | `EUR/Gold 53.0%` · `USD 47.0%` | Target: `54.3% EUR/Gold` / `45.7% USD` |
| **EUR Liquidity Buffer (`IEGE`)** | €49,940.86 (`4.90%`) | €499,409 (`20.0 mos`) | Min: €500k (Alert ≤ €450k) · Next Sweep: `2027-01-01` |
| **UCITS 5/10/40 & Sector Cap** | Max Issuer `O` (`2.20%`) | Max Sector `Energy Integrated` (`3.51%`) | Caps: `10%` Single Issuer · `15%` Equity Sector |
| **Overall Governance Verdict** | **`PASS_WITH_NOTES`** | **`PASS_WITH_NOTES`** | Updated `2026-12-22T02:48:29Z` |

![Red Line Daily Dashboard](output/red_line_dashboard.png)

---

## How the Automation Works

* **Schedule:** Runs automatically via GitHub Actions (`.github/workflows/daily_monitor.yml`) every weekday at **21:30 UTC** (after NYSE/NASDAQ close) and can be triggered manually anytime under the **Actions** tab.
* **Independent Price Feeds:** Pulls closing prices across NYSE, NASDAQ, Euronext, Xetra, BME, LSE, SIX, and Borsa Italiana plus `EURUSD=X` via `yfinance`, with currency sanity checks and stale-price fallbacks.
* **Custodian Reconciliation (`src/ibkr_parser.py`):** Whenever a new IBKR Activity Statement CSV is exported, run:
  ```bash
  python src/sfo_risk_monitor.py --ibkr-csv data/DUR392190_YYYYMMDD.csv
  ```
  The parser automatically isolates `Segmento = DUR392190` (ignoring any bundled demo advisor sub-accounts), updates quantities & cash, and recalculates all IPS controls.

## Repository Structure

```text
├── .github/workflows/daily_monitor.yml   # Automated weekday surveillance (21:30 UTC)
├── config/portfolio_manifest.json        # 23 verified positions, ISINs, yields & IPS v3 rules
├── data/DUR392190_20261125_clean.csv     # Official Day 0 IBKR statement (isolated DUR392190)
├── src/ibkr_parser.py                    # Multi-account IBKR CSV cleaner & manifest sync
├── src/sfo_risk_monitor.py               # Core Red Line, UCITS, Margin & Cash Sweep engine
├── output/audit_log.csv                  # Daily historical track record (Excel-ready)
├── output/alerts_log.csv                 # Timestamped compliance alerts for Quarterly Report
├── output/latest_report.json             # Structured JSON snapshot (ready for Fact Sheet / LLM)
└── output/red_line_dashboard.png         # 4-panel institutional risk dashboard
```
