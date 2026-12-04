# MAST Challenger Model — what it is and how to use it

A short guide for anyone picking this up for the first time. The first half is for reading; the
second half is for whoever wants to open the code.

## What it is

A challenger model for trade surveillance. It reads trade and order data in the Trading Hub
product schemas — Credit CDS, Rates swaptions, caps and FRAs, Fenics bond order streams and FX —
normalises all of it into one shape, and checks it for eleven kinds of market abuse. Layering,
spoofing, wash trading, front running and best execution are the five that matter most here;
insider dealing, ramping, banging the close, cross trading, off-market trading and internal front
running are also covered.

Two things make it different from a pattern-matching rule set.

**Everything is scored in dollars.** Each check produces a figure for what the behaviour was worth
— what the trader stood to gain, or in the case of best execution what the client lost — and that
figure is compared against a threshold the firm sets. A pattern on its own is not an alert. This
matters because a large order worked in clips and closed out later looks structurally like several
of these behaviours, and a tool that fires on the shape alone produces noise nobody can review.

**The thresholds are settings, not code.** Every one of them, and every condition behind them, sits
on the Admin page and in one config file. Change a number and the entire dataset is re-scored
against it — nothing is precomputed or cached overnight.

It is a second opinion for comparison against the production surveillance system. It is not a
replacement for it, and it is not a production system itself.

## What has been tested

30 test cases, run as a pack that is imported rather than generated in place, so the import path is
exercised too.

- **13 plant an abuse** and the named check has to find it. Each one carries the whole scheme, not
  just the pattern: where orders are placed to mislead the market, the trade that goes the other
  way while they stand, the cancellation, and the trade that closes the position afterwards are all
  in the data. At the default thresholds they score between $31,000 and $270,000.
- **17 plant something that looks like an abuse and is not**, and nothing may fire. Two different
  securities traded at the same moment. A position opened in the morning and closed in the
  afternoon. Buying from one client and selling to another. A trade hours after the client order it
  resembles. An order that actually filled.

All 30 pass. The 17 are the half worth scrutinising — they are what show the checks stay quiet on
ordinary business. Each one also names the single condition that is supposed to stop it, and the
report re-scores the pack with that condition relaxed, so "no alert" can be shown to mean "no alert
for the stated reason" rather than "no alert by accident".

Every trade in the pack is engineered. No production data is involved and no instrument, trader or
counterparty in it is real — deliberately, since real data cannot tell you whether detection works
when nobody has labelled which trades were abuse.

## Running it

Node 20 or newer, nothing else — no database, no accounts, no API keys, nothing that compiles.
`SETUP.md` has this in more detail if the short version does not work.

```bash
npm install
npm run seed      # builds the synthetic dataset, about 30 seconds
npm run dev       # then open http://localhost:3000
```

There is also a Python version of the five main checks in `python/`, which needs no installation at
all — see `python/README.md`. For results without running anything, open
`python/MAST-review.html` in a browser.

## Using the app

Every page is scored live off whatever data is selected in the **Data source** bar at the top.
There are four views: the seeded simulation on its own, the simulation plus anything imported, the
imported synthetic test pack on its own, and imported production data on its own. Switching the
view re-scores everything.

| Page | What it is for |
|---|---|
| **Dashboard** | Totals by metric, the largest alerts, and what the current data supports |
| **Alerts** | Every alert, sorted by USD Value. Click one for the trades behind it and the arithmetic |
| **By Metric** | The same, one behaviour at a time, with the conditions that metric applies |
| **Blotter** | Every trade and order in the data, filterable — the raw material, not the conclusions |
| **Traders** | Activity and alerts per trader |
| **Test Cases** | 27 cases planted in the seeded population, one per metric per severity tier |
| **UAT Pack** | The 30 imported cases described above, with pass or fail against each |
| **Admin** | Every threshold and condition, with what each one does. Change and the data re-scores |
| **Import** | Load a JSON extract. Reports what the adapters made of it before anything is committed |
| **Methodology** | The impact model and the USD Value calculation, then each metric |

### A reasonable first ten minutes

1. **UAT Pack** — check the banner reads 30 of 30, then read the summary table. This is the
   quickest answer to "does it work".
2. Open **UAT-SPOOF-01** on that page. It shows the four steps of a spoofing scheme in order, the
   trades each alert was built from, and the arithmetic behind the score.
3. **Alerts** — sort by USD Value and open the largest. Same structure: the trades, the sentence
   explaining the alert, then the numbers.
4. **Admin** — raise the layering threshold from $12,000 to $50,000, go back to **UAT Pack**. One
   layering case now fails. Put it back. Nothing is precomputed.
5. **Import** — load `uat/mast-uat-synthetic-trades.json` as synthetic test data if you want to see
   the import path, or a production extract as production data.

### Where the evidence files are

| File | What it answers |
|---|---|
| `uat/UAT-case-results.csv` | One row per case: what was tested, what was expected, what happened |
| `uat/UAT-trades.csv` | Every trade tested, against the case it belongs to |
| `uat/UAT-results.md` | The same in full: trades, alerts, and the arithmetic behind each |
| `uat/UAT-test-cases.md` | What each case tests and why those particular trades |
| `uat/UAT-trade-design.md` | Every trade in the pack with the reasoning behind its shape |
| `uat/UAT-walkthrough.md` | A script for presenting the results |

