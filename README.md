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

## Same carton price, fewer pieces?

A €12 carton falls from 100 to 80 pieces. The price per piece rises from €0.12 to €0.15 **(+25%)**. Comparing carton prices alone misses it. With just a few items, divide each net carton price by its own pack count before using the tool.

**Optional pack size review · €149 indicative.** For up to 100 distinct items across two CSVs (100 rows each), get a spreadsheet with old and new unit costs, pack changes and rows to hold for clarification. Unclear matches stay unresolved. One currency, one price tier and a shared variant ID required. No store access or edits. Estimated delivery in two business days after written agreement and receipt of suitable files.

[Request a quote without uploading your data](https://github.com/macouinea-web/cost-shift-free/issues/new?title=Pack%20size%20review%20estimate&body=Public%20request.%20No%20files%2C%20links%2C%20names%2C%20SKUs%2C%20contact%20details%20or%20business%20data.%20Use%20ranges%20only.%0A%0AApproximate%20number%20of%20items%20(1-25%20%2F%2026-50%20%2F%2051-100)%3A%0ADo%20both%20exports%20share%20a%20stable%20item%20ID%3F%20(yes%20%2F%20unsure)%0ADoes%20each%20file%20show%20the%20units%20per%20pack%3F%20(yes%20%2F%20unsure)%0APreferred%20delivery%20week%3A%0A%0APlease%20confirm%20eligibility%2C%20total%20price%20and%20private%20transfer%20process%20before%20any%20work.). GitHub issues are public. Share only the requested ranges and yes/no answers. No order is placed. Final price, tax, data handling and delivery are agreed privately before work starts.

## Privacy and use

CSV processing runs locally. Optional purchase links open Gumroad with fixed campaign labels. Never post business files or customer information in public issues. Use invented rows for any bug report.

Free for internal business use. No expiry. No resale or redistribution. This is a free edition, not an open-source license. AI-assisted development. Tested in Edge on Windows.

**Need to check more than 25 rows?** [Cost Shift for up to 50,000 rows per file](https://macouinea.gumroad.com/l/cost-shift?utm_source=github25&utm_medium=readme&utm_campaign=supplier_check) costs US$39 once for one business. The same file-size limit and input rules apply. Reopen the original files in the larger edition.

ZIP SHA-256 · B9537C87F953DCDED630FE976A81A457AE1F715AE8C52B8D7B8C839B6AEEC620
