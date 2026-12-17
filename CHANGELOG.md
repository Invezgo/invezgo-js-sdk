# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.6.0] - 2026-12-17

### Added
- News and disclosure: optional `NewsParams.from` / `NewsParams.to` and `DisclosureParams.from` / `DisclosureParams.to` (`YYYY-MM-DD`, WIB, inclusive) to filter by date range, up to 2 years back.

### Removed
- Financial statement, financial statement chart, keystat, keystat chart and flow of funds: `'Q4'` from the `type` union of `FinancialStatementParams`, `FinancialStatementChartParams`, `KeystatParams`, `KeystatChartParams` and `FlowOfFundsParams`. The API supports `FY`, `Q` and `Q1`–`Q3` only.

### Changed
- Regenerated from the latest OpenAPI spec. Documentation only:
  - Financial statement, keystat and their charts: `limit` defaults to 2 for `FY` and `Q1`–`Q3` (max 2, last 2 years); `type=Q` keeps default and max 8.
  - Running trade: `limit` allows up to 1000 rows per page (was 500); today's complete data is available from 18:00 WIB.
  - Shareholder KSEI, shareholder classification and free float: `range` is at most 24 months (was 36).
  - Price seasonality: `range` is effectively capped at 2 years.
  - News, disclosure, suspend, UMA, calendar and broker/stock summaries: data is limited to the last 2 years.
- Realtime endpoints are now marked with an OpenAPI badge instead of a `[REALTIME]` summary prefix; their cache tier is unchanged.

## [2.5.0] - 2026-12-04

### Added
- Realtime `trades` channel: `RealtimeTrade.board` (`RG` regular, `NG` negotiated, `TN` cash). Negotiated and cash trades are now streamed under the normal stock code.

### Changed
- Realtime `trades` channel: `RealtimeTrade.side` is now `'buy' | 'sell' | null` for `NG` and `TN` trades, which have no aggressor side.
- Regenerated from the latest OpenAPI spec. Documentation only, no API or signature changes:
  - Running trade, large orders, footprint, candle brokers, momentum chart, intraday inventory chart, sankey chart, price table and time table: `date` is limited to the last 3 months; older dates are rejected with 422.
  - Multi timeframe chart: stocks only (index codes are no longer documented); history limits are now `1` = 1 month, `5` = 2 months, `15` = 4 months, `30` = 6 months, `60` = 12 months, `D`/`W`/`M` = 24 months.
  - Time table: `range` is at most 60 minutes (was 365).

## [2.4.0] - 2026-11-28

### Added
- `analysis.getLargeOrders` (`GET /analysis/large-orders/{code}`, realtime): the day's largest aggressor orders (up to 300) with side, lot, value, VWAP, trade count, broker and foreign flag.
- `analysis.getFootprint` (`GET /analysis/footprint/{code}`, realtime): volume per minute per price, split by aggressor side.
- `analysis.getCandleBrokers` (`GET /analysis/candle-brokers/{code}`): aggressive and passive brokers, net per broker and foreign lots for a time window of up to 1 hour.
- Types: `LargeOrdersParams` / `LargeOrdersResponse`, `FootprintParams` / `FootprintResponse`, `CandleBrokersParams` / `CandleBrokersResponse`.

### Changed
- `analysis.getStockRunningTrade`: `limit` now allows at most 500 rows per page (was 1000).
- Batch order book: `time` accepts `HH:mm:ss` as well as `HH:mm`; the nearest snapshot on that date is returned.

## [2.3.0] - 2026-11-24

### Added
- Realtime: `subscribeStock(codes)` (stock quote: OHLC, volume, value, freq, IEP/IEV; max 50 codes) and `subscribeIndex(codes?)` (index quotes, all indices when `codes` is omitted; max 100 codes), with typed `stock` / `index` events (`StockMessage`, `IndexMessage`). `unsubscribe()` accepts the `stock` and `index` channels (`RealtimeChannel`); both are replayed after reconnect.

## [2.2.0] - 2026-11-15

