![Tableau Analytics Portfolio](https://github.com/Get-AZ/Tableau-Analytics-Portfolio/blob/main/Tableaue.png?raw=true)

# Tableau Analytics Portfolio

Tableau portfolio by Getamesay Zegeye featuring sales-performance analysis and earthquake geospatial analytics. The repository includes portable Tableau workbooks and their supporting Excel data files.

## System Architecture

```mermaid
flowchart TD
  N1["`**Choose a Tableau workbook**
Each workbook uses its own Excel data source and visualizes a separate subject.`"]
  N2["`**Connect to the Global Superstore workbook data**
Tableau reads the accompanying Excel file for sales and returns.`"]
  N3["`**Explore the sales performance dashboard**
The dashboard presents trends, returns, product comparisons, and maps by geography.`"]
  N4["`**Connect to the earthquake workbook data**
Tableau reads the accompanying Excel file of earthquakes with magnitudes of six or higher.`"]
  N5["`**Explore the geospatial dashboard**
The dashboard maps earthquake locations and compares depth, magnitude, and country totals.`"]
  N1 --> N2
  N2 --> N3
  N1 --> N4
  N4 --> N5
```

Each Tableau workbook uses its accompanying Excel file. The sales dashboard combines transaction and return analysis, including geographic drill-down. The earthquake dashboard combines location maps and country summaries with comparisons of depth and magnitude.

## Projects

### 1. Sales Performance Analysis

This Tableau project examines sales, revenue trends, returned orders, geographic performance, product categories, and salesperson results using Global Superstore data.

Key analytical views include:

- Revenue trends
- Regional and country-level sales
- Sales by product category
- Salesperson performance and units sold
- Returned-order analysis and return rate
- United States sales map
- Country, state, and city hierarchy

Files:

- `projects/sales-performance/Sales_Performance_Analysis.twb`
- `projects/sales-performance/data/GlobalSuperstore.xlsx`

### 2. Earthquake and Geospatial Analysis

This Tableau project analyzes earthquakes of magnitude 6 or greater through maps, magnitude comparisons, depth analysis, and country-level summaries.

Key analytical views include:

- Earthquake locations and magnitudes
- Depth versus magnitude
- Highest-magnitude earthquakes by country
- Countries with the most recorded earthquakes
- Global geospatial distribution

Files:

- `projects/earthquake-geospatial/Earthquake_Geospatial_Analysis.twb`
- `projects/earthquake-geospatial/data/Mag6PlusEarthquakes.xlsx`

## Open the projects

1. Download or clone this repository.
2. Keep each workbook in its project folder with the accompanying `data` folder.
3. Open the `.twb` file using Tableau Desktop or Tableau Public.
4. If Tableau requests a data connection, select the Excel file inside that project's `data` folder.

## Tools and skills demonstrated

- Tableau dashboards and worksheets
- Data visualization and visual analytics
- Geographic mapping
- Calculated fields and KPIs
- Data relationships and joins
- Interactive filtering and drill-down analysis
- Business and geospatial insight communication

## Repository structure

```text
Tableau-Analytics-Portfolio/
├── README.md
└── projects/
    ├── sales-performance/
    │   ├── Sales_Performance_Analysis.twb
    │   └── data/
    │       └── GlobalSuperstore.xlsx
    └── earthquake-geospatial/
        ├── Earthquake_Geospatial_Analysis.twb
        └── data/
            └── Mag6PlusEarthquakes.xlsx
```

## Author

Getamesay Zegeye  
GitHub: https://github.com/Get-AZ
