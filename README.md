# ⚡ VoltGrid India — EV Charging Network Analytics Dashboard (MS Excel)

![VoltGrid EV Charging Dashboard](dashboard_preview.png)

## 📌 Project Overview
An end-to-end interactive **Microsoft Excel BI Dashboard** built to analyze **2,500 EV charging sessions** across **12 Indian states and 13 major cities** for FY 2025. Instead of standard e-commerce datasets, this project focuses on India's fast-growing Electric Vehicle (EV) infrastructure—tracking revenue streams, charger utilization, operator ratings, and regional demand patterns.

---

## 🎯 Business Objectives
- Monitor core network KPIs: Revenue, Station Ratings, Average Session Value, Energy Dispensed (kWh), and Session Volume.
- Compare revenue contribution between **DC Fast Chargers** and **AC Standard Chargers**.
- Identify high-performing states, top cities, and seasonal/monthly demand trends.
- Spot service quality gaps across hub operators to guide maintenance priorities.

---

## 📊 Key Metrics & Insights (FY 2025)
| KPI | Value |
| :--- | :--- |
| **Total Revenue** | ₹8,67,851.79 |
| **Total Charging Sessions** | 2,500 |
| **Total Energy Dispensed** | 48,206 kWh |
| **Average Session Value** | ₹347.14 |
| **Average Station Rating** | 4.35 / 5.0 |

### 🔍 Actionable Findings
1. **DC Fast Chargers Drive Revenue:** DC Fast Chargers generate **~81% (₹6.99L)** of total network revenue despite mixed vehicle adoption, while AC Standard Chargers contribute **~19% (₹1.69L)**.
2. **Geographic Concentration:** **Maharashtra (₹221K)**, **Karnataka (₹150K)**, and **Delhi (₹98K)** lead state-wise revenue. At the city level, **Bengaluru (₹150K)** and **Mumbai (₹133K)** are the top revenue hubs.
3. **Q4 Festive & Weekend Surge:** Demand dips slightly during monsoon months and peaks strongly in **Oct–Dec**, with noticeably higher charging volume on weekends (Fri–Sun).
4. **Operator Performance Gap:** **VoltGrid Express (4.57)** and **MetroVolt Stations (4.49)** consistently earn top customer ratings, whereas **HighwayCharge Co (3.99)** lags behind—highlighting an immediate need for uptime and maintenance audits along highway corridors.

---

## 🛠️ Excel Techniques & Architecture Used
- **Structured Data Layer:** Normalized 19-column dataset converted into an official Excel Table (`EV_Charging_Data`) for dynamic scaling.
- **Pivot Backend:** 6 dedicated Pivot Tables powering KPIs, trends, Top-N filters, and state-level breakdowns (`Pivot_Backend` sheet).
- **Dynamic KPI Cards:** Custom rounded cards with formula-linked live values (bypassing `GETPIVOTDATA` restrictions).
- **Interactive India Map:** Built using a dynamic Pivot-linked Helper Range connected to Excel's Filled Map visual.
- **Live Linked Picture Heatmap:** State-wise performance table styled with Conditional Formatting Color Scales and embedded as a live Linked Picture for clean layout control.
- **Custom Dark-Themed Slicers & Navigation:** Custom-styled slicers linked via `Report Connections` across all Pivot Tables, paired with multi-sheet navigation hyperlinks.

---

## 💡 Business Recommendations
- **Expand DC Fast Infrastructure:** Prioritize installing additional DC Fast chargers in Bengaluru, Mumbai, and Pune where 4-wheeler & commercial fleet demand is highest.
- **Audit Highway Operators:** Investigate downtime, queue wait times, and charger faults at **HighwayCharge Co** stations to bring ratings above 4.30.
- **Off-Peak Pricing Campaigns:** Introduce discounted AC/DC tariff slots on weekday mornings to balance load away from peak weekend traffic.

---

## 🚀 How to Use
1. Download `VoltGrid_EV_Charging_India_Dashboard.xlsx` from this repository.
2. Open in **Microsoft Excel (2019 / 2021 / Microsoft 365)** and click **Enable Content** if prompted.
3. Use the left sidebar filters and quick-view navigation buttons to explore the data interactively.
