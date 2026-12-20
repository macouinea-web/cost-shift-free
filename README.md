# Cost Shift Free

Compare a supplier price list against your store export before changing prices. See which items would sell at a loss, which fall short of your margin target and which need a manual cost check.

**[Download the free offline tool](https://github.com/macouinea-web/cost-shift-free/raw/refs/heads/main/Cost-Shift-Free.zip)** · [Inspect all 25 example results](Example.csv) · No checkout or sign-in

![Cost Shift showing a fictional catalog with five items below target including one loss, plus two unresolved matches](Preview.png)

## Try a price change

1. Extract the ZIP and open **Cost Shift Free.html** in a modern desktop browser with JavaScript enabled. The fictional example opens automatically.
2. Check item **000007**. The store charges CHF 111.00. The supplier now charges CHF 115.44 and freight costs CHF 1.20 per unit. Each sale would lose CHF 5.64. At a 30% margin target, the minimum price is CHF 166.63, rounded up to the next cent.
3. Check **000008** and **000009**. One has no supplier match. The other has two. Neither gets an invented cost or a target price.
4. Select **Compare CSV files** and load the included store.csv and vendor.csv. Confirm the column mapping and run the comparison. At the default settings, **Export all CSV** should match [Example.csv](Example.csv).

## Check your own files

Use matching subsets of up to 25 data rows **per file**. The tool rejects larger inputs without silently dropping rows. Check for duplicates in your full sources before relying on a subset. Keep SKU columns as text, including when importing the result into a spreadsheet.

| File | Required columns | Optional |
| --- | --- | --- |
| Store | SKU, selling price, prior unit cost | Historical units sold, fixed cost per unit |
| Supplier | Matching SKU, new unit cost | None |

Use UTF-8 CSV, up to 15 MB per file. Match currency, tax-exclusive basis and pack size. The currency selector changes labels only. The tool excludes percentage fees, rebates, returns and changing demand. Cost exposure is a scenario based on past units sold. It does not predict realized losses.

## Privacy and use

CSV processing runs locally. Optional purchase links open Gumroad with fixed campaign labels. Never post business files or customer information in public issues. Use invented rows for any bug report.

Free for internal business use. No expiry. No resale or redistribution. This is a free edition, not an open-source license. AI-assisted development. Tested in Edge on Windows.

**Need to check more than 25 rows?** [Cost Shift for up to 50,000 rows per file](https://macouinea.gumroad.com/l/cost-shift?utm_source=github25&utm_medium=readme&utm_campaign=supplier_check) costs US$39 once for one business. The same file-size limit and input rules apply. Reopen the original files in the larger edition.

ZIP SHA-256 · B9537C87F953DCDED630FE976A81A457AE1F715AE8C52B8D7B8C839B6AEEC620
