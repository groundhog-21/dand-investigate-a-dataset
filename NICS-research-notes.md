# Understanding NICS before aggregating 2016

Research notes for discussion • Separate from the project notebook

## What does one check measure?

The Brady Act prompted the FBI to establish NICS. It began operating on November 30, 1998. The FBI and designated state agencies use records from multiple systems to determine whether federal or state law prohibits a proposed transfer. This lets a reviewer consider relevant records from outside the applicant’s state. A record match can require more review. The published counts track workload and transaction purpose. They do not identify individual buyers or confirm purchases. [FBI overview](https://www.fbi.gov/how-we-can-help-you/more-fbi-services-and-information/nics/about-nics)

In 2016 the FBI’s NICS Section reported 120,497 denial decisions among 9,360,833 transactions it processed (about 1.29%). State agencies handled additional transactions. The CSV has no decision field, so it cannot establish a state denial rate or the number of crimes prevented. [2016 FBI operations report, pp. 20–27](https://www.fbi.gov/file-repository/cjis/2016-nics-operations-report-final-5-3-2017.pdf#page=20)

## Reading the 27 columns in gun_data.csv

The [FBI table legend](https://www.fbi.gov/file-repository/cjis/nics_firearm_checks_-_year_by_state_type.pdf#page=1) defines the categories. The [BuzzFeed News repository](https://github.com/BuzzFeedNews/nics-firearm-background-checks) describes how the FBI tables were converted to CSV. Each numeric entry counts checks initiated for that purpose in a jurisdiction and month.

| CSV field | Interpretation |
|---|---|
| `month` | Reporting month in YYYY-MM format. |
| `state` | Reporting jurisdiction. Includes the 50 states, DC, Guam, Mariana Islands, Puerto Rico and Virgin Islands. |
| `permit` | Eligibility checks connected with firearm permits. Permit practices differ by state. |
| `permit_recheck` | Repeat eligibility checks associated with existing permits. |
| `handgun` | Standard transfer checks for handguns, such as pistols or revolvers. |
| `long_gun` | Standard transfer checks for rifles or shotguns. |
| `other` | Standard checks for other firearm types, including frames and receivers. |
| `multiple` | More than one firearm type on a single check. Several firearms of the same type need not appear here. |
| `admin` | Other authorized administrative uses of NICS. |
| `prepawn_handgun`, `prepawn_long_gun`, `prepawn_other` | Checks before a firearm is pledged as collateral. |
| `redemption_handgun`, `redemption_long_gun`, `redemption_other` | Checks when someone seeks to reclaim a pawned firearm. |
| `returned_handgun`, `returned_long_gun`, `returned_other` | Agency checks before returning a firearm in law enforcement custody. |
| `rentals_handgun`, `rentals_long_gun` | Dealer checks connected with off-premises loans or rentals. |
| `private_sale_handgun`, `private_sale_long_gun`, `private_sale_other` | Dealer-facilitated checks for transfers from private sellers. |
| `return_to_seller_handgun`, `return_to_seller_long_gun`, `return_to_seller_other` | Checks associated with returning a firearm to the original seller after an incomplete private transfer. [ATF guidance](https://www.atf.gov/media/25271/download#page=7) |
| `totals` | Sum of reported checks across the preceding 24 categories. Avoid double counting when aggregating. |

## Does the measure track sales?

A check may be denied, abandoned or associated with several firearms. A permit check may involve no new firearm. State processes also affect which column records activity. ATF therefore selects particular sale-related purpose codes for its estimated minimum sales volume. The aggregate CSV lacks the transaction detail needed to reproduce that measure exactly. [ATF assessment, p. 15](https://www.atf.gov/media/18606/download#page=15)

**A limited California comparison.** I paired each calendar year's California NICS handgun count with the Handguns column in the [California DOJ Dealer Record of Sale table, p. 2](https://oag.ca.gov/sites/all/files/agweb/pdfs/firearms/forms/dros_chart.pdf#page=2). I used all 18 complete years in the project file (1999–2016), without subtracting denials. Pearson correlations below are my descriptive calculations, not published estimates.

| California measure compared with DOJ handgun transactions | Annual levels | Year-to-year changes |
|---|---:|---:|
| NICS handgun checks | 0.943 | 0.920 |
| All NICS checks | 0.941 | 0.507 |

Changes compare each year with the preceding year (17 pairs), reducing the influence of a shared long-run trend. In 2016 California recorded 560,355 handgun checks and 572,644 DOJ handgun transactions. These administrative series cover related processes. They are not independent counts of completed purchases. The comparison supports using category-specific checks to explore changes in California. It cannot validate a national conversion factor or a 2016 comparison across states. The [California DOJ crime gun report, p. 30](https://oag.ca.gov/system/files/media/ab1191-crime-gun-report-2025.pdf#page=30) also identifies 2016 as a peak in new firearm sales.

## What about purchases without checks?

A [2015 national survey published by Miller and colleagues](https://pubmed.ncbi.nlm.nih.gov/28055050/) found that 22% (95% confidence interval 16–27%) of recent acquirers reported no check for their most recent acquisition within two years. Acquisitions include gifts and inheritances. Among purchasers the corresponding estimate was [13%](https://www.factcheck.org/2018/02/sanders-uses-stale-gun-sales-stat/). These are percentages of respondents describing one event each. They cannot be applied as a correction to 2016 sales totals.

A [subsequent national survey using 2019 data](https://pubmed.ncbi.nlm.nih.gov/34706846/) also found differences in reported coverage across state legal regimes. A respondent reporting no check does not establish illegal conduct, deliberate evasion or ease of evasion. Unrecorded transactions are absent from this CSV by definition. Assessing compliance would require independent evidence about transactions and the law in effect at the time.

## Checks against the local 2016 file

- All 55 jurisdictions together yield 660 rows and 27,425,512 checks, matching the [FBI 2016 state/type table](https://www.fbi.gov/file-repository/cjis/nics_firearm_checks_-_year_by_state_type.pdf#page=12). The operations report gives 27,538,673, a difference of 113,161. I could not establish the reason. Use the matching table to validate this file.
- The 50 states yield 600 rows and 27,405,549 checks. Permit checks and rechecks account for 42.52% of those checks. Hawaii recorded 16,627 permit checks out of 16,681 total. Kentucky recorded 3,372,613 out of 3,676,847.
- In every 2016 row, summing the available 24 categories reproduces the reported total. Missing values occur across all 55 jurisdictions in January for permit rechecks and January–July for both rental categories. This identifies reporting gaps without establishing that the underlying activity was zero.
- For comparison with Census data, consider annual checks per 100,000 residents using the July 2016 estimate. Keep the original monthly file for coverage checks. A population adjustment accounts for state size but leaves differences in reporting practices.

## Questions to explore independently

1. Which states change rank most when comparing total checks per resident with handgun and long gun checks per resident?
2. Do states with similar total rates have different mixes of transaction types?
3. Would a relationship with a Census indicator still appear if the measure were restricted to a narrower set of checks?

Decide what each measure means before selecting an outcome. These are exploratory prompts, not findings for submission.
