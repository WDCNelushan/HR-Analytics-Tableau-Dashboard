# 📊 HR Analytics Dashboard - Tableau

## 📋 Project Overview
This project involves designing and developing an interactive **HR Analytics Dashboard** using Tableau. The dashboard provides deep insights into employee demographics, attrition trends, job satisfaction, and departmental performance. It helps HR professionals and stakeholders make data-driven decisions to improve employee retention and workplace satisfaction.

🔗 **View the Live Interactive Dashboard Here:** [HR Analytics Dashboard on Tableau Public](https://public.tableau.com/app/profile/chamika.nelushan/viz/HRAnalyticsDashboard_17838352086990/HRAnalyticsDashboard?publish=yes)

---

## 📸 Dashboard Preview

![HR Analytics Dashboard](HR%20Analytics%20Dashboard.png)
*Figure 1: Interactive HR Analytics Dashboard showing attrition rates, demographics, and job satisfaction metrics.*

---

## 🎯 Key Performance Indicators (KPIs)
The dashboard highlights the following critical HR metrics at a glance:
* **Employee Count:** 1,470
* **Attrition Count:** 237
* **Attrition Rate:** 16.12%
* **Active Employees:** 1,233
* **Average Age:** 37

---

## 📊 Visualizations & Insights

### 1. Attrition Overview
* **Attrition by Gender:** A quick comparison showing 87 female vs. 150 male attrition cases.
* **Department-wise Attrition:** A pie chart breaking down attrition across departments (56.12% in one department, 38.82% in another).

### 2. Demographics & Age Analysis
* **No of Employees by Age Group:** A bar chart showing employee distribution across different ages (18-60), featuring an interactive **Bin Size Parameter** to adjust age group ranges dynamically.
* **Attrition Rate by Gender for Different Age Groups:** A series of donut charts visualizing attrition percentages for males and females across five age brackets:
  - Under 25: 8.44% (20 employees)
  - 25-34: 29.11% (69 employees)
  - 35-44: 15.61% (37 employees)
  - 45-54: 6.75% (16 employees)
  - Over 55: 3.38% (8 employees)

### 3. Employee Satisfaction & Education
* **Job Satisfaction Rating:** A heatmap/table displaying job satisfaction scores (1-4) across different job roles including Healthcare Representative, Human Resources, Laboratory Technician, Manager, Research Scientist, Sales Executive, and more.
* **Education Field-wise Attrition:** A horizontal bar chart showing which educational backgrounds have the highest attrition rates:
  - Life Sciences: 89 employees
  - Medical: 63 employees
  - Marketing: 35 employees
  - Technical Degree: 32 employees

---

## 🛠️ Tools & Technologies
* **Data Visualization:** Tableau Desktop / Tableau Public
* **Data Source:** HR Analytics Dataset (Excel)
* **Advanced Features:** 
  - Parameters (Bin Size for age grouping)
  - Calculated Fields (Attrition Rate)
  - Interactive Filters (Education, Department)
  - Heatmaps and Donut Charts
  - Dynamic Binning

---

## 💡 How to Interact with the Dashboard
1. **Adjust Bin Size:** Use the "Bin Size" parameter slider in the "No of Employees by Age Group" chart to dynamically change the age group intervals.
2. **Filter by Education:** Use the "Education" dropdown filter at the top right to isolate data for specific educational backgrounds.
3. **Hover for Details:** Hover over any chart segment, bar, or cell to view detailed tooltips with exact numerical values and percentages.
4. **Cross-Filtering:** Click on specific departments, job roles, or age groups to filter the rest of the dashboard dynamically.
5. **View Job Satisfaction Details:** Examine the heatmap to see which job roles have higher or lower satisfaction ratings.

---

## 🗄️ Dataset Information
The dashboard is powered by a comprehensive HR dataset (`HR Data.xlsx`) containing employee records.

**Key Fields Include:**
* **Employee Info:** Age, Gender, Education Field, Department, Job Role
* **Performance & Satisfaction:** Job Satisfaction Rating (1-5 scale), Attrition Status
* **Demographics:** Active vs. Attrited employees
* **Counts:** Employee distribution across various categories

---

## 🎯 Key Insights from the Dashboard

1. **Attrition Rate:** The overall attrition rate is 16.12%, with 237 employees leaving out of 1,470 total.
2. **Gender Distribution:** Male employees show higher attrition (150) compared to females (87).
3. **Age Group Analysis:** The 25-34 age group has the highest attrition rate at 29.11%, suggesting younger mid-career employees are more likely to leave.
4. **Department Impact:** Different departments show varying levels of attrition, requiring targeted retention strategies.
5. **Job Satisfaction:** The heatmap reveals which job roles have lower satisfaction scores, indicating areas for improvement.

---

*© 2026 Chamika Nelushan. Built for portfolio and educational purposes.*
