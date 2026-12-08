# Invoice requirements dataset

VAT and GST rates, tax ID labels, standard invoice notes and e-invoicing rules for 23 countries plus a generic EU entry. Each value comes with its source and the date we checked it (the US, Brazil and Jordan entries have no default rate; the US entry cites nothing). It's one JSON file, licensed CC BY 4.0.

We maintain this data for the free [Intaj invoice maker](https://intaj.shop/tools/invoice-generator/?ref=ds-github), which uses it to suggest tax lines when you pick a currency. We publish it on its own because anyone building an invoicing script, an accounting side project or a spreadsheet needs the same lookups.

> **Not tax or legal advice.** Rates and rules change, and your own situation may need a different rate, an exemption or a different invoice wording. Check every value against the official source before you rely on it.

## What's in it

`presets.json` has one entry per country code:

| Code | Country | Currency | Default rate | Other rates in the file | Tax ID label | E-invoicing warning |
|---|---|---|---|---|---|---|
| AE | United Arab Emirates | AED | VAT 5% | 0% | TRN | yes |
| AU | Australia | AUD | GST 10% | | ABN | |
| BE | Belgium | EUR | BTW 21% | 12%, 6% | BTW-nr / N° TVA | yes |
| BR | Brazil | BRL | none (see below) | | CPF/CNPJ | yes |
| CA | Canada | CAD | GST 5% | HST 13% (ON), 14% (NS), 15% (NB/NL/PE) | GST/HST No. | |
| DE | Germany | EUR | USt 19% | 7% | USt-IdNr. | yes |
| EG | Egypt | EGP | VAT 14% | 10% | رقم التسجيل الضريبي | yes |
| ES | Spain | EUR | IVA 21% | 10%, 4%; IRPF withholding -15%, -7% | NIF | yes |
| EU | Generic EU fallback | EUR | none | | VAT ID | |
| FR | France | EUR | TVA 20% | 10%, 5.5% | SIRET | yes |
| GB | United Kingdom | GBP | VAT 20% | 5%, 0% | VAT number | |
| IT | Italy | EUR | IVA 22% | 10%, 5%, 4% | Partita IVA | yes |
| JP | Japan | JPY | 消費税 10% | 8% (reduced) | 登録番号 | |
| KR | South Korea | KRW | 부가가치세 10% | 0% (zero rate) | 사업자등록번호 | yes |
| MA | Morocco | MAD | TVA 20% | 10% | ICE | |
| NL | Netherlands | EUR | btw 21% | 9% | btw-id | |
| PL | Poland | PLN | VAT 23% | 8%, 5% | NIP | yes |
| PT | Portugal (mainland) | EUR | IVA 23% | 13%, 6% | NIF | yes |
| US | United States | USD | none | sales tax (empty rate) | EIN | |

Some gaps are on purpose:

- US and Brazil have no default rate. US sales tax is set by states and cities. Brazil's ISS, ICMS and IPI depend on the city, the state and the service.
- Some reduced rates are left out. France's 2.1% isn't there, and neither are Portugal's lower rates for the Azores and Madeira. Morocco only gets 10% as an alternative, because its reduced rates are being cut back under the 2024-2026 reform.
- Tax names and labels stay in the local language (USt, TVA, 消費税, 부가가치세, رقم التسجيل الضريبي), because that's how they appear on a real invoice.

## E-invoicing: when a PDF is not enough

In eleven of the entries, structured e-invoicing or certified invoicing software is already mandatory or is being phased in, so a PDF invoice may not count as a valid invoice. These are Germany, France, Italy, Spain, Belgium, Poland, Portugal, the UAE, Egypt, Brazil and South Korea. Each of them has `einvoiceWarning: true` and a one-line summary in `einvoiceNote`. For example:

- Italy: invoices between Italian businesses go through the SdI as XML. A PDF is only a courtesy copy.
- Belgium: VAT-registered businesses have had to exchange structured Peppol e-invoices with each other since 1 Jan 2026.
- Portugal: invoices must carry an ATCUD code and a fiscal QR code, so they come from AT-certified software, AT-authorised forms or the Portal das Finanças.
- Poland: invoices are issued in KSeF; large taxpayers since 1 Feb 2026, the rest since 1 Apr 2026, and the smallest sellers have until the end of 2026.

The notes are short summaries with dates. They don't replace the rules themselves.

## Fields

```json
{
  "currency": "EUR",
  "taxIdLabel": "USt-IdNr.",
  "altTaxIdLabel": "Steuernummer",
  "taxes": [{ "name": "USt", "rate": "19" }],
  "alt": [{ "name": "USt", "rate": "7" }],
  "notes": ["Gemäß § 19 UStG wird keine Umsatzsteuer berechnet.", "Reverse charge: ..."],
  "einvoiceWarning": true,
  "einvoiceNote": "Germany: all businesses must be able to receive B2B e-invoices since 1 Jan 2025; ...",
  "verified": true,
  "name": "Germany",
  "sources": [
    {
      "covers": ["taxes", "alt"],
      "kind": "official",
      "url": "https://europa.eu/youreurope/business/taxation/vat/vat-rules-rates/index_en.htm",
      "checked": "2026-10-11",
      "note": "European Commission, Your Europe VAT rates table."
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `currency` | ISO 4217 code |
| `taxIdLabel` / `altTaxIdLabel` | What the seller's tax number is usually called on an invoice; the alternative covers cases such as German sole traders who print their Steuernummer |
| `taxIdPattern` | Regex for the ID, where the format is fixed (Japan: `T` plus 13 digits; South Korea: 10-digit business number) |
| `taxes` | The default tax line(s). Empty where there is no sensible default |
| `alt` | Other common rates. A negative rate is a withholding (Spain's IRPF) |
| `notes` | Standard invoice wording, for example small-business exemption lines and the EU reverse-charge mention (Art. 196, Directive 2006/112/EC) |
| `einvoiceWarning` / `einvoiceNote` | See the section above |
| `verified` | The rate was confirmed on an official government or tax-authority source |
| `sources` | Where each value came from: `covers` names the fields, `kind` is `official` or `secondary`, then `url` or `title`, and the `checked` date |

Rates are strings with a dot as the decimal separator (`"5.5"`), so they don't pick up float rounding.

`kind: "secondary"` means the fact came from secondary sources that quote the official text, which we didn't read ourselves. It applies to the e-invoicing dates for the UAE, Belgium, Spain and Italy, the Spanish VeriFactu dates, the Portuguese ATCUD rule and both South Korea sources. Treat those with extra care.

Most EU rates come from the European Commission's [Your Europe VAT rates table](https://europa.eu/youreurope/business/taxation/vat/vat-rules-rates/index_en.htm).

## Use it

The files live at https://intaj.shop/data/invoice-requirements/ :

- `presets.json`: the full dataset (the file described above)
- `invoice-requirements.csv`: one row per country, for spreadsheets
- `CHANGELOG.md` and `LICENSE`

```bash
curl -sL https://intaj.shop/data/invoice-requirements/presets.json | jq '.countries.DE.taxes'
```

```python
import json, urllib.request
url = "https://intaj.shop/data/invoice-requirements/presets.json"
data = json.load(urllib.request.urlopen(url))
print(data["countries"]["FR"]["einvoiceNote"])
```

The file at this address always holds the latest version. If you need the values to stay fixed, save a copy and note its `version`.

## Updates

We re-check every entry at least once a year and whenever a rate or an e-invoicing date changes. A change in the invoice maker and a change here ship together. [CHANGELOG.md](CHANGELOG.md) lists what changed and when.

Found a wrong or outdated value? Email support@intaj.shop with a link to the official source. We only change a value when we can point to a source for it.

## License and how to cite

[CC BY 4.0](LICENSE). You can use, adapt and redistribute the data, commercially too, as long as you credit the source. For example:

> Invoice requirements dataset by Intaj, https://intaj.shop/data/invoice-requirements/, CC BY 4.0. Version 1.6.1, updated 2026-12-07.

A fixed copy of each version is archived on Zenodo with a DOI. Version 1.6.1: [10.5281/zenodo.24967598](https://doi.org/10.5281/zenodo.24967598). To cite every version at once: [10.5281/zenodo.24657281](https://doi.org/10.5281/zenodo.24657281).

The license covers this compilation. The official texts it points to belong to their publishers.

## Used in

[Intaj invoice maker](https://intaj.shop/tools/invoice-generator/?ref=ds-github): a free invoice generator that runs in your browser. No sign-up, and the data stays on your device.
