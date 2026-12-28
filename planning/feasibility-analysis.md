# Feasibility Analysis

TITLE: Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
TEAM: Oliva

## Items

```csv
# Conservative / Default: Year 0 cash outlay PHP 285000; NPV at 10% is PHP -6578306; no payback in Years 0-10.
# Assumes two founders (Business Lead and Technical Lead); business logic sets no team size or price; five center equivalents x PHP 2500/month; residents are free.
# Procedure 2 also identifies mobile-access gaps and local-government coordination; the five-center payer, contract authority, price, and 5% uptake remain unvalidated. Confirm low-bandwidth/offline access and local authorization before treating subscriptions as collectible.
# Privacy, cybersecurity, and climate-continuity needs are not priced separately; PHP 20000 legal and PHP 18000 annual cloud are placeholders, not proof that safeguards, incident response, backups/recovery, or offline continuity are funded. Obtain scoped quotes before launch.
# Adoption 25% slower gives NPV PHP -6845303; price 20% lower gives PHP -6791904; one-year launch delay gives PHP -6755136; none pays back by Y10.
# Conservative best NPV (-6578304); Balanced adds Android/Back-end (-10546848); Growth adds Sales/Marketing/Admin/Accounting (-17317431); Aggressive adds COO/CFO/Product/DevOps/Test (-42259343).
# One-founder sensitivity is PHP -3065455 but is operationally weak; adding two developers at Y4 gives PHP -10626684; neither pays back.
# Conventional salary benchmark gives PHP -5272318 NPV but underfunds Y4 salaries; Accelerated gives PHP -6352425; neither pays back.
# Local fees and payroll contributions are estimates; 3% non-VAT tax plus 2% MCIT from Y4 assume RA 11534 (2021); confirm with an accountant.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Subscription revenue: Recurring fees paid by customers.,"Five center equivalents x PHP 2500/month x 12; institutional price is unvalidated; 5% annual uptake proxy.",150000,1,10,No,
Outflow,Personnel Services,Honoraria,"Two founders at PHP 10000/month each during the three-year MVP period.",240000,0,3,Yes,
Outflow,"Taxes, Insurance, and Other Fees","""Taxes, duties, and licenses"": Cost due to regulatory agencies.",Initial company registration and permits; estimate pending entity type and LGU.,25000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","""Taxes, duties, and licenses"": Cost due to regulatory agencies.","PHP 10000 renewals plus 3% tax on Year 1 receipts of PHP 150000; 5% nominal growth.",14500,1,3,No,
Outflow,"Taxes, Insurance, and Other Fees","""Taxes, duties, and licenses"": Cost due to regulatory agencies.","Y4 permits PHP 11576 plus 3% gross receipts tax and 2% MCIT on PHP 173644; 5% annual growth.",20258,4,10,No,
Outflow,Professional Services,Legal,Initial company formation and regulatory advice; non-development work.,20000,0,0,Yes,
Outflow,Operating Expenses,Others: Other maintenance and operating expenses.,Paid production cloud budget allowance; PHP 18000/year; no vendor quote; 5% escalation.,18000,1,10,No,
Outflow,Operating Expenses,Advertising: Cost incurred for promotion and market of products/services and other associated expenses.,Low-cost community and social media outreach; 5% annual budget increase.,12000,1,10,No,
Outflow,Professional Services,Others,Bookkeeping and annual tax filing assistance; 5% nominal escalation.,18000,1,10,No,
Outflow,Financial Expenses,Bank charges,Institutional invoices use local bank transfer; no online checkout gateway assumed.,1000,1,10,Yes,
Outflow,Labor and Wages,"Labor and wages [salary item: list its Staff; leave Value per Year empty]",Full annual salary PHP 1560000 including 13th month from Year 4.,,4,10,Yes,Business Lead; Technical Lead
Outflow,Operating Expenses,Others: Other maintenance and operating expenses.,Employer statutory payroll contribution allowance for two paid founders.,132000,4,10,Yes,
Outflow,Equipment and Machinery,ICT equipment: Broad category of equipment for computing and networking.,Replace two founder-owned laptops after four years; PHP 60000 each.,120000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment: Broad category of equipment for computing and networking.,Second four-year laptop refresh; PHP 60000 each.,120000,8,8,Yes,
```
