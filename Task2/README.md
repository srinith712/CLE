# PySpark ETL Pipeline & Performance Optimization

## 1. Overview

This project focuses on building a large-scale ETL pipeline using PySpark and Databricks. The NYC Yellow Taxi Trip dataset is used to practice data profiling, cleaning, transformation, data modelling, partitioned storage and Spark performance optimization.

The pipeline processes millions of taxi trip records and converts raw data into structured analytical datasets using fact and dimension tables.

## 2. Objectives

- Process a dataset containing more than one million records.
- Perform data profiling to understand data quality and structure.
- Clean and transform raw data using PySpark.
- Create fact and dimension tables for analytical purposes.
- Store processed data in partitioned Parquet format.
- Compare regular joins and optimized broadcast joins.
- Analyze Spark execution using the Spark UI.

## 3. Technologies Used

- Python
- PySpark
- Apache Spark
- Databricks
- Parquet
- Spark UI

## 4. Dataset

**NYC Yellow Taxi Trip Records – January 2024**

Source: [NYC Taxi & Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

The dataset contains millions of taxi trip records with information about pickup and drop-off times, passenger counts, trip distances, fares, tips, payment methods and pickup/drop-off locations.

Input format: Parquet

## 5. Implementation

### Step 1 – Data Ingestion

Loaded the January 2024 NYC Yellow Taxi dataset into a PySpark DataFrame using Databricks.

Inspected the dataset using:
- `count()` to identify the total number of records.
- `show()` to preview the data.
- `printSchema()` to understand the column names and data types.

### Step 2 – Data Profiling

Performed initial data analysis to understand the quality and structure of the dataset.

Operations included:
- Identifying null values in each column.
- Checking column data types.
- Generating descriptive statistics.
- Analyzing categorical distributions such as vendor and payment types.
- Examining numerical distributions of trip distance, fare and total amount.

### Step 3 – Data Cleaning

Applied data cleaning operations to improve data quality.

- Removed duplicate records using `dropDuplicates()`.
- Filtered records with missing essential values.
- Removed invalid or negative trip distances.
- Filtered invalid fare and total amounts.
- Removed records where drop-off time was earlier than or equal to pickup time.
- Filtered implausible trip durations and average speeds.

### Step 4 – Data Transformation

Created additional columns using PySpark functions.

Derived columns included:
- `pickup_date`
- `pickup_year`
- `pickup_month`
- `trip_duration_minutes`
- `average_speed_mph`

These transformations helped prepare the dataset for further analysis.

### Step 5 – Fact and Dimension Tables

Applied basic dimensional modelling concepts to organize the processed data.

**Fact Tables**

1. `fact_trips` – Contains individual trip details, distances, durations, fares, tips and payment information.
2. `fact_daily_summary` – Contains daily aggregated metrics such as total trips, passengers, distance, fares, tips, revenue and average trip duration.

**Dimension Tables**

1. `dim_vendor` – Contains vendor IDs and their corresponding vendor names.
2. `dim_payment_type` – Contains payment type IDs and their descriptions.

### Step 6 – Partitioned Parquet Storage

Stored the processed datasets in Parquet format.

The `fact_trips` table was partitioned using `pickup_date` to organize records by date and improve the efficiency of date-based queries.

The remaining analytical tables were also stored as Parquet datasets.

### Step 7 – Join Performance Optimization

Compared two join strategies using the large trip fact table and the smaller payment dimension table.

**Regular Join**

- Used a Sort-Merge Join hint to request a regular shuffle-based join strategy.
- Examined the execution plan.
- Observed shuffle and sorting operations.

**Broadcast Join**

- Used PySpark's `broadcast()` function on the smaller payment dimension table.
- Examined the Broadcast Hash Join execution plan.
- Studied how broadcasting a small table can reduce data shuffling on the larger side.

### Step 8 – Spark UI Analysis

Used the Spark UI to understand how Spark executes DataFrame operations.

Analyzed:
- Jobs and stages.
- Number of tasks.
- DAG visualization.
- Physical execution plans.
- Shuffle read and shuffle write metrics.
- Execution time.

Compared the regular join and broadcast join to understand the impact of join optimization.

## 6. Project Structure

```text
Task_2_NYC_Taxi_ETL/
│
├── notebooks/
│   └── NYC_Taxi_ETL_Pipeline
│
├── data/
│   └── yellow_tripdata_2024-01.parquet
│
├── output/
│   ├── fact_trips/
│   ├── fact_daily_summary/
│   ├── dim_vendor/
│   └── dim_payment_type/
│
└── README.md
```

## 7. Key Learnings

- Understanding large-scale data processing using PySpark.
- Performing data profiling and quality checks.
- Applying data cleaning and transformation techniques.
- Creating fact and dimension tables using dimensional modelling concepts.
- Understanding partitioned Parquet storage.
- Learning how shuffle operations affect Spark performance.
- Understanding the difference between Sort-Merge Join and Broadcast Hash Join.
- Analyzing Spark jobs, stages, tasks and DAGs using the Spark UI.

## 8. Conclusion

Successfully developed a PySpark ETL pipeline using the NYC Yellow Taxi dataset. The project provided practical experience in processing large datasets, improving data quality, creating analytical datasets and storing them in partitioned Parquet format.

The join optimization exercise helped understand how different join strategies affect Spark execution, while Spark UI analysis provided insights into the internal execution of distributed data processing operations.

--- 
**Platform:** Databricks
