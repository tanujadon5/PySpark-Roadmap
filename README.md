# PySpark-Roadmap
The repository consists of spark coding problems from beginner to advanced


Phase 1: PySpark foundations (Days 1–5)
Goal: Become comfortable writing DataFrame code without depending on examples.
Day	Coding topics	Exercises
1	SparkSession, DataFrame creation, schema	Create DataFrames, inspect, count, validate
2	Reading data, writing data	CSV, JSON, Parquet, schemas
3	select, filter, where, isin, between	15 filtering and selection problems
4	withColumn, lit, alias, cast, drop, rename	Create and modify columns
5	when, otherwise, NULL handling	Conditional transformations and data cleansing


Phase 2: Data manipulation (Days 6–10)
Goal: Become comfortable manipulating real-world datasets.
Day	Coding topics	Exercises
6	String functions	trim, upper, lower, split, substring, regexp_replace
7	Date and timestamp functions	Date differences, date extraction, timestamp conversion
8	Aggregations	groupBy, agg, sum, avg, count, min, max
9	Advanced aggregations	countDistinct, collect_list, collect_set, pivot
10	Deduplication	distinct, dropDuplicates, window-based deduplication


Phase 3: Joins and window functions (Days 11–15)
Goal: Solve the types of coding questions frequently asked in Data Engineer interviews.
Day	Coding topics	Exercises
11	Inner, left, right, full joins	10 join problems
12	Left anti, left semi, self joins	Finding missing and unmatched records
13	Window functions	row_number, rank, dense_rank
14	Advanced windows	lag, lead, first, last, running totals
15	Complex interview problems	Top N, latest record, consecutive records, duplicate detection


Phase 4: Advanced DataFrame operations (Days 16–19)
Day	Coding topics	Exercises
16	Arrays and structs	explode, explode_outer, array_contains, struct
17	Maps and nested JSON	Nested field extraction, flattening
18	User-defined functions	UDF, pandas UDF, built-in alternatives
19	Spark SQL and DataFrame API	Solve the same problems using both


Phase 5: Real-world data engineering (Days 20–23)
Day	Coding topics	Exercises
20	File ingestion	Multiple CSV/JSON/Parquet files, schema handling
21	Incremental processing	Watermarks, high-water marks, incremental loads
22	CDC and upserts	Insert, update, delete, MERGE logic
23	Data quality	Null checks, duplicate checks, schema validation, reconciliation


Phase 6: Spark performance and optimization (Days 24–27)
Day	Coding topics	Exercises
24	Partitioning	repartition, coalesce, partitionBy
25	Joins optimization	Broadcast joins, skew handling, salting
26	Performance optimization	Cache, persist, explain, predicate pushdown, column pruning
27	Advanced execution	Shuffle, stages, tasks, AQE, Spark UI troubleshooting


Phase 7: Production projects (Days 28–30)
These three days will test whether you can combine everything independently.
Day	Project	Requirements
28	Bronze to Silver pipeline	Ingestion, cleansing, deduplication, validation
29	Silver to Gold pipeline	Joins, aggregations, business metrics, incremental processing
30	End-to-end production project	Full pipeline, optimization, error handling, testing



