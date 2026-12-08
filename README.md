# country-br

What a place in Brazil must do by law when it sells through a [Verifiable Build
Format](https://verifiableformats.org/vbf/) file. A file for a place in Brazil adds `country-br@0.1.0` to `uses`,
declares one entity of kind `country-br:Business` and, when it issues fiscal documents, one entity of kind
`country-br:ItemTax` with the tax data of each item it sells.

| Kind                 | What it holds                                                                          |
| -------------------- | -------------------------------------------------------------------------------------- |
| `country-br:Business` | Legal name, CNPJ (numeric or alphanumeric), state, tax regime (`mei`, `simples`, `normal`) and the privacy contact. |
| `country-br:ItemTax`  | Per item: NCM, CFOP of a sale inside the state, CEST when under tax substitution, origin and ICMS situation. |

Its rules check that:

- a file that takes payments also needs the `fiscal` block, so every sale carries an NFC-e, unless the business is an
  MEI selling to individuals;
- every item sold with a fiscal document has its tax data, and tax data names an item on the menu;
- the ICMS situation fits the tax regime: a CSOSN under Simples Nacional or MEI, a CST otherwise;
- a file that signs people in or takes payments names a contact for questions about personal data (LGPD).

The integrations behind the blocks, such as the Pix provider and the NFC-e issuer, belong to the runtime. The pack
holds only what can be checked in the file.

## Before version 1

The rules state Brazilian law as the maintainers understand it, and need review by a Brazilian tax and privacy
lawyer before version 1. Known gaps:

- The CNPJ check digits are not verified yet, only their form.
- The fields the consumption tax reform adds to fiscal documents (IBS and CBS, phased in from 2026) are not in
  `ItemTax` yet.
- Sales to companies, which need the buyer's CNPJ on the document even for an MEI, are left to the `fiscal` block.

Specification: [country packs](https://verifiableformats.org/vbf/specification/v0/country-packs#brazil).

## Use it

A VBF file names the pack, at an exact version, in `uses`:

```json
{ "$schema": "vbf/0", "uses": ["app@0.1.0", "food@0.1.0", "country-br@0.1.0"] }
```

It depends on `core@0.1.0` only; its examples also use `app` and `food`. The
[verifier](https://github.com/verifiableformats/verifier) checks a file with it:

```sh
verify check app.vbf.json --pack <core> --packs <folder with the packs>
```

## Problems

Each problem has a code that does not change and at least one example in [`examples/fail/`](examples/fail) that must
fail with it.

| Code | The problem |
| ---- | ----------- |
| `country-br.shape` | A business or an item's tax data does not have the fields of its kind, such as a CNPJ with punctuation, a state that does not exist or a CFOP of a sale to another state. |
| `country-br.business.one` | A file for a place in Brazil has exactly one entity of kind `country-br:Business`, with one record. |
| `country-br.sale.fiscal` | The file takes payments but does not need the fiscal block, so its sales would have no NFC-e. |
| `country-br.item.tax` | The item is sold with a fiscal document but has no tax data (`country-br:ItemTax`). |
| `country-br.item.tax-unknown` | The tax data is for an item the menu does not have. |
| `country-br.item.icms` | The ICMS situation does not fit the business's tax regime: a CSOSN under Simples Nacional or MEI, a CST otherwise. |
| `country-br.privacy.contact` | The file signs people in or takes payments, but the business names no contact for questions about personal data. |

## Check the pack

With the verifier's `verify` command on the path, Node.js 20 or later, and a folder holding the packs it is checked
with (`core`, `app`, `food`):

```sh
PACKS=../packs node tools/check.mjs
```

It runs every example in [`examples/cases.json`](examples/cases.json) and confirms that every rule has a problem above
and an example that fails with it. CI does the same with the versions pinned in
[`.github/workflows/check.yml`](.github/workflows/check.yml).

## License

[Apache 2.0](LICENSE).
