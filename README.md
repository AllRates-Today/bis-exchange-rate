# Bank for International Settlements Exchange Rates API — bis-exchange-rate

[![npm version](https://img.shields.io/npm/v/bis-exchange-rate.svg)](https://www.npmjs.com/package/bis-exchange-rate)
[![license](https://img.shields.io/npm/l/bis-exchange-rate.svg)](https://github.com/AllRates-Today/bis-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/bis-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/JPY today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbis%3Fsource%3DUSD%26target%3DJPY&query=%24.rate&label=USD%2FJPY%20official%2C%20Bank%20for%20International%20Settlements&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bis/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbis%3Fsource%3DUSD%26target%3DJPY&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/bis/)

**Official Bank for International Settlements (BIS) weekly exchange rates for Node.js and TypeScript. The published international organisation rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Bank for International Settlements itself prints, every week.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Bank for International Settlements's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2000** — point-in-time tables and daily series for any past date
- 🆓 **Free on every plan, history included** — no paid plan and no quota cost, as the BIS terms of use require; the BIS is cited as the source
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Bank for International Settlements itself published, fixed once printed and carrying the international organisation's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Every method is on every plan, free included, history and dated tables too, and BIS calls cost no quota: the BIS terms of use do not allow a charge for its data. A (free) key is still required.

## 📈 Latest official table

[![Latest Bank for International Settlements table](https://allratestoday.com/api/open/central-bank/bis/table.svg)](https://allratestoday.com/central-bank-rates-api/bis/)

The image is rendered live from the keyless endpoint, so it follows the international organisation's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the international organisation publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-11-24 by Bank for International Settlements — 123 rates, first 60 shown. Updated 2026-11-29.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| USD | AED | reference | 3.6725 |
| USD | ALL | reference | 81.89 |
| USD | AMD | monthly_average | 363.594762 |
| USD | ANG | monthly_average | 1.79 |
| USD | AOA | monthly_average | 912.9234 |
| USD | ARS | monthly_average | 1525.0191 |
| USD | ARS | reference | 1545.3974 |
| USD | AUD | reference | 1.505701 |
| USD | AWG | monthly_average | 1.79 |
| USD | AZN | monthly_average | 1.7 |
| USD | BAM | monthly_average | 1.744576 |
| USD | BAM | reference | 1.750653 |
| USD | BBD | monthly_average | 2 |
| USD | BDT | monthly_average | 122.950577 |
| USD | BHD | monthly_average | 0.376 |
| USD | BIF | monthly_average | 2997.98 |
| USD | BND | reference | 1.2911 |
| USD | BRL | reference | 5.8696525 |
| USD | BSD | monthly_average | 1 |
| USD | BTN | monthly_average | 95.464124 |
| USD | BWP | monthly_average | 17.6901 |
| USD | BYN | monthly_average | 2.9462 |
| USD | BZD | monthly_average | 2 |
| USD | CAD | reference | 1.432728 |
| USD | CHF | reference | 0.837636 |
| USD | CLP | reference | 1017.66 |
| USD | CNY | reference | 6.664508 |
| USD | COP | reference | 3415.1 |
| USD | CRC | monthly_average | 449.528 |
| USD | CVE | monthly_average | 95.158714 |
| USD | CZK | reference | 22.282222 |
| USD | DJF | monthly_average | 177.721 |
| USD | DKK | reference | 6.817842 |
| USD | DOP | monthly_average | 58.8755 |
| USD | DZD | monthly_average | 134.503655 |
| USD | DZD | reference | 135.9107 |
| USD | EGP | monthly_average | 50.3017 |
| USD | ERN | monthly_average | 15.075 |
| USD | EUR | reference | 0.912159 |
| USD | FJD | monthly_average | 2.232291 |
| USD | GBP | reference | 0.763477 |
| USD | GEL | monthly_average | 2.6114 |
| USD | GMD | monthly_average | 72.354398 |
| USD | GTQ | monthly_average | 7.63186 |
| USD | HKD | reference | 7.841832 |
| USD | HNL | monthly_average | 26.880329 |
| USD | HTG | monthly_average | 130.5176 |
| USD | HUF | reference | 337.225212 |
| USD | IDR | reference | 18228.203959 |
| USD | ILS | reference | 3.340144 |
| USD | INR | reference | 92.918909 |
| USD | ISK | reference | 125.15 |
| USD | JMD | monthly_average | 158.050875 |
| USD | JOD | monthly_average | 0.71 |
| USD | JPY | reference | 159.071422 |
| USD | KES | monthly_average | 129.54 |
| USD | KGS | monthly_average | 87.44959 |
| USD | KHR | monthly_average | 4049.725806 |
| USD | KMF | monthly_average | 424.362726 |
| USD | KRW | reference | 1344.513363 |

</details>

[Full table on the Bank for International Settlements rates page](https://allratestoday.com/central-bank-rates-api/bis/) · Source: [Bank for International Settlements (BIS), bilateral exchange rates (WS_XRU), https://data.bis.org/topics/XRU. Served free of charge under the BIS terms of use; not an official BIS product.](https://allratestoday.com/central-bank-rates-api/bis/). Rates are as printed by the international organisation; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install bis-exchange-rate
```

```bash
yarn add bis-exchange-rate
```

```bash
pnpm add bis-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/bis-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bis-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'bis-exchange-rate';

const pair = await getRate('USD', 'JPY', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Bank for International Settlements rate, on the international organisation's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the international organisation printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the international organisation does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'JPY', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'bis',
  name: 'Bank for International Settlements',
  rate_date: '2026-11-24',   // Bank for International Settlements's own publication date
  source: 'USD',
  target: 'JPY',
  rate: 159.07142,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'bis-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'bis',
  name: 'Bank for International Settlements',
  rate_date: '2026-11-24',
  rates: [
    { "base": "USD", "quote": "JPY", "type": "reference", "value": 159.07142 },
    // … the rest of the official table (128 currencies vs USD)
  ],
  disclaimer: '…'
}
```

### Table for a date

Every plan, free included, at no quota cost. The official table for any date since 2000 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'bis-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'JPY' });
```

**Response:**

```javascript
{
  bank: 'bis',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Every plan, free included, at no quota cost. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'bis-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'JPY', from: '2026-01-01', to: '2026-11-24' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'bis',
  source: 'USD',
  target: 'JPY',
  from: '2026-01-01',
  to: '2026-11-24',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-24', rate: 159.07142, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'JPY' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Bank for International Settlements currently publishes rates covering **128 currencies** against the USD (as of the latest table):

🇦🇪 `AED` · 🇦🇱 `ALL` · 🇦🇲 `AMD` · `ANG` · 🇦🇴 `AOA` · 🇦🇷 `ARS` · 🇦🇺 `AUD` · 🇦🇼 `AWG` · 🇦🇿 `AZN` · 🇧🇦 `BAM` · 🇧🇧 `BBD` · 🇧🇩 `BDT` · 🇧🇭 `BHD` · 🇧🇮 `BIF` · 🇧🇳 `BND` · 🇧🇴 `BOB` · 🇧🇷 `BRL` · 🇧🇸 `BSD` · 🇧🇹 `BTN` · 🇧🇼 `BWP` · 🇧🇾 `BYN` · 🇧🇿 `BZD` · 🇨🇦 `CAD` · 🇨🇩 `CDF` · 🇨🇭 `CHF` · 🇨🇱 `CLP` · 🇨🇳 `CNY` · 🇨🇴 `COP` · 🇨🇷 `CRC` · 🇨🇻 `CVE` · 🇨🇿 `CZK` · 🇩🇯 `DJF` · 🇩🇰 `DKK` · 🇩🇴 `DOP` · 🇩🇿 `DZD` · 🇪🇬 `EGP` · 🇪🇷 `ERN` · 🇪🇺 `EUR` · 🇫🇯 `FJD` · 🇬🇧 `GBP` · 🇬🇪 `GEL` · 🇬🇭 `GHS` · 🇬🇲 `GMD` · 🇬🇹 `GTQ` · 🇬🇾 `GYD` · 🇭🇰 `HKD` · 🇭🇳 `HNL` · 🇭🇹 `HTG` · 🇭🇺 `HUF` · 🇮🇩 `IDR` · 🇮🇱 `ILS` · 🇮🇳 `INR` · 🇮🇶 `IQD` · 🇮🇸 `ISK` · 🇯🇲 `JMD` · 🇯🇴 `JOD` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇬 `KGS` · 🇰🇭 `KHR` · 🇰🇲 `KMF` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇰🇾 `KYD` · 🇰🇿 `KZT` · 🇱🇦 `LAK` · 🇱🇧 `LBP` · 🇱🇰 `LKR` · 🇱🇸 `LSL` · 🇱🇾 `LYD` · 🇲🇦 `MAD` · 🇲🇩 `MDL` · 🇲🇬 `MGA` · 🇲🇰 `MKD` · 🇲🇳 `MNT` · 🇲🇴 `MOP` · 🇲🇺 `MUR` · 🇲🇻 `MVR` · 🇲🇽 `MXN` · 🇲🇾 `MYR` · 🇳🇦 `NAD` · 🇳🇬 `NGN` · 🇳🇮 `NIO` · 🇳🇴 `NOK` · 🇳🇵 `NPR` · 🇳🇿 `NZD` · 🇴🇲 `OMR` · 🇵🇦 `PAB` · 🇵🇪 `PEN` · 🇵🇬 `PGK` · 🇵🇭 `PHP` · 🇵🇰 `PKR` · 🇵🇱 `PLN` · 🇵🇾 `PYG` · 🇶🇦 `QAR` · 🇷🇴 `RON` · 🇷🇸 `RSD` · 🇷🇺 `RUB` · 🇷🇼 `RWF` · 🇸🇦 `SAR` · 🇸🇧 `SBD` · 🇸🇨 `SCR` · 🇸🇪 `SEK` · 🇸🇬 `SGD` · 🇸🇷 `SRD` · 🇸🇹 `STD` · 🇸🇿 `SZL` · 🇹🇭 `THB` · 🇹🇯 `TJS` · 🇹🇲 `TMT` · 🇹🇳 `TND` · 🇹🇴 `TOP` · 🇹🇷 `TRY` · 🇹🇹 `TTD` · 🇹🇼 `TWD` · 🇺🇦 `UAH` · 🇺🇬 `UGX` · 🇺🇾 `UYU` · 🇺🇿 `UZS` · 🇻🇳 `VND` · 🇻🇺 `VUV` · 🇼🇸 `WST` · `XAF` · `XCD` · `XDR` · `XOF` · 🇿🇦 `ZAR` · 🇿🇲 `ZMW`

## 🏛️ Source

The Bank for International Settlements in Basel, owned by about 60 central banks, compiles the exchange rates its members report into one dataset: daily rates against the U.S. dollar for about 70 currencies and monthly averages for about 180, many with history going back decades. It updates the daily series about once a week, a few days behind the central banks themselves. The API serves the daily rates under base USD and, for currencies with no daily series, the newest monthly average, dated the month's last day. BIS data is free on every AllRatesToday plan, with no quota cost, as the BIS terms of use require; the BIS is cited as the source on every response.

> **Source: Bank for International Settlements (BIS), bilateral exchange rates (WS_XRU), https://data.bis.org/topics/XRU. Served free of charge under the BIS terms of use; not an official BIS product.**
>
> Cite it wherever you show these rates. Every API response for this source carries the same text in its `citation` field.

- Publisher's own page: [Bilateral exchange rates (BIS Data Portal)](https://data.bis.org/topics/XRU) · [www.bis.org](https://www.bis.org)
- Publication: every week; the exact schedule, freshness status and any current delay are on the [Bank for International Settlements rates page](https://allratestoday.com/central-bank-rates-api/bis/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- The Bank for International Settlements series are **units of each currency per 1 US dollar** (`base: "USD", quote: "JPY"`). About 70 currencies have a daily series (`rate_type: "reference"`); for the rest the row is the newest monthly average (`rate_type: "monthly_average"`, dated the last day of the month). The BIS updates the daily series about once a week, a few days behind the central banks that report them. Check `rate_type` on every row.
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the international organisation's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Bank for International Settlements rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/bis/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('bis')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate bis ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); BIS dated tables and history are free on every plan as well. The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Bank for International Settlements does not print a pair directly, the API resolves it from the international organisation's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The international organisation printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via USD from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `404` | Pair or date range not covered by Bank for International Settlements |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'bis-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('bis-exchange-rate');

getRate('USD', 'JPY', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once a week — cache the official table locally and a small monthly quota goes a long way.
- BIS requests cost no quota: they are not counted against your key's monthly allowance.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The international organisation's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Free | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Free | Daily series since 2000 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/bis.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/bis/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Bank for International Settlements rates page](https://allratestoday.com/central-bank-rates-api/bis/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 120+ central banks and 50+ tax authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/bis-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/bis-exchange-rate)

## 📜 License

MIT
