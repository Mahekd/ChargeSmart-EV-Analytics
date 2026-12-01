# ChargeSmart — Data Dictionary

## 1. Dataset Overview

- **Source:** ChargePlace Scotland
- **Reporting period:** October 2026
- **Charging session records:** 57,403
- **Charging point performance records:** 1,765
- **Data status:** Raw, before cleaning

## 2. Charging Sessions Dataset

**Filename:** `sessions_2026_10.xlsx`

**Granularity:** One row per recorded charging session.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| site_name | str | Name of the charging location | Site-level performance |
| charging_point_id | str | Charging point identifier | Data integration and charger-level analysis |
| charging_type | str | Charging category | Charger type comparison |
| connector_id | int64 | Connector identifier | Connector-level analysis |
| currency | str | Transaction currency | Financial validation |
| amount | float64 | Recorded transaction amount in GBP | Financial performance analysis |
| consum | float64 | Recorded energy consumption; unit requires confirmation | Energy consumption analysis |
| duration_time | object | Recorded session duration with mixed Python types | Session duration analysis |
| start_time | datetime64[us] | Recorded session start timestamp | Temporal demand analysis |
| Local authority area | str | Local authority associated with the session | Geographical analysis |

## 3. Charge Point Performance Dataset

**Filename:** `charge_points_2026_10.xlsx`

**Granularity:** One row per charging point in the monthly performance report.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| CPID | object | Charging point identifier containing integers and strings | Primary key candidate and data integration |
| Reliability (%) | float64 | Reported charging point reliability percentage | Operational performance analysis |
| Local Authority | str | Local authority associated with the charging point | Regional comparisons |
| Host / Owner | str | Reported infrastructure host or owner | Ownership analysis |
| Manufacturer | str | Charging equipment manufacturer | Manufacturer performance analysis |

## 4. Dataset Relationships

The datasets have a candidate many-to-one relationship:

`charging_point_id → CPID`

Identifier comparison after temporary string conversion and whitespace removal:

| Metric | Value |
|---|---:|
| Unique session charging point IDs | 1,443 |
| Unique performance report CPIDs | 1,765 |
| Matched charging point IDs | 1,186 |
| IDs only in sessions | 257 |
| IDs only in performance report | 579 |
| Identifier match coverage | 82.19% |
| Matched session records | 46,275 |
| Unmatched session records | 11,128 |
| Session match coverage | 80.61% |

No duplicate CPIDs were introduced through temporary identifier standardization.

## 5. Data Quality Summary

- No Pandas-detected missing values.
- No exact duplicate rows.
- Mixed duration representations.
- Mixed charging point identifier types.
- Inconsistent manufacturer and owner labels.
- Suspicious duration values.
- Positive consumption recorded alongside zero duration.
- Extreme transaction amounts requiring investigation.
- Incomplete identifier matching between datasets.

## 6. Analytical Limitations

- The source definition and unit of consumption require confirmation.
- The calculation methodology for reliability requires confirmation.
- Timestamp timezone conventions require validation.
- Recorded transaction amounts do not necessarily represent collected revenue.
- Separate active charging and connected durations are unavailable.
- True occupancy utilization cannot be calculated without reliable capacity and availability information.
- Missing session matches do not necessarily indicate unused charging points.
- Zero recorded transaction amounts do not establish revenue leakage.

This dictionary will be updated after data cleaning, integration and feature engineering.# ChargeSmart — Data Dictionary

## 1. Dataset Overview

- **Source:** ChargePlace Scotland
- **Reporting period:** October 2026
- **Charging session records:** 57,403
- **Charging point performance records:** 1,765
- **Data status:** Raw, before cleaning

## 2. Charging Sessions Dataset

**Filename:** `sessions_2026_10.xlsx`

**Granularity:** One row per recorded charging session.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| site_name | str | Name of the charging location | Site-level performance |
| charging_point_id | str | Charging point identifier | Data integration and charger-level analysis |
| charging_type | str | Charging category | Charger type comparison |
| connector_id | int64 | Connector identifier | Connector-level analysis |
| currency | str | Transaction currency | Financial validation |
| amount | float64 | Recorded transaction amount in GBP | Financial performance analysis |
| consum | float64 | Recorded energy consumption; unit requires confirmation | Energy consumption analysis |
| duration_time | object | Recorded session duration with mixed Python types | Session duration analysis |
| start_time | datetime64[us] | Recorded session start timestamp | Temporal demand analysis |
| Local authority area | str | Local authority associated with the session | Geographical analysis |

## 3. Charge Point Performance Dataset

**Filename:** `charge_points_2026_10.xlsx`

**Granularity:** One row per charging point in the monthly performance report.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| CPID | object | Charging point identifier containing integers and strings | Primary key candidate and data integration |
| Reliability (%) | float64 | Reported charging point reliability percentage | Operational performance analysis |
| Local Authority | str | Local authority associated with the charging point | Regional comparisons |
| Host / Owner | str | Reported infrastructure host or owner | Ownership analysis |
| Manufacturer | str | Charging equipment manufacturer | Manufacturer performance analysis |