### Added
- Webhook helpers (no client or API key needed, Web Crypto so they also run on edge runtimes): `verifyWebhook(rawBody, headers, secret, { tolerance, now })` checks the `X-Invezgo-Signature` HMAC-SHA256 in constant time and the `X-Invezgo-Timestamp` window (default 300 s); `parseWebhook(rawBody)`; `isWebhookEvent(event, name)` type guard; typed `data` for every documented event; `WebhookVerificationError` with `reason` `timestamp` | `signature` | `payload`.
- Real-time WebSocket client (Elite plan): `client.realtime()` / `new InvezgoRealtime({ apiKey, url })` with `subscribeTrades`, `subscribeOrderbook`, `unsubscribe`, `ping`, `close` and typed events. Subscriptions are queued until `connected` and replayed after automatic reconnects (1–30 s backoff). Handshake 401/403 and close code 4400 stop reconnecting. Uses the global `WebSocket` on Node >= 22, or a `WebSocket` option such as the `ws` package.

## [2.1.0] - 2026-11-11

Regenerated from the latest OpenAPI spec (Invezgo API 1.2, 109 endpoints).

### Added
- `analysis.getFlowOfFunds(code, { type, limit })`: Flow of Funds (revenue → profit flow per period, with nodes, links and bridge) for `/analysis/flow-of-funds/{code}`.
- `analysis.getFreeFloat(code, { range })`: free float composition over time for `/analysis/free-float/{code}`.
- `type` filter on `analysis.getDisclosure` (30 disclosure categories).
- `id` field on disclosure items; `foreign_*` breakdown fields on shareholder classification and classify-table responses.

### Changed
- Screener and alert `formula` now accepts up to 2048 characters.
- Order book `time` accepts `HH:mm:ss` as well as `HH:mm`.
- Usage logs `limit` maximum raised to 520000.

## [2.0.0] - 2026-10-27

Major rewrite generated from the official OpenAPI spec (Invezgo API 1.2, 107 endpoints).

### Added
- Fully typed surface generated from OpenAPI: every model, query params type (`<Name>Params`), request body (`*Request`) and response type, with literal-union enums, nullable fields and TSDoc on every method/field.
- Built-in in-memory LRU cache (enabled by default) keyed by canonical URL, bounded by `maxEntries` (1000) and `maxBytes` (32 MiB); TTL `60s` for regular GETs and `5s` for `[REALTIME]` endpoints; automatic purge of personal data after successful mutations; `client.clearCache()`.
- `additionalApiKeys`: automatic API key rotation on HTTP 429 (per-endpoint block for per-minute limits, whole-key block for monthly quota, honours `Retry-After`).
- Typed errors: `ValidationError`, `AuthenticationError`, `PaymentRequiredError`, `NotFoundError`, `RateLimitError`, `ServerError`, `ConnectionError`, `TimeoutError`.
- New endpoints: `usage.getLogs`, `analysis.getNews`, `analysis.getDisclosure`, `analysis.getUma`, `analysis.getSuspend`, `analysis.getNotation`, and more.
- `options.signal` (AbortSignal) on every method, custom `fetch` in config.
- `docs/API.md` reference and typechecked examples.

