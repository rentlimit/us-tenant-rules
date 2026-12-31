---
license: cc-by-4.0
language: [en]
pretty_name: US Tenant Rules by State (rent increase notice, rent caps, notice to vacate, security deposits)
tags: [housing, rent, tenant, landlord, security-deposit, rent-control, law, united-states]
size_categories: [n<1K]
configs:
- config_name: default
  data_files: us-tenant-rules-by-state.csv
---

# US tenant rules by state

One row per state and D.C.: the notice a landlord must give before a rent increase, the statewide rent cap where one exists, the notice a tenant must give to move out, and the security deposit rules (return deadline, penalty, cap, interest). Every rule cites the statute; rules were read in the statute texts (rent increase notice: 2026-11-08; notice to vacate and deposits: December 2026).

Maintained by [RentLimit](https://rentlimit.com/) and used on [rentlimit.com/security-deposit-return/](https://rentlimit.com/security-deposit-return/), [rentlimit.com/rent-increase-notice/](https://rentlimit.com/rent-increase-notice/) and [rentlimit.com/notice-to-vacate/](https://rentlimit.com/notice-to-vacate/).

**Not legal advice.** Statewide rules for residential month-to-month tenancies; leases, local ordinances, subsidized housing and exemptions can change them.

## Columns

| Column | Description |
|---|---|
| `state` | State or D.C. |
| `state_code` | USPS code |
| `rent_increase_notice_days` | Minimum written notice before a rent increase on a month-to-month tenancy, in days (empty = rule is not a fixed day count, see text) |
| `rent_increase_notice` | Rent increase notice rule, short |
| `rent_increase_notice_citation` | Statute |
| `statewide_cap_now` | Statewide cap on annual rent increases in force on 2026-12-27 (empty = no statewide cap) |
| `vacate_tenant_days` | Notice a tenant must give to end a month-to-month tenancy, in days (empty = see text or no statute) |
| `vacate_citation` | Statute |
| `deposit_return_days` | Days the landlord has to return the security deposit or itemize deductions (empty = no fixed day count; in Colorado and Idaho the lease may allow more, see deposit_return_rule) |
| `deposit_return_rule` | Deposit return rule, plain English |
| `deposit_penalty` | What the tenant can recover if the landlord fails |
| `deposit_cap` | Statutory cap on the deposit amount |
| `deposit_interest` | Whether interest on deposits is required statewide |
| `deposit_citation` | Statute |
| `deposit_source_url` | Official statute page |

## License

CC BY 4.0. Please cite: RentLimit, “US tenant rules by state”, 2026-12, https://rentlimit.com/
