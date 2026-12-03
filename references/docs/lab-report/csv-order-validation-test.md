# LAB-03 — CSV Order Validation Test

**Date:** December 3, 2026  
**Environment:** Python 3.12, local test environment  
**Subject:** Order import validation

## 1. Introduction

A small inventory application imports customer orders from CSV files. Before storing the records, the application must identify duplicate order IDs and records with missing identifiers.

This investigation evaluates whether the validation script correctly identifies these invalid records while accepting valid orders.

## 2. Methodology

A sample CSV file containing five order records was prepared. Three records contained valid, unique identifiers, one repeated an existing identifier, and one had no identifier.

The CSV file was submitted to the validation script using the command:

`python validate_orders.py sample_orders.csv`

The reported results were compared against the expected outcomes for each record.

## 3. Results

The following results were observed in this illustrative test.

| Order ID | Expected outcome | Observed outcome |
|---|---|---|
| ORD-101 | Accepted | Accepted |
| ORD-102 | Accepted | Accepted |
| ORD-102 (repeated) | Rejected | Rejected |
| ORD-103 | Accepted | Accepted |
| Missing ID | Rejected | Rejected |

The script reported:

- Total records processed: 5
- Accepted records: 3
- Rejected duplicate records: 1
- Rejected records with missing IDs: 1

All five observed outcomes matched their expected results.

## 4. Discussion

The results indicate that the script correctly handled the duplicate and missing-identifier cases included in this test.

The repeated ORD-102 identifier was rejected, while the three records with unique identifiers were accepted. The missing-identifier record was also rejected.

However, this experiment covered only five predetermined records. It did not establish how the script would behave with malformed CSV files, large datasets, or simultaneous imports.

Therefore, the results support correctness for the tested cases but do not establish that the validation mechanism is reliable under all possible conditions.

## 5. Conclusion

The validation script successfully identified the invalid records in the prepared dataset.

All expected outcomes matched the observed results, meeting the objective of this limited investigation.

Additional testing with malformed input and larger datasets is recommended before using the script in a production environment.