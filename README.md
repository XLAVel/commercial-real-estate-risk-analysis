# Commercial Real Estate Risk Analysis (Excel)

![Overview of results](screenshots/overview.jpg)

An Excel analysis of 12 office and retail buildings: which are worth keeping, and which are about to be hurt by leases ending.

> **Sample data.** Every building, tenant and figure is generated. It shows the method, not a real portfolio or the real market.

Full write-up: [case study on my portfolio](https://xavierveloso.com/projects/commercial-real-estate-risk/)

## Findings

- **A 10.2% yield rests on one tenant.** One law firm pays 40% of the rent at Beacon Street Tower, and its lease ends in October 2027. Without it, NOI falls from $1.53M to $49K, against $822K of debt payments.
- **The fullest building earns the least.** Larkspur Village is 100% leased but yields 5.5% on equity, the lowest of the twelve.
- **31% of the rent is up for renewal by 2028.** If 65% of it renews at market rent and the rest sits empty, NOI falls 15%.

## Recommendations

1. **Protect Beacon Street Tower.** Open renewal talks with the law firm now.
2. **Price a sale of Larkspur Village.** It frees about $10.9M after the loan and selling costs.
3. **Fill Dover Business Park.** Its empty space is worth about $618,000 a year at market rent.
4. **Start the Alder Point loan early.** It matures in 2027, while 34% of the rent ends by 2028.

## The workbook

The Excel workbook runs on live formulas, so changing the renewal rate, minimum yield or leasing costs updates every sheet.

| Lease expirations | Summary |
|---|---|
| ![Lease Expirations sheet](screenshots/lease-expirations.jpg) | ![Summary sheet](screenshots/workbook-summary.jpg) |

## Files

| File | What it is |
|---|---|
| `properties.csv` | The 12 buildings, with size, market rent, appraised value and loan |
| `rent_roll.csv` | Every suite, with tenant, lease dates, rent and expense recoveries |
| `operating_expenses.csv` | Yearly operating costs for each building |
| `screenshots/` | The results overview and two sheets from the workbook |

## Author

**Xavier Veloso** · [Portfolio](https://xavierveloso.com/) · [LinkedIn](https://www.linkedin.com/in/xavierveloso/)
