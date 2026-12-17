# Inventory Reconciliation

## 1. Objective

The purpose of inventory reconciliation is to compare recorded stock quantities with stock movements and identify differences that require investigation.

## 2. Key Inventory Terms

| Term | Meaning |
|---|---|
| Opening Stock | Quantity available at the beginning of a period |
| Stock Received | Additional products received |
| Quantity Sold | Products sold during the period |
| Closing Stock | Quantity remaining at the end of the period |
| Stock Discrepancy | Difference between expected and physically counted stock |

## 3. Inventory Calculation

The basic formula is:

**Closing Stock = Opening Stock + Stock Received − Quantity Sold**

For example, using hypothetical figures:

- Opening stock: 50 units
- Stock received: 20 units
- Quantity sold: 15 units

Closing stock:

50 + 20 − 15 = 55 units

These figures are illustrative and are not actual transactions from the project workbook.

## 4. Excel Formula

Assuming:

- Opening Stock is in column B.
- Stock Received is in column C.
- Quantity Sold is in column D.
- Closing Stock is in column E.

The formula in cell E2 would be:

`=B2+C2-D2`

## 5. Stock Reconciliation

To identify inventory discrepancies, compare calculated closing stock with the physical stock count.

**Stock Discrepancy = Physical Stock Count − Calculated Closing Stock**

A non-zero result should be investigated.

Possible explanations include:
- Unrecorded sales.
- Incorrect stock entries.
- Damaged or missing products.
- Receiving errors.
- Duplicate or incomplete records.

## 6. Data Limitations

The initial workbook provided product information and opening-stock records but did not contain actual sales transaction records.

Consequently, verified closing stock cannot be calculated without the missing stock movement information.

## 7. Recommendations

1. Record every stock receipt.
2. Maintain accurate sales transaction records.
3. Conduct regular physical stock counts.
4. Investigate differences between recorded and physical stock.
5. Keep an audit trail of inventory adjustments.

## 8. Conclusion

Inventory reconciliation helps businesses maintain accurate stock records and identify discrepancies.

For this project, the reconciliation method and formulas are documented, but actual closing-stock calculations remain pending until the required transaction records are supplied.

**Inventory status:** Incomplete — stock movement records not supplied.
