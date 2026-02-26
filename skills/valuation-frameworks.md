# Valuation Frameworks — Financial Analysis Skill

## Purpose
Auto-loaded context for financial analysis tasks. Ensures consistent use of industry-standard valuation methodologies.

## When to Apply
Activate whenever the user is analyzing company value, building models, or discussing entry/exit pricing.

## Core Methodologies

### Public Markets
- **DCF**: Use WACC = CAPM (risk-free + beta × equity premium) + cost of debt × (1-tax). Terminal value via Gordon Growth or exit multiple. Sensitivity table on WACC and terminal growth rate.
- **Trading Comps**: Use forward multiples (NTM EV/EBITDA, NTM P/E) as primary. LTM as sanity check. Normalize for non-recurring items.
- **M&A Precedents**: Include control premium (typically 20-40% for public cos). Adjust for deal type (strategic vs financial buyer).
- **Sum of Parts**: For conglomerates. Each segment gets its own multiple. Apply holdco discount (typically 10-20%).

### Private Markets (PE/VC)
- **Entry / Exit Multiple**: Consensus multiple × projected EBITDA at exit. IRR bridge = entry multiple, EBITDA growth, margin expansion, leverage paydown, multiple expansion.
- **VC Method**: Post-money = exit value / target return multiple. Dilution = (new shares / post-round shares).
- **Revenue Multiple**: For pre-EBITDA companies. Benchmark to public SaaS/sector comps on EV/Revenue.

### Credit
- **Leverage**: Net Debt / EBITDA. <3x = conservative, 5-6x+ = aggressive for LBO.
- **Coverage**: EBITDA / Interest Expense. >2.5x generally comfortable.
- **LTV / DSCR**: Real estate and infrastructure contexts.

## Output Standards
- Always show base / bull / bear cases
- Flag all key assumptions explicitly
- Sensitivity tables for top 2 value drivers
- State data vintage: trailing 12 months vs. consensus estimates vs. management projections
