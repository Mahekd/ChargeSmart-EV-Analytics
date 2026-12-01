# ChargeSmart - Data Quality Issue Log

## Purpose

Track identified data quality issues, potential business impacts and proposed remediation strategies.

All issues are initially open until the relevant cleaning or validation procedures have been completed.

| ID | Issue | Evidence | Proposed Resolution | Status |
|---|---|---|---|---|
| DQ001 | Mixed duration types | 56,803 time values and 600 datetime values | Validate Excel serial values and standardize durations | Open |
| DQ002 | Mixed CPID types | 1,737 integers and 28 strings | Standardize identifiers as strings | Open |
| DQ003 | Inconsistent column names | Mixed capitalization, spaces and punctuation | Adopt snake_case naming | Open |
| DQ004 | Consumption unit unverified | Source column named consum | Confirm source definition | Open |
| DQ005 | Reliability methodology unverified | Reliability percentages available | Confirm calculation methodology | Open |
| DQ006 | Suspicious duration dates | Historical dates in duration values | Investigate invalid Excel serial values | Open |
| DQ007 | Identifier suffix variations | CPIDs containing -C suffix | Investigate candidate identifier mappings | Open |
| DQ008 | Inconsistent owner labels | 114 raw labels versus 110 normalized labels | Standardize verified equivalent labels | Open |
| DQ009 | Inconsistent manufacturer labels | 14 raw labels versus 13 normalized labels | Standardize verified manufacturer names | Open |
| DQ010 | Extreme transaction amounts | Ten highest amounts associated with CPID 52051 | Investigate billing patterns and flag anomalies | Open |
| DQ011 | Zero duration with positive consumption | 68 session records | Validate and flag duration inconsistencies | Open |
| DQ012 | Positive consumption with zero recorded fees | 6,247 session records | Investigate tariff and charging patterns | Open |
| DQ013 | Timezone-naive timestamps | No timezone attached to start_time | Confirm source timestamp convention | Open |
| DQ014 | Incomplete dataset matching | 11,128 unmatched session records | Investigate identifiers and preserve transactions using a left join | Open |
| DQ015 | Performance-only charging points | 579 identifiers without matching sessions | Investigate reporting coverage and identifier differences | Open |

## Data Cleaning Principles

1. Preserve the original source datasets.
2. Avoid unnecessary deletion of records.
3. Do not remove observations solely because they are statistical outliers.
4. Validate identifier mappings before applying them.
5. Preserve valid financial and consumption values where possible.
6. Document all transformations.
7. Validate record counts and aggregate totals before and after cleaning.
8. Distinguish confirmed errors from legitimate unusual business activity.
9. Never replace unknown reliability with an assumed value.

## Resolution History

To be populated during the data cleaning and integration stages.