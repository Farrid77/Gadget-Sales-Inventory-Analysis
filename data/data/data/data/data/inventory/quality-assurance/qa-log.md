# Quality Assurance Log

## 1. Purpose

This document records data-quality checks performed during the gadget sales and inventory analysis project.

The objective is to identify missing, inconsistent or unreliable information before producing business reports.

## 2. Data Sources Inspected

| Worksheet | Inspection Purpose |
|---|---|
| Product List | Review product details and opening-stock information |
| Sales Data | Check availability and completeness of transaction records |

## 3. Quality Assurance Checks

| QA Check | Expected Result | Status |
|---|---|---|
| Product information | Product records available for review | Available for inspection |
| Opening stock | Opening-stock quantities recorded | Available for inspection |
| Sales transactions | Actual sales records supplied | Missing |
| Transaction dates | Valid dates available | Not verifiable |
| Quantity sold | Recorded sales quantities available | Not verifiable |
| Selling prices | Verified transaction prices available | Not verifiable |
| Revenue calculations | Supported by actual sales records | Pending |
| Closing stock | Supported by stock movement records | Pending |

## 4. Identified Data Issues

### Issue 1: Missing Sales Transactions

**Description:** Actual sales transaction records were not supplied.

**Impact:** Actual revenue and monthly sales performance cannot be calculated.

**Recommended Action:** Obtain the original sales transaction records.

### Issue 2: Incomplete Stock Movement Information

**Description:** Opening-stock information is available, but the required stock movement records are missing.

**Impact:** Actual closing inventory cannot be reliably calculated.

**Recommended Action:** Obtain verified sales and stock receipt records.

### Issue 3: Unverifiable Transaction Details

**Description:** Without transaction records, sales dates, quantities and selling prices cannot be independently checked.

**Impact:** Sales calculations and product performance findings cannot be validated.

**Recommended Action:** Review complete source transactions before reporting financial results.

## 5. Data Integrity Decisions

The following controls were applied:

- No fictional sales transactions were created.
- Missing quantities were not estimated.
- Revenue was not confused with profit.
- Opening stock was not presented as closing stock.
- Unsupported calculations were identified as pending.
- Data limitations were documented.

## 6. Overall QA Assessment

The available product and opening-stock information provides a starting point for the analysis.

However, missing sales transactions prevent the completion of several important calculations.

The project therefore requires additional verified records before actual sales and inventory results can be approved.

**QA Status:** Incomplete data — further source records required.

## 7. Conclusion

Quality assurance helps ensure that business decisions are based on accurate and verifiable information.

Documenting missing information is preferable to producing misleading financial or inventory reports.
