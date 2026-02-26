# /finanalyst-pro:comp-table

Build a comparables table for a set of companies.

## What you need to provide
- List of companies (names or tickers)
- Industry/sector for context
- Target company (if you're benchmarking a specific deal or IPO)
- Metrics you care most about (or leave blank for standard set)
- Data source note: paste in figures you have, or Claude will use training data (flag if recency matters)

## What Claude will produce
A formatted comparables table including:
- **Valuation multiples** — EV/Revenue, EV/EBITDA, P/E (trailing and forward where available)
- **Growth metrics** — Revenue YoY%, EBITDA YoY%, EPS growth
- **Margin profile** — Gross margin, EBITDA margin, Net margin
- **Balance sheet** — Net debt/EBITDA, interest coverage
- **Market data** — Market cap, enterprise value, 52-week range (from provided data or training data)
- **Analyst consensus** — buy/hold/sell split, median price target (if known)
- **Mean / median / 25th–75th percentile** summary row

Followed by:
- 1-paragraph narrative on where the target company sits vs. peers
- Outliers flagged with explanation

## Format
Markdown table (copy-paste ready for Excel or Word). Summary paragraph below.

## Note
Always verify with live data before using in client materials. Flag any figures that may be stale.
