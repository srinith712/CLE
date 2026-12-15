# Apache Spark with Databricks

## Overview
Worked with Apache Spark using Databricks Free Edition to understand PySpark DataFrames, data transformations, Parquet storage, and Spark execution concepts.

## Tasks Completed
- Created a Python notebook in Databricks.
- Prepared and uploaded sample `customers.csv` and `orders.csv` datasets.
- Loaded CSV files into Spark DataFrames using PySpark.
- Converted CSV datasets into Parquet format.
- Loaded Parquet files back into Spark DataFrames.
- Performed DataFrame operations using `select()`, `filter()`, and `withColumn()`.
- Joined customer and order datasets using `join()`.
- Performed aggregations using `groupBy()`, `sum()`, `count()`, and `avg()`.
- Executed Spark actions using `show()`.

## Concepts Learned
- Apache Spark and PySpark fundamentals.
- Spark DataFrames and schema inspection.
- CSV vs Parquet file formats.
- DataFrame transformations and actions.
- Lazy Evaluation in Spark.
- Spark execution hierarchy: Applications, Jobs, Stages, and Tasks.
- Narrow and wide transformations (conceptual understanding).
- Shuffle operations, Shuffle Read, and Shuffle Write.
- Basic Spark execution and performance analysis.

## Spark UI Exploration
Explored Spark execution monitoring and learned the purpose of Jobs, Stages, Tasks, and Shuffle metrics. Databricks Free Edition uses serverless compute and does not expose the traditional Spark UI, so Query Profile was explored as an alternative for understanding query execution.

## Outcome
Gained practical experience with PySpark DataFrames, CSV-to-Parquet conversion, data transformations, joins, aggregations, and fundamental Spark execution concepts using Databricks.
