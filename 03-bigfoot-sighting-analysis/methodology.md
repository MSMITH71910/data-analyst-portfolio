# Methodology – Bigfoot Sighting Reports Analysis

## Data Source
Publicly available dataset from the Bigfoot Field Researchers Organization (BFRO) containing over 5,000 processed sighting reports.

## Data Cleaning Process
1.  **Duplicate Removal**: Initial scan for redundant entries based on Report Number.
2.  **Date Standardization**: Converted text-based dates to standard ISO format (`YYYY-MM-DD`).
3.  **Missing Value Handling**: Imputed missing coordinates where possible and categorized incomplete dates.
4.  **Classification Standardization**: Grouped sightings into Class A (Clear visibility), Class B (Indirect evidence), and Class C (Third-hand reports).

## Key Formulas & Analysis

### Percentage of Total Sightings by State
```excel
=COUNTIF(State_Column, "Washington") / COUNTA(State_Column)
```

### Year-over-Year Growth
```excel
= (CurrentYearCount - PreviousYearCount) / PreviousYearCount
```

### Season Grouping (Power BI DAX)
```dax
Season Group = 
SWITCH(TRUE(),
    'Table'[Season] = "Summer", "Peak Activity",
    'Table'[Season] = "Fall", "Moderate Activity",
    "Lower Activity"
)
```

### Seasonal Distribution Analysis
```excel
=AVERAGEIFS(Sightings_Count, Season_Column, "Summer")
```

## Interpretation Guide
-   **Geographic Hotspots**: Washington and California consistently show the highest report frequencies, likely due to both habitat and population density.
-   **Seasonal Trends**: Sightings peak in **Summer**, correlating with increased human outdoor activity (hiking, camping).
-   **Historical Trends**: A significant spike in reports is noted in the early 2000s, coinciding with the rise of digital reporting tools and internet accessibility.
