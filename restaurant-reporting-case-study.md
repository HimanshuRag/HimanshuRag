# Restaurant reporting requirements and UAT

The regional operations team needs to review two branches in one meeting. Branch managers want to explain changes in sales and service times, marketing wants to compare acquisition costs by channel, and the reporting owner needs to see whether each source loaded cleanly. This portfolio case uses a synthetic 2025 workbook. The roles and acceptance criteria below illustrate how the report can be specified and reviewed.

[Open the Power BI report and source workbook](https://github.com/HimanshuRag/franks-power-bi-portfolio)

![Manchester sales rose from £45,787 in January to £55,528 in December in the synthetic 2025 data.](./restaurant-sales-preview.png)

## Who needs to make a decision?

| Stakeholder | Decision | Reporting requirement |
| --- | --- | --- |
| Branch manager | Check whether sales and service performance are changing at their branch | Filter the sales and fulfilment pages by branch and month. Show monthly revenue, order volume and average fulfilment time. |
| Marketing lead | Decide which channels need a closer look before reallocating spend | Show acquisition cost by channel and month. Keep spend and the new-customer count at compatible levels of detail. |
| Pricing lead | Decide whether the pricing test warrants further investigation | Compare order counts and AOV for control and test groups. Calculate relative lift from the underlying averages. |
| Reporting owner | Identify a source or reporting week that needs reconciliation | Show records received, load rate, duplicate rate and failures by source, with a weekly trend. |

## Scope decisions

- **Keep events at their original level of detail.** Orders are individual transactions, marketing spend is monthly by channel, and quality records are weekly by source. Date and channel dimensions connect the three facts. That avoids multiplying spend or quality totals through an order-level join.
- **Treat branch-level CAC as out of scope.** Spend has no branch field. A branch filter would change the order-derived customer denominator while leaving channel spend untouched. The CAC page uses a month slicer.
- **Use the observed window for customer value and retention.** CLV is revenue per active customer during 2025. Retention compares months since first order against each cohort's month-zero base. Later cohort months remain blank where the sample period ends before they can be observed.
- **Separate experiment readout from a rollout decision.** The report describes the observed order-value difference. A rollout decision would also need the assignment protocol, uncertainty around uplift, and guardrails such as order volume or margin.

## Review workflow

```mermaid
flowchart LR
    A[Import orders, spend and source quality] --> B[Check weekly source reconciliation]
    B --> C{Load issues need investigation?}
    C -->|Yes| D[Review affected source and week]
    C -->|No| E[Review sales, acquisition and service KPIs]
    D --> F[Record the issue and rerun checks after correction]
    E --> G[Assign follow-up for the next operations review]
```

The flow shows how a team could use the report. The report itself uses an Excel import in Power BI Desktop.

## Requirements-to-UAT traceability

Start with the supplied workbook loaded and slicers cleared. The expected values below are for the synthetic baseline.

| ID | Acceptance check | Expected result | Review owner |
| --- | --- | --- | --- |
| R01 | Open Sales Overview and clear the branch and month slicers. | **61,281 orders**, **£1,079,891** sales and **£17.62** AOV. | Branch manager |
| R02 | Select Manchester on Sales Overview, then clear it. | AOV changes to **£18.41** and the Glasgow line is filtered out. Clearing the selection restores the overall figures. | Branch manager |
| R03 | Open Pricing A/B Test and check the order total and both group cards. | **3,508** experiment orders, **£17.52** control AOV and **£18.98** test AOV. Lift displays as **8.4%**. | Pricing lead |
| R04 | Open Customer Acquisition Cost and check the blended and channel figures. | **£89,040** spend and **12,947** new customers give **£6.88** blended CAC. In-store POS shows **£3.23**. The page offers a month slicer. | Marketing lead |
| R05 | Open Retention and check the month-zero column and the final cohort. | All 2025 cohorts begin at **100%**. The December cohort has no month-one value. | Reporting owner |
| R06 | Open Data Quality and reconcile the all-source cards. | **61,603** received records, **97.3%** loaded, **1.6%** duplicates and **9** load failures. | Reporting owner |

### When a figure fails a check

Record the page, filter selections, expected value and actual value. Reconcile to the workbook at the matching level of detail before changing a measure. For a CAC discrepancy, check the spend period and channel filters first. For a retention discrepancy, check which customers enter the cohort and whether the follow-up month falls within the reporting window.
