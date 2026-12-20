# Transportation & Logistics Operations Analytics (Power BI)

An end-to-end **Power BI** business intelligence solution developed as a capstone project for the **TS Academy Data Analytics Program**. This project integrates **14 separate datasets** into a structured data model to evaluate financial performance, fleet efficiency, fuel costs, delivery reliability, customer concentration, and driver safety across **300 vehicles** and **85K completed trips**.

---

## 📊 Dashboard Preview
*(Upload your Power BI screenshots into an `/assets` folder and link them here, e.g., `![Executive Overview](assets/overview.png)`)*

---

## 🎯 Project Objectives
The goal was to move beyond isolated charts and build a unified analytical model capable of answering core operational questions:
- How profitable is the current fleet, and where are the biggest cost drivers?
- Which trucks and routes are dragging down on-time delivery and maintenance budgets?
- How concentrated is revenue across the customer base?
- Where do safety risks sit, and how many incidents are preventable?

---

## 🛠️ Tools & Technical Workflow
- **Tools:** Microsoft Power BI, Power Query, DAX
- **Workflow:**
  1. **Data Cleaning & Transformation:** Standardized, cleaned, and validated 14 raw datasets in Power Query.
  2. **Data Modeling:** Integrated all 14 sources into a relational data model with properly defined table relationships.
  3. **Feature & Metric Engineering:** Built calculated columns and custom DAX measures for revenue, profit, fuel efficiency, on-time delivery rates, maintenance costs, and incident tracking.
  4. **Dashboard Design:** Created interactive report pages tailored for executive and operational decision-makers.

---

## 📈 Key Operational Insights

| Metric | Value | Business Implication |
| :--- | :--- | :--- |
| **Total Revenue** | **$262.53M** | Strong top-line volume across the active fleet |
| **Total Profit** | **$159.60M** | Healthy overall margin, with room to reduce operating drag |
| **Fuel Cost** | **$95.59M** | Largest single operating expense and primary cost-saving lever |
| **On-Time Delivery Rate** | **55.67%** | Significant gap in delivery reliability and scheduling |
| **Completed Trips** | **85K** | Across a fleet of **300 vehicles** |
| **Safety Incidents** | **170 total** | Includes **64 preventable incidents**, pointing to training gaps |

**Additional Findings:**
- **Customer Concentration:** A small group of customers accounts for a disproportionately large share of total revenue, presenting both growth potential and concentration risk.
- **Asset & Driver Outliers:** Specific trucks drove elevated maintenance expenses, while safety incidents clustered around particular drivers.

---

## 💡 Recommendations
1. **Optimize Route Planning & Scheduling:** Address the 55.67% on-time rate by tightening dispatch schedules and reviewing recurring route bottlenecks.
2. **Reduce Fuel Expenditure:** Target the $95.59M fuel spend through idle-time monitoring and eco-driving coaching.
3. **Preventive Maintenance Reviews:** Audit high-maintenance trucks to decide between preventive servicing schedules and fleet replacement.
4. **Targeted Safety Training:** Use driver-level incident data (focusing on the 64 preventable incidents) to prioritize coaching and safety monitoring.
5. **Manage Customer Concentration:** Protect and expand high-value accounts while building strategies to diversify revenue across mid-tier customers.

---

## 📁 Suggested Repository Structure
```text
logistics-operations-powerbi-dashboard/
├── assets/                 # Dashboard screenshots / GIF walkthrough
├── dashboard/              # .pbix file (if data is shareable/anonymized)
└── README.md               # Project documentation & insights
