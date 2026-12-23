# India-Trade-Treasury-and-Risk-Monitor
An end-to-end Python &amp; macroeconomic analytics framework integrating India’s external trade, USD/INR volatility, FX reserves, and macro indicators (Apr 2021–Nov 2026) to model corporate treasury FX exposure and stress-test unhedged USD payables
India Trade, Treasury, and Risk Monitor

Overview

The India Trade, Treasury, and Risk Monitor is an analytical framework that integrates India’s external trade performance, currency risk, external liquidity, and selected macroeconomic indicators to evaluate corporate foreign exchange (FX) exposure. Designed around a corporate treasury lens, the project moves sequentially from national trade flows and currency/liquidity risk to firm-level exposure measurement and risk-monitoring decisions. Its core premise is to identify and measure financial exposure rather than predict exchange rates, recognizing that national trade balances and sovereign reserves provide macro context rather than a firm’s own cash flows or liquidity.

Key Objectives

Trade Flow Analysis: Track India’s monthly merchandise and services exports, imports, and net trade balances, and measure how much of the goods deficit is offset by the services surplus.Currency & Volatility Monitoring: Monitor USD/INR average and closing spot movements alongside annualised FX volatility.External Liquidity Assessment: Evaluate foreign exchange reserves and simplified merchandise import coverage as country-level buffers.Macroeconomic Context: Examine currency dynamics alongside NEER/REER indices, 3-month annualised forward premiums, Brent crude prices, CPI/WPI inflation, the RBI repo rate, and US 10-year Treasury yields.FX Shock Modelling: Quantify the INR settlement impact of hypothetical exchange rate shocks on an unhedged USD payable.Treasury Dashboard: Consolidate trade, FX, reserve, and volatility signals into a unified monitoring view.

Dataset & Methodology

Coverage: 68 monthly observations from April 2021 to November 2026 across 26 variables (observation_date, financial_year running April–March, trade flows in USD million, FX rates, reserves, and macro indicators).Analytical Pipeline: Built in Python (pandas, numpy, matplotlib) in a reproducible notebook workflow covering schema validation, chronological integrity checks, financial-year aggregations, scenario stress testing, and a 4-panel risk dashboard.Reference Data Sources: Mapped to DGCI&S / Ministry of Commerce (merchandise trade), RBI / DBIE (services trade, FX, reserves, NEER/REER, forward premium, repo rate), MoSPI (CPI), Office of Economic Adviser (WPI), US EIA (Brent crude), and US Treasury (10-year yield).

Key Findings (Apr 2021 – Nov 2026)

Record Goods Deficit & Weakening Services Cushion: The monthly merchandise deficit reached a sample high of -$49.63bn in November 2026, while the +$16.09bn services surplus offset only 32.4% of the gap—producing a record combined net trade deficit of -$33.54bn.Rupee Depreciation & Volatility Resurgence: Monthly average USD/INR rose 25.5% from 74.52 (April 2021) to 93.53 (November 2026), closing at 94.04. Annualised volatility climbed to 4.77% in November 2026—remaining above the sample’s 75th-percentile warning threshold (3.31%) for five consecutive months (Jul–Nov 2026).Sovereign Liquidity Buffer: Foreign exchange reserves reached a sample high of $747.01bn in November 2026, equivalent to 8.15 months of simplified November goods imports.Corporate Payable Sensitivity: Stress-testing a hypothetical unhedged USD 100,000 payable at the November 2026 close (94.04, base cost INR 94.04 lakh) shows each 1% USD/INR move shifts settlement cost by INR 0.94 lakh, while a +5% shock (98.74) adds INR 4.70 lakh (INR 470,200).

Repository Contents

Copy_of_India_Trade_Treasury_Risk_Monitor_Readable.ipynb — End-to-end Python analysis, statistical tables, scenario modelling, and 4-panel treasury dashboard.India_Trade_Treasury_Risk_Monitor_USD_INR_Annual_Change_Filled.csv — 68-month macro, trade, and FX dataset (Apr 2021 – Nov 2026).India_Trade_Treasury_Risk_Monitor_7_Slides.pptx — Executive summary deck covering key trends, FX sensitivity, and recommended treasury actions.

Disclaimer

This repository is an analytical and educational case study. Hypothetical FX shock scenarios are illustrative stress tests rather than exchange rate forecasts, and national indicators do not substitute for firm-specific cash flow, hedge accounting, or policy limits

