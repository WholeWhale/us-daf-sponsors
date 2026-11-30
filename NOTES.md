# Reading this data: notes for analysts and AI tools

Read this before you analyze the files or point an AI model at them. Each note below is a mistake the data makes easy.

## What a row is

- `daf-sponsors.csv` has one row per sponsor, taken from its **latest** Form 990. By fiscal year end, latest returns end in 2025 (1,037 sponsors), 2024 (953), 2023 (171), 2026 (19) or earlier (13). A row is a snapshot of that sponsor's latest year, not of one common year.
- `daf-filings.csv` has one row per sponsor per return, up to six years, with all four Schedule D figures (accounts, contributions, grants, year-end value) for every year. Use it for trends.
- Join on `ein`, and read it as text (`dtype={"ein": str}`), because it has leading zeros.

## Years

- **IRS tax year is the year a fiscal year starts.** A June filer's "tax year 2024" runs July 2024 to June 2025. Fidelity, NPT, Schwab and Vanguard all file this way.
- To compare across sponsors in time, group by the year of `tax_period_end`, not by `tax_year`. Grouping by `tax_year` lines up June 2025 balances for some sponsors against December 2024 balances for others, and it misplaces market peaks and dips.
- History before 2021 is thin. 293 of the 796 returns indexed for 2020 are missing from the IRS 2020 bundles, so fiscal 2020 sums run about 10% under published totals.
- A sponsor that changed its fiscal year has a short-period return, so 21 sponsors have two returns ending in the same calendar year. When you sum by year, keep the one with the later `tax_period_end`.
- The website names every year by fiscal year end: the table's **FY ending** column, sponsor pages ("fiscal year ending June 2025"), their FY2020 to FY2025 charts, and the industry payout line. That is the month and year of `tax_period_end`, the same convention as the DAFRC. `tax_year` stays in the files because it is the IRS field.

## Totals

- **Summing the file does not give a sector total.** Fiscal years differ, and some sponsors file late, on paper, or not as e-file data.
- For an industry figure, cite the [DAF Research Collaborative](https://www.dafresearchcollaborative.org/annual-daf-report/2025): FY2024, 1,512 sponsors, $327.87B in DAF assets, $64.60B in grants. The DAFRC imputes the sponsors it lacks data for.
- As a check, this data summed by the year of `tax_period_end`, against the DAFRC's Annual DAF Report 2025 Updated Analysis Memo (April 2026):

| Fiscal year | Returns | DAF assets | vs DAFRC | Grants | vs DAFRC | Contributions | vs DAFRC | Accounts | vs DAFRC |
|---|---|---|---|---|---|---|---|---|---|
| 2020 | 1,438 | $151.7B | -10.1% | $32.1B | -9.7% | $45.3B | -8.4% | 1.00M | -36.0% |
| 2021 | 1,646 | $230.3B | -1.7% | $47.6B | -0.6% | $76.1B | -1.8% | 1.92M | +1.6% |
| 2022 | 1,731 | $225.8B | -1.7% | $53.2B | -4.1% | $75.2B | -1.6% | 3.31M | +1.6% |
| 2023 | 1,870 | $255.4B | -0.4% | $54.1B | -1.2% | $64.6B | -1.1% | 3.27M | +7.8% |
| 2024 | 1,862 | $322.1B | -1.7% | $65.8B | +1.9% | $92.2B | +1.8% | 3.34M | -6.9% |

  The DAFRC had filed data for 73% of fiscal 2024 DAF assets and imputed the rest, so neither column is a pure count. Account totals move with a few platforms (below) and with each source's sponsor list.

## Early estimate

The /daf/ page carries an early estimate for the fiscal year after the latest DAFRC report (now fiscal 2025). It is an estimate, not a count, and it is recalculated on every build:

1. Take every sponsor with returns ending in both years (2024 and 2025), about 12 months apart, with more than $0 in DAF assets in both. On the 2026-11-30 build that is 915 sponsors holding 66% of fiscal 2024 DAF assets; 92% of that sits at sponsors whose year ends June 30.
2. For each sponsor type, compute the change in DAF assets, grants and contributions across those sponsors. A type uses the all-sponsor change when under 20% of its assets has filed.
3. Grow each type's fiscal 2024 total (every return ending in 2024) by its change, and take the overall change.
4. Apply that change to the DAFRC's fiscal 2024 totals.
5. Predicted payout rate, shown on sponsor charts as a dashed segment after the last measured year: fiscal 2024 DAF grants grown by the estimated grant change, over fiscal 2024 DAF assets, from every return ending in 2024 (sponsors at $0 at year end left out). On the 2026-11-30 build: 22.9%, against 25.5% measured for fiscal 2024. The measured industry line stops at fiscal 2024 until most fiscal 2025 returns are in.

Back-test. For each fiscal year 2021 to 2024, the same method was run with only the sponsors that have already filed for 2025, applied to the DAFRC's prior year, and compared with the DAFRC's published figure. Miss, estimate vs published:

| Fiscal year | DAF assets | Grants | Contributions | Payout rate (pts) |
|---|---|---|---|---|
| 2021 | +0.7% | +12.7% | -7.5% | +3.7 |
| 2022 | +5.7% | -3.0% | +20.6% | -0.5 |
| 2023 | -0.6% | -2.5% | -9.2% | -1.1 |
| 2024 | +1.5% | +2.8% | -2.8% | +0.5 |
| Average miss | 2.1% | 5.2% | 10.0% | 1.5 |

The range on the page is the estimate moved by the worst miss. Contributions are shown only as a range. The misses have no steady direction, so no correction is applied. With every sponsor on file, the same method misses by 0.8% (assets), 2.1% (grants) and 1.6% (contributions), so most of the error comes from estimating December filers from June filers. The back-test uses today's data and the DAFRC's restated series, not what was on file at the time.

Limits: the sponsors not yet on file are mostly calendar-year filers, including most community foundations (35% filed). Their 2025 ran on a different calendar than a June filer's July 2024 to June 2025 year, so their growth is borrowed from the filers of their type. The page shows the estimate only while filers cover at least half of the base year's assets.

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
