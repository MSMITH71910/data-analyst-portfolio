# Methodology – Concrete Mix Analysis

## Data Source
Synthetic dataset with 50 batches (20 standard, 30 fly ash) tested at 7 and 28 days.

## Key Formulas

### Average Strength by Mix & Age
```excel
=AVERAGEIFS(Strength_Column, MixType_Column, "Fly Ash", Age_Column, 28)
```

### Strength Advantage (%)
```excel
= (FlyAsh_28d - Standard_28d) / Standard_28d
```

### Cost per MPa (Efficiency)
```excel
= Cost_per_m3 / Strength_MPa
```

### Coefficient of Variation (Consistency)
```excel
= STDEV.P(Strength_Range) / AVERAGE(Strength_Range)
```

### Conditional Formatting Rules
**Green (Fly Ash advantage at 28 days):**
```excel
=AND($B2="Fly Ash", $E2=28, $F2 > AVERAGEIFS($F:$F, $B:$B, "Standard", $E:$E, 28))
```

**Red (Standard weakness at 7 days):**
```excel
=AND($B2="Standard", $E2=7, $F2 < AVERAGEIFS($F:$F, $B:$B, "Fly Ash", $E:$E, 7))
```

### Array Formula Note
The CV formulas require Ctrl+Shift+Enter in Excel. Google Sheets accepts them as normal formulas.

## Interpretation Guide
- **Fly Ash advantage** appears at 28 days – slower pozzolanic reaction
- **Standard mix better** for early strength – higher cement content
- **Lower CV** indicates more predictable quality – critical for structural safety
