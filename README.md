# EcomReality Platform Pricing & Fees Dataset

A public snapshot of the [EcomReality Platform Pricing & Fees Database](https://ecomreality.com/platform-database/), covering subscription pricing, transaction charges, trading fees and other published commercial conditions.

## Snapshot: December 9, 2026

| Coverage | Count |
| --- | ---: |
| Companies | 79 |
| Plan and fee observations | 195 |
| Verified records | 10 |
| Auto-detected records | 80 |
| Last found records | 105 |

All 195 observations include an official-source URL and the source date shown in the live database. The snapshot preserves the original verification labels and conditions; it does not imply that all observations were manually verified.

## Files

- [platform-pricing.csv](platform-pricing.csv) - full dataset, one row per plan or fee observation.
- [platform-pricing.json](platform-pricing.json) - the same observations in structured JSON.
- [CITATION.cff](CITATION.cff) - suggested citation metadata.

## Data dictionary

- company, category, platform_type: company identity and classification.
- display_price, company_status: the company-level pricing overview and label shown on the source page.
- plan_or_fee, price_or_fee: the individual plan or fee name and published value; these are strings because some observations include percentages, multiple currencies, ranges or conditional amounts.
- record_status: Verified, Auto-detected or Last found, as displayed by the database.
- conditions: accompanying qualifications, restrictions or source context.
- source_url, source_date: official source and date associated with the observation.
- company_profile, official_website: the EcomReality profile and company website.

## Methodology and limitations

The full dataset was extracted from the public pricing table on December 9, 2026. Verified means a saved official source and verification date; Auto-detected and Last found are source-linked observations, not additional manual verification. Deposits are funding requirements, not fees. Pricing, eligibility, exchange rates, promotional terms, taxes and account conditions can vary by jurisdiction and change over time. Read the linked official source before making a decision. This dataset is not financial advice or a recommendation to select any platform.

## Citation

EcomReality. (2026). *Platform Pricing & Fees Dataset, snapshot 2026-12-09*. https://ecomreality.com/platform-database/

The live database is the primary source for current information. This repository is a versioned snapshot.

## Related research

- [Live platform pricing database](https://ecomreality.com/platform-database/)
- [Ecommerce platform cost calculator](https://ecomreality.com/ecommerce-platform-cost-calculator/)
- [Ecommerce platform fees comparison](https://ecomreality.com/ecommerce-platform-fees-compared/)
