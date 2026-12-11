# Interview Preparation – Junior Data Analyst

**Wangari Ndegwa** · BSc Actuarial Science · Python · SQL · R · Excel

## 60-second introduction
I'm an actuarial science graduate with two years at Mogo Auto in insurance claims and procurement, both data-driven roles. I then completed the PLP data analytics programme. For my capstone I cleaned over a million rows of online-retail transactions in Python and SQL, segmented customers with RFM analysis, and showed that 1,188 top customers produce 71% of revenue. I'm looking for a junior analyst role that combines my statistics background with business experience.

## Technical questions

### 1. Explain a LEFT JOIN
It returns every row from the left table and the matching rows from the right; unmatched right-side columns are `NULL`.
```sql
SELECT c.client_id, cl.claim_id
FROM clients c
LEFT JOIN claims cl ON c.client_id = cl.client_id;
```
Adding `WHERE cl.claim_id IS NULL` finds clients with no claims. Two pitfalls: one-to-many matches duplicate left rows and inflate totals, so I check row counts; and filtering right-table columns in `WHERE` turns it into an INNER JOIN, so those filters belong in `ON`.

### 2. How do you handle missing data?
1. **Measure** the share missing per column and look for patterns.
2. **Ask why** it is missing. Missingness can itself be meaningful.
3. **Choose a treatment:** drop if few and random; impute with the median (skewed numbers) or mode (categories); add a flag column; or fix at source.
4. **Document** each decision and check whether the conclusion changes.

### 3. Mean vs median
The mean uses every value but is pulled by outliers. The median is robust to skew. Claim amounts are right-skewed, so the median describes a typical claim better, while the mean is right for totals and budgets. A mean far above the median signals skew, so I report both.

### 4. What does a p-value mean?
It is the probability of a result at least as extreme as the one observed, assuming the null hypothesis is true. If p = 0.03, a difference this large would occur about 3% of the time by chance alone. It is not the probability that the null is true, and it says nothing about effect size, so I also report the effect and a confidence interval.

### 5. Sales suddenly dropped. What do you do?
1. Confirm it is real (pipeline, tracking or definition changes).
2. Size and date it; rule out seasonality.
3. Segment by region, product, channel and customer type.
4. Break sales into customers × conversion × order value and find what moved.
5. Check internal causes (price, stock-outs, campaigns) and external ones (competitors, holidays).
6. Report the likely causes with a chart and a recommended action.

## Behavioural questions (STAR)

### Improving a process with data
- **Situation:** As Insurance Officer at Mogo Auto, claims stalled because clients were slow to submit documents, delaying settlement and loan repayments.
- **Task:** Move claims from notification to settlement and get clients back on schedule.
- **Action:** I built an Excel tracker showing each claim's stage, missing documents and days open, sorted weekly by age. I added a document checklist sent on day one and a fixed follow-up schedule.
- **Result:** Claims moved faster, fewer files stalled on missing documents, and management got a weekly view of open claims and slow insurers.

### Limited budget and conflicting information
- **Situation:** In procurement, purchases often went to one familiar supplier without price comparison, and spending ran close to budget.
- **Task:** Source goods on time and stay within budget.
- **Action:** I made a comparison sheet scoring quotes on price, delivery time and reliability, used competing quotes to negotiate, and tracked deliveries against LPO dates.
- **Result:** Purchases were based on compared quotes, which lowered prices and kept the department within budget. Delivery tracking showed which suppliers were reliable and guided future orders.
