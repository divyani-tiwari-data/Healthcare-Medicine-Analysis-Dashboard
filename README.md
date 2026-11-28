# Healthcare Medicine Analysis Dashboard (Excel + Power BI)
An interactive pharmaceutical catalog and manufacturer analytics dashboard built using **Microsoft Excel** and **Power BI Desktop**.

---

## Project Overview 
This project analyzes a dataset of **11,825 medicines** across **22 dosage categories**, **759 pharmaceutical manufacturers**, and **3,358 distinct chemical compositions**. The dashboard enables users to explore category distribution, identify the most common active compositions, and compare leading manufacturers through interactive filters.

---

## Dataset Overview 
The dataset consists of **11,825 records** across **7 columns**:

1. **`Medicine ID`**: Unique identifier (`MED001` to `MED11825`) generated for accurate record counting and tracking.
2. **`Medicine Name`**: Commercial brand name and dosage strength of each medicine.
3. **`Composition`**: Active pharmaceutical ingredients and their chemical concentration.
4. **`Uses`**: Primary therapeutic uses and medical conditions associated with the medicine.
5. **`Side_effects`**: Commonly reported adverse reactions.
6. **`Manufacturer`**: Name of the pharmaceutical company producing the medicine.
7. **`Category`**: Standardized dosage form classification (such as Tablet, Capsule, Cream, Drops, Injection, and Syrup).

---

## Tools & Tech Stack
* **Microsoft Excel:** Data structuring and sequential `Medicine ID` generation
* **Power BI Desktop:** Interactive dashboard layout, KPI cards, and visual storytelling
* **Power Query:** Data loading, formatting, and preprocessing
* **DAX (Data Analysis Expressions):** Calculated columns (`Category`) and dynamic KPI measures

---

## Problem Statement

Pharmaceutical catalogs often contain thousands of medicine entries without unique tracking identifiers or standardized dosage classifications, making it difficult to evaluate product distribution, compare manufacturer portfolios, and identify dominant chemical formulations. 

The goal of this project is to structure and analyze a dataset of **11,825 medicines** using **Microsoft Excel** and **Power BI Desktop** to build an interactive dashboard that answers the following key business questions:

* What is the overall scale of the pharmaceutical dataset in terms of total medicines, dosage categories, manufacturers, and unique chemical compositions?
* Which dosage forms (such as Tablets, Capsules, Creams, Drops, Injections, and Syrups) account for the largest share of the medicine catalog?
* What are the most frequently occurring active chemical compositions across all listed medicines?
* Which pharmaceutical companies lead the catalog by total medicine count?
* How do medicine counts, top compositions, and category shares change when filtered by a specific dosage category or manufacturer?

---

## Data Preparation & DAX Implementation
* **Unique Identifier Creation (Microsoft Excel):** Added a standardized `Medicine ID` column (`MED001`–`MED11825`) in Excel to establish a clean primary key across all records.
* **Dosage Category Classification (Power BI DAX):** Created a custom `Category` calculated column using DAX formulas to classify all 11,825 medicines into 22 distinct dosage forms.
* **Dynamic KPI Measures (DAX):** Built measures for `Total Medicines`, `Total Category`, `Total Manufacturer`, and `Total Distinct Compositions` to dynamically respond to slicer selections.

---

## Dashboard Visuals & Features
* **Executive KPI Cards:** Displays **Total Medicines (11,825)**, **Total Categories (22)**, **Total Manufacturers (759)**, and **Total Distinct Compositions (3,358)**.
* **Interactive Slicers:** Top-level **Category Slicer** and **Manufacturer Slicer** for granular filtering across all visuals.
* **Medicines by Category (Donut Chart):** Compares medicine distribution across leading dosage forms.
* **Medicines by Composition (Horizontal Bar Chart):** Highlights the top 5 most frequently occurring chemical compositions.
* **Top Manufacturers by Medicine Count (Column Chart):** Ranks the top 15 pharmaceutical manufacturers by catalog volume.
* **Key Insights Panel:** Presents core analytical takeaways directly on the dashboard canvas.

---

## Key Insights
* **Dominant Dosage Form:** **Tablets** account for the largest share with **6,871** medicines, followed by **Capsules (1,106)**, **Creams (638)**, **Drops (505)**, **Injections (505)**, and **Syrups (357)**.
* **Most Frequent Compositions:** **Luliconazole (1% w/w)** leads with **98** medicines, followed by **Levocetirizine (5mg) + Montelukast (10mg)** (**77**), **Ketoconazole (2% w/w)** (**66**), **Domperidone (30mg) + Rabeprazole (20mg)** (**60**), and **Itraconazole (100mg)** (**53**).
* **Leading Manufacturers:** **Sun Pharmaceutical Industries Ltd.** holds the largest catalog with **820** medicines, followed by **Intas Pharmaceuticals Ltd. (654)**, **Cipla Ltd. (574)**, **Torrent Pharmaceuticals Ltd. (445)**, and **Lupin Ltd. (435)**.
* **Broad Formulation Variety:** Covers **3,358 unique compositions** distributed across **759 manufacturers**.

---

##  Scope & Disclaimer
*This dashboard is created strictly for **data analysis and visualization purposes**. It is not intended for medical advice or prescription recommendations.*

---

## How to Use

1. Download the `.pbix` (Power BI file) and the dataset file from this repository.
2. Open the `.pbix` file in Microsoft Power BI Desktop.
3. Reconnect the dataset source locally if prompted to load the interactive dashboard properly.
4. Check out the `Snapshot of the Dashboard.png` file for a quick preview of the final design!

---

## Dashboard Preview

![Healthcare Data Analysis Dashboard](Snapshot%20of%20the%20Dashboard.png)

---

## Author

**Divyani Tiwari** | B.Sc. Computer Science & Mathematics Student | Aspiring Data Analyst