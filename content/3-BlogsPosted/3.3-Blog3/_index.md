---
title: "AWS Glue Bookmarks - How to Process Incremental Data Without Extra Costs"
menuTitle: "AWS Glue Job Bookmarks"
date: 2024-10-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS Glue Bookmarks - How to Process Incremental Data Without Extra Costs

- **Author:** Nguyen Dinh Tan Loc
- **Published Date:** 26/11/2026 (Week 9)
- **AWS Community Post Link:** [https://www.facebook.com/share/p/1K4y4j7XvK/](https://www.facebook.com/share/p/1K4y4j7XvK/)

![Blog 3 Screenshot - AWS Glue Bookmarks](/images/blogs/blog3-glue-bookmarks.png)
*Published post "AWS Glue Bookmarks" on AWS Study Group Community*

---

If you run daily AWS Glue jobs and notice that your job keeps reprocessing all historical data on every single run, this post is for you. **AWS Glue Job Bookmarks** can help solve that exact problem.

---

## The Problem with Daily Cumulative Data Processing

Imagine you have an Amazon S3 bucket where a new CSV file is uploaded every day, and a nightly AWS Glue Job processes data from that bucket.

Without Job Bookmarks, if your job scans the entire bucket on every run, the volume of data processed grows continuously over time:
- On Day 1, the dataset is small, so the job finishes quickly.
- By Day 30, Day 60, or Day 90, the job is reading and reprocessing months of historical files, driving up both execution time and cloud costs.

This is where **AWS Glue Job Bookmarks** shine.

---

## What Are AWS Glue Bookmarks?

**Glue Job Bookmarks** allow AWS Glue to maintain state and track data processing progress across consecutive job runs.

For supported data sources—such as files stored in Amazon S3—Bookmarks help the job identify which objects have already been processed so they can be skipped in subsequent runs.

Think of Bookmarks as a physical bookmark in a notebook: the job records where it left off so the next run picks up only newly arrived data.

> **Note:** Bookmarks do not automatically guarantee end-to-end exactly-once processing in every architecture. You still need to design your data sources, output sinks, and error-handling logic carefully.

---

## Why Use Glue Bookmarks?

### Without Bookmarks
- The job may re-read the entire historical dataset on every execution.
- Runtime increases steadily as data accumulates.
- Costs grow proportionally with the redundant data scanned and transformed.

### With Bookmarks Enabled
- The job skips files already marked as processed in the bookmark state.
- Significantly reduces the volume of data read and transformed in subsequent runs.
- Keeps runtime and costs predictable when processing daily incremental additions.

**Example:** Suppose a daily log pipeline ingests `100 MB` of new data per day:
- If every run reprocesses the entire history, by Day 30 the job scans roughly **3 GB** of data.
- With Bookmarks properly configured so only new files are read, the Day 30 run processes just the **100 MB** of new data.

---

## How Do Glue Bookmarks Work?

Bookmarks persist processing state per AWS Glue Job. For Amazon S3 sources, Glue tracks object modification timestamps/states to determine which files need processing on the next run.

**Basic Workflow:**
1. Configure your AWS Glue Job with Job Bookmarks enabled.
2. The job reads data from a supported source (using Glue DynamicFrames / transformation contexts) and performs transformations.
3. Upon successful completion (`job.commit()`), Glue updates and saves the bookmark state.
4. On the next scheduled run, Glue uses that saved state to filter out previously processed files.

Keep in mind that Bookmarks track state according to the underlying data source connector and are not a substitute for idempotent pipeline design when handling mid-job failures.

---

## How to Enable Bookmarks (The 3 Modes)

In your AWS Glue Job settings (or via job run parameters), you can configure Job Bookmarks in one of 3 modes:

1. **Disable:** Turns off Bookmarks. The job ignores bookmark state and processes all matching source data.
2. **Enable:** Turns on Bookmarks. The job reads only new data since the last committed bookmark and updates the bookmark state upon completion. This is the recommended starting point for incremental pipelines.
3. **Pause:** Reads data based on the existing bookmark state without updating the state after the run finishes. `Pause` is useful for testing or reprocessing a specific window of data.

---

## 4 Important Caveats When Using Bookmarks

### Caveat 1: Bookmarks Are Scoped Per Job
Each AWS Glue Job maintains its own independent bookmark state. Creating a new job does not automatically inherit the bookmark history of an older job.

### Caveat 2: Schema Changes Do Not Always Require Resetting Bookmarks
Adding a column or evolving your schema does not automatically mean you should reset your job bookmark. Evaluate schema compatibility and reader behavior first—resetting a bookmark forces Glue to re-read all historical data, which can cause duplicate records downstream if your sink is not idempotent.

### Caveat 3: Support Depends on Data Source and Read Method
Bookmarks support specific connectors (such as Amazon S3 and certain JDBC sources using Glue `DynamicFrame` with `transformation_ctx`). Always check the AWS Glue documentation for your specific connector and job type.

### Caveat 4: Mutated Historical Files Require Careful Handling
If an already-processed file is overwritten or modified later, do not assume Bookmarks will handle every late-arriving update or reconciliation scenario automatically. Design explicit change-detection or backfill procedures when historical data mutates.

---

## When Should You Use Bookmarks?

### Use Bookmarks When:
- Data grows incrementally over time (e.g., new daily files landing in S3).
- You only need to process newly arrived records on each run.
- Your job runs on a regular schedule (e.g., hourly or nightly).
- You want to avoid scanning historical files and keep ETL costs flat.

### Exercise Caution When:
- Your business logic requires full-dataset recalculations on every run.
- Historical files are frequently mutated in place.
- You regularly process out-of-order late-arriving data or perform arbitrary historical backfills.

In complex pipelines, combine Job Bookmarks with S3 date partitioning (`year=YYYY/month=MM/day=DD`) and idempotent target writes.

---

## 90-Day Data Volume & Cost Comparison

Suppose **1 GB of new data** arrives every day and your Glue Job runs on `2 DPUs` (at an illustrative rate of `$0.44 per DPU-hour`):

| Scenario | Day 1 | Day 30 | Day 90 | Total Data Processed Over 90 Days |
|----------|-------|--------|--------|-----------------------------------|
| **Case 1: Without Bookmarks** (reprocessing cumulative history daily) | 1 GB | ~30 GB | ~90 GB | `1 + 2 + 3 + ... + 90 =` **4,095 GB** |
| **Case 2: With Bookmarks Enabled** (processing only daily new data) | 1 GB | 1 GB | 1 GB | `90 × 1 GB =` **90 GB** |

In this 90-day scenario, total input data processed drops from **4,095 GB down to 90 GB**—a **~97.8% reduction in processed data volume**.

> **Note:** While actual cost savings depend on job startup time, DPU allocation, and transformation complexity, eliminating 97.8% of redundant data scanning dramatically reduces runtime and keeps your daily ETL bill predictable.

---

## Summary

**AWS Glue Job Bookmarks** are essential for building cost-effective incremental batch ETL pipelines. Instead of rescanning your entire S3 bucket every night, your Glue Job uses bookmark state to focus strictly on new data—saving time, compute resources, and budget.

If you run scheduled daily Glue jobs, check whether your pipeline is re-reading historical data—enabling Job Bookmarks is one of the highest-leverage optimizations you can make.

To learn more, watch this video guide:
- [AWS Glue Job Bookmarks Guide (YouTube)](https://www.youtube.com/watch?v=A855y2NeDEo)

**Tags:** `#AWS` `#Glue` `#GlueBookmarks` `#ETL` `#DataEngineering` `#Serverless` `#CloudComputing` `#DataPipeline` `#awsstudygroup` `#fcaicloud` `#cloudjourney`
