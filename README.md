# Global-procurement-warehouse-dashboard
Global- MM and EWM for US and Canada Plants. Dashboard with detailed performance KPIs 2024- 2026
# Global Procurement & Warehouse Performance Overview
https://app.powerbi.com/view?r=eyJrIjoiMGM4M2M4MjctYmRjOS00ZTdjLWIwZTctOWZjODNlNjFkYmRmIiwidCI6ImVlYzRhNGZjLTVlNTQtNDFmMS05N2I5LWE3NTBjOWRjYjM3YSJ9

An interactive **Power BI** executive dashboard designed to track procurement spend, supplier delivery reliability (**OTIF %**), PO document mix, top vendors, and warehouse putaway turnaround times.

## Dashboard Preview

![Global Procurement & Warehouse Performance Overview](dashboard-overview.png)

## Key Metrics & KPIs

- **Total Spend (CAD):** Tracks total purchase order value across active and closed POs (`$32.8M` in sample dataset).
- **OTIF % (On-Time In-Full):** Measures closed PO reliability where deliveries arrived both on time and in full (`64.56%` in sample dataset).
- **Avg Putaway Hrs:** Tracks average warehouse putaway duration across managed plants (`9.89 hrs` in sample dataset).

## Data Model (Star Schema)

- **Fact Table:** `Fact_PO_EWM` (1,500 purchase order & warehouse transaction rows)
- **Dimension Tables:**
  - `Dim_Date` (Year, Month, Month_Year sorting)
  - `Dim_Vendor` (Vendor attributes & spend ranking)
  - `Dim_Plant` (Plant & warehouse classification)
  - `Dim_Material` (Material categories & item details)

## Key Visuals & Interactive Filters

- **Global Slicers:** `Year`, `Warehouse Type`, and `Material Category`
- **Monthly Spend Trend vs. OTIF %:** Combo chart comparing monthly order value (columns) against OTIF % performance (line)
- **Spend Mix by PO Document Type:** Donut breakdown across PO document types

<img width="660" height="378" alt="Screenshot 2026-12-17 182613" src="https://github.com/user-attachments/assets/32962dc9-bcb2-4d7d-a2f3-60689d731559" />

- **Top 5 Vendors by Spend (CAD):** Ranked horizontal bar chart of leading suppliers
- **Avg Putaway Hours by Plant:** Plant-level putaway time comparison

  <img width="861" height="372" alt="Screenshot 2026-12-17 182621" src="https://github.com/user-attachments/assets/12b6a4ed-266f-4190-b322-fa5260f7ae0a" />
  

## Sample DAX Measures

```DAX
Total Spend = SUM(Fact_PO_EWM[Net_Order_Value_CAD])

OTIF % = 
VAR OTIFLines = 
    CALCULATE(
        COUNTROWS(Fact_PO_EWM),
        Fact_PO_EWM[On_Time_Status] = "On Time",
        Fact_PO_EWM[In_Full_Status] = "In Full"
    )
VAR ClosedLines = 
    CALCULATE(
        COUNTROWS(Fact_PO_EWM),
        Fact_PO_EWM[PO_Status] = "Closed"
    )
RETURN
DIVIDE(OTIFLines, ClosedLines, 0)

Avg Putaway Hrs = AVERAGE(Fact_PO_EWM[EWM_Putaway_Hours])
