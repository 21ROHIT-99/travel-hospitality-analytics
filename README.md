# Logistics & Fleet Operations Analytics (SQL)

## Project Overview
This repository contains end-to-end SQL queries and database views built for a trucking and freight logistics database. The analysis evaluates route profitability, fleet availability, driver safety performance, strict trip-level On-Time Delivery (OTD), truck maintenance breakdowns, and customer profitability to support fleet operations and BI dashboarding.

## Database Schema Covered
The scripts query and join 12 core tables:
- **Fact Tables:** `trips`, `loads`, `fuel_purchases`, `delivery_events`, `safety_incidents`, `maintenance_records`
- **Aggregated Fact Tables:** `driver_monthly_metrics`, `truck_utilization_metrics`
- **Dimension Tables:** `routes`, `trucks`, `drivers`, `customers`

## Core Business Use Cases & Script Breakdown

### 1. Route Profitability Analysis
Identifies the highest-margin freight lanes after accounting for trip fuel expenses.
- **Top 20 Profitable Trips (`route_profit_analysis`):** Joins `fuel_purchases`, `trips`, `loads`, and `routes` inside a CTE to calculate net profit (`revenue - fuel cost`) by origin, destination, transit days, and load type.

### 2. Fleet Usability & Terminal Readiness
Tracks active truck availability across the fleet and by home terminal.
- **Terminal Breakdown:** Uses conditional aggregation to count active, maintenance, and inactive trucks per `home_terminal` and compute usability percentages.
- **Overall Usability KPI (`truck_usability_matrix`):** Calculates total vehicles, active vehicles, and overall fleet usability percentage.

### 3. Driver Safety Performance & Experience Cohorts
Evaluates safety incidents and at-fault rates fairly across driver experience levels.
- **Driver & Cohort Analysis:** Progresses from individual incident counts to normalized `avg_incidents_per_driver` by `years_experience` using `LEFT JOIN` so incident-free drivers are included.
- **Experience Tiers CTE (`DriverTiers`):** Groups drivers into `0-1 Years`, `2-4 Years`, and `5+ Years` tiers to compare incident frequency across experience brackets.

### 4. On-Time Delivery (OTD) & Monthly Trip Status
Monitors SLA compliance at both the stop/trip level and monthly trend level.
- **Strict Trip-Level OTD (`on_time_delivary`):** Marks a trip as on time only when zero stops are late (`0`) or missing (`NULL`), then computes overall on-time trip percentage.
- **Weighted Fleet OTD (`on_time_delivary_rate`):** Calculates the trip-weighted fleet on-time delivery percentage from `driver_monthly_metrics`.
- **Monthly Delivery Trends (`trip_status_by_month`):** Tracks monthly on-time vs. delayed delivery counts using `DATE_FORMAT(COALESCE(actual_datetime, scheduled_datetime), '%Y-%m')`.

### 5. Truck Maintenance, Breakdowns & Downtime
Pinpoints costly vehicle model years and high-breakdown trucks eroding fleet uptime.
- **Model Year Cost Analysis (`truck_manitaince_analysis`):** Aggregates average maintenance costs by `model_year` and incident count.
- **High-Breakdown Watchlist (`truck_utilazation_rate`):** Filters `truck_utilization_metrics` using `HAVING avg_monthly_events > 0.83` to isolate trucks performing worse than the fleet average, along with total repair costs and downtime hours.
- **Total Cost Checks:** Summarizes overall maintenance spend across `truck_utilization_metrics` and `maintenance_records`.

### 6. Customer Revenue Potential & Realized Profitability
Compares client growth potential against actual net profit generated.
- **Top Potential Accounts:** Ranks customers by `annual_revenue_potential` and `customer_type`.
- **Customer Net Profit (`profit_genrated_from_custmers`):** Joins `customers`, `loads`, `trips`, and `fuel_purchases` to compare annual revenue potential against realized net profit.

### 7. Driver Productivity & Mileage Output
Tracks fleet distance metrics and ranks top-performing drivers each month.
- **Fleet Mileage KPI (`total_distance`):** Calculates total, average, and maximum miles achieved.
- **Monthly Driver Leaderboard:** Ranks drivers within each month by `trips_completed` using `DENSE_RANK() OVER (PARTITION BY month ORDER BY trips_completed DESC)`.
