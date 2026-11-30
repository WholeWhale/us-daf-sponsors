# U.S. Donor-Advised Fund Sponsors

Every U.S. charity that reports donor-advised funds on IRS Form 990 Schedule D Part I, with up to six years of filings each. Figures are as filed; derived fields say how they were made. Data from IRS e-file returns processed 2020 to 2026; sponsors' latest returns mostly cover fiscal years ending in 2024 or 2025. Filings build 2026-11-30; websites checked 2026-11-03.

**Version 2026-11-30** · 2,193 sponsors · 9,820 sponsor-years · browse it at [nonprofitnewsfeed.com/daf](https://nonprofitnewsfeed.com/daf/)

No field in this dataset was written by AI. Figures are as filed on IRS Form 990; every derived field says how it was made, and every row carries the IRS e-file object ID of the return it came from.

**Before you analyze it, read [NOTES.md](NOTES.md):** tax years versus fiscal years, why the totals are not sector totals, account-count outliers, payout edge cases, and how sponsor types were assigned. If you point an AI tool at this repo, give it NOTES.md too.

## Files

- [`daf-sponsors.csv`](daf-sponsors.csv): One row per sponsor, from its latest return.
- [`daf-filings.csv`](daf-filings.csv): One row per sponsor per return (up to six years), for trends and payout over time. Group by the year of tax_period_end for fiscal-year totals.
- [`daf-sponsors.json`](daf-sponsors.json): The same sponsors as one JSON file, each with its filings nested.
- [`datapackage.json`](datapackage.json): field names, types and sources ([Frictionless Data](https://specs.frictionlessdata.io/data-package/) descriptor).

Pull the latest straight from the site or from this repo:

```python
import pandas as pd
filings = pd.read_csv("https://nonprofitnewsfeed.com/wp-content/uploads/wwdata/daf-open/daf-filings.csv", dtype={"ein": str})
```

## Fields

### daf-sponsors.csv

| Field | Meaning | Source |
|---|---|---|
| `ein` | Employer Identification Number, 9 digits with leading zeros | Form 990, as filed |
| `name` | Name shown in the directory: the name on the sponsor's own website for the largest sponsors, otherwise the legal name reformatted | Nonprofit News Feed, from the sponsor's website or the legal name |
| `legal_name` | Legal name, including IRS name line 2 | Form 990, as filed |
| `category` | Sponsor type (see /daf/glossary/#sponsor-type) | Assigned by Nonprofit News Feed AI Defined Categories |
| `city` | City of the filing address | Form 990, as filed |
| `state` | State of the filing address | Form 990, as filed |
| `zip` | ZIP code of the filing address | Form 990, as filed |
| `website` | Website, only when it loaded and named the organization at the last check; blank otherwise | Form 990 or the sponsor's own site, checked by Nonprofit News Feed |
| `website_status` | verified, or why the website is blank: none_filed, unreachable, parked, hijacked, unverified | Nonprofit News Feed website check |
| `website_checked` | Date of the website check | Nonprofit News Feed website check |
| `phone` | Phone number | Form 990, as filed |
| `regional_focus` | Where the sponsor concentrates its giving | Derived by Nonprofit News Feed from the type and Schedule F |
| `regional_focus_basis` | How regional_focus was decided | Derived by Nonprofit News Feed |
| `ntee` | NTEE activity code | IRS Business Master File |
| `ruling_year` | Year the IRS recognized the organization as tax-exempt | IRS Business Master File |
| `tax_year` | IRS tax year of the latest return (the year the fiscal year starts) | Form 990, as filed |
| `tax_period_end` | Last day of the fiscal year the latest return covers | Form 990, as filed |
| `daf_count` | Donor-advised funds held at year end (Schedule D Part I line 1, column a) | Form 990, as filed, Schedule D |
| `daf_contributions` | Contributions to DAFs during the year, USD (Schedule D Part I line 2, column a) | Form 990, as filed, Schedule D |
| `daf_grants` | Grants from DAFs during the year, USD (Schedule D Part I line 3, column a) | Form 990, as filed, Schedule D |
| `daf_eoy_value` | Value of DAFs at year end, USD (Schedule D Part I line 4, column a) | Form 990, as filed, Schedule D |
| `payout_rate` | daf_grants divided by DAF value at the end of the prior year; blank without a prior return | Calculated by Nonprofit News Feed |
| `data_note` | Why a row is marked as an outlier, if it is | Calculated by Nonprofit News Feed |
| `other_funds_count` | Other funds held (agency, field-of-interest and similar), count (Schedule D Part I line 1, column b) | Form 990, as filed, Schedule D |
| `other_funds_eoy_value` | Other funds, value at year end, USD (Schedule D Part I line 4, column b) | Form 990, as filed, Schedule D |
| `total_assets` | The organization's total assets at year end, USD | Form 990, as filed |
| `grants_foreign_regions` | Regions of grants outside the U.S. | Form 990, as filed, Schedule F |
| `directory_url` | Sponsor page on nonprofitnewsfeed.com; blank for sponsors listed without a page | Nonprofit News Feed |
| `propublica_url` | The organization on ProPublica Nonprofit Explorer | Nonprofit News Feed |
| `object_id` | IRS e-file object ID of the latest return, for tracing every figure to its filing | IRS e-file index |

### daf-filings.csv

| Field | Meaning | Source |
|---|---|---|
| `ein` | Employer Identification Number | Form 990, as filed |
| `name` | Name shown in the directory | Nonprofit News Feed |
| `category` | Sponsor type | Assigned by Nonprofit News Feed AI Defined Categories |
| `state` | State of the filing address | Form 990, as filed |
| `tax_year` | IRS tax year of this return (the year the fiscal year starts; group by tax_period_end instead) | Form 990, as filed |
| `tax_period_end` | Last day of the fiscal year this return covers | Form 990, as filed |
| `daf_eoy_value` | Value of DAFs at year end, USD | Form 990, as filed, Schedule D |
| `daf_grants` | Grants from DAFs during the year, USD | Form 990, as filed, Schedule D |
| `daf_count` | DAFs held at year end; blank when the filed count looks like a dollar amount | Form 990, as filed, Schedule D |
| `daf_contributions` | Contributions to DAFs during the year, USD | Form 990, as filed, Schedule D |
| `payout_rate` | daf_grants over the prior year's daf_eoy_value; blank when that year is missing or under $1M, as on sponsor pages | Calculated by Nonprofit News Feed |
| `is_latest` | This is the sponsor's latest return | Nonprofit News Feed |
| `object_id` | IRS e-file object ID of this return | IRS e-file index |

`daf-sponsors.json` has the same fields as `daf-sponsors.csv`, with each sponsor's filings nested under `filings`.

## Corrections

Use the [update request form](https://nonprofitnewsfeed.com/daf/data/#request) on Nonprofit News Feed, or open an issue here. Websites, names and sponsor types are changed after we confirm them; DAF figures change only to match a filed or amended Form 990.

## License and citation

The figures are public IRS records. The compilation, sponsor types and derived fields are released under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](LICENSE)).

> Nonprofit News Feed, U.S. Donor-Advised Fund Sponsor Directory (version 2026-11-30), https://nonprofitnewsfeed.com/daf/data/. Data from IRS Form 990 e-file returns.

Sources: [IRS Form 990 e-file data](https://www.irs.gov/charities-non-profits/form-990-series-downloads); [IRS Exempt Organizations Business Master File](https://www.irs.gov/charities-non-profits/exempt-organizations-business-master-file-extract-eo-bmf).
