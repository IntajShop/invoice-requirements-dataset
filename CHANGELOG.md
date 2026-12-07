# Changelog

Dates are when the change was published. Each source inside `presets.json` carries its own `checked` date.

## 1.6.1 (2026-12-07)
- Spain (ES): the VeriFactu part of `einvoiceNote` now follows Real Decreto-ley 43/2026 of 24 November 2026 (BOE-A-2026-24701), which amended final provision 4 of RD 1007/2023: invoicing systems must be adapted before 6 October 2028, for companies and the self-employed alike. The old dates (1 January 2027 companies, 1 July 2027 self-employed, from RDL 15/2025) no longer apply. Read in the BOE consolidated text of RD 1007/2023 (updated 25 November 2026) and the AEAT note of 25 November 2026, so that source is now `kind: "official"`. The B2B e-invoicing dates (Oct 2027 / Oct 2028) did not change.

## 1.6.0 (2026-12-07)
- Added Mexico (MX, MXN, RFC, IVA 16%). The 8% alternative is the northern border region incentive: only for businesses registered for it, on goods delivered or services provided in that region, valid until 31 December 2026 unless extended (DOF decree of 2018-12-31, extended by the DOF decree of 2025-12-31; read 2026-12-06). `einvoiceWarning` is true: tax invoices in Mexico are CFDI electronic invoices stamped through SAT or an authorised provider, so a PDF is a commercial invoice or quote only. That note is marked `kind: "secondary"`. The dataset now covers 23 countries plus a generic EU entry.

## 1.5.0 (2026-12-04)
- Added Colombia (CO, COP, NIT, IVA 19% with 5% and 0% alternatives), Chile (CL, CLP, RUT, IVA 19%) and Argentina (AR, ARS, CUIT, IVA 21% with 10.5% and 27% alternatives). The rates were read at the official texts on 2026-12-03 (Estatuto Tributario arts. 468 and 468-1; SII FAQ on the IVA rate, DL 825 art. 14; Ley de IVA t.o. 1997 art. 28). All three carry `einvoiceWarning` true: tax invoices there are national electronic documents (DIAN, SII DTE, ARCA), so a PDF is a commercial invoice or quote only. Those e-invoicing notes are marked `kind: "secondary"`: we did not read the obligation in an official legal text. The dataset now covers 22 countries plus a generic EU entry.
- Italy (IT): an official source for the SdI part of the e-invoicing note (Agenzia delle Entrate, Guida alla fattura elettronica, December 2025). The forfettari date still rests on the secondary source. The values did not change.

## 1.4.0 (2026-11-21)
- Added Jordan (JO): currency JOD, `einvoiceWarning` true, with an `einvoiceNote` on the national e-invoicing system of the Income and Sales Tax Department (businesses bound by it issue their invoices through it; since 1 April 2025 purchases count as expenses only with invoices from that system or one linked to it). Both sources are ISTD pages, `kind: "official"`, read 2026-11-21. No default tax rate: the general sales tax rate was not read on an official page yet, so `taxes` is empty and the alternative "General sales tax" has no rate. The dataset now covers 19 countries plus a generic EU entry.

## 1.3.1 (2026-11-18)
- United Arab Emirates (AE): the e-invoicing dates are now read at the official text (Ministerial Decision No. 244 of 2025 as amended by No. 66 of 2026, Articles 4 and 5: voluntary from 1 July 2026, revenue of AED 50 million or more by 1 January 2027, other businesses by 1 July 2027). The source is now `kind: "official"`. The values did not change. The same text says business-to-consumer transactions are not subject to the system until a later decision.

## 1.3.0 (2026-11-11)
- Portugal (PT): `einvoiceWarning` is now true, with an `einvoiceNote` on the ATCUD code and fiscal QR code (Portaria 195/2020). Source marked `kind: "secondary"`.
- Spain (ES): `einvoiceNote` adds the VeriFactu software rules (RD 1007/2023, dates from RDL 15/2025: 1 Jan 2027 companies, 1 Jul 2027 self-employed) and says the announced delay to Oct 2028 was not law when checked (9 Nov 2026). Source marked `kind: "secondary"`.
- The dataset is now published at https://intaj.shop/data/invoice-requirements/ with a CSV copy. The GitHub repository is unavailable for now.

## 1.2.0 (2026-10-18)
- Added South Korea (KR): VAT 10%, zero rate 0%, business registration number format, electronic tax invoice note (KRW 80M threshold for sole proprietors since 1 July 2024). Both KR sources are secondary and marked `kind: "secondary"`. The dataset now covers 18 countries plus a generic EU entry.

## 1.1.0 (2026-10-14)
- Removed Saudi Arabia (SA). The dataset now covers 17 countries plus a generic EU entry.

## 1.0.0 (2026-10-13)

First public release.

- 18 countries plus a generic EU entry: AE, AU, BE, BR, CA, DE, EG, ES, FR, GB, IT, JP, MA, NL, PL, PT, SA, US, EU.
- Default and alternative VAT/GST rates, tax ID labels, standard invoice notes (small-business exemptions, EU reverse charge).
- E-invoicing warnings and dated summaries for DE, FR, IT, ES, BE, PL, SA, AE, EG and BR.
- A source and check date for every value (checked 2026-10-11; EU reverse-charge and Brazil portal links 2026-10-13). Values that rest on secondary sources are marked `kind: "secondary"`.
