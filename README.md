# US Laundromat Official-Record Benchmarks

A reproducible, aggregate-only snapshot of **132 tracked official records in four US states**, compiled by [LaundromatScout](https://laundromatscout.com/). Snapshot: **2026-11-25**. This is a selected research sample, not a census of laundromats, openings, issued building permits, or businesses for sale.

## Coverage

| State | Tracked official records |
|---|---:|
| CA | 11 |
| IL | 12 |
| PA | 12 |
| TX | 97 |
| Total | 132 |

Texas alone contributes 97/132 records (73.5%). Do not interpret these proportions as national market share or compare state development rates from them.

## What is in the CSV files?

- [State summary](data/summary-by-state.csv): counts with recorded stage, reported cost band, and reported floor-area band distributions.
- [City and ZIP summary](data/summary-by-city-zip.csv): the same distributions grouped by state/city/reported five-digit ZIP. `UNKNOWN` preserves missing ZIPs. A row may count more than one related filing at a location.
- Every band distribution sums to `tracked_records`; missing values remain `UNKNOWN`. No individual records, record identifiers, names, precise addresses, raw evidence, or private database files are included.

## Recorded stages

- ARCHIVED: 7
- DETECTED: 81
- PERMITTED: 16
- PLANNED: 7
- PRE_OPENING: 10
- UNDER_CONSTRUCTION: 11

These are the snapshot's classification labels, not independent confirmation of a store opening or current construction progress. DETECTED is not an issued permit. No opening date or procurement demand is inferred.

## Reported project-cost and area bands

Reported cost is present for 120/132 records; area is present for 96/132. These are filing fields, not actual paid construction invoices or complete startup budgets. Unknown values are not zero. The fields may describe different project scopes; neither a mean startup cost nor a national benchmark can be calculated from these bands.

- Cost $100K–$250K: 33
- Cost $1M+: 9
- Cost $250K–$500K: 45
- Cost $500K–$1M: 24
- Cost UNKNOWN: 12
- Cost Under $100K: 9

- Area 1,500–2,500 sq ft: 18
- Area 2,500–5,000 sq ft: 56
- Area 5,000+ sq ft: 21
- Area UNKNOWN: 36
- Area Under 1,500 sq ft: 1

## Methods and limitations

The source is the already-public, redacted `projects-2026-11-25.json` snapshot. This repository groups that public snapshot without querying or distributing any internal SQLite database. A snapshot date does not mean every underlying record was independently reverified that day.

Texas includes TABS registration signals, which are not equivalent to issued construction permits. Los Angeles and Philadelphia may include related/sub-permits at the same location; Chicago business and permit records may reflect different events. Coverage, reporting conventions and dates vary. There is no claim of complete geographic coverage or exclusive ownership of government facts.

Read the [data methodology](https://laundromatscout.com/methodology) before interpretation. To view full city ZIP breakdowns, use [Houston](https://laundromatscout.com/market/houston-tx#zip-activity), [Chicago](https://laundromatscout.com/market/chicago-il#zip-activity), [Los Angeles](https://laundromatscout.com/market/los-angeles-ca#zip-activity) and [Philadelphia](https://laundromatscout.com/market/philadelphia-pa#zip-activity).

## Turn research into a deal check

A nearby filing is one input to due diligence, not an income forecast. The free [Laundromat Profit & Valuation Calculator / Deal Analyzer](https://laundromatscout.com/tools/laundromat-deal-analyzer) lets buyers test their own deal inputs. Its examples are hypothetical, not observed store profits. The [buyer checklist](https://laundromatscout.com/laundromat-due-diligence-checklist) provides verification actions.

## Reproducibility and reuse

Both CSVs contain only counts and distributions computed from the public snapshot. All totals reconcile to 132. Treat this as a fixed dated sample. Cite the repository and snapshot date if discussing it. No rights or licensing claims over the underlying government records are asserted; consult each original agency's terms before obtaining or redistributing source records.
