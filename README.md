# US construction prompt payment acts (federal, 50 states + DC)

How many days an owner has to pay the prime contractor, and the prime to pay subs and suppliers, on public and private construction work: the payment clock, what starts it, approval windows, interest on late payment, pay-if-paid and attorney-fee rules. One row per jurisdiction and sector (104 rows), each linked to the statute with a short quote from it and the date it was checked.

Source page (cite this URL): https://os.construction/tools/prompt-payment-calculator. The same data is served there as CSV, JSON and Markdown, and this repository is the canonical copy of the files. Also published on [Hugging Face](https://huggingface.co/datasets/os-construction/construction-prompt-payment) and [Kaggle](https://www.kaggle.com/datasets/osconstruction/us-construction-prompt-payment-acts-by-state).

Try it with your own invoice dates: [prompt payment calculator](https://os.construction/tools/prompt-payment-calculator).

## Files

| File | What it is | Also at |
| --- | --- | --- |
| `data/prompt-payment.csv` | Flat table: one row per jurisdiction and sector (public, private) | https://os.construction/tools/prompt-payment-calculator.csv |
| `data/prompt-payment.json` | Full structure: tiers (owner→prime, prime→sub, sub→sub-tier), approval window, interest, disputes, sources with verbatim quotes, `verified` date | https://os.construction/tools/prompt-payment-calculator.json |
| `data/prompt-payment.md` | The same data as readable Markdown, state by state | https://os.construction/tools/prompt-payment-calculator.md |

The site's CSV starts with a byte-order mark and ends with a disclaimer row so it opens cleanly in Excel; the copy here has neither.

## Fields (JSON)

Top level: `disclaimer`, `source`, `license`, `license_url`, `citation`, `first_verified`, `last_verified`, `rows`.

Each row is one jurisdiction:

| Field | Meaning |
| --- | --- |
| `state`, `abbr`, `slug` | Name, postal abbreviation (`US` for federal contracts), anchor on the source page |
| `federal` | `true` on the federal Prompt Payment Act row |
| `public`, `private` | One regime each for government-owned and private work (below) |
| `source_page` | Link to the row on os.construction |

Each regime:

| Field | Meaning |
| --- | --- |
| `status` | `verified`, `unverified`, `none-found` or `n/a` (see below) |
| `scope` | What the statute covers, as we read it |
| `tiers[]` | One per payment step: `who` (`owner-prime`, `prime-sub`, `sub-sub`), `days`, `dayKind` (`calendar` or `business`), `from` (`invoice`, `approval`, `upstream-payment`, `contract-due-date`, `other`), `fromText`, `plain` (the rule in one sentence), `cite`, `url`, `quote` (short verbatim statute text). Optional: `interest` (late interest for this step, same shape as the regime's `interest`; present only when the step has its own rate, start or no rate) and `via` (`contract-clause` when the statute works by requiring the term in the contract) |
| `approval` | Approval or dispute window: `days`, `dayKind`, `plain`, `cite`, `url` |
| `interest` | Late-payment interest for every step that has no `interest` of its own. **For one step, read `tiers[].interest` first.** Fields: `kind` (`fixed`, `reference`, `penalty-daily`, `none`), `annualPct`, `monthlyPct`, `dailyPct`, `capPct`, `refAdd` and `refMult` for reference rates (rate = refMult × reference + refAdd), `compounding`, `wholeMonths`, `startShift` (interest counts from the day after the due date plus this many days; negative when it runs back), `minDaysLate` (nothing is owed until the payment is more than this many days late), `noFigure` (why our calculator shows the rule without a dollar amount), `verified` (when this rule was read, if later than the regime), `startsText`, `text` (statute wording), `referenceName` and `referenceUrl` (where the current value is published), `cite`, `url`, `quote` |
| `dispute`, `payIfPaid`, `fees`, `retainage`, `waivable` | Short summaries where the statute addresses them, else `null` |
| `official` | `false` when the text was read on a free full-text host because the official site did not load |
| `sources[]` | Every page read: `{ label, url }` |
| `notes`, `verified` | Exceptions and caveats; the date the regime was read in the statute text |

## How to read the status

- **verified**: read in the statute text on the `verified` date. The JSON keeps the URL and a short quote for every clock and interest rule.
- **official = false**: read on a free full-text host (Justia, FindLaw and similar) because the official site would not load. These are flagged in every row; re-check them against the official code before relying on them.
- **none-found**: no general prompt payment statute for that kind of work was found when we looked. That is a search result, not proof that none exists. Contracts and other statutes may still set payment terms.
- **unverified**: not confirmed yet. Check the statute.
- Variable interest rates (prime, Treasury, judgment rates) are never stored as numbers; the row names the reference and links where its current value is published.

As of 2026-12-01: federal verified; public work verified in 50 of 51 jurisdictions (no general statute found for New Hampshire); private work verified in 36, with 15 "none found".

## Use it

```bash
curl -LO https://os.construction/tools/prompt-payment-calculator.json
curl -LO https://raw.githubusercontent.com/os-construction/construction-prompt-payment/main/data/prompt-payment.csv
```

```js
const res = await fetch('https://os.construction/tools/prompt-payment-calculator.json');
const { rows } = await res.json();
const ny = rows.find(r => r.abbr === 'NY');
console.log(ny.public.tiers.map(t => `${t.who}: ${t.plain}`));
```

## Cite

os.construction. (2026). *US construction prompt payment acts (federal, 50 states + DC)*. https://os.construction/tools/prompt-payment-calculator. Data last verified 2026-12-16. CC BY 4.0. See `CITATION.cff`.

Credit os.construction and give the source URL. Plain-text credit is enough; a hyperlink is welcome but not required.

## Versions

Releases are named by the date the data was last verified (`last_verified`).

- **2026-12-16**: correction. Earlier releases gave one interest rule per state and sector, which is the owner's rule in most states. Where the statute sets a different rate, start or no rate for another payment step, the step now has its own `tiers[].interest` (26 regimes). Example: an Illinois public-work sub is owed 2% a month, not the 1% a month a local government owes. Adds `via`, `startShift`, `minDaysLate` and `noFigure`. In the CSV, `Interest` is replaced by one column per payment step, and a column lists steps set through a required contract clause. If you used `interest` for a subcontractor payment from an earlier release, check it again.
- **2026-12-11**: Colorado private-work notes re-read in C.R.S. 38-46 (no private prompt-pay statute; 5% retainage cap noted) and Louisiana private work updated for Act 822 of 2026 (La. R.S. 9:2784: 35-day owner payment, 7-day pass-through, 1.5% per month), read on legis.la.gov on 2026-12-11. Adds top-level `license`, `license_url` and `citation`.
- **2026-12-01**: first release. Federal, 50 states and DC, public and private work, read in the statute text on 2026-12-01.

## Maintenance

Every rule is re-read in the statute text at least once a year, and after any amendment reported to us. A changed rule gets a new `verified` date, and the release takes the new `last_verified` date as its name.

## About

General information, not legal advice. The statute and your contract govern; summaries leave out exceptions and statutes change.

Found an error, a newer amendment or a missing statute? [Open an issue](https://github.com/os-construction/construction-prompt-payment/issues/new) with the statute link. Corrections from contractors, credit managers and construction attorneys are welcome and are credited.

Related open data: [lien deadlines](https://github.com/os-construction/construction-lien-deadlines) · [retainage rules](https://github.com/os-construction/construction-retainage-rules) · [public bond requirements](https://os.construction/resources/little-miller-act-bond-requirements) · [glossary](https://github.com/os-construction/construction-glossary) · [construction-calcs](https://github.com/os-construction/construction-calcs). Maintained by [os.construction](https://os.construction). Data CC BY 4.0.
