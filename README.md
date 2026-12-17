# Kenya Public Procurement (PPRA) Red-Flag Analysis & Alert Automation

An analysis of Kenya's public procurement awards using open-contracting (OCDS) data from the Public Procurement Regulatory Authority (PPRA), plus an automated workflow that flags risky new awards, logs them and sends email alerts and digests.

> **Disclaimer:** red flags are risk indicators for review, not evidence of wrongdoing. Every flagged award should be checked against the source tender documents.

**Start here:** [PPDA_ANALYSIS_with_SQL.ipynb](PPDA_ANALYSIS_with_SQL.ipynb) is the fuller notebook, with the Python analysis followed by SQL on the 2026 data. [PPDA ANALYSIS.ipynb](PPDA%20ANALYSIS.ipynb) is the Python-only version.

## Why this project

Public procurement is a large share of government spending and a well-known corruption risk. This project asks:

1. Is a small group of suppliers or awards taking a disproportionate share of public funds?
2. How much value goes through direct (non-competitive) procurement instead of open tendering?
3. Can the red-flag checks be automated so new awards are screened as they arrive?

The questions follow public procurement monitoring practice (Open Contracting Partnership standards and World Bank-style red flags).

## How this helps an organization

The same approach works for any organization that buys goods or services, or that oversees those who do. It turns procurement data into a short, prioritised list of awards to review, instead of leaving reviewers to search through thousands of records by hand.

**Who can use it**

| Organization | How it helps |
|---|---|
| Procurement and supply chain teams | Screen new awards and supplier concentration before contracts are signed or renewed |
| Internal audit and compliance | Get a ready review list of high-value, direct, zero-value and missing-supplier awards, with a log showing when each was flagged |
| Public bodies and oversight agencies | Spot where spending is concentrated and which buyers rely most on non-competitive methods |
| NGOs, journalists and transparency groups | Monitor public spending using open data, with rules that can be checked and repeated |

**What it delivers**

- **Early warning:** high-risk awards trigger an email as soon as they are added, so review can start earlier than it would in a periodic audit.
- **Saved review time:** in the 2026 test, 205 of 4,553 awards (4.5%) were flagged for review, so reviewers start with the riskiest 5% instead of all of them.
- **Clear spending picture:** shows how much value sits in a few awards (the top 1% hold 77.9%) and how much goes through direct procurement (8.2% of value), which helps set audit priorities and sourcing strategy.
- **Supplier and category risk:** measures concentration with the Herfindahl-Hirschman Index and by share of value, so dependence on a few suppliers is visible.
- **Audit trail:** each flagged award is logged with a time, the rule that flagged it and the source record, which supports follow-up and accountability.
- **Data governance feedback:** the data-quality checks show where records are incomplete (missing supplier or buyer identifiers, unreliable tender dates), which gives a concrete case for fixing data capture.
- **Low cost to run:** it uses tools most teams already have (Google Sheets, Gmail, Zapier, SQL) and needs no new system. The rules are in plain terms and can be adjusted to the organization's own thresholds.

**Example use**

1. Procurement officers or auditors add each week's new awards to the Awards sheet, or the sheet is fed from the organization's own system.
2. The workflow applies the rules, logs flagged awards and emails the high-risk ones.
3. A reviewer checks each flagged award against the tender file, records the outcome, and the thresholds are tuned over time to cut false alarms.
4. The daily and weekly digests give managers a summary of what was flagged and the largest awards.

**What it does not do:** it doesn't prove fraud or replace a procurement or audit review. It also can't detect issues the data doesn't contain, such as single-bidder tenders (no bid counts) or conflicts of interest (no ownership data). Treat it as a screening tool that points reviewers to where to look first.

## Key findings

| Finding | Result |
|---|---|
| Records analysed | 80,309 award–supplier rows, KES 1.174 trillion in total value |
| Value concentration | The top 1% of awards hold 77.88% of total value |
| Largest awards | The two largest awards (Causeway Engineering, KES 160.6B, and Liason Group, KES 140.1B) are about 25.6% of all value |
| Top-N share of value | Top 5: 38.3% · Top 10: 42.6% · Top 100: 61.6% |
| Market concentration (HHI) | 413.6, which looks unconcentrated but understates risk because the value is so skewed |
| Procurement methods (by tender count) | Open 89.98% · Selective 6.64% · Direct 3.33% |
| Direct awards by value | 8.19% of award value (KES 96.1B); average direct award KES 35.4M vs KES 13.7M for open, about 2.6x |
| Award vs contract value | Zero variance across 109,586 matched award–contract pairs (21 unmatched) |