## 4. Dataset Relationships

The datasets have a candidate many-to-one relationship:

`charging_point_id → CPID`

Identifier comparison after temporary string conversion and whitespace removal:

| Metric | Value |
|---|---:|
| Unique session charging point IDs | 1,443 |
| Unique performance report CPIDs | 1,765 |
| Matched charging point IDs | 1,186 |
| IDs only in sessions | 257 |
| IDs only in performance report | 579 |
| Identifier match coverage | 82.19% |
| Matched session records | 46,275 |
| Unmatched session records | 11,128 |
| Session match coverage | 80.61% |

No duplicate CPIDs were introduced through temporary identifier standardization.

## 5. Data Quality Summary

- No Pandas-detected missing values.
- No exact duplicate rows.
- Mixed duration representations.
- Mixed charging point identifier types.
- Inconsistent manufacturer and owner labels.
- Suspicious duration values.
- Positive consumption recorded alongside zero duration.
- Extreme transaction amounts requiring investigation.
- Incomplete identifier matching between datasets.

## 6. Analytical Limitations

- The source definition and unit of consumption require confirmation.
- The calculation methodology for reliability requires confirmation.
- Timestamp timezone conventions require validation.
- Recorded transaction amounts do not necessarily represent collected revenue.
- Separate active charging and connected durations are unavailable.
- True occupancy utilization cannot be calculated without reliable capacity and availability information.
- Missing session matches do not necessarily indicate unused charging points.
- Zero recorded transaction amounts do not establish revenue leakage.

This dictionary will be updated after data cleaning, integration and feature engineering.  # ChargeSmart — Data Dictionary

## 1. Dataset Overview

- **Source:** ChargePlace Scotland
- **Reporting period:** October 2026
- **Charging session records:** 57,403
- **Charging point performance records:** 1,765
- **Data status:** Raw, before cleaning

## 2. Charging Sessions Dataset

**Filename:** `sessions_2026_10.xlsx`

**Granularity:** One row per recorded charging session.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| site_name | str | Name of the charging location | Site-level performance |
| charging_point_id | str | Charging point identifier | Data integration and charger-level analysis |
| charging_type | str | Charging category | Charger type comparison |
| connector_id | int64 | Connector identifier | Connector-level analysis |
| currency | str | Transaction currency | Financial validation |
| amount | float64 | Recorded transaction amount in GBP | Financial performance analysis |
| consum | float64 | Recorded energy consumption; unit requires confirmation | Energy consumption analysis |
| duration_time | object | Recorded session duration with mixed Python types | Session duration analysis |
| start_time | datetime64[us] | Recorded session start timestamp | Temporal demand analysis |
| Local authority area | str | Local authority associated with the session | Geographical analysis |

## 3. Charge Point Performance Dataset

**Filename:** `charge_points_2026_10.xlsx`

**Granularity:** One row per charging point in the monthly performance report.

| Column | Raw Data Type | Description | Analytical Purpose |
|---|---|---|---|
| CPID | object | Charging point identifier containing integers and strings | Primary key candidate and data integration |
| Reliability (%) | float64 | Reported charging point reliability percentage | Operational performance analysis |
| Local Authority | str | Local authority associated with the charging point | Regional comparisons |
| Host / Owner | str | Reported infrastructure host or owner | Ownership analysis |
| Manufacturer | str | Charging equipment manufacturer | Manufacturer performance analysis |

## 4. Dataset Relationships

The datasets have a candidate many-to-one relationship:

`charging_point_id → CPID`

Identifier comparison after temporary string conversion and whitespace removal:

| Metric | Value |
|---|---:|
| Unique session charging point IDs | 1,443 |
| Unique performance report CPIDs | 1,765 |
| Matched charging point IDs | 1,186 |
| IDs only in sessions | 257 |
| IDs only in performance report | 579 |
| Identifier match coverage | 82.19% |
| Matched session records | 46,275 |
| Unmatched session records | 11,128 |
| Session match coverage | 80.61% |

No duplicate CPIDs were introduced through temporary identifier standardization.

## 5. Data Quality Summary

- No Pandas-detected missing values.
- No exact duplicate rows.
- Mixed duration representations.
- Mixed charging point identifier types.
- Inconsistent manufacturer and owner labels.
- Suspicious duration values.
- Positive consumption recorded alongside zero duration.
- Extreme transaction amounts requiring investigation.
- Incomplete identifier matching between datasets.

## 6. Analytical Limitations

- The source definition and unit of consumption require confirmation.
- The calculation methodology for reliability requires confirmation.
- Timestamp timezone conventions require validation.
- Recorded transaction amounts do not necessarily represent collected revenue.
- Separate active charging and connected durations are unavailable.
- True occupancy utilization cannot be calculated without reliable capacity and availability information.
- Missing session matches do not necessarily indicate unused charging points.
- Zero recorded transaction amounts do not establish revenue leakage.

This dictionary will be updated after data cleaning, integration and feature engineering.