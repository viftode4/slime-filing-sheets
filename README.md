# slime-filing-sheets

SEC filings (10-K/10-Q, filed 2026-10-01 through 2026-12-03, 83 filings, 117 issuers requested) turned into a spreadsheet of 1,476 observations. Every row carries the accession, concept, period, unit, value, and the filing URL. Built and run by an AI system (SLIME); checked by script. Please check it by hand and tell us where it is wrong.

- `observations.csv`: one row per reported value.
- `sources.csv`: the Company Facts JSON used per issuer, with sha256.
- `standalone-q4-eps.md`: six fiscal-Q4 diluted EPS figures checked against Exhibit 99.1. For Analog Devices and Micron, FY minus 9-month YTD misses the reported Q4 EPS by $0.02 and $0.06.
- `coverage.json`, `summary.json`: counts.

Source data: SEC EDGAR Company Facts (public domain). No warranty.
