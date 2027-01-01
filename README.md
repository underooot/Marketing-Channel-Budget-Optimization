# Marketing Channel Budget Optimization

How to split a fixed digital marketing budget across five channels, solved with linear programming in Excel Solver.

## Business problem

A company is moving its advertising online. It has $30,000 to spend on Email, SMS, Facebook, Instagram and YouTube. A campaign costs $90 on Email but $420 on Facebook, and people spend a different amount of time on each. Splitting the money equally wastes a large part of it.

**Question:** how many campaigns should run on each channel to get the most engagement from the budget?

**Who uses the answer:** the marketing manager, when planning the campaign budget.

## Result

**The optimized plan gives 80% more engagement than splitting the same budget equally.**

![Engagement per dollar and total engagement](images/channel_optimization.png)

| Channel | Cost per campaign | Campaigns | Spend | Engagement (seconds) |
|---|---|---|---|---|
| Email | $90 | 200 | $18,000 | 1,097 |
| SMS | $120 | 92 | $11,040 | 263 |
| Facebook | $420 | 1 | $420 | 8 |
| Instagram | $210 | 1 | $210 | 3 |
| YouTube | $300 | 1 | $300 | 3 |
| **Total** | | **295** | **$29,970** | **1,375** |

Facebook holds attention longest per campaign (7.8 seconds), but it costs too much. Email gives about three times more engagement per dollar than Facebook.

## Recommendations

1. Fund Email up to its limit, then put the rest into SMS.
2. Keep Facebook, Instagram and YouTube at one campaign each until their cost falls or their engagement improves.
3. If the budget grows by 15% to $34,500, solve again. Email rises to 230 campaigns, SMS to 107, and engagement to 1,582.

## Method

- **Data:** 189 records of time spent on each channel.
- **Goal:** maximise total engagement (campaigns x average time spent).
- **Limits:** total spend within budget, no channel above 60% of the budget, at least one campaign per channel, whole campaigns only.
- **Solver:** Simplex LP with whole-number campaigns.

The 60% limit matters. Without it, nearly all the money would go to Email and engagement would reach about 1,778, but the company would depend on one channel.

## Limitations

- The model assumes every campaign on a channel works equally well. In practice, people tire of the 200th email, so real engagement would be lower.
- Time spent is not the same as sales. The next step is to use conversions or revenue instead.
- The data and budget come from a class case study.

## Files

```
Channel_Budget_Optimization.xlsx    Data and both solved plans
images/                             Chart
```

## Tools

Excel (Solver, linear programming)

## Team

Group project for Marketing Analytics, PGDM (Analytics), SOIL School of Business Design. Repository by Utkarsh Suman | [LinkedIn](https://linkedin.com/in/utkarsh372)
