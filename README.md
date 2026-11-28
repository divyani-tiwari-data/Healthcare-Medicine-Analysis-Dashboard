# 💊 Healthcare Medicine Analysis Dashboard (Excel + Power BI)

> **Quality Medicines, Better Healthcare** — An interactive pharmaceutical catalog and manufacturer analytics dashboard built using **Microsoft Excel** and **Power BI Desktop**.

![Healthcare Medicine Analysis Dashboard](dashboard_preview.png)

---

## 🎯 Problem Statement
Large pharmaceutical catalogs containing thousands of medicines often lack unique tracking identifiers and standardized dosage classifications, making it difficult to analyze product distribution, compare manufacturer portfolios, or identify dominant chemical compositions. 

The objective of this project is to structure and standardize a dataset of **11,825 medicines** using **Microsoft Excel** and **Power BI**, transforming raw records into an interactive executive dashboard that enables quick, filterable insights across dosage categories, active compositions, and pharmaceutical companies.

---

## 🗂️ Dataset Overview (`Medicine_Details_Analysis`)
The dataset consists of **11,825 records** across **7 columns**:

1. **`Medicine ID`** *(Custom ID — Created in Excel)*: Unique identifier (`MED001` to `MED11825`) generated for accurate record counting and tracking.
2. **`Medicine Name`** *(Raw Data)*: Commercial brand name and dosage strength of each medicine.
3. **`Composition`** *(Raw Data)*: Active pharmaceutical ingredients and their chemical concentration.
4. **`Uses`** *(Raw Data)*: Primary therapeutic uses and medical conditions associated with the medicine.
5. **`Side_effects`** *(Raw Data)*: Commonly reported adverse reactions.
6. **`Manufacturer`** *(Raw Data)*: Name of the pharmaceutical company producing the medicine.
7. **`Category`** *(Calculated Column — Created via DAX)*: Standardized dosage form classification (such as Tablet, Capsule, Cream, Drops, Injection, and Syrup).

---

## 🛠️ Tools & Tech Stack
* **Microsoft Excel:** Data structuring and sequential `Medicine ID` generation
* **Power BI Desktop:** Interactive dashboard layout, KPI cards, and visual storytelling
* **Power Query:** Data loading, formatting, and preprocessing
* **DAX (Data Analysis Expressions):** Calculated columns (`Category`) and dynamic KPI measures

---

## ⚙️ Data Preparation & DAX Implementation
* **Unique Identifier Creation (Microsoft Excel):** Added a standardized `Medicine ID` column (`MED001`–`MED11825`) in Excel to establish a clean primary key across all records.
* **Dosage Category Classification (Power BI DAX):** Created a custom `Category` calculated column using DAX formulas to classify all 11,825 medicines into 22 distinct dosage forms.
* **Dynamic KPI Measures (DAX):** Built measures for `Total Medicines`, `Total Category`, `Total Manufacturer`, and `Total Distinct Compositions` to dynamically respond to slicer selections.

---

## 📊 Dashboard Visuals & Features
* **Executive KPI Cards:** Displays **Total Medicines (11,825)**, **Total Categories (22)**, **Total Manufacturers (759)**, and **Total Distinct Compositions (3,358)**.
* **Interactive Slicers:** Top-level **Category Slicer** and **Manufacturer Slicer** for granular filtering across all visuals.
* **Medicines by Category (Donut Chart):** Compares medicine distribution across leading dosage forms.
* **Medicines by Composition (Horizontal Bar Chart):** Highlights the top 5 most frequently occurring chemical compositions.
* **Top Manufacturers by Medicine Count (Column Chart):** Ranks the top 15 pharmaceutical manufacturers by catalog volume.
* **Key Insights Panel:** Presents core analytical takeaways directly on the dashboard canvas.

---

## 🔍 Key Insights
* **Dominant Dosage Form:** **Tablets** account for the largest share with **6,871** medicines, followed by **Capsules (1,106)**, **Creams (638)**, **Drops (505)**, **Injections (505)**, and **Syrups (357)**.
* **Most Frequent Compositions:** **Luliconazole (1% w/w)** leads with **98** medicines, followed by **Levocetirizine (5mg) + Montelukast (10mg)** (**77**), **Ketoconazole (2% w/w)** (**66**), **Domperidone (30mg) + Rabeprazole (20mg)** (**60**), and **Itraconazole (100mg)** (**53**).
* **Leading Manufacturers:** **Sun Pharmaceutical Industries Ltd.** holds the largest catalog with **820** medicines, followed by **Intas Pharmaceuticals Ltd. (654)**, **Cipla Ltd. (574)**, **Torrent Pharmaceuticals Ltd. (445)**, and **Lupin Ltd. (435)**.
* **Broad Formulation Variety:** Covers **3,358 unique compositions** distributed across **759 manufacturers**.

---

## ⚠️ Scope & Disclaimer
*This dashboard is created strictly for **data analysis, visualization, and portfolio demonstration purposes**. It is not intended for medical advice or prescription recommendations.*

---

## 👩‍💻 Author
**Divyani Tiwari**  
Aspiring Data Analyst | Power BI, Excel & Python | B.Sc. (Computer Science & Mathematics)  
* **GitHub:** [divyani-tiwari-data](https://github.com/divyani-tiwari-data)
