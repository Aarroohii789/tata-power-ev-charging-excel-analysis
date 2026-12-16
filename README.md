# Tata Power — EV Charging Infrastructure Analysis

An Excel dashboard project evaluating the performance, profitability, and expansion potential of Tata Power's electric vehicle charging infrastructure across districts.

## Business context

Tata Power operates EV charging infrastructure across multiple districts in India. Senior management, strategy teams, and operations managers need a decision-ready view of charging demand, station utilisation, customer behaviour, and financial ROI to guide investment, pricing, and expansion decisions.

As a Data Analyst, the objective was to build a **4-page Excel dashboard** combining operational data, customer usage, and financial ROI metrics.

## Dashboard pages (4)

### Page 1 — Business & Usage Overview
Tracks charging demand evolution, station capacity against growing demand, and charging behaviour by time of day.

**KPIs:** Total charging sessions, total energy consumed (kWh), total revenue, active customers, average revenue per session, average kWh per session.

### Page 2 — Station Utilization & Operational Efficiency
Identifies overutilised stations needing capacity expansion and underutilised stations needing operational improvement. Analyses plug usage and load distribution across districts/stations.

**KPIs:** Sessions per station, average utilisation (sessions per plug), plugs count vs actual usage, average kWh per station, district-wise station density, sessions-per-plug ratio.

### Page 3 — Customer & Demand Behaviour
Segments customers by income tier, EV model, and battery capacity to find high-potential but low-engagement groups.

**KPIs:** Unique customers, sessions per customer, average kWh per customer, revenue per customer, usage by income tier, usage by car model and battery capacity.

### Page 4 — Financial Performance & Expansion Strategy (ROI Focus)
Evaluates district/project ROI, payback period, CAPEX/land lease/infrastructure impact, and priority locations for new deployment based on demand and ROI.

**KPIs:** Total CAPEX per project, annual revenue and EBITDA, payback period (with/without subsidy), 5-year ROI %, existing stations vs projected EVs, demand-supply gap, priority tier classification.

Full brief: [`docs/business-questions.md`](docs/business-questions.md)

## Key insights

- Charging demand shows a **positive growth trend**; revenue growth closely follows charging activity.
- Customer participation remains consistently high, with **peak-hour charging concentrated in specific time periods**.
- Utilisation varies significantly across stations; some stations operate at much higher capacity than others.
- High-utilisation locations may need additional charging infrastructure, while underperforming stations need operational improvement.
- District-wise differences show **uneven distribution of charging demand**.
- Customer segments show distinct charging patterns; certain income groups contribute significantly more revenue.
- Battery capacity and EV model influence charging frequency and energy consumption.
- Recommended strategy: expand high-demand districts, improve underperforming stations, introduce loyalty/subscription plans, use off-peak incentives, and explore dynamic pricing.

## Tools & skills demonstrated

- **Microsoft Excel** dashboard design (4 dashboard pages)
- KPI definition and business metrics
- Pivot-style summaries and visualisations
- Operational efficiency and utilisation analysis
- Customer segmentation and demand analysis
- Financial analysis: CAPEX, EBITDA, payback period, ROI
- Expansion strategy and executive recommendations

## Repository contents

```text
.
├── dashboard/
│   └── excel.milestone_project.xlsx              # Final Excel dashboard workbook
├── reports/
│   └── Tata-Power-EV-Charging-Infrastructure-Analysis.pdf
├── docs/
│   ├── business-questions.md
│   └── key-findings.md
├── README.md
├── LICENSE
└── .gitignore
```

## View the project

- Excel workbook: [`dashboard/excel.milestone_project.xlsx`](dashboard/excel.milestone_project.xlsx)
- Submitted report: [`reports/Tata-Power-EV-Charging-Infrastructure-Analysis.pdf`](reports/Tata-Power-EV-Charging-Infrastructure-Analysis.pdf)

## Author

**Arohi Sharma**  
Data Analyst
