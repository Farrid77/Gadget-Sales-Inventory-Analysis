# Gadget Sales Analysis

## 1. Objective

The purpose of this analysis is to examine gadget sales records, identify sales trends and calculate revenue using verified transaction data.

## 2. Required Sales Information

The following fields are required for a complete sales analysis:

| Field | Description |
|---|---|
| Transaction ID | Unique sales reference |
| Sale Date | Date of transaction |
| Product ID | Identifier for the product sold |
| Product Name | Name of the gadget |
| Quantity Sold | Number of units sold |
| Unit Selling Price | Selling price per unit |
| Total Revenue | Quantity sold multiplied by unit selling price |

## 3. Revenue Calculation

The basic formula is:

**Revenue = Quantity Sold × Unit Selling Price**

For example, if a business sells 10 smartphones at ₦150,000 each:

Revenue = 10 × ₦150,000

Revenue = ₦1,500,000

This is a hypothetical example, not an actual transaction from the project workbook.

## 4. Excel Formulas

Assuming the sales worksheet contains:

- Quantity Sold in column E.
- Unit Selling Price in column F.
- Total Revenue in column G.

The revenue formula in cell G2 would be:

`=E2*F2`

To calculate total revenue:

`=SUM(G2:G1000)`

The range should be adjusted to match the actual dataset.

## 5. Monthly Revenue Analysis

Monthly revenue can be calculated by grouping verified transactions according to their sale dates.

A PivotTable can be used to summarise revenue by month.

However, monthly performance cannot be established without actual transaction dates and sales records.

## 6. Data Limitations

The initial workbook did not contain actual sales transaction records.

Therefore:

- Actual total revenue cannot be established.
- Monthly revenue cannot be calculated.
- Product sales performance cannot be compared.
- Sales trends cannot be reliably identified.

## 7. Recommendations

1. Obtain complete sales transaction records.
2. Ensure every transaction has a valid date and product identifier.
3. Record quantities and selling prices accurately.
4. Check for duplicate transaction IDs.
5. Validate revenue calculations before preparing reports.

## 8. Conclusion

The analysis establishes the calculations and data requirements needed for reliable gadget sales reporting.

Actual financial findings will remain pending until verified transaction records are available.

**Data status:** Incomplete — actual sales transactions not supplied.