## Data quality issues found

These limits shaped which checks the project reports and which it leaves out:

- **Tender periods are unreliable.** 93.7% of tender periods are under one day and some are negative, so the "short tender period" red flag was **excluded** instead of reported.
- **No buyer identifiers.** 0% of buyers carry a standard identifier, so buyers can't be cross-referenced reliably.
- **Missing suppliers.** 29,298 awards have no linked supplier row.
- **Regional analysis not possible.** The region join matched only 2 awards.
- **No bidder data.** The single-bidder check can't be run because the dataset doesn't include bid counts.

## Red-flag rules

An award is flagged when any of these hold:

| Flag | Rule |
|---|---|
| `TOP_1_PERCENT_VALUE` | Award value of KES 122,832,165 or more (the 99th percentile in the full dataset) |
| `DIRECT_HIGH_VALUE` | Direct or specially permitted procurement with value of KES 50,000,000 or more |
| `ZERO_VALUE` | Award value of 0 |
| `MISSING_SUPPLIER` | No supplier recorded |

## Automation

```
Google Sheet "Awards" tab
  (new row)
      |
      v
Zapier workflow: apply red-flag rules
      |
      +--> not flagged: skip
      |
      +--> flagged: log a row to the "Red Flags" tab
                |
                +--> TOP_1_PERCENT_VALUE or DIRECT_HIGH_VALUE: instant Gmail alert
                +--> ZERO_VALUE or MISSING_SUPPLIER: logged only, shown in the digests

Schedule: daily digest (08:00 Nairobi) and weekly digest (Mondays 08:00 Nairobi)
          read the "Red Flags" tab and send one summary email
```

| Workflow | Trigger | Output |
|---|---|---|
| Award Red-Flag Monitor | New row in the Awards tab | Logs flagged awards; emails high-risk ones immediately |
| Daily Red-Flag Digest | Every day | Summary of awards flagged in the last 24 hours (no email on quiet days) |
| Weekly Red-Flag Digest | Mondays | Summary of the last 7 days |

**Tested on 2026 data:** 205 of 4,553 awards were flagged (35 top-1% value, 28 non-competitive of KES 50M or more, 123 zero value, 35 missing supplier). Some awards carry more than one flag.

### Usage notes

- Add new awards **below the last row** of the Awards tab with these columns: `award_id, supplier, buyer_name, title, procurement_method, value_amount_kes, tender_start, tender_end`.
- **Don't delete rows** in the Awards tab. The Google Sheets trigger only fires for row numbers it hasn't seen, so a deleted and reused row is skipped.
- Add rows in small batches. Each high-risk award sends one email.

## Repository contents

| Item | Description |
|---|---|
| `PPDA ANALYSIS.ipynb` | The analysis notebook: cleaning, concentration, procurement methods, value outliers and data-quality checks |
| `PPDA_ANALYSIS_with_SQL.ipynb` | The same analysis plus a SQL section on the 2026 data |

## Data

- **Source:** Open Contracting Partnership data registry, Kenya PPRA (OCDS format): https://data.open-contracting.org
- **Tables used:** `main`, `parties`, `awards`, `contracts`, `awards_suppliers`
- **Joins:** `awards.id = awards_suppliers.awards_id` and `awards.main_id = main.id`

The raw data isn't included in this repository because of its size. Download it from the source above.

## How to reproduce

1. Download the Kenya PPRA OCDS tables from the data registry.
2. Open `PPDA_ANALYSIS_with_SQL.ipynb` in Jupyter and update the data paths at the top.
3. Run all cells to reproduce the tables and findings above.

## Tools

Python (pandas, matplotlib, seaborn) · SQL · Google Sheets · Zapier · Gmail

## Recommendations (summary)

- Review the largest awards and the direct awards of KES 50M or more first.
- Treat tender-period data as unreliable until buyers publish correct dates.
- Require buyer and supplier identifiers on every award so ownership and repeat winners can be tracked.
- Publish bid counts so single-bidder tenders can be detected.

## Roadmap

- Load the remaining PPRA years into the monitor in small batches.
- Add a per-buyer view of repeat winners.
- Re-test the tender-period flag on 2026 data, where start dates usually fall before end dates.

## Author

**Ramadhan Nagib**, Procurement & Logistics Management student, Multimedia University of Kenya
[LinkedIn](https://linkedin.com/in/RamadhanNagib)

## Data terms

The PPRA data is subject to the source's own terms.
