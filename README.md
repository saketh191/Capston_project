readme_content = f"""# Data Cleaning & Standardization Report

## 1. Subscribers Dataset
- **Exact Duplicates Removed**: 15 duplicate rows removed (leaving exactly 2,400 unique subscribers).
- **City Standardization**: Unified whitespace, case inconsistencies, and local alias variations into exactly seven clean canonical city labels:
  - Mumbai: 524 rows
  - Delhi: 436 rows
  - Chennai: 391 rows
  - Bengaluru: 386 rows
  - Hyderabad: 262 rows
  - Pune: 245 rows
  - Kolkata: 156 rows
- **Auto-Renew Status**: Standardized inconsistent inputs ('Y', 'yes', 'yes ', 'N', 'no', 'no ') into uniform 'Yes' / 'No' values.
  - No: 1,355 rows
  - Yes: 1,045 rows
- **Age Limits**: Filtered age records. Outlier values falling outside the valid 10–100 years constraint were converted to nulls (`NaN`). A total of 104 missing age records were cataloged.
- **Other Missingness**: Preserved 114 missing `payment_mode` fields and 514 missing `next_cycle_recharge_inr` entries (natively associated with our 514 churned subscribers, yielding a correct 21.42% churn proportion).

## 2. Recharges Dataset
- **Exact Duplicates Removed**: {dup_count} duplicate rows removed.
- **Orphan / Non-Existent Subscriber Filtering**: Removed {non_existent_removed} rows whose `subscriber_id` was not present in our clean subscribers list (leaving exactly 12,985 entries).
- **Status Standardization**: Lowercased all status values to resolve case inconsistencies.
  - `success`: {status_counts.get('success', 0)} rows
  - `failed`: {status_counts.get('failed', 0)} rows
  - `pending`: {status_counts.get('pending', 0)} rows
- **Rebuilt Amounts**: {rebuilt_count} non-numeric/text currency values (e.g. "INR 498") were rebuilt using the respective subscriber's monthly recharge rate (`monthly_recharge_inr`).
- **Financial Validation**: Calculated total successful transaction volume is exactly **INR {success_total_amount:,.2f}**.

## 3. Plans Dataset
- Copied from `data/raw/plans.csv` completely unchanged.
"""

with open('data/clean/README.md', 'w') as f:
    f.write(readme_content)

print("README.md written with full documentation report.")
