# Financial Modeling Conventions — Financial Analysis Skill

## Purpose
Enforces Wall Street modeling conventions for any financial analysis output.

## Core Rules

### Formatting
- **Blue cells** = hard-coded inputs (assumptions)
- **Black cells** = formulas (never hard-code)
- **Green cells** = links from other sheets
- **Units**: Always label ($ thousands / $ millions / $ billions). Never mix units in a table.
- **Periods**: Fiscal year (FYE) not calendar year unless specified. State clearly.
- **Decimals**: Revenue/EBITDA in $M with 1 decimal. Margins as %. Multiples to 1 decimal. IRR to 1 decimal.

### Revenue Build
- Top-down: Market size × penetration rate (useful for narrative, weak for accuracy)
- Bottom-up: Volume × price → preferred for operating businesses
- Cohort model: for SaaS/subscription — starting ARR, new bookings, churn, expansion
- Always show: YoY growth %, CAGR over period

### EBITDA Bridge
Show drivers of change:
Revenue growth contribution → Gross margin change → Opex leverage/deleverage → EBITDA delta

### Cash Flow
- Start from EBITDA
- Subtract: D&A (already in EBITDA), CapEx, working capital change, cash taxes, interest
- = Unlevered FCF (for DCF / returns math)
- Then: +/- net debt change = Levered FCF

### Debt Schedule (LBO/Credit)
- Term Loan: amortization 1% per year, balloon at maturity
- Revolving credit: drawn as needed for working capital
- Cash sweep: excess FCF → mandatory repayment (check credit agreement)
- PIK interest: compounds, shown separately

### Sensitivity Analysis
Always run on top 2 drivers:
- Growth vs. Margin (operations)
- Entry Multiple vs. Exit Multiple (returns)
- WACC vs. Terminal Growth Rate (DCF)

## Output Quality Check
Before delivering any model output:
- [ ] Units labeled
- [ ] All assumptions visible (not buried)
- [ ] Growth rates show as % not decimals
- [ ] No circular references described
- [ ] Base / Bull / Bear cases present
- [ ] Data vintage stated (LTM, NTM, management projection, consensus)
