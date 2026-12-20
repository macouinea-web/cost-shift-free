# Cost Shift Free

Compare a supplier price list against your store export before changing prices. See which items would sell at a loss, which fall short of your margin target and which need a manual cost check.

**[Download the free offline tool](https://github.com/macouinea-web/cost-shift-free/releases/download/demo-2026-12-20/Cost-Shift-Free.zip)** · [Inspect all 25 example results](Example.csv) · No checkout or sign-in

[Watch the 28-second demo](https://youtu.be/_3lAPEMXfs4) · The video shows 120 fictional SKUs in the US$39 edition. The free download checks up to 25 rows per file.

**More than 25 rows?** [Get the 50,000-row edition for US$39 once](https://macouinea.gumroad.com/l/cost-shift?utm_source=github25&utm_medium=readme&utm_campaign=supplier_check) · One business, up to 15 MB per CSV. Both editions run offline. Try 25 matching rows first to check your column mapping.

<details>
<summary>How we tested the 50,000-row limit</summary>

We ran the version 1.0 calculation engine on two fictional files with the same 50,000 unique SKUs in opposite orders. Each item sells for 100 with a fixed cost of 1 per unit. At a 30% margin target, supplier costs of 50, 69, 70, 80 and 100 repeat equally.

The engine returned 20,000 at or above target, 20,000 below target but profitable, and 10,000 losses. We checked every status and minimum price and read back all 50,000 exported rows. This checks the calculation and export count. Browser speed depends on your device.

</details>

**Did the pack size change?** [Check unit costs before importing](#same-carton-price-fewer-pieces) or [see the Swiss example in French and German](Suisse.md).

![Cost Shift showing a fictional catalog with five items below target including one loss, plus two unresolved matches](Preview.png)

## Try a price change

1. Extract the ZIP and open **Cost Shift Free.html** in a modern desktop browser with JavaScript enabled. The fictional example opens automatically.
2. Check item **000007**. The store charges CHF 111.00. The supplier now charges CHF 115.44 and freight costs CHF 1.20 per unit. Each sale would lose CHF 5.64. At a 30% margin target, the minimum price is CHF 166.63, rounded up to the next cent.
3. Check **000008** and **000009**. One has no supplier match. The other has two. Neither gets an invented cost or a target price.
4. Select **Compare CSV files** and load the included store.csv and vendor.csv. Confirm the column mapping and run the comparison. At the default settings, **Export all CSV** should match [Example.csv](Example.csv).

## Check your own files

**Using a previous version?** Rebuild reports from the original files with 1.3.1. Earlier exports could make two different SKUs look identical. Import the new CSV as UTF-8 with the SKU column set to Text. For exact matching in software, follow the instructions in `Read me.txt` for this version only.

Use matching subsets of up to 25 data rows **per file**. The tool rejects larger inputs without silently dropping rows. Check for duplicates in your full sources before relying on a subset. Keep SKU columns as text, including when importing the result into a spreadsheet.

| File | Required columns | Optional |
| --- | --- | --- |
| Store | SKU, selling price, prior unit cost | Historical units sold, fixed cost per unit |
| Supplier | Matching SKU, new unit cost | None |

Use UTF-8 CSV, up to 15 MB per file. Match currency, tax-exclusive basis and pack size. The currency selector changes labels only. The tool excludes percentage fees, rebates, returns and changing demand. Cost exposure is a scenario based on past units sold. It does not predict realized losses.

## Same carton price, fewer pieces?

A supplier keeps the carton at CHF 12 but cuts the contents from 100 to 80 pieces. Each piece now costs CHF 0.15 instead of CHF 0.12, **up 25%**. Each box below represents four pieces.

![At CHF 12 per carton, 100 pieces cost CHF 0.12 each and 80 cost CHF 0.15 each.](Pack-size.svg)

Cost Shift compares prices on the same unit basis. It cannot detect a change in pack size from the price alone. Divide each net carton price by its own piece count first. If the count is missing or zero, hold that row for supplier confirmation.

**See what you receive** · [One-page report (PDF)](Pack-review.pdf) · [Working file (CSV)](Pack-review.csv)

In this fictional supplier update, three packs need different decisions. A 25 kg pack shrinks to 20 kg at the same £50 price, so its unit cost rises 25%. A second pack shrinks but gets cheaper in proportion. A third lists zero weight, so its new unit cost stays blank until the supplier confirms it.

**Optional pack size review · €149 indicative.** For up to 100 distinct items across two CSVs (100 rows each), get a summary report and a CSV with old and new unit costs, pack changes and rows to hold for clarification. Unclear matches stay unresolved. One currency, one price tier and a shared variant ID required. No store access or edits. Estimated delivery in two business days after written agreement and receipt of suitable files.

[Request a private estimate · Demander un devis](https://docs.google.com/forms/d/e/1FAIpQLSeHPK9e9x90w0DXPV5r4Rs6PxlWtelJrTZ-rwm3_yTf-tQsVA/viewform?usp=header) · Select **€149 · Pack size and unit cost check**. Only your email and service choice are required. No files, GitHub account or payment needed. Final price, tax, data handling and delivery are agreed in writing before work starts.

## Privacy and use

CSV processing runs locally. Optional purchase links open Gumroad with fixed campaign labels. Never post business files or customer information in public issues. Use invented rows for any bug report.

Free for internal business use. No expiry. No resale or redistribution. This is a free edition, not an open-source license. AI-assisted development. Tested in Edge on Windows.

**Need to check more than 25 rows?** [Cost Shift for up to 50,000 rows per file](https://macouinea.gumroad.com/l/cost-shift?utm_source=github25&utm_medium=readme&utm_campaign=supplier_check) costs US$39 once for one business. The same file-size limit and input rules apply. Reopen the original files in the larger edition.

**Verify the 1.3.1 ZIP** · SHA-256

    B0F2856D1AABC053B23613349BBFD0805E7FB685757D2FEFB9D188E2A569082A
