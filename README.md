# 💧 Water Consumption Dashboard – Power BI

## 📌 Project Overview

The **Water Consumption Dashboard** is a Business Intelligence project developed using Microsoft Power BI to analyze household water consumption patterns, water recycling, and water-related expenses.

The dashboard helps understand how water is consumed across different cities, areas, and household types. It provides insights into water usage, meter readings, and water costs to support better monitoring and data-driven decision-making.

## 🎯 Project Objectives

- Analyze total household water consumption.
- Monitor water consumption across different cities and areas.
- Understand water usage based on household types.
- Analyze water recycling patterns.
- Track water costs in Indian Rupees (INR).
- Examine meter readings across different areas.
- Identify water consumption trends over time.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and visualization.
- **Power Query** – Data transformation and preparation.
- **DAX (Data Analysis Expressions)** – Measures and calculations.
- **Data Modeling** – Organizing and analyzing water consumption data.

## 📊 Dataset Information

The dataset contains the following fields:

| Column | Description |
|---|---|
| Date | Water consumption date |
| City | City information |
| Area | Residential area |
| Household_ID | Unique household identifier |
| Household_Type | Type of household |
| Water_Source | Source of water |
| Water_Consumed_L | Water consumed in litres |
| Water_Recycled_L | Water recycled in litres |
| Water_Cost_INR | Water cost in INR |
| Meter_Reading | Water meter reading |
| Residents | Number of residents |

## 📈 Key DAX Measures

The project includes DAX measures for calculating:

- Total Water Cost
- Total Meter Reading
- Central Area Meter Reading
- East Area Meter Reading
- Monthly Water Consumption

Example DAX:

```dax
Monthly Water Consumption =
SUM(Sheet1[Water_Consumed_L])
```

```dax
total water_cost_INR =
SUM(Sheet1[Water_Cost_INR])
```

```dax
central meter reading =
CALCULATE(
    SUM(Sheet1[Meter_Reading]),
    Sheet1[Area] = "Central"
)
```

## 💡 Business Insights

This dashboard is designed to help users:

- Understand household water consumption patterns.
- Compare water usage across different locations.
- Monitor water recycling activities.
- Analyze water expenditure.
- Track meter readings across residential areas.
- Support better water resource management.

## 📂 Project File

- `Water Consumption Dashboard.pbit` – Power BI dashboard template.

## 🚀 How to Use

1. Download the project repository.
2. Open the `.pbit` file using Microsoft Power BI Desktop.
3. Configure the required data source if prompted.
4. Load the dataset.
5. Explore the dashboard and its visualizations.

## 👨‍💻 Author

**Ganesh Laxman Phadtare**

B.Tech – Computer Science Engineering

Skills: Power BI | SQL | Python | Advanced Excel | Data Analytics

Dashboard Screenshot:(https://github.com/ganu4533/Water-Consumption-Dashborad-/blob/main/Screenshot%202026-12-03%20153401.png)

---

⭐ If you find this project useful, feel free to star the repository!
