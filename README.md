# AWS Cost Optimization & Resource Analysis Toolkit

This Python module provides AWS FinOps utilities using `boto3`, `pandas`, and AWS APIs. It includes tools for analyzing costs, identifying underutilized resources, and finding unused assets like EBS volumes, snapshots, and Elastic IPs.

## Requirements

* Python 3.7+
* AWS credentials (configured via environment or AWS CLI)
* Required packages:

  ```bash
  pip install boto3 pandas python-dateutil
  ```

## Features

### 1. Get AWS Cost Summary by Service

Fetches monthly unblended cost data grouped by AWS service for a given time period.

```python
get_cost_summary(start_date: str, end_date: str) -> pd.DataFrame
```

* **Input**: Start and end dates in `YYYY-MM-DD` format.
* **Output**: Cost per AWS service as a sorted DataFrame.
* **Example**:

  ```python
  get_cost_summary("2025-06-01", "2025-09-01")
  ```

---

### 2. Cost by Service – Last 3 Months

Shortcut to return cost data for the past 3 months.

```python
cost_by_service_last_3_months() -> pd.DataFrame
```

* **Output**: 3-month historical cost summary by service.

---

### 3. List Unused EBS Volumes

Lists unattached (available) EBS volumes older than a specified number of days.

```python
list_unused_ebs_volumes(older_than_days=7, region_name="us-east-1") -> pd.DataFrame
```

* **Input**:

  * `older_than_days`: Default is 7 days.
  * `region_name`: AWS region.
* **Output**: DataFrame of unused volumes with size and creation time.

---

### 4. Identify Underutilized EC2 Instances

Detects running EC2 instances with low average CPU utilization over a time window.

```python
identify_underutilized_ec2(threshold_cpu=10, period_days=14, region_name="us-east-1") -> pd.DataFrame
```

* **Input**:

  * `threshold_cpu`: Percentage threshold for CPU.
  * `period_days`: Lookback window in days.
* **Output**: List of EC2 instances with average CPU usage below the threshold.

---

### 5. S3 Storage Insights

Retrieves total size and object count for S3 buckets (optionally filtered by prefix).

```python
s3_storage_insights(bucket_prefix=None, max_buckets=20) -> pd.DataFrame
```

* **Input**:

  * `bucket_prefix`: Optional prefix filter.
  * `max_buckets`: Maximum number of buckets to scan.
* **Output**: DataFrame showing storage size and object count per bucket.

---

### 6. Find Orphaned Snapshots and Unattached Elastic IPs

Identifies snapshots not linked to any AMI and EIPs not associated with any instance.

```python
orphaned_snapshots_and_elastic_ips(region_name="us-east-1") -> Tuple[pd.DataFrame, pd.DataFrame]
```

* **Output**:

  * First DataFrame: Orphaned snapshots
  * Second DataFrame: Unattached EIPs


## Notes

* All cost data is retrieved from AWS Cost Explorer via the `boto3` client.
* Make sure `Cost Explorer` is enabled in your AWS account.
* Some API calls (e.g., CloudWatch metrics) may require additional IAM permissions.


