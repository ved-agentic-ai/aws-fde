# 🏆 AWS Partner FDE Micro-Credential Playbook: AWS Data Lakehouse Demonstrated

> **Credential ID**: `4ef3c4e1-3ed6-40b3-be4d-2ce3d9bf6973`  
> **Candidate Exam Status**: **PASSED (100% — All 7/7 Objectives Met)**  
> **Format**: 110-minute timed hands-on exam in a live AWS environment  
> **Target Audience**: Forward Deployed Engineers (FDE), Data Architects, and Platform Engineers  

---

## Executive Summary & Architecture

The **AWS Data Lakehouse Demonstrated** credential tests real-world problem-solving across the entire AWS analytics stack:
- **Storage & Metadata**: Apache Iceberg tables on Amazon S3 managed via AWS Glue Data Catalog.
- **Ingestion & Streaming**: Amazon Data Firehose streaming directly into Iceberg with CDC upserts; S3 + EventBridge + Step Functions for automated vendor file delivery.
- **Batch Processing & ETL**: AWS Glue (PySpark) jobs with snapshot maintenance, deduplication, and schema/partition evolution.
- **Analytics & SLA**: Amazon Athena optimizing query execution to sub-5-second response times via Iceberg bin-packing compaction and file vacuuming.
- **Governance & Security**: AWS Lake Formation Tag-Based Access Control (LF-TBAC) and fine-grained Data Cell Filters (simultaneous row-level filtering and column masking).

```
[Streaming Data] ---> [Amazon Data Firehose] --(ACID Upsert)--> [Apache Iceberg on S3] <---> [AWS Lake Formation]
                                                                      ^                              ^
[Vendor Files]   ---> [S3 Event] -> [EventBridge] -> [Step Functions] |                              |
                                                            |         |                              |
                                                    [AWS Glue Jobs] --+                              |
                                                                                                     v
                                                                                           [Amazon Athena Engine]
                                                                                           (Sub-5s SLA Bin-Packed)
```

---

## 🛠️ Complete Solutions Reference (Challenges A – G)

### **Challenge A: Vendor File Processing Pipeline**
* **Services**: Amazon EventBridge, AWS Step Functions, AWS Lambda, AWS Glue
* **Problem**: Vendors upload daily CSV files to `s3://anycompany-lakehouse-raw-<suffix>/raw/vendors/`, but the pipeline never triggers. Furthermore, the Lambda validator allows null identifiers through, and the Glue load step crashes without retry handling.
* **Root Causes & Fixes**:
  1. **EventBridge Rule**: Created standard rule on default bus matching S3 Object Created events with key wildcard `raw/vendors/*.csv`.
     ```json
     {
       "source": ["aws.s3"],
       "detail-type": ["Object Created"],
       "detail": {
         "bucket": { "name": ["anycompany-lakehouse-raw-<suffix>"] },
         "object": { "key": [{ "wildcard": "raw/vendors/*.csv" }] }
       }
     }
     ```
  2. **Rule Target & Input Transformer**: Targeted Step Functions state machine `vendor-file-pipeline-<suffix>` using role `anycompany-eventbridge-sfn-role-<suffix>`. Configured input transformer:
     * **Input path**: `{"bucket": "$.detail.bucket.name", "key": "$.detail.object.key"}`
     * **Template**: `{"bucket": "<bucket>", "key": "<key>"}`
  3. **Lambda Validator (`vendor-file-validator-<suffix>`)**: Filtered out and quarantined invalid rows missing mandatory `vendor_id`:
     ```python
     for row in reader:
         if not row.get('vendor_id', '').strip():
             rejected_rows.append(row)
             continue
         valid_rows.append(row)
     ```
  4. **Step Functions Retry**: Added exponential backoff retry to `LoadToIceberg` state:
     ```json
     "Retry": [
       {
         "ErrorEquals": [ "States.ALL" ],
         "IntervalSeconds": 2,
         "MaxAttempts": 3,
         "BackoffRate": 2
       }
     ]
     ```

