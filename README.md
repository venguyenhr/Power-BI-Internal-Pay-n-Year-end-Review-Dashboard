# HR Salary Review & Compensation Analytics Dashboard

## Project Overview

This project is a simulated **HR Compensation & Year-End Salary Review Dashboard** built using **Python, SQL and Power BI**.

The goal of this project was to explore how HR and compensation data can be transformed into meaningful business insights related to:
- Internal pay equity
- Market competitiveness
- Salary review planning
- Compensation budgeting
- Workforce decision-making

The dataset was fully generated using Python to simulate a real-world company compensation review cycle. The dashboard was then developed in Power BI to analyze salary positioning, market benchmarking, performance outcomes, and compensation adjustment scenarios across different employee groups.

This project also represents part of my learning lessons from 2025 Year-end salary review.

---

# Business Context

In many organizations, compensation planning is not only about increasing salaries.

HR and business leaders must balance:
- Internal pay fairness
- External market competitiveness
- Employee performance
- Promotion planning
- Budget constraints
- Retention risks

This dashboard simulates how organizations may evaluate salary review decisions during a year-end compensation cycle while balancing both employee and business needs.

---

# Dataset Description

The dataset was synthetically generated using Python and does not contain any real employee data.

It includes multiple HR and compensation-related dimensions designed to simulate a realistic company workforce environment.

## Employee Information
- Employee ID
- Employee Name
- Gender
- Industry
- Function / Department
- Job Level
- Position Class
- Player Status

## Compensation Data
- Current Salary
- Salary Range
- Compa Ratio
- Range Penetration
- Merit Increase %
- Promotion Increase %
- Market Catch-up %

## Market Benchmarking
- Market Median (P50)
- Market Gap %
- Company Pay vs Market Position

## Performance & Talent Metrics
- Performance Ratings
- Calibration Scores
- Key Player Identification

## Compensation Planning Metrics
- Salary Review Budget
- Budget Consumption
- Payroll Impact
- Compensation Catch-up Scenarios

---

# Tools & Technologies

- **Python** → Synthetic HR dataset generation
- **Pandas & NumPy** → Data preparation and transformation
- **SQL** → Data querying and validation
- **Power BI** → Dashboard development and storytelling
- **DAX** → KPI calculations and compensation metrics

---

# Dashboard Structure & Analysis

---

## 1. Internal Pay Distribution

This section analyzes employee salary positioning across different job levels and employee groups.

### Key Metrics
- Average Compa Ratio: **106.13%**
- Median Range Penetration: **51.67%**
- Employees Below Minimum Range: **7.20%**
- Employees Above Maximum Range: **16.00%**

### Analysis Focus
- Internal pay equity
- Salary compression risks
- Overpaid and underpaid employee groups
- Compensation positioning across job levels

### Key Insight
The analysis showed that while many employees were already positioned competitively, a portion of the workforce still remained below salary range minimums. At the same time, some groups exceeded maximum salary range thresholds, indicating potential salary compression and pay structure imbalance.

---

## 2. Market Position Analysis

This section compares company compensation positioning against external market median benchmarks (P50).

### Key Metrics
- Employees Below Market: **26.20%**
- Employees At Market: **21.80%**
- Employees Above Market: **52.00%**
- Average Market Gap: **6.13%**

### Highest Market Gap by Job Level
- Specialist: **15.60%**
- Manager: **15.99%**

### Analysis Focus
- External market competitiveness
- Compensation gap identification
- Market positioning by employee segment

### Key Insight
Although most employees were positioned above market median, specialist and manager populations still showed noticeable market gaps, which may increase retention risk and pressure future compensation planning.

---

## 3. Market Gap & Compensation Scenario Planning

One of the most strategic sections of the dashboard was compensation scenario simulation.

### Scenarios Included
| Scenario | Estimated Payroll Impact |
|---|---|
| Bottom 25% Adjustment | 20.4B |
| Bring to P50 | 45.1B |
| Bring to P75 | 258.8B |
| Budget-Constrained Allocation | 7.2B |

### Analysis Focus
- Compensation investment estimation
- Payroll impact analysis
- Budget allocation simulation
- Funded vs unfunded adjustment comparison

