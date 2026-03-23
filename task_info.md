Task

Goal: Assess your ability to work with data, debug issues, and formulate and validate trading hypotheses.


What’s provided
File: futures-pnls.csv.zip
Data: Cumulative returns of futures across multiple assets
Contract rolls: Accounted for (rolled each month into the most liquid contract)
Return basis: Calculated assuming margin collateral of $100,000 per asset
Tickers and asset groups: See the appendix


What you need to do
Check the data for errors (no external sources required).
Perform EDA (exploratory data analysis).
Conceive, develop, test, and describe a strategy, including:
How it works (what to buy/sell, when, and in what size);
Why it should work (economic rationale, statistics, or any other sound basis);
How to extend it (a prioritized roadmap).


Deliverables
A Jupyter notebook: code + charts, a written and implemented idea; a backtest and/or cross-validation (profitability is not the sole objective).
A brief discussion: the idea’s lifecycle, potential extensions, etc.—everything you’d bring to an investment committee.


If you need more data
Either obtain it yourself (from open sources),
Or write to us: describe your idea and what you need—we’ll try to help.

Good luck!

Appendix
List of assets

FUTURES = {
  "CLA": "Light Sweet Crude Oil (CLA)",
  "BTC": "CME Bitcoin (BTC)",
  "QPA": "Gasoil (Combined) (QPA)",
  "EB": "Euro/British Pound (EB)",
  "SAA": "S. African Rand (All Sessions) (SAA)",
  "PV": "Milling Wheat (PV)",
  "ZIN": "S&P CNX Nifty Index – SGX (ZIN)",
  "ZG": "MSCI Singapore Stock Index (ZG)",
  "BPA": "British Pound (All Sessions) (BPA)",
  "MXA": "Mexican Peso (All Sessions) (MXA)",
  "CNA": "Corn (Combined) (CNA)",
  "SFA": "Swiss Franc (All Sessions) (SFA)",
  "WHA": "Wheat (Combined) (WHA)",
  "PLA": "Platinum (Nymex) Combined (PLA)",
  "KCA": "Coffee (Combined) (KCA)",
  "EUA": "Euro FX (All Sessions) (EUA)",
  "DAA": "Australian Dollar (All Sessions) (DAA)",
  "CAA": "Canadian Dollar (All Sessions) (CAA)",
  "LHA": "Lean Hogs (All Sessions) (LHA)",
  "CTA": "Cotton (Combined) (CTA)",
  "SBA": "Sugar #11 (Combined) (SBA)",
  "CCA": "Cocoa (Combined) (CCA)",
  "NKD": "Nikkei 225 (Globex) (NKD)",
  "USAA": "30 Year Bond (Combined) (USAA)",
  "GCA": "Gold (Combined) (GCA)",
  "NGA": "Natural Gas (Combined) (NGA)",
  "VX": "CBOE Volatility Index VIX (VX)",
  "PAA": "Palladium (Combined) (PAA)",
  "BOA": "Bean Oil (Combined) (BOA)",
  "EP": "E Mini S&P (EP)",
  "CPA": "Copper(Combined) (CPA)",
  "GLA": "Live Cattle (All Sessions) (GLA)",
}

CATEGORIES = {
  "QPA": ("Commodities", "Energy"),
  "CLA": ("Commodities", "Energy"),
  "CNA": ("Commodities", "Grains"),
  "WHA": ("Commodities", "Grains"),
  "PLA": ("Commodities", "Precious Metals"),
  "KCA": ("Commodities", "Softs"),
  "GCA": ("Commodities", "Precious Metals"),
  "NGA": ("Commodities", "Energy"),
  "LHA": ("Commodities", "Livestock"),
  "CTA": ("Commodities", "Softs"),
  "SBA": ("Commodities", "Softs"),
  "CCA": ("Commodities", "Softs"),
  "PAA": ("Commodities", "Precious Metals"),
  "BOA": ("Commodities", "Oilseeds"),
  "PV": ("Commodities", "Grains"),
  "CPA": ("Commodities", "Industrial Metals"),
  "GLA": ("Commodities", "Livestock"),
  "EB": ("Currencies", "Crosses"),
  "SFA": ("Currencies", "Major"),
  "BPA": ("Currencies", "Major"),
  "MXA": ("Currencies", "Emerging"),
  "SAA": ("Currencies", "Emerging"),
  "EUA": ("Currencies", "Major"),
  "DAA": ("Currencies", "Major"),
  "CAA": ("Currencies", "Major"),
  "BTC": ("Cryptocurrencies", "Major"),
  "ZIN": ("Equity Indices", "Emerging"),
  "NKD": ("Equity Indices", "Asia"),
  "EP": ("Equity Indices", "US"),
  "ZG": ("Equity Indices", "Asia"),
  "USAA": ("Rates/Bonds", "Long-Term Bonds"),
  "VX": ("Volatility", "Index Volatility"),
}