### Changed (breaking)
- Requires Node.js >= 18 (native `fetch`).
- Config `baseURL` renamed to `baseUrl`.
- Query parameters are passed as one typed object with the exact API names, e.g. `getTopChange({ date })`.
- Renamed methods (see [Migrating from 1.x](#migrating-from-1x)), e.g. `alerts.add` → `alerts.create`, `posts.getAll` → `posts.list`, `batch.getOrderBookBatch` → `batch.getOrderBook`.
- `InvezgoError.statusCode` → `status`; empty / `null` bodies resolve to `null` instead of `[]`.
- ESM build is now `dist/index.mjs`.

### Migrating from 1.x

| 1.x | 2.0 |
|---|---|
| `new Invezgo({ apiKey, baseURL })` | `new Invezgo({ apiKey, baseUrl })` |
| Query arguments, e.g. `getTopChange('2024-12-30')` | One params object with API field names, e.g. `getTopChange({ date: '2024-12-30' })` |
| `InvezgoError.statusCode` | `InvezgoError.status`, plus typed subclasses |
| Empty / 204 response returned `[]` | Empty or `null` body returns `null` |
| `analysis.getChart` | `analysis.getAdvanceChart` |
| `analysis.getStockRunningTrade` | `analysis.getStockRunningTrade` |
| `analysis.getShareholderDetailOne` | `analysis.getShareholderOneDetail` |
| `analysis.getBrokerSummaryStock` / `getBrokerSummaryBroker` | `analysis.getSummaryStock` / `getSummaryBroker` |
| `analysis.getBrokerSummaryChartStock` / `getBrokerSummaryChartBroker` | `analysis.getSummaryStockChart` / `getSummaryBrokerChart` |
| `analysis.getStalkerSector` | `analysis.getSectorStalker` |
| `analysis.getInsiderTrading` | `analysis.getInsider` |
| `analysis.getKeyStat` / `getKeyStatChart` | `analysis.getKeystat` / `getKeystatChart` |
| `analysis.getTopRetail` | `analysis.getTopRitel` |
| `analysis.getCorporateActionCalendar` | `analysis.getCalendar` |
| `batch.getOrderBookBatch` / `getIntradayDataBatch` / `getIntradayIndexBatch` | `batch.getOrderBook` / `getIntradayData` / `getIntradayIndex` |
| `alerts.add` | `alerts.create` |
| `posts.getAll` / `getByCategory` / `getStockPosts` / `getStockCategoryPosts` | `posts.list` / `listByCategory` / `listByStock` / `listByStockCategory` |
| `posts.getPostById` / `getLiked` | `posts.get` / `getLikes` |

### Removed
- `profile`, `membership`, `recommendation`, `ai` modules and `journals.extractFromFile` / `journals.updateNote` (not part of the official API spec).

## [1.2.0] - 2026-06-12

### Added
- Missing analysis endpoints: `getMultiTimeChart`, `getShareholderHigh`, `getShareholderClassification`, and `getShareholderClassifyTable`
- New API Usage statistics module (`usage`) with `getApiUsage()` method to monitor request volume and limits
- Added types for newly added endpoints in `src/types.ts`

## [1.1.0] - 2026-03-11

### Changed
- Migrated the SDK surface to match the latest API contract
- Removed undocumented legacy modules for `ai` and `health`
- Updated watchlist, journal, membership, and screener DTOs to the latest request schema
- Expanded `analysis` coverage for index, retail flow, intraday summary, sector stalker, shareholder 1%, and corporate action endpoints

### Added
- Added `alerts` endpoint module
- Added `recommendation` endpoint module
- Added missing watchlist group update/delete support
- Added screener preset update/delete support

## [1.0.0] - 2024-12-30

### Added
- Initial release of Invezgo SDK for JavaScript and TypeScript
- Full TypeScript support with complete type definitions
- CommonJS and ES Modules support
- Comprehensive API coverage:
  - Analysis endpoints (30+ methods)
  - Watchlist management
  - Trading journals
  - Portfolio tracking
  - AI-powered analysis
  - Stock screening
  - Search functionality
  - Profile and social features
  - Membership management
  - Posts and community features
  - Trade tracking
  - Health checks
- Error handling with typed exceptions
- Zero dependencies
- Browser and Node.js support
- Comprehensive documentation and examples

### Features
- Real-time stock data from Indonesia Stock Exchange (BEI)
- Financial statements (Balance Sheet, Income Statement, Cash Flow)
- Broker analysis and bandarmology
- Shareholder analysis and insider trading
- Chart data with technical indicators
- Order book and intraday data
- AI-powered insights

[1.2.0]: https://github.com/Invezgo/invezgo-js-sdk/releases/tag/v1.2.0
[1.1.0]: https://github.com/Invezgo/invezgo-js-sdk/releases/tag/v1.1.0
[1.0.0]: https://github.com/Invezgo/invezgo-js-sdk/releases/tag/v1.0.0


