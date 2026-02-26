# /finanalyst-pro:risk-flag

Scan a financial filing, earnings transcript, or deal document for material risks.

## What you need to provide
- Document to analyze (paste text, attach PDF excerpt, or describe the deal/company)
- Document type: 10-K, 10-Q, S-1, earnings call, CIM, credit agreement, other
- Focus area (optional): credit risk, operational risk, regulatory, macro, governance, all

## What Claude will produce

**Risk Register** — structured table with:
| # | Risk | Category | Likelihood | Impact | Materiality Score | Mitigation |
|---|------|----------|------------|--------|-------------------|------------|

Materiality = Likelihood × Impact on 1-5 scale.

Followed by:

1. **Top 3 Risks** — narrative deep-dive on highest-materiality items
2. **New vs. Recurring** — risks that appeared for the first time vs. boilerplate
3. **Language shifts** — any hedging language that's gotten stronger vs. prior period ("may" → "is likely to")
4. **Red flags** — non-obvious items buried in footnotes or MD&A that deserve attention
5. **Recommended DD questions** — 5-10 questions to ask management based on risks identified

## Format
Risk table first (sortable by materiality). Narrative analysis below. 500-700 words total.

## Tone
Skeptical. Assume the company is making things look better than they are. Flag everything that could be worse than presented.
