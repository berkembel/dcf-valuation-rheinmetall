# Rheinmetall AG — DCF Valuation Model

A discounted cash flow (DCF) valuation of Rheinmetall AG (RHG.DE), built entirely from publicly available financial statements and analyst assumptions. The model projects free cash flows through FY2029, derives an implied share price, and cross-validates against trading comps.

---

## Model Structure

| Sheet | Description |
|---|---|
| `Assumptions` | Historical financials (FY2022–2024), projection inputs, WACC build-up |
| `DCF Model` | 5-year FCF projections, discounting, terminal value, equity bridge |
| `Sensitivity Analysis` | Share price matrix across WACC × TGR and WACC × EBIT margin |
| `Comps` | EV/EBITDA and EV/Revenue trading comps vs. BAE Systems, Saab, Leonardo, Rolls-Royce, Lockheed Martin |

---

## Key Assumptions

| Input | Value |
|---|---|
| Projection period | FY2025E – FY2029E |
| Revenue CAGR (FY2024–29E) | ~31% (driven by European rearmament cycle) |
| EBIT margin trajectory | 20% → 16% (compression as capacity scales) |
| WACC | 8.88% |
| Terminal growth rate | 2.8% |
| Beta (leveraged) | 1.10 |
| Risk-free rate | 3.5% |
| Equity risk premium | 5.5% |

---

## Results

**Base Case (DCF)**

| Metric | Value |
|---|---|
| Enterprise Value | €34,334M |
| Net Debt (FY2024A) | €1,170M |
| Implied Equity Value | €33,164M |
| **Implied Share Price** | **€764** |

**Comps Cross-Check (EV/EBITDA peer median)**

| Metric | Value |
|---|---|
| Peer Median EV/EBITDA | 15.2x |
| Implied Share Price | €589 |

**Sensitivity: Implied Share Price (€) — WACC vs. Terminal Growth Rate**

| WACC \ TGR | 2.0% | 2.4% | 2.8% | 3.2% | 3.6% |
|---|---|---|---|---|---|
| 7.9% | 813 | 866 | 927 | 999 | 1,083 |
| 8.4% | 743 | 787 | 837 | 894 | 962 |
| **8.9%** | **683** | **720** | **761** | **809** | **863** |
| 9.4% | 631 | 662 | 697 | 737 | 782 |
| 9.9% | 586 | 613 | 642 | 676 | 714 |

---

## Investment Thesis

Rheinmetall is the primary beneficiary of European rearmament - a structural, multi-year spending cycle driven by NATO commitments and the post-2022 geopolitical shift. Revenue has grown from €6.4B (FY2022) to €9.8B (FY2024), with order backlog expanding significantly. The base case assumes continued above-market growth decelerating toward normalization by FY2029, with margin expansion from operating leverage partially offset by capacity investment.

The DCF-implied price of €764 sits above the comps-implied €589, reflecting a growth premium the market assigns to Rheinmetall relative to more mature Western defense peers. The spread between the two methods provides a reasonable valuation range.

---

## Data Sources

- Rheinmetall AG Annual Reports (FY2022, FY2023, FY2024)
- Bloomberg / FactSet for comparable company trading multiples
- ECB data for risk-free rate

---

## Tools

Built in Microsoft Excel — no external data feeds or macros.
