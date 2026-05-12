# Global Data Professional Salary Dashboard 📊

## 📌 Project Overview
This project is an end-to-end Business Intelligence dashboard built with Microsoft Power BI. The primary objective is to analyze the global compensation landscape for data professionals and uncover the hidden patterns driving salary differences. The dashboard provides an executive-ready, clutter-free UI/UX that allows stakeholders to easily digest complex data spanning multiple countries, job roles, and experience levels.

## 🖼️ Dashboard Preview
*(Note: Ensure your dashboard image is uploaded to the repository and named `dashboard_preview.png`, or replace the link below with your actual file name)*

![Global Data Professional Salary Dashboard](dashboard_preview.png)

## 💡 Key Business Insights

Based on the visualized data, several critical insights regarding data professional compensation have been identified:

### 1. The Experience Premium is the Strongest Driver
There is a strictly linear and strong positive correlation between years of experience and average salary. 
* Entry-level professionals (0-4 years) start at an average of **$124K**.
* Salaries peak for highly tenured professionals (20+ years) at **$173K**, representing a **~39.5% compensation growth** over a career lifespan.

### 2. High-Value Specializations (Job Titles)
Engineering and Product roles command the highest market value compared to purely analytical roles.
* **Top Earners:** AI Engineers ($173K) and Machine Learning Engineers ($163K) lead the market, reflecting the high demand for advanced AI/ML skills.
* **Mid to Lower Tier:** Traditional Data Analysts ($120K) and Business Analysts ($123K) form the baseline of the compensation spectrum in this dataset.

### 3. Geographic Disparities in Compensation
Location remains a massive factor in salary determination, with Western countries significantly outpaying Eastern ones.
* **North America Leads:** The USA is the highest-paying country at **$182K**, followed by Canada ($167K).
* **European Average:** Countries like the UK, Germany, and Sweden sit comfortably in the mid-tier ($139K - $160K).
* **Lowest Tier:** India has the lowest average compensation in this dataset at **$98K**, nearly half of the USA average.

### 4. The "Company Size" Advantage
The data reveals a direct relationship between the scale of the company and the salary it offers.
* **Enterprise-level companies** offer the highest average salary (**$170K**), indicating stronger financial backing and a need for top-tier data talent to manage massive data infrastructures.
* **Startups** offer the lowest baseline (**$127K**), which is typical as startups often compensate with equity rather than high base salaries.

### 5. Education Correlates with Pay
While skills are important, formal education still heavily influences the salary ceiling. 
* Professionals with a **PhD ($164K)** and **Master's degree ($153K)** earn significantly more than those with a High School diploma ($132K). This implies that advanced degrees are highly valued, particularly for high-paying roles like AI/ML Engineering and Data Science.

### 6. The Remote Work Paradigm is Perfectly Balanced
The work environment for data professionals is evenly distributed.
* The workforce is almost perfectly split into thirds: **Remote (33.39%)**, **Hybrid (33.45%)**, and **On-site/No Remote (33.16%)**. This indicates a highly flexible industry where geographical location might determine the salary, but the physical work arrangement does not heavily skew toward one dominant model.

## ⚙️ Technical Execution & Tools
* **Data Modeling & UI/UX:** Prioritized maximizing the data-ink ratio by removing redundant axes and gridlines. Applied a consistent monochrome theme with strategic blue accents to guide the viewer's eye.
* **DAX Formulation:** Utilized custom DAX (`SWITCH` function) to dynamically group numerical data into logical text-based bins (e.g., categorizing raw experience years into 5-year intervals) for better categorical analysis.
* **Tools Used:** Microsoft Power BI, Data Analysis Expressions (DAX), Excel/CSV for raw data storage.

## 📂 Files in this Repository
* `Job Salary Dashboard.pbix` : The interactive Power BI file.
* `job_salary.xlsx` : The raw dataset used for this analysis.
* `Job_Salary_Dashboard.pdf` : A static PDF presentation of the dashboard.
