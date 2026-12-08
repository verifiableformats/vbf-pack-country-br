# country-br

What a place in Brazil must do by law when it sells through a VBF file. A file for a place in Brazil adds
`country-br@0.1.0` to `uses`, declares one entity of kind `country-br:Business` and, when it issues fiscal documents,
one entity of kind `country-br:ItemTax` with the tax data of each item it sells.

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

- Specification: [country packs](../../docs/specification/v0/country-packs.md).
- Problems: the `country-br.*` codes on [the problems page](../../docs/specification/v0/problems.md).
- Examples: [`examples/cases.json`](examples/cases.json).
