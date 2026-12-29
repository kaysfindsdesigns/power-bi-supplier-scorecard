# Who gets the first call? | Worked solution

[Return to the challenge](README.md) · [Reference measures](measures.dax) · [Source data](Friday-Dispatch-Supplier-Scorecard.csv)

**Call Birch on Thursday.** Ask for a recovery date for B04 and B05. Cedar has a missed promise too, but its late line is already in the shop.

## Reconcile the scorecard

Both rates use the same count of on-time lines. The first divides by receipts from the due group. The second divides by all lines due.

| Close | Plant | Due | Received | On time | Received rate | All-due rate | Open overdue |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Dec 17 | Birch | 5 | 3 | 3 | 100% | 60% | $2,040 |
| Dec 17 | Cedar | 5 | 5 | 4 | 80% | 80% | $0 |
| Dec 17 | **Total** | **10** | **8** | **7** | **87.5%** | **70%** | **$2,040** |
| Dec 18 | Birch | 5 | 4 | 3 | 75% | 60% | $240 |
| Dec 18 | Cedar | 5 | 5 | 4 | 80% | 80% | $0 |
| Dec 18 | **Total** | **10** | **9** | **7** | **77.8%** | **70%** | **$240** |

Thursday's combined received rate is 7/8. Averaging 100% and 80% would give 90% and incorrectly give the two plants equal weight. Friday's combined rate is 7/9, rounded here to one decimal place.

## Follow the lines

| Line | What happened | How it changes the decision |
| --- | --- | --- |
| B04 | Due Dec 15, received Dec 18, $1,800 | Open on Thursday. On Friday it joins the received denominator. It can never join the on-time numerator. |
| B05 | Due Dec 16, still open, $240 | Chase this line on Friday. Ask for the expected arrival and identify any customer commitments. |
| C02 | Due Dec 10, received Dec 11, $600 | A late receipt counts against punctuality but contributes no open dollars on either day. |
| C06 | Due Dec 21, received Dec 17, $450 | Already in stock but outside the due group at both closes. |
| B06 | Due Dec 21, no receipt, $2,600 | Still open and not yet due. Leave it out of both snapshots. |

**Why Birch falls from 100% to 75%.** Thursday's dashboard sees three timely receipts and misses two open lines. Friday adds one late receipt. Three on time out of four received is 75%. Both missed promises were already visible in the all-due rate, which stays at 3/5. The open balance falls by $1,800.

## A buyer's note for Friday

> Ask Birch for a firm arrival date for B05, worth $240. B04 has arrived, so only one overdue line is outstanding. Check which orders depend on B05. Before moving future work, compare a longer run of similar orders and the cost of a shortage.

Open purchase value measures exposure. It cannot tell us lost profit or which customer is most at risk.

## Test the model

- **Blank receipt filter.** Removing blanks drops B05 and B06. Only B05 belongs in Thursday's due group. B04 has a date in the export, so it survives that filter even though it was open on Thursday. Compare the receipt date with the cutoff as well.
- **Eleven due lines.** Check C06. An early arrival cannot bring its promise into the reporting period.
- **Only $240 overdue on Thursday.** Check B04. A later receipt must still count as open at the earlier close.
- **Friday total of 77.5%.** Divide seven by nine instead of averaging the two displayed rates.

## Review your portfolio

Award one point for each item you can demonstrate.

- [ ] My report shows both dates, ten due lines at each close and the two different denominators.
- [ ] My totals reconcile to 7/8 and 7/9, with the all-due rate unchanged.
- [ ] I can explain the $1,800 change using B04 and identify the remaining line.
- [ ] My buyer's note names an action and a reason to wait before reallocating orders.
