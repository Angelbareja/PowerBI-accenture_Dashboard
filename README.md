# 📊 HR Analytics & Workforce Management Dashboard

A data analytics project focused on analyzing employee demographics, workforce attrition, compensation, performance, and recruitment trends using Microsoft Power BI.

## 📌 Project Overview

The HR Analytics Dashboard provides insights into an organization's workforce and human resource operations. It helps analyze employee distribution, attrition patterns, salary structures, employee performance, and recruitment activities.

The project uses multiple fact and dimension tables to create a structured data model for interactive HR reporting and business intelligence.

## 🎯 Project Objectives

- Analyze employee demographics and workforce distribution.
- Identify employee attrition patterns and reasons.
- Evaluate employee compensation and bonus structures.
- Monitor employee performance and promotion trends.
- Analyze recruitment sources and hiring stages.
- Compare workforce trends across departments, job levels, and locations.

## 📂 Dataset Overview

The project contains 9 CSV datasets.

| Dataset | Records | Description |
|---|---:|---|
| DimDate | 1,461 | Calendar and date information |
| DimDepartment | 15 | Department details |
| DimEmployee | 50,000 | Employee information |
| DimJobLevel | 10 | Employee job levels |
| DimLocation | 12 | Office locations |
| FactAttrition | 8,000 | Employee attrition records |
| FactCompensation | 50,000 | Salary, bonus, and variable pay |
| FactPerformance | 150,000 | Performance ratings and promotions |
| FactRecruitment | 500,000 | Recruitment and candidate information |

**Total Records:** 759,498

**Date Coverage:** January 2022 – December 2025

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Datasets
- Data Modeling
- Data Visualization
- Business Intelligence

## 📈 Key Analysis Areas

### 1. Employee Analytics
- Total employee count
- Gender distribution
- Department-wise employee distribution
- Location-wise workforce analysis
- Job-level distribution

### 2. Attrition Analytics
- Total attrition records
- Department-wise attrition
- Gender-wise attrition
- Location-wise attrition
- Attrition reasons analysis

### 3. Compensation Analytics
- Total base salary
- Bonus distribution
- Variable pay analysis
- Department-wise compensation
- Employee salary comparison

### 4. Performance Analytics
- Employee performance ratings
- Promotion analysis
- High-performer identification
- Department-wise performance
- Performance distribution

### 5. Recruitment Analytics
- Total candidate records
- Recruitment source analysis
- Candidate stage distribution
- Department-wise recruitment
- Location-wise recruitment trends

## 📊 Suggested Dashboard Pages

1. **HR Overview Dashboard** – Overall workforce KPIs and employee statistics.
2. **Employee Analytics** – Employee demographics, departments, and locations.
3. **Attrition Analysis** – Employee turnover and attrition reasons.
4. **Compensation Analysis** – Salary, bonus, and variable pay insights.
5. **Performance Analysis** – Performance ratings and promotion trends.
6. **Recruitment Analysis** – Recruitment sources and candidate pipeline.

## 🔗 Data Model

The project includes fact tables and dimension tables.

**Dimension Tables:**
- DimDate
- DimDepartment
- DimEmployee
- DimJobLevel
- DimLocation

**Fact Tables:**
- FactAttrition
- FactCompensation
- FactPerformance
- FactRecruitment

### Suggested Relationships

Create the following relationships in Power BI:

- DimEmployee[EmployeeID] → FactAttrition[EmployeeID]
- DimEmployee[EmployeeID] → FactCompensation[EmployeeID]
- DimEmployee[EmployeeID] → FactPerformance[EmployeeID]
- DimEmployee[EmployeeID] → FactRecruitment[EmployeeID]
- DimDepartment[DepartmentID] → DimEmployee[DepartmentID]
- DimJobLevel[JobLevelID] → DimEmployee[JobLevelID]
- DimLocation[LocationID] → DimEmployee[LocationID]
- DimDate[DateKey] → FactRecruitment[DateKey]

Additional department and location relationships can be created for the recruitment and attrition tables where appropriate.

Note: FactRecruitment contains records with blank EmployeeID values, so recruitment analysis should also use CandidateID and the recruitment dimensions rather than relying only on employee relationships. FactPerformance contains multiple performance records per employee.

## ⭐ Key Highlights

- 50,000 employee records
- 8,000 attrition records
- 50,000 compensation records
- 150,000 performance records
- 500,000 recruitment records
- 15 departments
- 12 office locations
- 10 job levels
- Four years of calendar data

## 🚀 How to Use

1. Download or clone this repository.
2. Open Microsoft Power BI Desktop.
3. Import all 9 CSV datasets.
4. Perform data cleaning using Power Query.
5. Create relationships between fact and dimension tables.
6. Develop DAX measures for important HR KPIs.
7. Design interactive dashboard pages.
8. Add slicers for department, gender, location, job level, and date where applicable.
9. Analyze workforce trends and generate business insights.

## 📁 Project Structure

```text
HR-Analytics/
│
├── Dataset/
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimEmployee.csv
│   ├── DimJobLevel.csv
│   ├── DimLocation.csv
│   ├── FactAttrition.csv
│   ├── FactCompensation.csv
│   ├── FactPerformance.csv
│   └── FactRecruitment.csv
│
├── Dashboard/
│   └── HR-Analytics.pbix
│
└── README.md
```

## 💡 Business Value

This project demonstrates how data analytics and business intelligence can support HR decision-making by:

- Understanding workforce composition.
- Identifying employee attrition patterns.
- Evaluating compensation structures.
- Monitoring employee performance.
- Improving recruitment visibility.
- Supporting data-driven HR strategies.

## 👨‍💻 Author

**Angel Bareja**
⭐ If you find this project interesting, feel free to explore the repository and connect!

**Built with Microsoft Power BI | HR Analytics | Data Visualization | Business Intelligence**
