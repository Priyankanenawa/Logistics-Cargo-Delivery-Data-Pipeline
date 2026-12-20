# Logistics-Cargo-Delivery-Data-Pipeline
End-to-end Logistics Data Pipeline using Databricks, PySpark, Delta Lake, and Spark SQL

Logistics & Cargo Delivery Data Pipeline

An end-to-end Data Engineering ETL pipeline built in Databricks using PySpark, Delta Lake, and Spark SQL implementing a Medallion Architecture (Bronze, Silver, Gold) to process and analyze 25,000 logistics shipment records.

Tech Stack

• Platform: Databricks
• Processing: PySpark (Python)
• Storage & Architecture: Delta Lake (ACID-compliant tables), Medallion Architecture
• Analytics: Spark SQL

Pipeline Architecture

1. Bronze Layer (workspace.default.logistics_bronze): Ingested 25,000 raw logistics shipment records as-is into an ACID-compliant Delta table to preserve raw historical data.
2. Silver Layer (workspace.default.logistics_silver):
	• Validated schema and performed deduplication checks across 25,000 rows (0% duplicates detected).
	• Handled missing (NULL) values across numeric and categorical columns (distance_km, package_weight_kg, delivery_cost, weather_condition).
	• Standardized categorical text formatting (Title Case) and rounded delivery cost metrics to 2 decimal places.
3. Gold Layer (workspace.default.logistics_gold_partner_kpi): Built aggregated, business-ready Delta tables tracking total shipments, delayed deliveries, average delivery cost, and customer ratings across delivery partners and regions.
4. Business Reporting (Spark SQL): Authored analytical SQL queries on curated Delta tables to evaluate cargo type revenue, route efficiency, and delivery mode performance.
