# Who gets the first call?

**A Power BI supplier scorecard challenge from Friday Dispatch**  
12 fictional purchase order lines · 2 pressing plants · 1 buying decision

It's Thursday, December 17, 2026. Your record shop can make one call before the plants close. The dashboard shows how often each plant delivered on time.

![Thursday at close. Birch delivered 3 of 3 received lines on time (100%). Cedar delivered 4 of 5 on time (80%). Which plant would you call?](supplier-scorecard.png)

<details>
<summary>Starting figures in table form</summary>

| Supplier | On time among receipts | Dashboard score |
| --- | ---: | ---: |
| Birch | 3 of 3 | 100% |
| Cedar | 4 of 5 | 80% |

</details>

**Your job is to get overdue stock moving. Who do you call?** Write down a name before you open the data. Keep that first answer for your portfolio.

## Start with the data

Open [Friday-Dispatch-Supplier-Scorecard.csv](Friday-Dispatch-Supplier-Scorecard.csv) and select **Download raw file**. In Power BI Desktop, choose **Get data → Text/CSV**. Name the table `PO`. Use this one table with no date relationships or page filters.

| Column | Power BI type | Meaning |
| --- | --- | --- |
| `LineID` | Text | Unique purchase order line |
| `Supplier` | Text | Pressing plant |
| `PromisedDate` | Date | Last day the delivery counts as on time |
| `FirstReceiptDate` | Date | Day the complete line arrived. Keep missing dates null. |
| `LineUSD` | Whole number | Purchase value of the line in US dollars |

You have Friday's export. To reconstruct Thursday, treat every receipt after Thursday as still open. Each line arrives in full, with no cancellations or partial receipts. A blank means no receipt through Friday's close.

## Build one report page

1. **Set the close.** Create a measure named `As Of Day` with `As Of Day = DATE ( 2026, 12, 17 )`. Include only lines promised by the close, even if a later promise arrived early.
2. **Rebuild the score.** Use `Supplier` for matrix rows. Count lines due, lines received from that group by the close, and lines delivered on time from that group. Show two rates with the same numerator. Divide first by received lines, then by all lines due. Format both as percentages.
3. **Decide whom to call.** Sum the value of due lines still open. Show the line IDs behind that amount. State the recovery question you would ask the plant.
4. **Advance one day.** Capture Thursday's results, then change 17 to 18 in the measure. Keep the same CSV. Explain why a delivery can make the score worse while improving the stock position.

**Check your work.** The two suppliers together have ten lines due at each close. Recalculate total rates from the counts. An average of supplier percentages can mislead you.

## What to put in your portfolio

Show both dated snapshots, the matrix and a short buyer's note. Include a specific line, its value, a next action and one piece of evidence you would want before shifting future orders. State whether the data changed your first answer.

> At the close on ___, I would call ___ about ___. The dashboard shows ___ because ___. Tomorrow I would check ___ before deciding ___.

**Interview question**  
A colleague proposes filtering out every row with a blank receipt date. Which lines would disappear from your Thursday decision? Would the same filter catch a Friday delivery that was still missing on Thursday?

## Compare your answer

- [Seven reference DAX measures](measures.dax) — create each measure separately, including the cutoff.
- [Worked solution and a four-point review](solution.md) — reconcile the two days and test the buyer's recommendation.

## About this case

Friday Dispatch created this fictional exercise for learners. Please credit Friday Dispatch and link back to this project when sharing your own analysis.

The purchasing question comes from Chapter 10 of [The Decisions Behind the Dashboard: Supply Chain Analytics with Power BI](https://www.amazon.com/dp/B0HXZ27PW8). The author earns royalties on book sales. Everything you need for this case is in this repository.
