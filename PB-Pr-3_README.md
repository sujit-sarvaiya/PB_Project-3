# Power BI Sales Analysis Project

## Project Overview

This project is built in **Microsoft Power BI** using a star schema data
model. The goal is to demonstrate hands-on skills in **data modeling,
DAX, time intelligence, filter context handling**, and **matrix-based
reporting**.

All insights are displayed using **a single Matrix visual**, strictly
following the project requirements.

------------------------------------------------------------------------

## Dataset Tables

The following tables were used:

-   **Sales_Fact**
-   **Returns_Fact**
-   **Customer_Dim**
-   **Product_Dim**
-   **Date_Dim**
-   **Region_Dim**

------------------------------------------------------------------------

## Data Modeling

-   Star schema implemented
-   Fact tables connected to dimension tables using **Many-to-One**
    relationships
-   Single-direction filter flow maintained
-   Returns_Fact linked to Sales_Fact using `SalesID`

------------------------------------------------------------------------

## Calculated Columns

Created using **DAX (Data View)**:

1.  **Profit**\
    `SalesAmount - Cost`

2.  **ReturnFlag**\
    Identifies whether a transaction was Returned or Not Returned

3.  **Customer Full Name**\
    Concatenation of First Name and Last Name

4.  **Product Category**\
    Retrieved using the `RELATED()` function

------------------------------------------------------------------------

## Measure Management

-   A dedicated table named **Measure_Table** was created
-   All DAX measures are stored in this table for better organization

------------------------------------------------------------------------

## Measures Implemented

-   Total Sales
-   Total Cost
-   Total Profit
-   Average Sale per Transaction
-   Return Rate %
-   Year-To-Date (YTD) Sales
-   Sales Last Year (LY)
-   Running Total
-   Year-over-Year Sales Growth
-   Current vs Previous Month Sales Difference

------------------------------------------------------------------------

## Major Issue & Resolution

### Issue:

Return Rate % was displaying incorrect values (greater than 100%) at
lower hierarchy levels.

### Root Cause:

Row-level duplication caused by improper filter context propagation.

### Solution:

-   Used `DISTINCTCOUNT()` instead of `COUNT()`
-   Controlled filter context using `REMOVEFILTERS()`
-   Applied proper percentage formatting

Result: Return Rate % is now accurate at **all hierarchy levels**.

------------------------------------------------------------------------

## Time Intelligence

The following DAX functions were used: - `TOTALYTD()` -
`SAMEPERIODLASTYEAR()` - `DATESBETWEEN()`

These were applied to analyze sales trends across months and years.

------------------------------------------------------------------------

## Matrix Visual Configuration

**Only ONE Matrix visual** was used.

### Rows (Hierarchy):

-   Region\
-   Month\
-   Product Category\
-   Customer Segment

### Values:

-   Total Sales
-   Total Profit
-   Return Rate %
-   YTD Sales
-   Running Total

No other visuals were used.

------------------------------------------------------------------------

## Final Outcome

-   All project requirements successfully completed
-   Errors identified, debugged, and resolved
-   Clean, scalable, and interview-ready Power BI report
-   Demonstrates strong understanding of DAX and filter context

------------------------------------------------------------------------

## Status

✅ **PROJECT COMPLETED SUCCESSFULLY**
