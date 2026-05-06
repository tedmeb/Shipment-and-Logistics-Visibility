# Shipment & Logistics Visibility Analytics
### End-to-End Business Intelligence & SQL Project

This project provides a complete Business Intelligence case study focused on shipment tracking, logistics visibility, carrier performance, and supply-chain analytics. It demonstrates SQL data modeling, ETL logic, KPI engineering, and BI dashboard development using DAX.

---

## Project Overview

Modern logistics operations require real-time visibility into shipments, delays, carrier performance, and delivery accuracy.  
This project simulates a mid-size logistics company that wants to:

- Track shipments from origin to destination  
- Monitor delays and exceptions  
- Measure carrier performance  
- Improve on-time delivery  
- Reduce transit variability  
- Provide operational dashboards for managers  

This repository includes:

- SQL scripts for data cleaning, modeling, and KPI queries  
- Database schema (star schema)  
- DAX measures for Power BI  
- Business requirements and KPIs  
- Dashboard design structure  

---

## Repository Structure

```
shipment-logistics-visibility/
│
├── data/
│   ├── raw/
│   │   ├── shipments.csv
│   │   ├── carriers.csv
│   │   ├── locations.csv
│   │   └── tracking_events.csv
│   └── cleaned/
│       ├── fact_shipments.csv
│       ├── dim_carriers.csv
│       ├── dim_locations.csv
│       └── fact_tracking_events.csv
│
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_data_cleaning.sql
│   ├── 03_dimensional_model.sql
│   ├── 04_kpi_queries.sql
│   └── 05_ad_hoc_analysis.sql
│
├── dax/
│   ├── shipment_kpis.dax
│   ├── carrier_performance.dax
│   └── date_table.dax
│
├── docs/
│   ├── business_requirements.md
│   ├── data_dictionary.md
│   └── dashboard_mockups/
│
└── README.md
```

---

# Database Schema (Star Schema)

## Fact Table: fact_shipments

| Column | Description |
|--------|-------------|
| shipment_id | Unique shipment identifier |
| carrier_id | Foreign key to carrier |
| origin_id | Foreign key to origin location |
| destination_id | Foreign key to destination location |
| ship_date | Date shipped |
| expected_delivery_date | SLA delivery date |
| actual_delivery_date | Actual delivery date |
| weight | Shipment weight |
| status | Delivered, In-Transit, Exception |
| transit_days | Calculated transit duration |

## Fact Table: fact_tracking_events

| Column | Description |
|--------|-------------|
| event_id | Unique tracking event |
| shipment_id | Foreign key |
| event_timestamp | Scan timestamp |
| event_type | Departed, Arrived, Delay, Exception |
| location_id | Foreign key |

## Dimensions

- dim_carriers  
- dim_locations  
- dim_date  

---

# Sample SQL Code

## 1. Create Tables

```sql
CREATE TABLE shipments (
    shipment_id INT PRIMARY KEY,
    carrier_id INT,
    origin_id INT,
    destination_id INT,
    ship_date DATE,
    expected_delivery_date DATE,
    actual_delivery_date DATE,
    weight DECIMAL(10,2),
    status VARCHAR(50)
);
```

## 2. Data Cleaning

```sql
UPDATE shipments
SET actual_delivery_date = NULL
WHERE actual_delivery_date < ship_date;

UPDATE shipments
SET status = UPPER(status);
```

## 3. Build Fact Table

```sql
SELECT 
    s.shipment_id,
    s.carrier_id,
    s.origin_id,
    s.destination_id,
    s.ship_date,
    s.expected_delivery_date,
    s.actual_delivery_date,
    DATEDIFF(day, s.ship_date, s.actual_delivery_date) AS transit_days,
    s.weight,
    s.status
INTO fact_shipments
FROM shipments s;
```

## 4. KPI Queries

### On-Time Delivery Percentage

```sql
SELECT 
    (SUM(CASE WHEN actual_delivery_date <= expected_delivery_date THEN 1 END) * 100.0) 
    / COUNT(*) AS on_time_delivery_pct
FROM fact_shipments;
```

### Average Transit Days

```sql
SELECT AVG(transit_days) AS avg_transit_days
FROM fact_shipments;
```

---

# DAX Measures (Power BI)

### On-Time Delivery Percentage

```DAX
OnTime Delivery % =
DIVIDE(
    CALCULATE(COUNTROWS(fact_shipments),
        fact_shipments[actual_delivery_date] <= fact_shipments[expected_delivery_da