---

### **Challenge B: Product Catalog Schema & Partition Evolution**
* **Services**: AWS Glue Studio, Apache Spark SQL, Apache Iceberg, Amazon Athena
* **Problem**: Upstream Aurora PostgreSQL widened the `quantity` column from `INT` to `BIGINT`, crashing daily Glue ingestion. Date-range queries on `updated_at` performed full table scans because the table was partitioned only by `category`.
* **Root Causes & Fixes**:
  1. **In-Place Schema Evolution (`products-schema-fix`)**: Widened column without table re-creation:
     ```python
     spark.sql("ALTER TABLE glue_catalog.lakehouse_db.products ALTER COLUMN quantity TYPE bigint")
     ```
  2. **Re-Run Ingestion**: Executed `products-ingest-<suffix>`, which completed with `Succeeded`.
  3. **Partition Evolution (`products-partition-fix`)**: Applied hidden partitioning evolution to add month-based pruning on `updated_at` without rewriting existing category files:
     ```python
     spark.sql("ALTER TABLE glue_catalog.lakehouse_db.products ADD PARTITION FIELD months(updated_at)")
     ```

---

### **Challenge C: Lake Formation Data Cell Filters**
* **Services**: AWS Lake Formation, Amazon Athena
* **Problem**: Regional managers need access restricted strictly to their geographic zone (`region = 'us-east'`) with limited columns (`customer_id`, `region`, `signup_date`, `lifetime_value`). Marketing has an existing filter that unintentionally leaks customer email addresses.
* **Root Causes & Fixes**:
  1. **Exclude PII**: Edited data filter `marketing-no-pii` on `lakehouse_db.customers` to uncheck and exclude `customer_email`.
  2. **Create Data Cell Filter (`regional-us-east`)**:
     * **Target**: `lakehouse_db.customers`
     * **Column-level access**: Include columns ONLY: `customer_id`, `region`, `signup_date`, `lifetime_value`.
     * **Row-level filter expression**: `region = 'us-east'`.
  3. **Grant Permissions**: Granted `Select` on data filter `regional-us-east` to IAM principal `anycompany-regional-manager-role-<suffix>`.

---

### **Challenge D: Order Ingestion Deduplication & Iceberg Snapshot Rollback**
* **Services**: AWS Glue, Apache Iceberg Spark SQL, Amazon Athena
* **Problem**: The `orders-ingest` job read all historical exports instead of daily deltas, inserting 150,000 duplicate rows into `lakehouse_db.orders` instead of 50,000 unique records.
* **Root Causes & Fixes**:
  1. **Identify Clean Snapshot**: In Athena workgroup `anycompany-lakehouse-<suffix>`, executed saved query `orders-earliest-snapshot` to retrieve earliest snapshot ID (`7311678269627921477`).
  2. **Fix S3 Path in `orders-ingest`**: Changed broad wildcard read path to use date-scoped argument:
     ```python
     export_path = f"s3://{args['raw_bucket']}/raw/orders/export-{args['export_date']}/"
     ```
  3. **Execute Table Rollback (`orders-rollback`)**: Invoked Iceberg system procedure with fully-qualified table identifier and snapshot integer:
     ```python
     spark.sql("CALL glue_catalog.system.rollback_to_snapshot('lakehouse_db.orders', 7311678269627921477)")
     ```
  4. **Verify**: Confirmed `SELECT COUNT(*) as total, COUNT(DISTINCT order_id) as unique_orders FROM lakehouse_db.orders;` returns `50,000` for both.

---

