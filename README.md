# Travel RN Offer & Pay Calculator (2027)

A free, browser-only calculator for comparing US travel nurse contracts by **true weekly take-home pay** — after federal + state taxes, housing rent, and FY2026 GSA stipend caps — instead of the gross weekly number on the recruiter's offer sheet.

**Live calculator:** https://skim2786.github.io/travel-rn-calculator/

No account, no email, no tracking: everything runs locally in your browser and nothing is sent or stored.

## What it does

- **Offer comparison** — enter taxable hourly rate, hours, housing stipend, M&IE, actual rent, and bonus; see True Net Take-Home per week and a 13-week contract total.
- **Charts** — stacked cashflow bars per offer (Net Kept vs Rent vs Taxes) and an interactive donut showing how every dollar splits.
- **State matrix (12 states)** — pay vs. state income tax scatter plot with Nurse Licensure Compact (NLC) status. Tap a state to load it into Offer A.
- **Tax & scripts tab** — IRS tax-home notes and a recruiter negotiation script for pushing back on a low taxable base.
- **Auto-saved inputs** — numbers stay in your browser between visits.

## Data sources

| Data | Source |
| --- | --- |
| RN wages by state | U.S. Bureau of Labor Statistics, OEWS May 2025 (SOC 29-1141 Registered Nurses) |
| State income tax rates | Tax Foundation, 2026 State Income Tax Rates (single filer) |
| Stipend caps | U.S. GSA FY2026 Per Diem Rates |
| Compact license status | Nurse Licensure Compact (NLC), status as of Dec 2026 |
| Payroll taxes | FICA 7.65%; CA SDI 1.3%; WA Cares 0.58% (on taxable wages only) |

Estimates use an approximate 2026 single-filer federal tax calculation. Monthly rent is converted to weekly (÷ 4.333).
**Informational tool only — not tax, legal, or financial advice.** Always verify contract terms and county-specific GSA caps with a qualified tax professional.

## Free web vs. PRO ($5, one-time)

- **Free web (this repo):** https://skim2786.github.io/travel-rn-calculator/
- **PRO — Travel RN Offer & Pay Analytics (2027):** https://sookim0.gumroad.com/l/travel-rn-offer-analytics

The PRO version adds 3-offer side-by-side compare (Offer C), a red-flag detector (low taxable base, stipend over the GSA cap, missing guaranteed hours), 1-click CSV export, the full IRS tax-home checklist, and a lifetime offline HTML file with 2027 updates.