### Key Insight
Completely closing market gaps would require significant payroll investment. This demonstrates how compensation planning involves balancing:
- Market competitiveness
- Employee fairness
- Financial sustainability

A full market adjustment strategy may not always be feasible within a single review cycle.

---

## 4. Performance Ratings Analysis

This section evaluates employee performance outcomes across different job levels and business functions.

### Metrics Included
- Calibration Scores
- Final Performance Ratings
- Key Player Analysis

### Analysis Focus
- Performance distribution consistency
- Talent identification
- Compensation-performance relationship

### Key Insight
Performance outcomes varied across job levels and functions, reinforcing how compensation decisions are often closely tied to both talent evaluation and workforce planning strategies.

---

## 5. Merit Increase & Year-End Review Analysis

This section analyzes salary adjustments distributed during the year-end review process.

### Key Metrics
- Average Merit Increase: **6.33%**
- Budget Utilization: **5.47%**
- Merit Increase Allocation: **68.88%**

### Additional Findings
- Key Player Avg Merit: **6.40%**
- Player Avg Merit: **6.31%**
- Compa ratios improved after review cycles

### Analysis Focus
- Salary increase distribution
- Compensation effectiveness
- Budget utilization efficiency
- Post-review salary positioning

### Key Insight
Salary increases improved overall compensation positioning, but not all market gaps and internal equity challenges were fully resolved. This highlights that compensation planning requires long-term structural strategy rather than one-time adjustments.

---

# Key Business Insights

## 1. Internal Pay Equity Still Shows Imbalance
While overall compensation positioning appeared competitive, salary distribution remained uneven across several job levels.

Some employees were already above salary range maximums while others still remained below minimum positioning.

This suggests:
- Potential salary compression risks
- Internal equity concerns
- Need for salary structure review

---

## 2. Specialist & Manager Groups Require More Attention
Specialist and manager populations showed the highest market gaps versus external benchmarks.

Potential business impact:
- Increased retention risk
- Higher replacement cost
- Reduced external market competitiveness

---

## 3. Compensation Planning Has Major Financial Impact
Scenario simulations demonstrated that market alignment strategies can significantly impact payroll budgets.

This reinforces how compensation planning is both:
- an HR decision,
- and a financial planning decision.

---

## 4. Merit Increases Alone Cannot Fully Solve Compensation Gaps
Although merit increases improved compa ratios after year-end review, some structural market gaps still remained.

This suggests organizations may need:
- phased compensation strategies,
- market catch-up planning,
- and long-term workforce investment approaches.

---

# Recommendations & Opportunities

Based on the analysis, several opportunities could be explored:

## Compensation Strategy
- Prioritize market catch-up for specialist and manager populations
- Review employees significantly above salary range maximums
- Monitor salary compression risks across lower job levels

## Workforce Planning
- Build phased compensation adjustment strategies
- Align promotion and merit budgets with market gap analysis
- Improve budget forecasting for salary review cycles

## HR Analytics Enhancements
Potential future improvements include:
- Attrition prediction modeling
- Retention risk analysis
- External salary benchmark integration
- Predictive workforce planning
- Automated ETL pipelines

---

# Key Learnings

This project became one of the most meaningful parts of my 2025 learning journey because it allowed me to combine my HR domain expertise with data analytics and business intelligence skills.

## Technical Learnings
- Building realistic synthetic datasets requires strong business understanding
- HR compensation modeling can become highly complex
- DAX calculations are critical in compensation analytics
- Dashboard storytelling is just as important as visualization design

## Business Learnings
- Compensation analysis is not only about payroll numbers
- Salary decisions influence retention, fairness, and employee engagement
- Workforce planning requires balancing market competitiveness with financial constraints

## Personal Growth
This project helped me improve significantly in:
- Data storytelling
- Power BI dashboard development
- HR analytics thinking
- Compensation strategy analysis
- Translating business questions into measurable KPIs

---

# Final Reflection

This project represents more than just a dashboard.

It reflects my journey of exploring Data Analytics and Business Intelligence while continuing to leverage my HR domain expertise.

Through this project, I gained a deeper understanding of how data can support strategic HR decisions and create meaningful business impact.

I look forward to continuing building projects that combine:
- HR Analytics
- Compensation Strategy
- Workforce Planning
- Business Intelligence
- Data Storytelling
