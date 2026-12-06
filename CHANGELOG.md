# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Releases before 2.0.0 predate this file; see the
[GitHub releases](https://github.com/cmer81/open-meteo-mcp/releases) for their notes.

## [2.5.8] - 2026-12-06

### Security

- `cross-spawn` 7.0.6 → 7.1.2 (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh,
  GHSA-w3gc-668g-rf8f, critical: command and argument injection on Windows).
  Transitive dependency of the MCP SDK, which only uses it in its stdio
  client transport to spawn a server process; the server never imports that
  transport, so it was not exploitable here.

### Changed

- `express-rate-limit` 8.7.4 → 8.7.5.

## [2.5.7] - 2026-11-23

### Security

- `hono` 4.13.13 → 4.13.18 (GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v,
  GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, moderate; GHSA-3gg2-335m-rxc6,
  low). Transitive dependency of the MCP SDK; the server does not use hono
  directly (the HTTP transport runs on Express).
- `@hono/node-server` 2.1.5 → 2.1.8 (GHSA-jpvv-r467-5p4w, moderate).
  Transitive dependency of the MCP SDK.

### Changed

- `axios` 1.21.0 → 1.21.1, `dotenv` 18.0.9 → 18.0.10, `express-rate-limit`
  8.7.1 → 8.7.4.
- CI: daily `npm audit` of `main` and auto-merge of Dependabot patch/minor
  updates.

## [2.5.6] - 2026-11-01

### Security

- `follow-redirects` 1.16.1 → 1.16.2 (GHSA-mrwp-f3q8-3g9p, high).
  Transitive dependency of `axios`, used for every Open-Meteo API call.
- `@hono/node-server` 2.1.1 → 2.1.5 (GHSA-rmxm-3fg6-px4f, moderate).
  Transitive dependency of the MCP SDK.

### Changed

- `axios` 1.20.0 → 1.21.0.

## [2.5.5] - 2026-10-27

### Security

- `body-parser` 2.3.0 → 2.4.0 (GHSA-27r3-jxmh-p828: denial of service via
  trailing bytes after a compressed request body). Express uses it to parse
  request bodies on the HTTP transport; stdio is not affected. Pulls in `qs`
  6.17.0.
- `ip-address` 10.7.2 → 10.7.5 (GHSA-rxp7-6hxx-x8q5: quadratic-time parsing
  of an IPv6 zone identifier). Used by `express-rate-limit` on the HTTP
  transport.
- `fast-uri` 3.1.8 → 3.1.9 (GHSA-w74x-v6f9-j3xg, GHSA-xhq7-xmqj-769h,
  GHSA-wjr9-j795-jxcr, GHSA-333x-w4r6-6crp: URI scheme, host and path
  normalization flaws). Transitive dependency of the MCP SDK via `ajv`.

### Changed

- `@modelcontextprotocol/sdk` 1.32.1 → 1.32.2, `dotenv` 18.0.8 → 18.0.9.

## [2.5.4] - 2026-10-21

### Security

- `follow-redirects` 1.16.0 → 1.16.1 (GHSA-q3jh-wrc6-jgq8,
  GHSA-8r9p-f939-6h3c: credential headers could survive a cross-origin
  redirect). Axios uses it for every request to the Open-Meteo APIs; the
  server sends no credentials to them, so the practical exposure was low.
- `hono` 4.13.8 → 4.13.13 (GHSA-5r4p-p66f-jhc7: `serveStatic` middleware
  bypass). Transitive dependency; the server does not use `serveStatic`.
- Node.js shipped security releases the same day (22.23.4, 24.22.1, 26.12.1),
  including a Brotli decoder flaw and TLS hostname-check bypasses. They are
  fixed in the runtime, not in this package: upgrade Node.js, and pull a fresh
  `node:22-alpine` base when building the Docker image yourself.

## [2.5.3] - 2026-10-17

### Security

- `express` 5.2.1 → 5.3.0. It pulls in `qs` 6.16 (CVE-2026-2391,
  CVE-2026-82417, CVE-2026-82562: `arrayLimit` bypasses and a denial of
  service) and `proxy-addr` 2.0.8 (CVE-2026-90711), which the HTTP transport
  uses to resolve the client IP behind a trusted proxy. stdio-only setups were
  not exposed.

### Changed

- `@modelcontextprotocol/sdk` 1.31.0 → 1.32.1, `zod` 4.6.5 → 4.6.7, `dotenv`
  18.0.5 → 18.0.8, `express-rate-limit` 8.7.0 → 8.7.1, plus development
  tooling.

## [2.5.2] - 2026-10-03

### Changed

- `dotenv` 17.4.2 → 18.0.5. Its startup message now goes to stderr instead of
  stdout, so it can no longer end up in the stdio transport's protocol stream.
- `@modelcontextprotocol/sdk` 1.30.0 → 1.31.0, plus development tooling.
- **The Docker image is published only after the npm release succeeds.** The
  image and the npm package used to be built by two independent workflows on
  the same tag, so an image could ship from a tag whose tests, audit or npm
  publish had failed. The release also stops when the tag does not match the
  `package.json` version.

### Documentation

- README rewritten.

## [2.5.1] - 2026-10-03

### Fixed

- **`ensemble_forecast` requires `models`.** The ensemble API has no default
  model: a request without one fell back to `best_match` and was rejected
  ("Model 'best_match' is not supported by the Ensemble API"), yet the schema
  marked `models` optional, so clients had no way to know they must send it.
  It is now listed under `required` in the published schema, and a call
  without it fails validation up front. An empty array is rejected too, since
  it was sent as `models=` and answered with a misleading "No data is
  available for this location". Reported and fixed by @vishalhabib99 in #81;
  follow-up in #82.

## [2.5.0] - 2026-09-26

### Added

- **Open-Meteo responses are cached in memory.** Identical requests are served
  from an LRU cache until a per-endpoint TTL expires: 15 minutes for forecasts
  and ensembles, 30 minutes for air quality and marine, 1 hour for flood,
  6 hours for seasonal, 24 hours for archive and climate, 7 days for geocoding
  and 30 days for elevation. Archive ranges ending within the last 5 days are
  kept for only 1 hour, since the archive is still backfilling them. Failures
  are never cached. The cache is bounded by bytes, set with
  `OPEN_METEO_CACHE_MAX_BYTES` (default 20000000, about 50 MB of heap; `0`
  disables it). Contributed by @BouazizOmar in #66.

## [2.4.2] - 2026-09-25

### Changed

- **Cancelled tool calls stop their Open-Meteo request.** The MCP request's
  abort signal (client cancellation, or the connection closing) is passed to
  axios, instead of letting the upstream request run for up to its 30 s
  timeout with nobody waiting.
- **Logs no longer record exact user locations.** `tool_call` log entries keep
  latitude/longitude to one decimal (~11 km).
- **The API key is compared in constant time** (`timingSafeEqual` over SHA-256
  digests), so response timing no longer leaks how much of a guessed key is
  right, or its length.

### Removed

- `generateSessionId` from `security.ts`, unused since the HTTP transport
  became stateless in 2.4.0.

## [2.4.1] - 2026-09-25

### Changed

- **claude.ai traffic gets its own rate-limit pool.** Every claude.ai user
  reaches the server from Anthropic's outbound range `160.79.104.0/21`, so the
  per-IP limit (60 rpm) was one budget shared by all of them, with each MCP
  connection spending 2–3 requests. That range now has a separate pool,
  `RATE_LIMIT_ANTHROPIC_RPM` (default 600). `X-Forwarded-For` is still only
  believed from `TRUSTED_PROXIES`, so a direct client cannot claim the pool.
- **IPv6 clients are rate-limited per /56** instead of per address, so rotating
  addresses within one allocation no longer resets the limit.

## [2.4.0] - 2026-09-25

### Changed

- **The HTTP transport is stateless.** Each `POST /mcp` gets its own server
  instance, no `mcp-session-id` is issued, and `GET` / `DELETE /mcp` answer
  `405`, as the spec asks of stateless servers. Before, the server kept at most
  100 sessions with a 1-hour idle timeout and no per-client limit: 100
  `initialize` requests from a single client locked everyone else out with
  `503` for an hour. A per-IP cap would not have fixed it for claude.ai, whose
  users all arrive from Anthropic's shared egress IPs. No tool keeps state
  between calls, so clients lose nothing; standard MCP clients handle a server
  that issues no session ID. stdio is unchanged.

## [2.3.2] - 2026-09-25

### Changed

- **Tool responses are compact JSON** instead of 2-space indented. On real
  responses that is 33–56% fewer characters (a 7-day, 4-variable forecast:
  12,448 → 6,228), and about 2.4× more data now fits under the
  25,000-character truncation limit (an ICON ensemble keeps 4,200 of 6,720
  values instead of 1,720). The JSON content is unchanged.

## [2.3.1] - 2026-09-24

### Changed

- **Parameters whose meaning isn't obvious from their name are now described**
  in the published schemas: `timezone` on every tool (IANA name or `"auto"`
  for local time; the API defaults to GMT), `elevation` (values are adjusted
  to it), `current` / `current_weather`, `minutely_15`, `models` where
  omitting it picks a default, air-quality `domains`, flood `ensemble`,
  ensemble `temporal_resolution`, seasonal `weekly` / `monthly`, climate
  `disable_bias_correction`, and geocoding's `name`, `count`, `language` and
  `countryCode`. `tools/list` grows by ~4,400 characters.
- **Day counts and geocoding's `count` only accept integers.** `past_days`,
  `forecast_days` and `count` previously let fractional values through to the
  API.

## [2.3.0] - 2026-09-24

### Added

- **Server instructions.** The server now sends `instructions` at initialize,
  which MCP clients place in the model's system prompt. They say which of the
  17 tools answers which question (`weather_forecast` by default, the
  model-specific tools only for a named model or a comparison, `past_days` vs
  `weather_archive`, ensemble / seasonal / climate ranges), and the shared
  conventions: GMT unless `timezone` is set (`"auto"` for local time), keep
  requests narrow to avoid truncation, and `null` means no value, not zero.

## [2.2.1] - 2026-09-24

### Changed

- **Published tool schemas are ~35% smaller** (`tools/list` from ~155,600 to
  ~101,800 characters), which cuts the context every conversation spends on
  this server before its first message. Accepted inputs are unchanged.
  - The 133 forecast pressure-level variables (7 variables × 19 levels, e.g.
    `temperature_850hPa`) and the 114 ensemble ones are published as a single
    regex `pattern` instead of one enum member each. They were listed twice
    per forecast tool (`hourly` and `current`), across 8 tools.
  - Descriptions repeated across tools (`cell_selection`, `tilt`, `azimuth`,
    `start_hour`/`end_hour`, `past_*`/`forecast_*`) are shorter, with the same
    information.
- **An unknown `hourly`/`current` variable now gets an actionable error**
  explaining the `<variable>_<level>hPa` naming, instead of `Invalid input`.

## [2.2.0] - 2026-09-24

Model enums refreshed against the live API, and upstream responses are now
size-capped. Tool names are unchanged; the input changes are additive except
for geocoding's `format`, described below.

### Added

- **`ecmwf_forecast` accepts every model the `/v1/ecmwf` endpoint serves**:
  `ecmwf_ifs04`, `ecmwf_aifs025`, `ecmwf_aifs025_single`,
  `ecmwf_ifs_europe_ensemble_mean` and `ecmwf_aifs_europe_ensemble_mean`, in
  addition to `ecmwf_ifs`, `ecmwf_ifs025` and `best_match`. The tool
  description no longer claims AIFS returns 400. (#70)
- **New model IDs** for forecast, the provider-specific tools, ensemble and
  marine, among them the CHMI ALADIN models, the 15-minute HRRR / ICON-D2 /
  AROME variants, `jma_msm_upper_level`, the provider-prefixed ensemble names
  (`dwd_icon_*_eps`, `cmc_gem_geps`), `google_weathernext2_ensemble`, every
  `*_ensemble_mean` series, and the ECMWF WAM / NCEP GEFS-Wave marine models.
  (#71)

### Changed

- **Upstream responses are capped in size**: 10 MB for `weather_archive` and
  `climate_projection`, 5 MB for every other tool. Before this, a single
  archive query could download tens of MB and grow the process by 150 MB+,
  even though only 25 KB reached the model after truncation. A request over
  the cap now fails with `Response too large to process` and a hint to narrow
  it. (#67)
- **`geocoding`'s `format` only accepts `json`.** `protobuf` was offered but
  could never be returned as tool text. (#72)

### Fixed

- `express-rate-limit` is now declared as a direct dependency. It was imported
  by `src/security.ts` but resolved only through the MCP SDK's own
  dependencies. (#68)

## [2.1.0] - 2026-09-15

Major dependency upgrades. Tool names, parameters, schemas and responses are
unchanged; one error-reporting detail differs, described below.

### Changed

- **Cross-field validation errors now surface as MCP `-32602` instead of an
  `isError` tool result.** Tools with cross-field rules (`weather_archive` and
  `climate_projection`, both requiring `start_date <= end_date`) previously
  enforced them inside the handler and returned the failure as tool content.
  The SDK now validates against the full schema itself and rejects the call
  before dispatch. The message text is unchanged
  (`start_date must be before or equal to end_date`), but a client that
  branches on `isError` will see the difference.
- Upgraded to zod 4, express 5, TypeScript 7, vitest 5 and `@types/node` 22.
- The `ZodEffects` workaround in tool registration is gone. Under zod 3,
  `.refine()` wrapped the object in a `ZodEffects` the SDK could not
  introspect — it published an empty `{}` input schema while still validating
  strictly — so the schema had to be unwrapped via `.innerType()` before
  publication. Zod 4 attaches refinements to the object itself, so schemas
  publish correctly with no special handling.
- `moduleResolution` moved from the removed `node10` setting to `nodenext`,
  matching what this package already is: ESM with explicit `.js` extensions in
  relative imports.

### Added

- `npm run smoke` (`scripts/smoke-test.mjs`) starts the built server over stdio
  with a real MCP client and calls all 17 tools against the live API. It is the
  only check that catches a tool publishing an empty input schema — a silent
  failure where the server keeps validating strictly and every unit test keeps
  passing while clients lose the schema. Not part of `npm test`: it needs
  network access.
- The release workflow now runs `npm audit --audit-level high --omit=dev`
  before publishing. The audit previously ran only in CI on push and pull
  requests, so a tag could publish with known advisories.

## [2.0.2] - 2026-09-15

Maintenance release. No API or behaviour changes.

### Fixed

- **Geocoding validation errors are now in English.** Invalid input to
  `geocoding` was rejected with French text (`Le nom doit contenir au moins 2
  caractères`, `Le code pays doit être au format ISO-3166-1 alpha2`). These are
  not internal strings: Zod validation errors travel through the MCP error
  response to the client and the calling model, so a model correcting its own
  bad call got French while every other message in the server was English.

### Security

- **Updated dependencies to clear six transitive advisories**, two of them
  high-severity. `ip-address` 10.2.0 → 10.7.2 (SSRF and trust-boundary bypass,
  reached via `express-rate-limit`, which sits on the HTTP transport's request
  path next to the `TRUSTED_PROXIES` / `X-Forwarded-For` handling), `hono`
  4.12.32 → 4.13.8 (cache-key and proxy interpretation differential), and `qs`
  6.15.3 → 6.16.0 (array-limit bypass, denial of service via `isBuffer`).
  `npm audit` reports no vulnerabilities.

### Changed

- `@modelcontextprotocol/sdk` 1.26.0 → 1.30.0, `axios` 1.18.1 → 1.20.0,
  `dotenv` 17.3.1 → 17.4.2, `express` 4.22.2 → 4.22.3, plus development
  tooling. Declared version ranges were tightened to the versions actually
  tested, so `package.json` and the lockfile no longer disagree about the
  supported floor.

## [2.0.1] - 2026-07-26

Non-breaking schema documentation improvement.

### Changed

- **Ambiguous tool parameters now carry a description in the published JSON
  schema.** `cell_selection`, `tilt`, `azimuth`, `past_days`/`past_hours`,
  `forecast_days`/`forecast_hours`, and the date/hour string parameters
  previously exposed only their bare type/enum/min-max constraints, with
  nothing explaining what they mean (e.g. `tilt`/`azimuth` are for solar-panel
  irradiance calculations; `cell_selection` controls land/sea grid-cell
  preference near coastlines). They're now documented via shared, reusable Zod
  schemas applied across every endpoint that has them.
- Invalid `start_date`/`end_date`/`start_hour`/`end_hour` values now return a
  clear message (e.g. `Must be a date in YYYY-MM-DD format (e.g.
  "2024-03-15")`) instead of Zod's generic validation error.

## [2.0.0] - 2026-07-25

Security and correctness release. Everything breaking here is confined to the
**Streamable HTTP transport**. If you use the default stdio transport (npx,
Claude Desktop) or the Docker image, no action is required.

### Breaking Changes

- **The HTTP transport now binds to `127.0.0.1` instead of all interfaces.** A
  server started with `TRANSPORT=http` is reachable only from the local machine
  unless you set `HOST=0.0.0.0`. The failure mode is silent: the process starts
  normally and its internal health check still passes, but no external client can
  reach it. The Docker image sets `HOST=0.0.0.0` itself, so published ports keep
  working unchanged.

  ```bash
  # before
  TRANSPORT=http PORT=3000 npx open-meteo-mcp-server
  # after, for anything other than local-only use
  HOST=0.0.0.0 TRANSPORT=http PORT=3000 npx open-meteo-mcp-server
  ```

- **Requests carrying an `Origin` header are rejected with `403` unless the origin
  is allow-listed.** This is DNS rebinding protection. Clients that send no
  `Origin` — CLI tools, SDK transports, container probes — are unaffected. Browser
  based clients must now be declared:

  ```bash
  ALLOWED_ORIGINS=https://app.example,http://localhost:5173
  ```

- **`API_KEY` is now enforced on `GET` and `DELETE /mcp`, not just `POST`.** Any
  client that reached those two verbs without a key was relying on the flaw fixed
  below and will now receive `401`.

### Fixed

- **`weather_archive` and `climate_projection` published an empty input schema.**
  Both use a `.refine()` for their `start_date <= end_date` rule, which produces a
  `ZodEffects` the SDK cannot introspect: it advertised `{}` as the input schema
  while still validating strictly, so clients had no way to learn the parameters
  and any guess was rejected. Both tools now publish their full schema (16 and 13
  properties, with `latitude`, `longitude`, `start_date` and `end_date` required),
  and cross-field rules remain enforced.

- **Response truncation overshot its own limit by roughly 2.5x.** Sizes were
  measured on compact JSON while the response was emitted pretty-printed. A
  16-day, 20-variable forecast was "truncated" to 24,904 characters and emitted at
  61,279, which clients rejected outright. Truncation now measures the text as it
  is actually emitted, including the truncation notice, and the same request
  returns 24,959 characters.

- **Authentication and rate limiting never ran on `GET` and `DELETE /mcp`.** The
  middlewares were registered after those routes, and Express runs middleware in
  declaration order. With `API_KEY` set, `POST` answered `401` while `GET` and
  `DELETE` answered `404` having skipped authentication entirely; 70
  unauthenticated `DELETE`s drew no `429`. A caller holding a session id could
  terminate another client's session without a key. Session ids are UUIDv4 and
  cannot be guessed, so exploitation required a leaked id — but the key protected
  only one verb of three.

- **Clients sending `Accept: */*` received `406 Not Acceptable`.** The header
  normalizer mutated `req.headers`, but the SDK rebuilds the request from Node's
  raw header array through Hono, so its work was invisible to the transport. It
  now rewrites `rawHeaders` as well.

### Added

- `HOST` — interface the HTTP transport binds to (default `127.0.0.1`).
- `ALLOWED_ORIGINS` — comma-separated browser origins permitted to reach the
  server. Empty by default.
- 14 regression tests covering the published schema of every tool, the emitted
  response size, and the auth, origin and `Accept` behaviour of the HTTP pipeline.

### Documentation

- Documented `HOST`, `ALLOWED_ORIGINS` and the 25,000-character response cap,
  none of which were described anywhere despite appearing in every truncated
  payload.
- Corrected the README's production example, which the new binding default left
  unreachable, and its claim of 7-day forecasts (the schema allows 16).
- `CLAUDE.md` now records the three traps behind the fixes above, since none are
  apparent from reading the code: middleware mounted after a route silently skips
  it, truncation must measure the text as emitted, and `.refine()` yields a
  `ZodEffects` the SDK cannot introspect.

[2.5.8]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.7...v2.5.8
[2.5.7]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.6...v2.5.7
[2.5.6]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.5...v2.5.6
[2.5.5]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.4...v2.5.5
[2.5.4]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.3...v2.5.4
[2.5.3]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/cmer81/open-meteo-mcp/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/cmer81/open-meteo-mcp/compare/v2.4.2...v2.5.0
[2.4.2]: https://github.com/cmer81/open-meteo-mcp/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/cmer81/open-meteo-mcp/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/cmer81/open-meteo-mcp/compare/v2.3.2...v2.4.0
[2.3.2]: https://github.com/cmer81/open-meteo-mcp/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/cmer81/open-meteo-mcp/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/cmer81/open-meteo-mcp/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/cmer81/open-meteo-mcp/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/cmer81/open-meteo-mcp/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/cmer81/open-meteo-mcp/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/cmer81/open-meteo-mcp/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/cmer81/open-meteo-mcp/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/cmer81/open-meteo-mcp/compare/v1.7.0...v2.0.0
