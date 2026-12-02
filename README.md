# US construction prompt payment acts (federal, 50 states + DC)

Also published on [Hugging Face](https://huggingface.co/datasets/os-construction/construction-prompt-payment) and [Kaggle](https://www.kaggle.com/datasets/osconstruction/us-construction-prompt-payment-acts-by-state); this repository is the canonical copy.

How many days an owner has to pay the prime contractor, and the prime to pay subs and suppliers, on public and private construction work: the payment clock, what starts it, approval windows, interest on late payment, pay-if-paid and attorney-fee rules. One row per jurisdiction and sector (104 rows), each linked to the statute with a short quote from it and the date it was checked.

Try it with your own invoice dates: [prompt payment calculator](https://os.construction/tools/prompt-payment-calculator).

## Files

| File | What it is |
| --- | --- |
| `data/prompt-payment.csv` | Flat table: one row per jurisdiction and sector (public, private) |
| `data/prompt-payment.json` | Full structure: tiers (owner→prime, prime→sub, sub→sub-tier), approval window, interest, disputes, sources with verbatim quotes, `verified` date |
| `data/prompt-payment.md` | The same data as readable Markdown, state by state |

## How to read the status

- **verified**: read in the statute text on the `verified` date. The JSON keeps the URL and a short quote for every clock and interest rule.
- **official = false**: read on a free full-text host (Justia, FindLaw and similar) because the official site would not load. These are flagged in every row; re-check them against the official code before relying on them.
- **none-found**: no general prompt payment statute for that kind of work was found when we looked. That is a search result, not proof that none exists. Contracts and other statutes may still set payment terms.
- **unverified**: not confirmed yet. Check the statute.
- Variable interest rates (prime, Treasury, judgment rates) are never stored as numbers; the row names the reference and links where its current value is published.

As of 2026-12-01: federal verified; public work verified in 50 of 51 jurisdictions (no general statute found for New Hampshire); private work verified in 36, with 15 "none found".

## Use it

```bash
curl -LO https://raw.githubusercontent.com/os-construction/construction-prompt-payment/main/data/prompt-payment.csv
```

```js
const res = await fetch('https://raw.githubusercontent.com/os-construction/construction-prompt-payment/main/data/prompt-payment.json');
const { rows } = await res.json();
const ny = rows.find(r => r.abbr === 'NY');
console.log(ny.public.tiers.map(t => `${t.who}: ${t.plain}`));
```

## Cite

os.construction, *US construction prompt payment acts (federal, 50 states + DC)*, https://os.construction/tools/prompt-payment-calculator, CC BY 4.0. See `CITATION.cff`.

## About

General information, not legal advice. The statute and your contract govern; summaries leave out exceptions and statutes change.

Found an error, a newer amendment or a missing statute? [Open an issue](https://github.com/os-construction/construction-prompt-payment/issues/new) with the statute link. Corrections from contractors, credit managers and construction attorneys are welcome and are credited.

Related open data: [lien deadlines](https://github.com/os-construction/construction-lien-deadlines) · [retainage rules](https://github.com/os-construction/construction-retainage-rules) · [glossary](https://github.com/os-construction/construction-glossary) · [construction-calcs](https://github.com/os-construction/construction-calcs). Maintained by [os.construction](https://os.construction). Data CC BY 4.0.
