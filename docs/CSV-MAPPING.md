# Match an unfamiliar CSV layout

Save [unknown-layout.csv](../fixtures/unknown-layout.csv) as a CSV file. It contains three invented transactions for practice. No provider supplied this layout. You can follow the whole exercise without opening or sharing a personal statement.

## Match the columns

Open **Import statement** and choose the saved file. Under **Match your columns**, use the preview to find the header above each kind of value.

| Control             | Select        | First row          |
| ------------------- | ------------- | ------------------ |
| Date column         | When          | 01/09/2026         |
| Description column  | What happened | Transfer to friend |
| Amount column       | Money         | -25.00             |
| Counterparty column | Who           | Kweku              |
| Balance column      | Remaining     | 75.00              |

Leave **Debit column** and **Credit column** set to **Not used**. The sign in **Money** already tells you the direction. A minus sign means money out and a plus sign means money in. **Remaining** shows the balance after the transaction.

Read dates in Ghana's day/month/year order. For example, `01/09/2026` is 1 September 2026. Before choosing **Finish import**, check all three preview rows. The first two amounts should be negative and the last positive.

## Check the review screen

Look for **3 transactions** and compare each one with the file.

| Date       | Counterparty | Money out |  Money in |   Balance |
| ---------- | ------------ | --------: | --------: | --------: |
| 1 Sep 2026 | Kweku        |  GH₵25.00 |         — |  GH₵75.00 |
| 2 Sep 2026 | Mobile Data  |  GH₵10.50 |         — |  GH₵64.50 |
| 3 Sep 2026 | Akua         |         — | GH₵100.00 | GH₵164.50 |

A quick check is to start with GH₵75.00, subtract GH₵10.50 and add GH₵100.00. The result should match the final balance of GH₵164.50.

## If no rows import

If you choose **Who** for the date, none of the three rows has a usable date. The app can return to **Match your columns** without showing an error. Set **Date column** back to **When**, check that **Amount column** uses **Money**, and choose **Finish import** again.

If the app reports **“No transactions were found. Try a CSV export, or check the statement period.”**, check that the file contains transaction rows below the headers and covers the dates you need.
