# Workbook to Skill Mapping

The uploaded workbook is translated into semantic finance rules instead of brittle cell-address logic.

## Main input groups
### Asset / income
- Asking price
- Existing units
- ADU / JADU units
- Base rent per month
- Actual monthly rent
- Incremental rent after build-out
- Total annual cash flow

### Acquisition debt
- Down payment ratio
- Loan amount
- Loan rate
- Loan term
- Payment frequency
- PMT / debt service

### Construction debt
- Hard cost per square foot
- JADU conversion cost per square foot
- Build area
- Construction equity ratio
- Construction loan amount
- Construction interest rate
- Construction PMT

### Valuation / refinance
- Refinance rate
- Cap rate
- Refinance proceeds
- Cash-on-cash
- NPV
- Perpetuity NPV
- Post-construction NPV

## Sensitivity tables embedded in the workbook
1. Annual cash flow vs rent and unit count
2. Refinance value vs rent and cap rate

## Skill implication
- `property-underwrite` should produce a structured calculation table
- `cfo-review` should validate formula relationships and narrate conclusions
- `analyst-review` should connect neighborhood and demographic context to rent assumptions and downside risk