### **Challenge E: Tag-Based Access Control (LF-Tags)**
* **Services**: AWS Lake Formation
* **Problem**: Data science team received `Insufficient Lake Formation permission(s): Required SELECT` querying `customer_segments`. Interns had access to confidential customer PII in `analytics_summary`.
* **Root Causes & Fixes**:
  1. **Grant ASSOCIATE Permission**: Lake Formation requires explicit `ASSOCIATE` permission even for administrators. Under **LF-Tags and permissions** > **Grant**:
     * Selected **LF-Tag key-value pair permissions**.
     * Principal: Active session role (`AWSLabsUser-...`).
     * Added tags: `zone` (values: `raw`, `curated`, `analytics`) and `sensitivity` (values: `public`, `internal`, `pii`).
     * Permission: Checked **Associate**.
  2. **Update Table LF-Tags**:
     * `customer_segments` table: Assigned `zone = curated`.
     * `analytics_summary` table: Assigned `sensitivity = pii`.

---

### **Challenge F: Sub-5-Second Analytics SLA (Compaction & Vacuuming)**
* **Services**: Amazon Athena, Apache Iceberg, AWS Glue
* **Problem**: Frequent micro-batch commits created thousands of small files, inflating query latency to >25 seconds.
* **Root Causes & Fixes**:
  1. **Configure Table Maintenance Properties in Athena**:
     ```sql
     ALTER TABLE lakehouse_db.daily_orders SET TBLPROPERTIES (
       'optimize_rewrite_data_file_threshold' = '2',
       'vacuum_min_snapshots_to_keep' = '2',
       'vacuum_max_snapshot_age_seconds' = '60'
     );
     ```
  2. **Bin-Pack Compaction**: Compacted small Parquet files into unified chunks:
     ```sql
     OPTIMIZE lakehouse_db.daily_orders REWRITE DATA USING BIN_PACK;
     ```
  3. **Expire Snapshots & Remove Orphans**:
     ```sql
     VACUUM lakehouse_db.daily_orders;
     ```
  4. **Write Mode Alignment (`orders-write-mode-fix`)**: Set table write mode to merge-on-read in Glue Spark script:
     ```sql
     ALTER TABLE glue_catalog.lakehouse_db.orders SET TBLPROPERTIES (
       'write.merge.mode' = 'merge-on-read',
       'write.update.mode' = 'merge-on-read'
     );
     ```

---

### **Challenge G: Amazon Data Firehose Streaming Delivery to Iceberg**
* **Services**: Amazon Data Firehose, Apache Iceberg, Amazon S3
* **Problem**: Real-time order stream failed deliveries, dumping records into the S3 error prefix because the destination staging table was misconfigured, uniqueness keys were unset, and buffer timeouts triggered thrashing.
* **Root Causes & Fixes**:
  1. **Destination Table**: Updated target table from `orders_realtime` to `orders_realtime_staging` in database `lakehouse_db`.
  2. **Unique Key Specification**: Set `UniqueKeys` to `["order_id"]` so Firehose enforces Iceberg equality field matching.
  3. **Buffer Interval**: Increased delivery buffer interval from `60s` to `300s` to prevent small-file creation thrashing.

---

## 📁 Repository Deliverables for Teammates

| File | Description | How Teammates Use It |
|---|---|---|
| [`simulearn_diy_explainer.html`](./simulearn_diy_explainer.html) | Interactive Visual Hub & Architecture Simulator | Double-click to open in any browser. No installation or server required. Includes architecture diagrams, before/after fixes, code snippets, and flashcards. |
| [`AWS_Data_Lakehouse_Demonstrated_Exam_Guide.md`](./AWS_Data_Lakehouse_Demonstrated_Exam_Guide.md) | Full Text Solution Playbook | Read directly on GitHub, GitLab, Notion, or Confluence. Contains exact SQL, Python, and JSON configs. |
| [`diy-knowledge/micro_credentials.json`](./diy-knowledge/micro_credentials.json) | Structured Machine-Readable Exam Schema | Programmatic access to objectives, solutions, and certification metadata. |
| [`diy-knowledge/labs.json`](./diy-knowledge/labs.json) | Full Knowledge Base for All 7 SimuLearn DIYs | In-depth troubleshooting steps for DIY #1 through DIY #7. |