The two CSVs are the ones to attach to an email — they open in Excel and carry no commentary.
`npm run uat:report` regenerates all of it in about a second.

## Where the logic is

### The abuse checks — one file per behaviour

Everything in `src/lib/detect/`. Each file is written to be read: the conditions the check applies
are in order at the top of the function, before any scoring happens, so you can see what it is
looking for without following the maths.

| Behaviour | File |
|---|---|
| Layering | `src/lib/detect/layering.ts` |
| Spoofing | `src/lib/detect/spoofing.ts` |
| Wash trading | `src/lib/detect/washTrading.ts` |
| Front running | `src/lib/detect/frontRunning.ts` |
| Best execution | `src/lib/detect/bestExecution.ts` |
| Ramping | `src/lib/detect/ramping.ts` |
| Insider dealing | `src/lib/detect/insiderTrading.ts` |
| Banging the close | `src/lib/detect/bangingTheClose.ts` |
| Cross trading | `src/lib/detect/crossTrading.ts` |
| Off-market trading | `src/lib/detect/offMarket.ts` |

Ten files for eleven metrics: internal front running is the same check as front running with the
client leg required to be an internal book, so it lives in `frontRunning.ts` and is exported
separately.

`src/lib/detect/util.ts` holds the shared helpers; `src/lib/detect/types.ts` the shapes a detector
takes and returns. `src/lib/detect/engine.ts` maps each metric id to its detector, near the top —
that map is the authoritative list of what runs.

### Thresholds and every other setting

- **`src/lib/config/metrics.ts`** — the catalogue. Every metric, every tunable parameter, its
  default, its allowed range, and the help text that appears on the Admin page. The USD Value
  threshold is defined once, at the top, and applied per metric with its own default. This is the
  file to read to find out what can be changed at all.
- **`src/lib/config/store.ts`** — reads and writes the live settings. They persist to
  `data/config.json`, which is not committed, so defaults in `metrics.ts` are what a fresh checkout
  starts from.
- **`src/app/admin/page.tsx`** — the Admin screen itself. It is generated from `metrics.ts`, so a
  new parameter added there appears on the page without any UI work.
- **`python/thresholds.json`** — the same numbers for the Python scripts, with a note against each.

### Where an instance becomes an alert

One line, in `src/lib/detect/engine.ts`:

```ts
const threshold = params.threshold_usd_value ?? 0;
...
const metricAlerts = kept.filter((i) => i.usd_value > threshold);
```

Everything below the threshold is still scored and still visible on the By Metric pages — it is
simply not an alert. `engine.ts` is also what runs the detectors, caches a run against
`data fingerprint + config hash`, and re-runs everything when either changes.

### The scoring models the checks share

All in `src/lib/models/`:

- **`mim.ts`** — the Market Impact Model: `level impact = K × volatility × (notional / ADTV)`, with
  exponential decay and the conversion that makes asset classes comparable in dollars.
- **`usdvalue.ts`** — `USD Value = EMI × PTC`, and the exhaustion cap that stops a position being
  credited with more impact than it created.
- **`allocation.ts`** — matches buys to sells on closeness in time and size, which is how the tool
  decides whether an execution built a position or filled a client order.
- **`market.ts`**, **`instruments.ts`**, **`discover.ts`** — reference data, including deriving an
  instrument's level from the file itself where the firm holds no reference data for it.

### Reading the data in

- **`src/lib/schema/adapt.ts`** — the adapters that turn each product schema into executions and
  order streams.
- **`src/lib/schema/products.ts`** — instrument keys, tenor bucketing and the direction rules.
- **`src/lib/import/`** — import parsing, analysis and the per-metric coverage report.

### The test catalogues

- **`src/lib/testing/uatCases.ts`** — the 30 UAT cases: what each one tests, the scenario, and
  whether it must alert or must stay silent. Editable from the UAT page as well as here.
- **`src/lib/testing/uatPack.ts`** — the trades behind those cases, with the reasoning for each
  one's shape in comments.
- **`src/lib/testing/uatRun.ts`** — scoring the pack and judging each case.
- **`src/lib/testing/cases.ts`** and **`run.ts`** — the 27 cases planted in the seeded population.

After editing either of the first two:

```bash
npm run uat:pack     # rebuilds the pack, the docs, the CSVs and the Python copy
npm run uat:load     # imports it
npm run uat:report -- --out uat/UAT-results.md
```

### One more thing worth knowing

`scripts/explain-detection.ts` takes a JSON extract and prints every condition the spoofing,
layering and best execution checks apply, with the numbers, and then the arithmetic behind the
score. It is the fastest way to see why something did or did not alert without reading the
detectors first.

## Known limits

- Eleven behaviours are covered. It says nothing about a twelfth.
- Insider dealing needs an event calendar. The simulation generates one; a trade extract does not
  carry one, so that metric has nothing to work with on imported data.
- CDS records carry upfront points rather than a traded spread, and swaption strikes are negotiated
  terms rather than prints against a mid, so the three price-based metrics skip credit and rates
  and report nothing rather than guessing.
- Only Fenics carries order-level data, so spoofing and layering run on bonds alone. The Import
  page says so up front for any extract.
- Where an instrument is not in the firm's reference data, its level is taken from the file itself
  and its volatility and traded volume are asset-class assumptions. Dollar figures resting on those
  are indicative rather than precise, and the assumptions are all in one place.
