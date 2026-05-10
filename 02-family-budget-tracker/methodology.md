# Family Budget Tracker – Methodology

## Project Overview
This budget tracker helps families monitor daily spending against a monthly budget, identify overspending categories, and calculate remaining spendable income.

## Core Formulas

### Running Total in Expense Log
```excel
=SUMIFS([Amount], [Date], "<="&[@Date])
```
Calculates cumulative spending up to each transaction date.

### Category Actual Spending
```excel
=SUMIFS(tblExpenses[Amount], tblExpenses[Category], A12)
```
Sums all expenses for a specific category.

### Remaining Budget Alert
```excel
=IF(D12<0, "⚠️ OVER BUDGET", IF(D12<50, "⚠️ Near Limit", "✅ On Track"))
```
Three-tier alert system for budget health.

### Daily Spend Limit
```excel
=Remaining_Budget / (EOMONTH(TODAY(),0)-TODAY())
```
Calculates how much can be spent per remaining day to stay on budget.

### What-If Impact
```excel
=Current_Remaining + (Category_Budget * Reduction_Percentage)
```
Shows potential savings from reducing a specific category.

## Data Validation Rules
| Field | Rule |
| :--- | :--- |
| **Date** | Must be current month: `=AND(A2>=EOMONTH(TODAY(),-1)+1, A2<=EOMONTH(TODAY(),0))` |
| **Category** | Dropdown from Budget_Setup A10:A17 |
| **Amount** | Positive numbers only |
| **Monthly Income** | > 0 |
| **Savings %** | Between 0 and 50 |

## Conditional Formatting Triggers
| Condition | Format |
| :--- | :--- |
| **Remaining < $0** | Red fill, white text |
| **Remaining between $0-$50** | Yellow fill |
| **Remaining ≥ $50** | Green fill |
| **Amount > Category Budget** | Red text, bold |

## Chart Types & Purpose
| Chart | Type | Purpose |
| :--- | :--- | :--- |
| **Actual vs Budget** | Clustered Column | Visualize overspending categories |
| **Remaining Budget** | Bar Chart | See which categories have room left |
| **Daily Spending Trend** | Line Chart | Track spending patterns over time |

## Google Sheets Compatibility Notes
### Replace these Excel features:
- **Excel Tables (tblExpenses)** → Named ranges (Expense_Range)
- **Structured references [@Column]** → Standard cell references
- **Data bars** → `=SPARKLINE()` function

### Working features in Google Sheets:
- All formulas (`SUMIFS`, `VLOOKUP`, `TODAY`, `EOMONTH`)
- Conditional formatting (same rules)
- Data validation (same dropdown lists)
- Charts (same types available)

## How to Use This Tool
### Monthly Setup (Day 1 of month)
1. Enter total monthly income in **Budget_Setup B3**
2. Set savings goal percentage
3. Adjust category limits to match your priorities

### Daily Tracking
1. Log every expense in **Expense_Log**
2. Use dropdown for category consistency
3. Dashboard updates automatically

### Weekly Review
1. Check KPI cards for remaining budget
2. Review category status (red/yellow/green alerts)
3. Use What-If tool to plan reductions
