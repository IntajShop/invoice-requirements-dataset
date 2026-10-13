# Changelog

Dates are when the change was published. Each source inside `presets.json` carries its own `checked` date.

## 1.1.0 (2026-10-14)
- Removed Saudi Arabia (SA). The dataset now covers 17 countries plus a generic EU entry.

## 1.0.0 (2026-10-13)

First public release.

- 18 countries plus a generic EU entry: AE, AU, BE, BR, CA, DE, EG, ES, FR, GB, IT, JP, MA, NL, PL, PT, SA, US, EU.
- Default and alternative VAT/GST rates, tax ID labels, standard invoice notes (small-business exemptions, EU reverse charge).
- E-invoicing warnings and dated summaries for DE, FR, IT, ES, BE, PL, SA, AE, EG and BR.
- A source and check date for every value (checked 2026-10-11; EU reverse-charge and Brazil portal links 2026-10-13). Values that rest on secondary sources are marked `kind: "secondary"`.
