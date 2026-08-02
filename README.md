# UFood Marketing Campaign Analysis

## Summary

UFood's latest marketing campaign was not profitable. Each contact costs 3 and each acceptance generates 11, so a campaign breaks even at a 27.3% response rate. The campaign achieved 15.4%. Across 2,021 customers, this resulted in an estimated loss of 2,640.

This analysis explored whether customer characteristics and previous campaign behaviour could improve targeting. The strongest opportunity came from using campaign history: focusing on the 426 customers who had previously accepted an offer increased the response rate to 40.8% and changed the campaign outcome from a 2,640 loss to a 634 profit.

## Key findings

- **The campaign was not profitable as designed.** The overall response rate of 15.4% was below the 27.3% break-even threshold, meaning contacting every customer resulted in a financial loss.

- **Customer demographics were not strong enough for targeting.** The best-performing demographic group — customers with no teenagers at home — responded at 21.2%, still six percentage points below break-even.

- **Previous campaign behaviour was the strongest targeting signal.** Customers who had accepted at least one previous campaign responded at 40.8%, making this group profitable to target.

- **The highest response rate did not produce the highest profit.** Restricting targeting to customers with two or more previous acceptances increased the response rate to 52%, but reduced profit from 634 to 340 because the target group became too small.

- **Income was investigated but rejected as a standalone targeting rule.** Although the highest income band exceeded the break-even threshold, it contained only 29 customers — too few to generate meaningful returns or to provide a reliable estimate.

## Recommendation

Target future campaigns at customers who have previously accepted at least one offer. This group of 426 customers responded at 40.8%, exceeding the 27.3% break-even threshold and turning a 2,640 loss into an estimated 634 profit.

- **Do not tighten the rule further.** Restricting to two or more prior acceptances raises the response rate but lowers total profit, because the eligible group shrinks faster than the response rate improves.

- **Take no action on the remaining 1,595 customers under current campaign economics.** At an 8.6% response rate, contacting them loses money. This is a conclusion about the current cost structure, not about the customers: if contact costs fell below roughly 0.95 per customer, this group would become profitable to approach.

- **Run a randomised holdout with the next campaign.** Withhold the campaign from a randomly selected portion of eligible customers. This is the only way to establish whether campaigns build receptiveness over time or simply identify customers who were always receptive — a distinction that determines whether the excluded group is a permanent write-off or a future opportunity.

## What this analysis cannot show

This analysis identifies which customers are likely to respond. It cannot show that previous campaigns *caused* those customers to become more receptive.

Customers were not randomly assigned to receive campaigns, so two explanations remain indistinguishable. Campaigns may increase future receptiveness, or some customers may have been more receptive from the outset, with campaigns repeatedly identifying the same group.

The distinction matters commercially. If campaigns build receptiveness, contacting some currently unprofitable customers may create future value. If receptiveness is fixed, that spend is permanently wasted.

A randomised holdout would separate the two, at a cost limited to the foregone revenue from the withheld group. Full reasoning is in Section 6 of the notebook.

## Data quality notes

The dataset was pre-cleaned before it was received, and the supplied data dictionary does not describe the file as delivered. Issues identified during investigation:

- **Unknown missing-value handling.** `Income` is stored as a float despite containing only whole numbers, indicating missing values were present and resolved before delivery. Whether affected customers were removed or had values imputed is unknown.

- **184 duplicate rows.** These were identical across all 39 columns, including income to the exact unit. Coincidence being implausible, they were treated as a preprocessing artefact and removed, leaving 2,021 records.

- **A broken derived column.** `MntRegularProds` was calculated as `MntTotal - MntGoldProds`, but `MntTotal` excludes gold spending. This produced negative values for three customers, so the column was dropped rather than patched.

- **17 undocumented columns.** These were grouped by likely origin and verified where possible. `AcceptedCmpOverall` was confirmed to exclude `Response`, ruling out target leakage. `Age` and `Customer_Days` could not be verified, as their source fields were removed before delivery.

- **Outliers appear to have been removed before delivery.** No implausible values remain in any column, which is unusual for customer data. The high-income tail may be truncated, which would make profitability estimates conservative.

- **Unit economics are inferred.** `Z_CostContact` (3) and `Z_Revenue` (11) are undocumented. Their interpretation as cost per contact and revenue per acceptance is based on column names and business context, and all profit figures depend on it. The currency is unspecified; figures are reported in the data's native units.


## Data source

UFood Data Analyst case study