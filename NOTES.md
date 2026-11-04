# Reading this data: notes for analysts and AI tools

Read this before you analyze the files or point an AI model at them. Each note below is a mistake the data makes easy.

## What a row is

- `daf-sponsors.csv` has one row per sponsor, taken from its **latest** Form 990. Most latest returns are IRS tax year 2024 (1,574 sponsors). Others are 2025 (348), 2023 (218) or older (53). A row is a snapshot of that sponsor's latest year, not of one common year.
- `daf-filings.csv` has one row per sponsor per tax year, up to six years. Use it for trends.
- Join on `ein`, and read it as text (`dtype={"ein": str}`), because it has leading zeros.

## Years

- **IRS tax year is the year a fiscal year starts.** A June filer's "tax year 2024" runs July 2024 to June 2025. Fidelity, NPT, Schwab and Vanguard all file this way.
- To compare across sponsors in time, group by the year of `tax_period_end`, not by `tax_year`. Grouping by `tax_year` lines up June 2025 balances for some sponsors against December 2024 balances for others, and it misplaces market peaks and dips.
- History before 2021 is thin. 293 of the 796 returns indexed for 2020 are missing from the IRS 2020 bundles.

## Totals

- **Summing the file does not give a sector total.** Fiscal years differ, and some sponsors file late, on paper, or not as e-file data.
- For an industry figure, cite the [DAF Research Collaborative](https://www.dafresearchcollaborative.org/annual-daf-report/2025): FY2024, 1,512 sponsors, $327.87B in DAF assets, $64.60B in grants. The DAFRC imputes the sponsors it lacks data for.
- As a check, this data's returns for periods ending in calendar 2024 add up to 1,908 sponsors, $322.1B in assets and $65.9B in grants. That is within 2% of the DAFRC figures.

## Account counts (`daf_count`)

- Sponsors count accounts differently. Platforms open one account per user, so a few report very large counts with small balances:
  - Givinga Foundation: 1.42M accounts, $1.9M in assets
  - PayPal Charitable Giving Fund: 381K accounts
  - Communities in Schools Gulf South: 101K accounts on $198K, probably a filing error
- An account total is dominated by these three. Use medians, or leave platforms out, when comparing typical fund size.

## Payout rate

- **Definition:** a year's DAF grants divided by DAF assets at the end of the prior year. It is blank when there is no prior return.
- **Rates over 100%:** 156 sponsors have one. Some are real: money given and granted in the same year, as at The Signatry. Others reflect small balances. The website marks them as outliers and leaves them out of averages and medians.
- **Sponsors with $0 at year end:** 88 reported $0 in DAF assets but still paid grants, mostly because they wound down (Ayco granted $453M and closed). `data_note` flags them. Leave them out of grant totals and payout averages.
- **Small sponsors:** rates swing widely below $1M in assets, so the site's charts use only sponsors with $1M or more. In `daf-filings.csv`, `payout_rate` is blank when the prior year held under $1M.
- **Dollar-weighted rate:** total grants over total prior-year assets. For 2024 it comes to about 23.5%, while the median sponsor's rate is about 10%. Say which one you mean.

## Sponsor type (`category`)

- Assigned by Nonprofit News Feed AI Defined Categories. Each sponsor was first placed by rules on its name and IRS activity code, then reviewed with an AI model at Nonprofit News Feed's direction. This is not an IRS classification. Treat edge cases as judgment calls.
- Counts: Community Foundation 897, Charity-hosted 651, Faith-based 269, University/Hospital 146, National Independent 120, K-12 85, National Commercial 24, Other 1.
- National Commercial is only 24 sponsors, but it holds most of the assets. Any per-type average is dominated by Fidelity, Schwab and Vanguard.

## Data quality

- About 300 filers checked the Form 990 DAF box by mistake, entered dollar amounts as account counts, or reported negative balances. They are left out of these files.
- Grants or contributions filed as negative numbers are a sign convention, so they are shown as positive amounts.
- `website` is filled only when the site loaded and named the organization at the last monthly check (`website_status` says why one is blank). Nine filed websites had been hijacked by gambling sites on 2026-11-03.
- Figures are as filed. If something looks wrong, check the return through `object_id` (search for it on the IRS e-file data site, or open the organization through `propublica_url`) before treating it as a finding.

## Out of scope

- Private foundations, which file Form 990-PF, and organizations that file Form 990-EZ or 990-N.
- Individual funds and donors: Form 990 reports sponsor-level totals only.
- Investment returns, fees and asset mix: none of these are on Schedule D.

## Corrections

Use the [update request form](https://nonprofitnewsfeed.com/daf/data/#request), or open an issue in this repo.
