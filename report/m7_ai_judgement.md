# **AI Usage and Judgment**

## **Where AI helped**

* Drafting SQL queries in google colab.  
* Identifying possible data quality issues.  
* Structuring the experiment analysis.  
* Reviewing the contribution margin calculation.

## **How I verified the output**

* Compared raw and cleaned row counts.  
* Manually checked sample UTC-to-IST conversions.  
* Reconciled GMV and refund totals.  
* Independently calculated contribution margin for sample orders.  
* Verified that experiment users with zero orders were included.

## **Example of an AI error**

Refund / GMV reconciliation error: The AI subtracted refund amounts from net GMV using a join on order\_id without first aggregating partial refunds, causing orders with multiple refunds to be duplicated and overstating total GMV. I caught it while reconciling GMV and refund totals against the raw table and fixed it by pre-aggregating refunds by order\_id in a CTE before joining.

UTC-to-IST date boundary error: The AI applied a fixed date filter before converting order timestamps from UTC to IST, shifting orders placed between 00:00 and 05:30 IST into the previous day. I caught it during your manual sample timestamp checks and fixed it by converting timestamps to IST before truncating to date and filtering.

