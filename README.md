# Customer Churn Analysis | Power BI

A customer churn analysis for **Databel**, a fictitious telecom provider, built in **Power BI**. The goal is to discover **why customers are leaving** and to recommend how the company can keep them.

![Churn Analytics Overview dashboard](images/dashboard.png)

> **Data note:** the dataset is fictitious and comes from a data analysis diploma (graduation project). The raw data file is not included in this repository.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Problem](#business-problem)
3. [Dataset](#dataset)
4. [Tools and Skills](#tools-and-skills)
5. [Repository Structure](#repository-structure)
6. [Analysis Workflow](#analysis-workflow)
7. [Data Model and DAX](#data-model-and-dax)
8. [The Dashboard](#the-dashboard)
9. [Key Insights](#key-insights)
10. [Recommendations for the Client](#recommendations-for-the-client)
11. [Limitations and Next Steps](#limitations-and-next-steps)
12. [How to Use This Project](#how-to-use-this-project)
13. [Author](#author)

---

## Project Overview

Databel is losing customers and wants to know why. This project follows the full analysis flow:

```
Data check  →  Explore data  →  Analyze and visualize  →  Dashboard  →  Communicate insights
```

**Headline numbers:** about **6,700 customers**, of which about **1,800 churned**, a churn rate of **26.86%**. Average monthly charge is **$31** and total charges are about **$7M**.

---

## Business Problem

> **Churn rate = customers lost ÷ total number of customers**
> (for example, 10 lost out of 100 customers is a 10% churn rate)

There are several ways to define churn, and the definition depends on the industry and revenue model. In this project, a customer counts as churned when the `Churn Label` column is **Yes**.

Questions the analysis answers:

- What is the overall churn rate, and how many customers were lost versus retained?
- What reasons and categories do churned customers give?
- Which customer segments churn the most (age group, state, contract type)?
- Is customer service experience linked to churn?
- How important is price compared with competitors and service quality?

---

## Dataset

| Characteristic | Description |
|---|---|
| Provider | Databel, a fictitious telecom company |
| Structure | One big table with 29 columns |
| Grain | One row per customer |
| Type | Snapshot of the database at a specific moment in time |

**Main field groups**

| Group | Example columns |
|---|---|
| Customer and demographics | Customer ID, Age, Age (bins), Gender, Senior, Under 30, State, Group, Number of Customers in Group |
| Churn | Churn Label, Churn Category, Churn Reason, Churned |
| Contract and billing | Contract Type, Payment Method, Monthly Charge, Total Charges, Account Length (in months) |
| Plans and services | Unlimited Data Plan, Intl Plan, Intl Active, Device Protection & Online Backup |
| Usage | Local Calls, Local Mins, Intl Calls, Intl Mins, Avg Monthly GB Download |
| Extra charges | Extra Data Charges, Extra International Charges |
| Service | Customer Service Calls |

---

## Tools and Skills

| Area | Tools / techniques |
|---|---|
| Data preparation | Power BI (Power Query), data checks, data types, grouping (age bins) |
| Modeling | Power BI data model, a dedicated `_Measures` table |
| Calculations | DAX: a calculated column and measures for churn rate, churned and retained customers |
| Visualization | Interactive report, slicers, KPI cards, area, donut, bar, combo and map visuals |
| Communication | Insights and recommendations written for a business audience |

---

## Repository Structure

```
databel-churn-analysis-powerbi/
│
├── Databel_Churn_Dashboard.pbix     # Power BI report
├── dax/
│   └── measures.dax                 # Calculated column and measures
├── images/
│   ├── dashboard.png                # Final dashboard
│   └── data_model.png               # Model view (optional)
└── README.md
```

---

## Analysis Workflow

### 1. Data check

The dataset was provided as part of the diploma and was ready for analysis, so it was used without cleaning transformations. I reviewed the metadata sheet and the field list to understand each of the 29 columns (customer demographics, contract and billing, plans, usage, extra charges and churn fields).

The only preparation step was creating a `Churned` column that converts `Churn Label` into a number (Yes = 1, No = 0). This makes it possible to count and average churn in any visual, and it is the basis of the churn measures. All calculations are kept in a separate `_Measures` table.

### 2. Explore the data

I started with the overall picture: about 6,700 customers and a churn rate of 26.86%. Then I looked at how customers are distributed by age group, number of customer service calls and churn category, and compared churn rates across segments. The first patterns that stood out:

- Churn rises sharply as the number of customer service calls increases.
- Competitors are the largest churn category.
- Churn is higher among older age groups.

### 3. Analyze and visualize
Churn was analyzed by customer service calls, churn category, churn reason, state and age group, with slicers for contract type, group and state.

### 4. Dashboard
A one-page report, **Churn Analytics Overview**, with KPI cards and five visuals (see below).

### 5. Communicate insights
Findings are summarized in the insights and recommendations sections of this README.

---

## Data Model and DAX

The model contains the customer table (`Databel - Data`) and a separate `_Measures` table that holds the calculations.

### How churn is counted

The `Churn Label` column holds **Yes** or **No**. A calculated column, `Churned`, converts it to a number (**Yes = 1, No = 0**). Summing that column gives the number of churned customers, and retained customers are the total customers minus the churned ones.

```dax
-- Calculated column
Churned = IF ( 'Databel - Data'[Churn Label] = "Yes", 1, 0 )

-- Measures
Total Customers        = COUNTROWS ( 'Databel - Data' )
Churned Customers      = SUM ( 'Databel - Data'[Churned] )
Retained Customers     = [Total Customers] - [Churned Customers]
Churn Rate             = DIVIDE ( [Churned Customers], [Total Customers] )
Average Monthly Charge = AVERAGE ( 'Databel - Data'[Monthly Charge] )
Total Charge           = SUM ( 'Databel - Data'[Total Charges] )
```

The full file is in [`dax/measures.dax`](dax/measures.dax).

Using a 1/0 column keeps the logic simple: the same `Churned` field can be summed or averaged in any visual, and the average of it is the churn rate for any segment.

---

## The Dashboard

![Churn Analytics Overview dashboard](images/dashboard.png)

| Zone | Content |
|---|---|
| Filters | Contract Type, Group and State slicers |
| KPI cards | Total Charge, Average Monthly Charge, Churn Rate, Churned Customers, Retained Customers, Total Customers |
| Churn Rate by Customer Service Calls | Area and line chart, 0 to 5 calls |
| Churned Customers by Churn Category | Donut chart |
| Churn Rate by State | Filled map |
| Churned Customers by Churn Reason | Ranked bar chart |
| Total Customers and Churn Rate by Age (bins) | Columns for customers and a line for churn rate |

All visuals react to the slicers, so any segment can be examined on its own.

---

## Key Insights

**1. More than one in four customers left.**
The churn rate is **26.86%**: about 1,800 customers churned and about 4,900 stayed.

**2. Customer service calls are the strongest warning sign.**
Churn rises sharply with the number of service calls: **8.9%** with no calls, **31.3%** with one call, **36.6%** with two, and **87.5%** with three. Customers with four or more calls churn almost without exception (99.7% to 100%).

**3. Competitors are the main reason customers leave.**
**44.8%** of churned customers left for a competitor. Attitude (16.0%), dissatisfaction (15.9%), price (11.1%) and other reasons (10.6%) follow.

**4. Service experience matters more than price.**
Attitude and dissatisfaction together account for about **32%** of churn, nearly three times the share of price (**11%**). Among individual reasons, support-staff attitude is the largest non-competitor reason (203 customers).

**5. Older customers churn more.**
Churn is roughly 20% to 26% for most age groups up to 60, then rises to about 33% at 65, about 40% for ages 70 to 80, and about 50% at 85. The 65+ groups contain about 1,250 customers.

**6. California stands out on the map.**
It is the darkest state in the churn-rate map, so it deserves a closer look.

---

## Recommendations for the Client

| # | Recommendation | Evidence | Expected impact |
|---|---|---|---|
| 1 | **Intervene after the second service call**: escalate to a senior agent and follow up until the issue is resolved | Churn jumps from 36.6% at two calls to 87.5% at three | Stops customers before they reach the point of no return |
| 2 | **Improve first-call resolution** so customers do not need repeat calls | Churn climbs with every extra call | Fewer repeat calls and fewer lost customers |
| 3 | **Train support staff on communication and attitude** | Attitude is 16.0% of churn, and the top non-competitor reason | Reduces churn that is fully within the company's control |
| 4 | **Build retention offers against competitors** (counter-offers, win-back and loyalty deals), based on the specific competitor reasons customers give | Competitors account for 44.8% of churn | Targets the largest single cause |
| 5 | **Use targeted, not broad, price discounts** | Price explains only 11.1% of churn | Protects revenue by discounting only where price is the real issue |
| 6 | **Create a dedicated retention program for customers aged 65 and over** (simpler plans, assisted support) | Churn about 33% to 50% in these groups | Reduces churn in the highest-risk age segment |
| 7 | **Investigate California** for local network, competitor or service issues | Highest churn rate on the map | Finds a regional root cause |

**Scale of the opportunity:** every **1 percentage point** reduction in churn keeps about **67 customers** (1% of roughly 6,700).

---

## Limitations and Next Steps

**Limitations**
- Fictitious dataset, so findings illustrate the method and are not conclusions about a real company.
- The data is a single snapshot, so changes over time cannot be measured.
- Relationships between fields show association, not proof of cause. For example, customers may call service because they are already unhappy.
- Age-group churn values are read from the chart and are approximate.

**Next steps**
- Add a **revenue lost to churn** measure (total charges of churned customers) to complete the "Revenue Impact" part of the report.
- Show the number of customers in each service-call group, to confirm how many are in the high-risk groups.
- Build a churn-risk score to flag customers likely to leave.
- Track retention campaign results against these insights.

---

## How to Use This Project

1. Download `Databel_Churn_Dashboard.pbix` and open it in **Power BI Desktop** (free).
2. Use the slicers (Contract Type, Group, State) to explore churn by segment.
3. Inspect the logic in **Transform data** (Power Query), the **Model** view and the measures in the `_Measures` table.

---

## Author

**Hany Abdelkarim**

- GitHub: https://github.com/HanyElnahas
- LinkedIn: www.linkedin.com/in/hany-hassan-53787267
