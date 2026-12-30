# Customer Analytics – Microsoft Fabric End-to-End REST API Engineering

<p align="center">

**An end-to-end data engineering and analytics project using REST API, Microsoft Fabric, PySpark, Lakehouse, Data Warehouse, TMDL, DAX, Power BI and Python automation.**

</p>

<p align="center">

![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-Analytics-blue)
![Python](https://img.shields.io/badge/Python-Automation-yellow)
![PySpark](https://img.shields.io/badge/PySpark-Transformation-orange)
![Power BI](https://img.shields.io/badge/Power%20BI-Reporting-yellow)
![REST API](https://img.shields.io/badge/REST%20API-Integration-green)

</p>

---

## 1. Project Overview

This project demonstrates how to build an end-to-end customer analytics solution using a public REST API as the data source and Microsoft Fabric as the data engineering and analytics platform.

The objective was to understand and implement the complete data lifecycle:

1. Extract customer information from a REST API.
2. Ingest API data into a Microsoft Fabric Lakehouse.
3. Implement Bronze, Silver and Gold layers using Medallion Architecture.
4. Transform raw data using PySpark.
5. Create analytical tables in a Fabric Data Warehouse.
6. Build a semantic model with relationships and DAX measures.
7. Automate Power BI report creation using Python and Power BI Project files.
8. Publish the final report to the Microsoft Fabric workspace.
9. Configure scheduled pipeline execution.

### Technologies Used

| Technology | Purpose |
|---|---|
| JSONPlaceholder REST API | Public sample data source |
| Microsoft Fabric | End-to-end analytics platform |
| Fabric Data Factory | Data ingestion and orchestration |
| Lakehouse | Data storage |
| PySpark | Data transformation |
| Delta Tables | Lakehouse storage format |
| Data Warehouse | Analytical data model |
| T-SQL | Warehouse table creation |
| Semantic Model | Business data layer |
| TMDL | Semantic model definition and automation |
| DAX | Analytical calculations |
| Power BI Desktop | Report development |
| PBIP / PBIR | Power BI project and report definition formats |
| Python | Report automation |
| Visual Studio Code | Python development |
| GitHub | Source control and documentation |

---

## 2. Data Source – JSONPlaceholder REST API

The project uses JSONPlaceholder, a free public REST API that provides sample JSON data for development and testing.

**API endpoint:**

`https://jsonplaceholder.typicode.com/users`

The endpoint returns a collection of 10 sample users.

This is static demonstration data, not a live customer database. The scheduled pipeline demonstrates automated ingestion and orchestration; it does not mean the source provides continuously changing customer records.

### Understanding the REST API request

A REST API (Representational State Transfer Application Programming Interface) allows applications to exchange information using HTTP requests.

For this project, the API uses the HTTP GET method.

Example:

```python
import requests

url = "https://jsonplaceholder.typicode.com/users"

response = requests.get(url, timeout=30)

response.raise_for_status()

users = response.json()

print("Total records:", len(users))

for user in users:
    print(user["id"], user["name"], user["email"])
```

The response is in JSON (JavaScript Object Notation) format.

### Sample API response structure

```json
{
  "id": 1,
  "name": "Sample Customer",
  "username": "sampleuser",
  "email": "customer@example.com",
  "address": {
    "street": "Example Street",
    "suite": "Suite 100",
    "city": "Example City",
    "zipcode": "12345",
    "geo": {
      "lat": "-37.3159",
      "lng": "81.1496"
    }
  },
  "phone": "123-456-7890",
  "website": "example.com",
  "company": {
    "name": "Example Company",
    "catchPhrase": "Example business phrase",
    "bs": "business services"
  }
}
```

The nested JSON fields were flattened during ingestion to create structured columns.

---

## 3. Microsoft Fabric Workspace Setup

Created the following workspace:

**Workspace:** `WS_REST_API_ENGINEERING`

The workspace contains the project components:

- Lakehouse
- Data Factory pipeline
- Silver transformation notebook
- Gold transformation notebook
- Data Warehouse
- Semantic Model
- Power BI Report

### Lakehouse

**Name:** `LH_CUSTOMER_ANALYTICS`

### Data Factory Pipeline

**Name:** `PL_CUSTOMER_API_INGESTION`

### Notebooks

- `NB_CUSTOMER_SILVER_TRANSFORMATION`
- `NB_CUSTOMER_GOLD_TRANSFORMATION`

### Data Warehouse

**Name:** `WH_CUSTOMER_ANALYTICS`

### Semantic Model

**Name:** `SM_CUSTOMER_ANALYTICS`

### Power BI Report

**Name:** `RPT_CUSTOMER_ANALYTICS`

---

## 4. End-to-End Architecture

The project follows this logical architecture:

```text
                 JSONPlaceholder REST API
                           |
                           |
                    HTTP GET Request
                           |
                           v
                 Fabric Data Factory
                           |
                           v
                 BRONZE - Lakehouse
                 bronze_api_users
                           |
                           v
                 SILVER - PySpark
                 Data Cleaning
                 Standardization
                 Type Conversion
                 Duplicate Removal
                 Data Quality Checks
                           |
                           v
                 silver_api_users
                           |
                           v
                  GOLD - PySpark
                 Business Transformations
                 Customer Aggregations
                 City Aggregations
                 Company Aggregations
                           |
                           v
                  GOLD TABLES
                 gold_customers
                 gold_customer_summary
                 gold_customers_by_city
                 gold_customers_by_company
                           |
                           v
                  FABRIC WAREHOUSE
                           |
                           v
                   SEMANTIC MODEL
                   Relationships
                   DAX Measures
                   TMDL Definitions
                           |
                           v
                     POWER BI
                 Executive Overview
                   City Analysis
                 Company Analysis
                           |
                           v
                  Published Report
```

---

## 5. Medallion Architecture

The project uses the Medallion Architecture pattern.

It organizes data into three logical layers.

### Bronze Layer – Raw Data

**Table:** `dbo.bronze_api_users`

Purpose:

- Store data extracted from the REST API.
- Preserve the original API attributes.
- Provide the starting point for downstream transformations.

### Silver Layer – Cleaned Data

**Table:** `dbo.silver_api_users`

Purpose:

- Standardize column names.
- Convert data types.
- Trim text values.
- Handle empty values.
- Remove duplicate customer IDs.
- Validate email addresses.
- Add processing metadata.

### Gold Layer – Business-Ready Data

Four Gold tables were created:

| Table | Purpose |
|---|---|
| gold_customers | Customer-level analytical data |
| gold_customer_summary | Overall customer KPIs |
| gold_customers_by_city | City-level analysis |
| gold_customers_by_company | Company-level analysis |

---

## 6. Data Ingestion – Fabric Data Factory

Created the pipeline:

`PL_CUSTOMER_API_INGESTION`

Configured a REST API connection to the JSONPlaceholder endpoint.

### Source configuration

- Source type: REST
- Request method: GET
- Relative URL: `/users`
- Response format: JSON

### Column mapping

The nested API response was flattened into the following columns:

```text
id
name
username
email
address.street
address.suite
address.city
address.zipcode
address.geo.lat
address.geo.lng
phone
website
company.name
company.catchPhrase
company.bs
```

### Sink configuration

- Destination: Fabric Lakehouse
- Lakehouse: `LH_CUSTOMER_ANALYTICS`
- Destination table: `bronze_api_users`

The Copy Data activity extracts the API response and loads the records into the Bronze layer.

### Pipeline orchestration

The parent pipeline contains three sequential activities:

```text
Copy REST API to Bronze
          |
          v
Silver Transformation Notebook
          |
          v
Gold Transformation Notebook
```

Dependencies were configured using the **On Success** condition.

This ensures the next activity executes only after the previous activity succeeds.

### Pipeline execution

The pipeline was successfully executed.

The observed execution durations were approximately:

- Copy activity: 17 seconds
- Silver notebook: 56 seconds
- Gold notebook: 50 seconds

Execution time can vary between runs.

### Scheduled refresh

Configured a daily pipeline schedule:

**Schedule:** Daily  
**Time:** 4:00 PM  
**Time zone:** India Standard Time (IST)

The scheduled pipeline runs the ingestion and transformation sequence automatically.

---

## 7. Silver Layer – PySpark Transformation

Notebook:

`NB_CUSTOMER_SILVER_TRANSFORMATION`

The Silver notebook reads the Bronze table, cleans the data and writes a Delta table.

### Transformation logic

1. Read Bronze data.
2. Standardize column names.
3. Convert customer ID to Long.
4. Convert geographical coordinates to Double.
5. Trim string columns.
6. Convert empty strings to null.
7. Remove duplicate customer IDs.
8. Filter invalid customer records.
9. Create email validity indicator.
10. Add processing metadata.
11. Write the Silver Delta table.

### PySpark implementation

```python
from pyspark.sql import functions as F
from pyspark.sql.types import LongType, DoubleType

# Read Bronze data
bronze_df = spark.table("dbo.bronze_api_users")

# Standardize column names
for old_name in bronze_df.columns:
    new_name = (
        old_name.lower()
        .replace(".", "_")
        .replace(" ", "_")
    )

    bronze_df = bronze_df.withColumnRenamed(
        old_name,
        new_name
    )

# Convert data types
silver_df = (
    bronze_df
    .withColumn("id", F.col("id").cast(LongType()))
    .withColumn("address_geo_lat", F.col("address_geo_lat").cast(DoubleType()))
    .withColumn("address_geo_lng", F.col("address_geo_lng").cast(DoubleType()))
)

# Trim string columns and replace empty strings
for field in silver_df.schema.fields:
    if field.dataType.simpleString() == "string":
        silver_df = silver_df.withColumn(
            field.name,
            F.when(
                F.trim(F.col(field.name)) == "",
                None
            ).otherwise(F.trim(F.col(field.name)))
        )

# Remove duplicate customer IDs
silver_df = silver_df.dropDuplicates(["id"])

# Filter invalid records
silver_df = silver_df.filter(
    F.col("id").isNotNull() &
    F.col("name").isNotNull() &
    (F.col("name") != "")
)

# Email validation
silver_df = silver_df.withColumn(
    "email_valid",
    F.when(
        F.col("email").rlike(
            r"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$"
        ),
        True
    ).otherwise(False)
)

# Add metadata
silver_df = (
    silver_df
    .withColumn("record_source", F.lit("REST_API"))
    .withColumn("processed_timestamp", F.current_timestamp())
    .withColumn(
        "data_quality_status",
        F.when(
            F.col("email_valid") == True,
            F.lit("VALID")
        ).otherwise(F.lit("INVALID"))
    )
)

# Write Silver Delta table
(
    silver_df.write
    .format("delta")
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable("dbo.silver_api_users")
)

print("Silver transformation completed")
print("Silver records:", silver_df.count())
```

**Execution result:** 10 records and 19 columns.

---

## 8. Gold Layer – PySpark Business Transformation

Notebook:

`NB_CUSTOMER_GOLD_TRANSFORMATION`

The Gold notebook reads the Silver table and creates business-ready analytical datasets.

### Gold table 1 – Customer dimension data

`dbo.gold_customers`

Contains customer-level information such as:

- Customer ID
- Customer name
- Username
- Email
- Email validity
- Phone
- Website
- Address
- City
- Geographical coordinates
- Company details
- Data quality status
- Source and processing timestamp

### Gold table 2 – Customer summary

`dbo.gold_customer_summary`

Contains:

- Total customers
- Total cities
- Total companies
- Valid email count
- Invalid email count
- Missing email count
- Email validity percentage
- Report generation timestamp

### Gold table 3 – Customers by city

`dbo.gold_customers_by_city`

Contains:

- City
- Total customers
- Total companies
- Valid email count
- Invalid email count
- Customer percentage

### Gold table 4 – Customers by company

`dbo.gold_customers_by_company`

Contains:

- Company name
- Total customers
- Cities present
- Valid email count
- Report generation timestamp

### Gold transformation code

The following illustrates the main customer and aggregation transformations:

```python
from pyspark.sql import functions as F

# Read Silver data
silver_df = spark.table("dbo.silver_api_users")

# Customer-level Gold dataset
gold_customers = silver_df.select(
    F.col("id").alias("customer_id"),
    F.col("name").alias("customer_name"),
    "username",
    "email",
    "email_valid",
    "phone",
    "website",
    F.col("address_street").alias("address_street"),
    F.col("address_suite").alias("address_suite"),
    F.col("address_city").alias("address_city"),
    F.col("address_zipcode").alias("address_zipcode"),
    F.col("address_geo_lat").alias("address_geo_lat"),
    F.col("address_geo_lng").alias("address_geo_lng"),
    F.col("company_name").alias("company_name"),
    F.col("company_catchphrase").alias("company_catchphrase"),
    F.col("company_bs").alias("company_bs"),
    "data_quality_status",
    "record_source",
    "processed_timestamp"
)

gold_customers.write.format("delta").mode(
    "overwrite"
).option("overwriteSchema", "true").saveAsTable(
    "dbo.gold_customers"
)

# Overall summary
summary = silver_df.agg(
    F.count("*").alias("total_customers"),
    F.countDistinct("address_city").alias("total_cities"),
    F.countDistinct("company_name").alias("total_companies"),
    F.sum(
        F.when(F.col("email_valid"), 1).otherwise(0)
    ).alias("valid_email_count"),
    F.sum(
        F.when(~F.col("email_valid"), 1).otherwise(0)
    ).alias("invalid_email_count"),
    F.sum(
        F.when(F.col("email").isNull(), 1).otherwise(0)
    ).alias("missing_email_count")
)

summary = summary.withColumn(
    "email_validity_percentage",
    F.when(
        F.col("total_customers") > 0,
        F.col("valid_email_count") / F.col("total_customers") * 100
    ).otherwise(0)
).withColumn(
    "report_generated_at",
    F.current_timestamp()
)

summary.write.format("delta").mode(
    "overwrite"
).option("overwriteSchema", "true").saveAsTable(
    "dbo.gold_customer_summary"
)

# City aggregation
city_summary = silver_df.groupBy("address_city").agg(
    F.count("*").alias("total_customers"),
    F.countDistinct("company_name").alias("total_companies"),
    F.sum(
        F.when(F.col("email_valid"), 1).otherwise(0)
    ).alias("valid_email_count"),
    F.sum(
        F.when(~F.col("email_valid"), 1).otherwise(0)
    ).alias("invalid_email_count")
)

total_customers = silver_df.count()

city_summary = city_summary.withColumn(
    "customer_percentage",
    F.col("total_customers") / F.lit(total_customers) * 100
).withColumn(
    "report_generated_at",
    F.current_timestamp()
)

city_summary.write.format("delta").mode(
    "overwrite"
).option("overwriteSchema", "true").saveAsTable(
    "dbo.gold_customers_by_city"
)

# Company aggregation
company_summary = silver_df.groupBy("company_name").agg(
    F.count("*").alias("total_customers"),
    F.countDistinct("address_city").alias("cities_present"),
    F.sum(
        F.when(F.col("email_valid"), 1).otherwise(0)
    ).alias("valid_email_count")
).withColumn(
    "report_generated_at",
    F.current_timestamp()
)

company_summary.write.format("delta").mode(
    "overwrite"
).option("overwriteSchema", "true").saveAsTable(
    "dbo.gold_customers_by_company"
)

print("Gold transformation completed")
```

**Note:** This is a reproducible reference implementation of the transformations. The original executed notebook files should be committed separately if exact source-code preservation is required.

---

## 9. Data Warehouse Implementation

Created the Fabric Warehouse:

`WH_CUSTOMER_ANALYTICS`

The Warehouse provides a structured analytical layer for the semantic model.

### Warehouse tables

| Warehouse table | Source |
|---|---|
| dbo.dim_customer | gold_customers |
| dbo.fact_customer_summary | gold_customer_summary |
| dbo.fact_customers_by_city | gold_customers_by_city |
| dbo.fact_customers_by_company | gold_customers_by_company |

Additional dimension tables:

- `dbo.DimCity`
- `dbo.DimCompany`

### Example CTAS implementation

CTAS means Create Table As Select.

```sql
CREATE TABLE dbo.dim_customer AS
SELECT *
FROM LH_CUSTOMER_ANALYTICS.dbo.gold_customers;
```

```sql
CREATE TABLE dbo.fact_customer_summary AS
SELECT *
FROM LH_CUSTOMER_ANALYTICS.dbo.gold_customer_summary;
```

```sql
CREATE TABLE dbo.fact_customers_by_city AS
SELECT *
FROM LH_CUSTOMER_ANALYTICS.dbo.gold_customers_by_city;
```

```sql
CREATE TABLE dbo.fact_customers_by_company AS
SELECT *
FROM LH_CUSTOMER_ANALYTICS.dbo.gold_customers_by_company;
```

The Lakehouse and Warehouse object references should be adjusted to the actual SQL endpoint naming conventions if executing these statements in another workspace.

### City dimension

```sql
CREATE TABLE dbo.DimCity AS
SELECT DISTINCT address_city
FROM dbo.dim_customer
WHERE address_city IS NOT NULL;
```

### Company dimension

```sql
CREATE TABLE dbo.DimCompany AS
SELECT DISTINCT company_name
FROM dbo.dim_customer
WHERE company_name IS NOT NULL;
```

### Analytical view

A customer analytics view was also created:

`dbo.vw_customer_analytics`

This view provides a reusable query layer for customer analysis.

---

## 10. Semantic Model Development

Created the semantic model:

`SM_CUSTOMER_ANALYTICS`

The model uses the Warehouse tables.

### Six semantic model tables

1. `dim_customer`
2. `fact_customer_summary`
3. `fact_customers_by_city`
4. `fact_customers_by_company`
5. `DimCity`
6. `DimCompany`

### Why use a semantic model?

A semantic model provides a business-friendly layer between the Warehouse and Power BI reports.

It manages:

- Relationships
- Measures
- Business calculations
- Data organization
- Reusable analytical definitions

---

## 11. Relationships Using TMDL

TMDL stands for Tabular Model Definition Language.

It provides a text-based way to define and manage semantic model metadata.

Relationships were created using TMDL.

### Relationships implemented

```text
dim_customer[address_city]
             |
             v
DimCity[address_city]

fact_customers_by_city[address_city]
             |
             v
DimCity[address_city]


dim_customer[company_name]
             |
             v
DimCompany[company_name]

fact_customers_by_company[company_name]
             |
             v
DimCompany[company_name]
```

### Relationship configuration

| From table | From column | To table | To column |
|---|---|---|---|
| dim_customer | address_city | DimCity | address_city |
| fact_customers_by_city | address_city | DimCity | address_city |
| dim_customer | company_name | DimCompany | company_name |
| fact_customers_by_company | company_name | DimCompany | company_name |

Relationship configuration:

- Many-to-one cardinality
- Single-direction filtering
- Active relationships

The overall summary table remains disconnected because it contains a single overall aggregate record.

---

## 12. DAX Measures Using TMDL

DAX stands for Data Analysis Expressions.

Measures were created and organized using TMDL rather than creating each measure individually through the Power BI interface.

### Customer Summary Measures

| Measure | Purpose |
|---|---|
| Total Customers | Total customer count |
| Total Cities | Distinct city count |
| Total Companies | Distinct company count |
| Valid Emails | Valid email count |
| Invalid Emails | Invalid email count |
| Missing Emails | Missing email count |
| Email Validity % | Percentage of valid emails |
| Customers With Email Issues | Customer email quality issues |

### City Measures

- Customers by City
- Valid Emails by City
- Invalid Emails by City
- City Customer Share %

### Company Measures

- Customers by Company
- Companies in Analysis
- Valid Emails by Company
- Cities Covered by Company

### Example DAX definitions

```dax
Total Customers =
SUM(fact_customer_summary[total_customers])
```

```dax
Total Cities =
SUM(fact_customer_summary[total_cities])
```

```dax
Total Companies =
SUM(fact_customer_summary[total_companies])
```

```dax
Valid Emails =
SUM(fact_customer_summary[valid_email_count])
```

```dax
Invalid Emails =
SUM(fact_customer_summary[invalid_email_count])
```

```dax
Missing Emails =
SUM(fact_customer_summary[missing_email_count])
```

```dax
Email Validity % =
DIVIDE(
    [Valid Emails],
    [Total Customers],
    0
)
```

```dax
Customers With Email Issues =
[Invalid Emails] + [Missing Emails]
```

```dax
Customers by City =
SUM(fact_customers_by_city[total_customers])
```

```dax
Customers by Company =
SUM(fact_customers_by_company[total_customers])
```

The 16 measures were created successfully and organized across the summary, city and company fact tables.

---

## 13. Power BI Report Development

Report name:

`RPT_CUSTOMER_ANALYTICS`

The report was developed using Power BI Desktop and connected live to the existing Fabric semantic model.

### Live semantic model connection

```text
Workspace:
WS_REST_API_ENGINEERING

Semantic Model:
SM_CUSTOMER_ANALYTICS

Connection:
Power BI Service live connection
```

### Power BI Project format

The report was saved in Power BI Project format (PBIP).

PBIP stores the report project in a structured folder-based format rather than only as a single PBIX file.

The report definition uses PBIR (Power BI Enhanced Report Format) files.

This allows report definitions to be inspected and modified using supported project files.

---

## 14. Python-Based Power BI Report Automation

Instead of manually creating every visual, Python was used to automate report definition changes.

Development environment:

- Python
- Visual Studio Code
- Power BI Desktop
- PBIP project files
- PBIR JSON definitions

### Project files

```text
Customer Analytics/
│
├── RPT_CUSTOMER_ANALYTICS.pbip
│
├── RPT_CUSTOMER_ANALYTICS.Report/
│   └── definition/
│       ├── report.json
│       ├── version.json
│       └── pages/
│
├── RPT_CUSTOMER_ANALYTICS.SemanticModel/
│
├── build_customer_analytics_report.py
│
└── fix_customer_analytics_design.py
```

### Report generation script

`build_customer_analytics_report.py`

The script automated:

- Report page creation
- Visual definition generation
- Visual placement
- Field and measure bindings
- Page structure

Execution:

```powershell
python build_customer_analytics_report.py
```

### Design correction script

`fix_customer_analytics_design.py`

The design correction script updated:

- Page styling
- Visual formatting
- Page headings
- Subtitles
- Visual layout

Execution:

```powershell
python fix_customer_analytics_design.py
```

Backups were created before the automation scripts modified the report project.

**Important:** The two Python scripts should be committed alongside this README to preserve the actual automation source. The code above documents their purpose; it is not a replacement for the executed script files.

---

## 15. Power BI Dashboard – Executive Overview

The first report page presents an overall summary of customer data.

### KPIs

- Total Customers
- Total Cities
- Total Companies
- Valid Emails
- Invalid Emails
- Email Validity %

### Visuals

- Customer distribution analysis
- Company distribution analysis
- Customer details table

### Screenshot

<img width="954" height="407" alt="executive-overview" src="https://github.com/user-attachments/assets/bb534928-67b9-44e2-a61c-3dd2bf78f594" />


---

## 16. Power BI Dashboard – City Analysis

The second page focuses on geographical customer distribution.

### Analysis

- Customers by city
- Total companies by city
- Valid email count by city
- Invalid email count by city
- Customer percentage by city

### Screenshot

<img width="959" height="401" alt="city-analysis" src="https://github.com/user-attachments/assets/336816a3-04b7-411b-be07-9fb4b5553321" />


---

## 17. Power BI Dashboard – Company Analysis

The third page focuses on company-level customer distribution.

### Analysis

- Customers by company
- Cities covered by company
- Valid emails by company
- Company-level comparison

### Screenshot

<img width="932" height="416" alt="company-analysis" src="https://github.com/user-attachments/assets/56f6f0fd-2391-473a-82e8-5b52ce94154c" />


---

## 18. Screenshots – Project Implementation

### Fabric Data Factory Pipeline

<img width="959" height="410" alt="pipeline-architecture" src="https://github.com/user-attachments/assets/101e5abe-fa36-43b8-99f7-773b80a6cb21" />


### Fabric Data Warehouse

<img width="959" height="400" alt="data-warehouse" src="https://github.com/user-attachments/assets/a512e876-4c46-4796-8a83-167a54fc0f4a" />

### Semantic Model and Relationships

<img width="956" height="413" alt="semantic-model" src="https://github.com/user-attachments/assets/57953925-63eb-4bdc-bb47-cbe1e69ccc94" />

---

## 19. Execution, Refresh and Troubleshooting

### Pipeline execution sequence

```text
REST API
   |
   v
Copy Data Activity
   |
   v
Bronze Lakehouse
   |
   v
Silver Notebook
   |
   v
Silver Delta Table
   |
   v
Gold Notebook
   |
   v
Gold Delta Tables
```

The pipeline was configured for daily execution at 4:00 PM IST.

### Troubleshooting lessons

**1. REST API ingestion**

Check the endpoint, authentication requirements, HTTP method and response format.

**2. Data transformation**

Check column names, null handling, data types and duplicate records.

**3. Warehouse creation**

Run Warehouse SQL statements in the correct batch. For example, `CREATE VIEW` should be executed as the first statement in its batch.

**4. Semantic model relationships**

Ensure that dimension values are unique and that relationship columns have compatible data types.

**5. Power BI visual errors**

A visual can fail when its query references a relationship or field that is unavailable or not recalculated. Validate the semantic model relationships and refresh the model before troubleshooting visual definitions.

**6. PBIP report automation**

Close Power BI Desktop before running scripts that modify the report project files. Maintain backups and reopen the project after automation.

---

## 20. Key Learning Outcomes

Through this project, I gained practical experience in:

- REST API integration
- JSON data extraction
- Microsoft Fabric Data Factory
- Lakehouse architecture
- Medallion Architecture
- PySpark data engineering
- Delta Lake tables
- Data cleansing and quality validation
- Data Warehouse development
- T-SQL
- Dimensional modelling
- Semantic model development
- TMDL
- DAX measures
- Power BI live connections
- PBIP and PBIR report structures
- Python automation
- GitHub project documentation
- End-to-end pipeline orchestration

---

## 21. Future Enhancements

Potential next improvements:

- Incremental ingestion and upsert processing.
- API pagination and retry handling.
- API authentication and secure credential management.
- Advanced data quality framework.
- Pipeline failure notifications.
- Logging and monitoring.
- Slowly Changing Dimensions (SCD).
- Larger datasets and performance testing.
- Row-level security.
- Additional analytical KPIs.
- Automated deployment across development, test and production workspaces.

---

## 22. Important Project Notes

- JSONPlaceholder provides static demonstration data with 10 sample users.
- The daily schedule demonstrates pipeline automation, not live source-data changes.
- Current Silver and Gold notebook processing uses overwrite logic for this demonstration.
- Incremental processing is a future enhancement.
- The semantic model uses a live connection to the Fabric semantic model.
- Python automation modifies the PBIP/PBIR project files.
- The original execution scripts and notebooks should be maintained in source control.

---

## 23. Repository Structure

Recommended GitHub structure:

```text
Customer-Analytics-Microsoft-Fabric-End-to-End_REST_API/
│
├── README.md
│
├── images/
│   ├── Pipeline.png
│   ├── Warehouse.png
│   ├── Semantic Model.png
│   ├── Report-1.png
│   ├── Report-2.png
│   └── Report-3.png
│
├── notebooks/
│   ├── NB_CUSTOMER_SILVER_TRANSFORMATION.py
│   └── NB_CUSTOMER_GOLD_TRANSFORMATION.py
│
├── scripts/
│   ├── build_customer_analytics_report.py
│   └── fix_customer_analytics_design.py
│
├── sql/
│   ├── warehouse_tables.sql
│   └── analytical_views.sql
│
└── tmdl/
    ├── measures.tmdl
    └── relationships.tmdl
```

This is the recommended documentation and source-code organization. Commit the actual project files in these folders when available.

---

## 24. Final Summary

This project demonstrates a complete data engineering and analytics workflow, starting from a public REST API and ending with a published Power BI report in Microsoft Fabric.

The implementation combines API integration, data ingestion, Medallion Architecture, PySpark transformations, Warehouse development, semantic modelling, DAX, TMDL and Python-based report automation.

It serves as a practical learning reference for Microsoft Fabric Data Engineering, Power BI development and end-to-end analytics engineering.

**Project:** Customer Analytics – Microsoft Fabric End-to-End REST API Engineering

**Data Source:** JSONPlaceholder REST API

**Platform:** Microsoft Fabric

**Reporting:** Power BI

**Automation:** Python

**Documentation and Source Control:** GitHub

---

<p align="center">

**Built as a hands-on Microsoft Fabric and Analytics Engineering learning project.**

</p>
