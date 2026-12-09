# OFP Lens — Tickets

Derived from [PLAN.md](PLAN.md). Work them in order, one ticket per branch/PR.
Each ticket ends with tests green and its "Done when" shown working.

> **Status (11 Nov 2026):** OFP-01 to OFP-33 are done: the MVP, Phase 4 (live weather),
> **Phase 5 — AI briefing** (OFP-24 to OFP-28) and **Phase 6 — hazards along the route**
> (OFP-29 to OFP-33, route map included) are complete. Deployment (3b) follows.

**MVP = Phases 0–3**: load my latest SimBrief OFP, see a clean briefing, and keep a
history in Postgres, running locally. Deploy (3b), live weather (4) and everything AI
come after the MVP is usable.

---

## Phase 0 — Project setup

### OFP-01 · Monorepo scaffold
- pnpm workspaces with `apps/web`, `apps/api`, `packages/ofp`, `packages/db` (empty but building).
- Shared `tsconfig.base.json` (strict), ESLint, Prettier, Vitest at the root.
- Root scripts: `lint`, `typecheck`, `test`, `format`.
- **Done when:** `pnpm lint && pnpm typecheck && pnpm test` pass on a clean clone.

### OFP-02 · Postgres + API skeleton with health check
- `docker-compose.yml` with Postgres 16 (named volume, healthcheck).
- `apps/api`: Fastify + `fastify-type-provider-zod`; env config validated with Zod (`DATABASE_URL`, `PORT`).
- `packages/db`: Drizzle client + `drizzle.config.ts` (no tables yet).
- Error plugin that returns `{ error: { code, message } }` for every failure.
- `GET /api/health` runs `select 1` and reports `{ status: "ok", db: "up" }`, or 503 when the DB is down.
- **Done when:** `docker compose up -d` + starting the API returns ok; stopping Postgres returns 503. Route test with Fastify `inject`.

### OFP-03 · Web skeleton + `pnpm dev`
- `apps/web`: Vite, React, Tailwind, TanStack Router and Query.
- Vite proxy `/api` → API, so the browser never needs CORS.
- Placeholder home page showing API health.
- Root `pnpm dev` starts web and API together.
- **Done when:** `pnpm dev` opens the web app and it shows "API ok, DB up".

### OFP-04 · CI, CLAUDE.md, Claude settings
- GitHub Actions: install, lint, typecheck, test on every PR.
- `CLAUDE.md`: commands, repo layout, conventions (numbers from code, Zod at every boundary, UTC times).
- `.claude/settings.json` allowing test, lint, typecheck and migrate commands.
- **Done when:** a PR shows a green CI run.

---

## Phase 1 — Briefing UI from a fixture OFP

### OFP-05 · Capture fixtures and confirm the field mapping
- Generate and save at least 3 real OFPs (JSON v2) in `fixtures/ofp/`: one in kgs, one in lbs, one **without an alternate**.
- Redact personal fields (pilot id, name) if the repo will ever be public.
- Go through the "OFP field mapping" table in PLAN.md and mark each path confirmed or corrected. Note the real types: in JSON v2, numbers are strings, times are ISO strings and durations are `HH:MM:SS`.
- **Done when:** fixtures are committed and the mapping table in PLAN.md is confirmed.

### OFP-06 · `packages/ofp`: Zod schema + `parseOfp()`
- Zod schema for only the fields we use, coercing numeric strings and epoch times.
- `parseOfp(raw) → FlightPlanSummary` (header, times, fuel, weights, waypoints, OFP weather). The raw OFP is not part of the summary; the import keeps it separately for `raw_ofp`.
- Clear error type when the input is not a valid OFP.
- **Done when:** unit tests pass for every fixture, including the one without an alternate, plus one malformed input.

### OFP-07 · Formatting helpers
- `formatWeight(value, fromUnit, toUnit)`, `formatDuration(seconds)`, `formatZulu(iso)` / `formatLocal(iso, utcOffsetMin)` (the airport's offset from the OFP, not a timezone name), plus `localDayOffset`, `formatZuluDate` and `formatUtcOffset`.
- Live in `packages/ofp` so web and API share them.
- **Done when:** unit tests cover kg↔lbs rounding, durations over 10 h, and UTC/local around midnight.

### OFP-08 · Briefing page, part 1: header, times, fuel, payload
- Page built from a fixture imported through `packages/ofp`.
- Header (callsign, origin → destination, aircraft, reg, AIRAC).
- Times card: out, off, on, in, block and air time; Zulu first, local second.
- Fuel card and payload card with a kg/lbs toggle (local state for now).
- "Simulation use only" label in the layout.
- **Done when:** the page renders each fixture correctly and the toggle converts every weight.

### OFP-09 · Briefing page, part 2: OFP weather + route table
- Weather card: raw METAR/TAF for origin, destination, alternate (hidden when there is no alternate).
- Route table: waypoint, altitude, ETA, fuel on board.
- **Done when:** the no-alternate fixture renders without errors, and a component test covers it.

---

## Phase 2 — Load the latest OFP from SimBrief

> PLAN.md stores the SimBrief username in `pilots` in phase 2, but Drizzle tables only
> arrive in phase 3. OFP-10 pulls the DB setup forward so phase 2 has somewhere to save it.

### OFP-10 · Drizzle migrations + `pilots` table + settings API
- Migration workflow (`pnpm db:generate`, `pnpm db:migrate`).
- `pilots` table as in PLAN.md (single row for now).
- `GET /api/pilot` and `PUT /api/pilot` (`simbriefUsername`, `weightUnit`) — upsert the single pilot.
- **Done when:** migrations run on a fresh DB and the username survives an API restart.

### OFP-11 · SimBrief client
- Fetch the latest OFP with `xml.fetcher.php?username=…&json=v2` (or `userid=`), as confirmed in OFP-05.
- 10 s timeout, one retry on network errors and 5xx (not after a timeout, which would double the wait). An unknown user returns HTTP 400 with `fetch.status` "Error: Unknown UserID".
- Map "user not found / no plan" to a typed `NotFound` error; other failures to `UpstreamError`.
- **Done when:** unit tests with a mocked HTTP layer cover success, unknown user, timeout and retry.

### OFP-12 · `GET /api/simbrief/latest`
- Uses the saved username (or `?username=`), runs `parseOfp`, returns the summary. No saving.
- Errors: 404 with a helpful message for unknown user, 502 for SimBrief failures, 422 if the OFP does not parse.
- **Done when:** route tests cover each status code.

### OFP-13 · Web: settings page + "Load latest plan"
- Settings page for the SimBrief username and kg/lbs preference (saved via `/api/pilot`).
- "Load latest plan" button (TanStack Query mutation) that renders the briefing page from the API result.
- Loading, empty ("set your username first") and error states.
- **Done when:** a plan freshly generated on SimBrief appears after one click, and a wrong username shows the helpful error.

---

## Phase 3 — Postgres history

### OFP-14 · Flight plan schema + integration test harness
- Drizzle schema and migration for `flight_plans`, `flight_plan_fuel`, `flight_plan_weights`, `waypoints`, `weather_reports` (OFP source only).
- Integration test setup against a real Postgres (Testcontainers, or a separate Compose test DB), migrated and reset per test file.
- Review against the fixtures: nullability, indexes, any field that needs `numeric`.
- **Done when:** migrations apply cleanly and a smoke integration test runs in CI.

### OFP-15 · Import service + `POST /api/flight-plans/import`
- Fetch latest → `parseOfp` → insert plan and all child rows in one transaction, `raw_ofp` stored.
- Idempotent on `simbrief_request_id`: if it already exists, skip child inserts and return the existing plan (`200` vs `201`).
- **Done when:** integration tests show that importing the same OFP twice leaves one row of each, and a failure partway leaves nothing behind.

### OFP-16 · Read and delete endpoints
- `GET /api/flight-plans?cursor=&limit=` newest first; cursor on `(generated_at, id)`.
- `GET /api/flight-plans/:id` returns the same `FlightPlanSummary` shape the UI already renders.
- `DELETE /api/flight-plans/:id` (children cascade).
- **Done when:** integration tests cover pagination across pages, 404 on unknown id, and a round-trip check that `parseOfp(fixture)` equals the summary read back from the DB.

### OFP-17 · Web: history and detail pages
- "Load latest plan" now imports and navigates to the stored plan.
- History page: date, route, aircraft, block time, infinite scroll or "load more".
- Detail page from the DB reusing the phase 1 components; delete with confirmation.
- **Done when:** history survives restarts and the detail page matches the phase 1 output.

### OFP-18 · E2E smoke test — MVP checkpoint
- Playwright: set username → import (SimBrief mocked at the API) → history → detail → delete.
- Runs in CI.
- **Done when:** green in CI. 🎉 MVP done.

---

## Phase 4 — Live weather

Goal (PLAN.md): origin, destination and alternate show the OFP's weather and the current
weather side by side, with a flight category badge and a "changed since dispatch" flag;
repeated refreshes hit the cache.

> Checked against the aviationweather.gov Data API on 10 Nov 2026 (see PLAN.md, "Weather
> source"): `GET /api/data/metar|taf?ids=A,B,C&format=json` takes several stations per call;
> 100 requests/minute; a custom User-Agent is expected; an unknown station is HTTP 204 with an
> empty body; responses are `cache-control: max-age=60`; most METARs update about hourly.
> The OFP's METAR is plain text, so dispatch and live weather are compared by decoding both
> with our own code, not by trusting one side's labels.

### OFP-19 · `packages/weather`: aviationweather.gov client
- Fetch METARs and TAFs for several stations in one request each (`ids=EDDB,EDDM,EDDF`).
- Identify ourselves with a User-Agent (no personal data); 10 s timeout, one retry on network
  errors and 5xx, like the SimBrief client; HTTP 204 means "no report", not an error.
- Zod schemas for the fields we use, tolerant of the API's quirks (`wdir` can be `"VRB"`,
  `visib` can be `"10+"`, `fltCat` can be missing); results keyed by ICAO, since the API does
  not keep the request order.
- Capture real responses into `fixtures/weather/` for tests.
- **Done when:** unit tests with a faked HTTP layer cover success, several stations, 204,
  timeout, retry and a malformed body.

### OFP-20 · Decode METARs and work out the flight category
- One decoder for **both** the OFP's METAR text and live METARs: observation time (`091320Z`
  → a full UTC time, using the plan or fetch date for month and year), wind, visibility
  (`9999`, `5000`, `3/4SM`, `P6SM`, `CAVOK`), ceiling (lowest BKN/OVC/VV), and the flight
  category (VFR / MVFR / IFR / LIFR, FAA thresholds).
- Pure functions in `packages/weather`, no network.
- **Done when:** tests cover each visibility and ceiling form, and the category we compute
  matches aviationweather.gov's `fltCat` for every METAR in the captured fixtures.

### OFP-21 · Store live weather + refresh and read endpoints
- `POST /api/flight-plans/:id/weather/refresh`: fetch live METAR and TAF for origin,
  destination and alternate, store them as `weather_reports` rows with `source = 'live'`,
  observation time, flight category and decoded fields; a report already stored (same station,
  kind and observation time) is not stored again.
- Cache per station for 5 minutes, so repeated refreshes (or several plans with the same
  airports) do not call aviationweather.gov again.
- `GET /api/flight-plans/:id/weather`: per airport, the OFP report and the latest live one,
  each with its decoded category and time, plus `changedSinceDispatch` (a newer observation
  with a different category, or a TAF issued after dispatch).
- If aviationweather.gov is down, the refresh returns 502 and the stored reports still show.
- **Done when:** integration tests on Postgres cover storing, not duplicating, the cache (one
  upstream call for two refreshes), a plan without an alternate, and the "changed" rules.

### OFP-22 · Web: OFP vs live weather on the plan page
- The weather card shows, per airport, **at dispatch** and **now** side by side, each with a
  flight category badge (VFR green, MVFR blue, IFR red, LIFR magenta, labelled in text too),
  the observation time, and a "changed since dispatch" flag.
- Live weather loads with the page (route loader), is refreshed automatically when it is more
  than 10 minutes old, and has a "Refresh" button; when live weather is unavailable, the OFP
  side still shows with a short note.
- **Done when:** page tests cover both sides, the flag, refresh, and the unavailable state;
  checked in the browser against real aviationweather.gov.

### OFP-23 · End-to-end: live weather
- A fake aviationweather.gov in the e2e stack (like the fake SimBrief), serving METARs that
  differ from the OFP's.
- Journey: load a plan, see OFP and live weather side by side with the right badges and the
  "changed since dispatch" flag, refresh.
- **Done when:** green locally and in CI. 🎉 Phase 4 done.

---

## Phase 5 — AI briefing

Goal (PLAN.md): a stored plan gets a short weather briefing written by Claude, validated
against a schema, stored with its cost and trace; failures are stored as `failed`; no fuel,
time or weight figures come from the model.

**Ground rules for every Phase 5 ticket**

- **Numbers come from code, judgement from the agent.** The model reads decoded data through
  tools and writes words; fuel, times and weights on screen still come from the database.
- **Every claim is traceable.** Each report the tools return has an id; the briefing must cite
  those ids, and a post-check rejects anything it cannot match.
- **No real Claude in tests or CI.** A fake Claude answers with scripted responses; real calls
  happen only when the pilot presses the button, or in a manual script.
- **Tools are plain functions** in `packages/agent` (inputs, a database connection, output), with
  no dependency on Fastify or the agent loop, so the Phase 8 MCP server can reuse them as-is.
- Model, effort and limits come from config (`BRIEFING_MODEL`, default `claude-haiku-5-5`);
  the system prompt is versioned (`prompt_version`) so Phase 7 can compare versions.

### OFP-24 · `packages/agent`: tools and the `Briefing` schema
- Tools as typed functions with Zod input/output schemas:
  - `get_flight_plan(flightPlanId)`: airports (role, ICAO, name), planned times, route, cruise
    level, and the waypoint list (seq, ident, ETA), trimmed so the model sees what it needs.
  - `get_planned_weather(flightPlanId)`: the OFP's METAR/TAF per airport, decoded (category,
    ceiling, visibility, observation time).
  - `get_weather(flightPlanId)`: the latest live METAR/TAF per airport, refreshed through the
    existing cached client, decoded the same way, with `changedSinceDispatch`.
- Every report a tool returns carries a stable `reportId` (e.g. `metar:EDDB:2026-11-10T08:50Z`).
- The `Briefing` output schema from PLAN.md, with `sourceReportId` instead of free text, and
  `enrouteHazards` allowed but empty until Phase 6.
- **Done when:** unit tests run every tool against the captured fixtures (no LLM), and the
  schema accepts a hand-written valid briefing and rejects the usual mistakes.

### OFP-25 · The briefing agent loop, with guardrails
- `runBriefing(flightPlanId)` with the Anthropic TypeScript SDK (`@anthropic-ai/sdk`, 1.x): tool
  use for the three tools, at most 8 tool calls, the final answer as structured output
  validated by `Briefing`.
- Guardrails after the model answers, any failure making the run `failed`:
  - every conditions block cites a `reportId` that a tool actually returned, for that airport;
  - flight categories in the briefing match the decoded ones (no "VFR" for an IFR report);
  - waypoint names exist in the plan; hazards cite an advisory (none until Phase 6);
  - no fuel, weight or duration figures in the text (kg, lb, block time, "1:08").
- Handles refusals, `max_tokens`, API errors and timeouts as `failed` with the reason.
- Records model, prompt version, input/output tokens, latency, cost (from a price table in
  config) and the tool calls with their results.
- **Done when:** tests with a scripted fake Claude cover a valid run, each guardrail rejecting a
  bad answer, the tool-call limit, a refusal and an API error.

### OFP-26 · Store briefings + API with streamed progress
- Migration: the `briefings` table from PLAN.md (status, model, prompt_version, output,
  tool_calls, tokens, latency, cost, error).
- `POST /api/flight-plans/:id/briefings` runs the agent and streams progress as Server-Sent
  Events (`started`, `tool` with the tool's name, `done` with the briefing, or `failed`).
- `GET /api/flight-plans/:id/briefings/latest`.
- Budget protection: one running briefing per plan, and a daily limit (`BRIEFING_DAILY_LIMIT`)
  answered with 429 and a clear message.
- **Done when:** integration tests on Postgres with the fake Claude cover a stored success, a
  stored failure, the event stream, the per-plan lock and the daily limit.

### OFP-27 · Web: the briefing card
- On the saved-plan page: a **Generate briefing** button (briefings are never generated
  automatically, so nothing costs money without a click), live progress ("Reading EDDB
  weather…"), then the card: headline, overall risk, per-airport conditions with category
  badge and the cited report, pilot notes.
- Always labelled "AI-generated · for flight simulation only", with model and time; failures
  shown with the reason and a retry; the latest stored briefing loads with the page.
- **Done when:** page tests (mock API with a scripted event stream) cover progress, success,
  failure, the daily limit message and reloading a stored briefing.

### OFP-28 · First real briefings + end-to-end
- `pnpm briefing:try <planId>`: runs one real briefing with your key from `.env`, prints the
  result, tokens, cost and any guardrail failure. Used to tune the system prompt.
- A fake Claude in the e2e stack (the API pointed at it like SimBrief and aviationweather.gov);
  the journey generates a briefing and sees the card.
- **Done when:** real briefings for the three captured plans pass every guardrail and cost under
  the agreed limit each, and e2e is green in CI. 🎉 Phase 5 done.

---

## Phase 6 — Hazards along the route

Goal (PLAN.md): SIGMETs and similar advisories that touch the planned route are found in code,
mapped to the affected waypoints, shown on the plan page, and named by the AI briefing.

**Ground rules for every Phase 6 ticket**

- **Geometry comes from code.** Whether a hazard touches the route, between which waypoints, and
  at which levels and times is computed deterministically. The agent only describes what the
  tools return, and the guardrails check every advisory id and waypoint it names.
- **Real advisories, simulated flight.** The feeds are real, current aviationweather.gov data
  (X-Plane 12 uses real weather by default); everything stays labelled "for flight simulation only".
- **No network in tests.** Captured feeds in `fixtures/hazards/`, plus hand-made polygons over
  known waypoints of the captured OFPs.
- **Small and cached.** One request per feed covers the whole world; cached 5 minutes like METARs.

### OFP-29 · Hazard feeds: SIGMETs and G-AIRMETs
- `packages/weather`: a client for aviationweather.gov's `isigmet` (international SIGMETs,
  worldwide), `airsigmet` (US SIGMETs, convective included) and `gairmet` (US G-AIRMETs), with
  Zod schemas for each feed.
- One normalised `Advisory`: stable id, source, hazard (`thunderstorm`, `turbulence`, `icing`,
  `volcanic_ash`, `tropical_cyclone`, `mountain_wave`, `low_visibility`, `other`), severity,
  valid from/to, base/top in feet (null when not given), polygon (`[lon, lat][]`, or null when
  the feed gives no shape), FIR, raw text.
- `pnpm fixture:hazards` captures the three feeds to `fixtures/hazards/`.
- **Done when:** tests parse the captured feeds, map every hazard code seen in them (unknown
  codes become `other`), and keep advisories without a polygon (listed, never matched).
- *As built:* `polygons` is a list of rings (an advisory can cover several areas, "AREAS");
  empty means no shape. Areas across the antimeridian keep longitudes past ±180 so they stay
  continuous (OFP-30 must handle that). G-AIRMET freezing-level contours (`FZLVL`, lines) are
  left out; a G-AIRMET snapshot counts as valid 90 min either side of its time.

### OFP-30 · Match hazards to the route
- A pure function: the plan's legs (consecutive waypoints, with altitude and ETA from takeoff
  time + elapsed time) against each advisory, using Turf.js for the leg/polygon intersection.
  - **Where:** first and last affected waypoint per advisory (one advisory can cross the route
    more than once).
  - **Altitude:** a leg counts only if its planned altitude overlaps base–top.
  - **Time:** a leg counts only if its ETA falls in the valid window (with a small margin).
  - Routes across the antimeridian (e.g. transpacific) work.
- Migration: the `advisories` table from PLAN.md (per plan, with the matched waypoint range).
- API: `GET /api/flight-plans/:id/hazards` (stored) and `POST …/hazards/refresh` (fetch, match,
  store), next to the live weather endpoints.
- **Done when:** fixture tests map a known polygon to the right waypoints of the EDDB → EDDM
  and KSFO → KJFK plans, the altitude and time filters each exclude a case, an antimeridian
  route matches, and the routes are tested with `app.inject()`.
- *As built:* one `advisories` row per advisory with its `segments` (fix to fix) as JSON, since
  one advisory can cross the route more than once. Legs follow the great circle; a leg counts
  when any of its planned altitudes is inside base–top (a missing base is the surface; low
  visibility without levels counts below 10,000 ft). The time margin is 30 min. ETAs count from
  the planned takeoff, or from the check time when that has passed (plans flown later than
  planned). The route starts at the first navlog fix: SimBrief's navlog has no origin position.
  Feeds are cached 5 minutes (1 minute when one was down), shared by all plans.

### OFP-31 · Web: hazards on the plan page
- A **Hazards along the route** card: per hazard its type, severity, levels (FL), valid until
  (Zulu), the affected legs ("LUROS → ERNAS"), and the raw SIGMET folded away; "None on your
  route" with how many advisories were checked and when.
- The affected navlog rows are marked.
- Refreshes together with live weather (on open when stale, and on Refresh).
- **Done when:** page tests (mock API) cover hazards found, none found, a feed that is down,
  and the navlog marks.
- *As built:* the card sits after the weather card; navlog rows inside a hazard get an amber
  mark with the hazard codes ("⚠ TS"). Checked on open when the last check is over 10 minutes
  old, and with the weather card's Refresh. The API now also returns `advisoriesChecked`
  (migration 0006). The e2e fake serves the captured feeds plus a SIGMET over the e2e route.

### OFP-32 · Hazards in the AI briefing
- A `get_route_hazards` tool: each matched advisory with `advisoryId`, type, severity, levels,
  valid until and the from/to waypoints.
- Prompt `briefing-v3`: name each hazard in `enrouteHazards` and in the pilot notes when it
  matters for the flight.
- New guardrail: every hazard the tool returned must appear in `enrouteHazards` (the existing
  checks already reject unknown advisory ids and waypoints).
- The e2e fake Claude and `pnpm briefing:try` cover a plan with a hazard.
- **Done when:** guardrail tests pass, real briefings for the captured plans (with captured
  hazards) pass every guardrail within the cost limit, and e2e is green. 🎉 Phase 6 done.
- *As built:* the tool returns at most 10 hazards (`moreNotShown` counts the rest); guardrails
  also check each entry's type, severity, validUntil and that its from/to is one of the
  advisory's segments, and that get_route_hazards was called. Captured plans get made-up
  SIGMETs on their routes (`packages/agent/src/testing/routeHazards.ts`), since the captured
  feeds expire. First run of `briefing-v3` on the three captured plans (11 Nov): all done,
  every hazard cited, $0.0078 in total.

### OFP-33 · Optional: route map
- A MapLibre map of the route with the hazard polygons drawn on it, on the plan page.
- **Done when:** it renders the captured plans with and without hazards, on phone width too.
- *As built:* MapLibre 6 with OpenFreeMap tiles (no key; positron or dark, following the system
  theme), in its own chunk loaded when the card scrolls into view; the main bundle is
  unchanged. Route along great circles from the first navlog fix, hazard areas in a colour per
  type, affected stretches highlighted, a popup per area and a legend; "Map unavailable" when
  the map or its style cannot load. Also on sample pages (without hazards). e2e serves a plain
  style from the fake (`VITE_MAP_STYLE_BASE`), so no tiles come from the internet.

---

## Phase 7 — Evals

Goal (PLAN.md): `pnpm eval` runs the briefing agent on frozen cases and prints a pass rate per
check and per prompt version, so prompt or model changes are measured, not guessed.

**Ground rules for every Phase 7 ticket**

- **Frozen inputs.** Each case is a captured OFP, a fixed clock and saved METARs, TAFs and
  advisories, so a case gives the agent the same tool results every run. No live feeds.
- **The real agent.** The eval calls `runBriefing()` with test dependencies, never its own copy
  of the Claude call.
- **Code checks only.** Grading is deterministic and free; no model judges a model. Checks are
  tested with hand-written passing and failing briefings, without calling Claude.
- **Paid runs are asked for.** A run prints its case count, repeats and estimated cost first,
  and stops at a budget. Tests never call Claude.
- **For flight simulation only**, like the rest of the app.

### OFP-35 · Frozen eval cases
- Agent tools take an injectable clock (`ToolDeps.now`), so ETAs, "today" and the hazard time
  filter follow the case, not the computer.
- Fixed weather and hazard clients that serve a case's reports and advisories (and can report
  a feed as down).
- Plans: the 3 captured OFPs plus 3–5 more varied ones captured with `pnpm fixture:capture`
  (other regions, long haul, winter).
- Scenarios, built from real captured reports re-dated to the case: quiet day; LIFR at the
  destination; freezing fog or freezing rain; worse since dispatch; TAF worsening around
  arrival; no live METAR; thunderstorm SIGMET on the route; severe turbulence; volcanic ash;
  hazard feeds down; no alternate.
- `packages/evals`: the cases in TypeScript (plan, clock, scenario, tags, and what a correct
  briefing says), and `CASES.md` listing every case with what the agent will see, for review.
- **Done when:** 18–24 cases load and their tool results are identical on every run (tested
  without Claude), and the case list is reviewed.

### OFP-36 · Graders
- Per briefing, each check passes or fails with a reason:
  - **guardrails:** the existing guardrails pass (citations, flight categories, hazard
    coverage, no fuel, weights or durations).
  - **risk:** `overallRisk` matches the rule in the prompt, worked out in code from the case.
  - **no invented weather:** each weather word in the text (freezing rain, thunderstorm, fog,
    snow, hail, ...) is backed by a code in that airport's METAR or TAF (FZRA, TS, FG, ...).
  - **numbers:** wind direction and speed and cloud heights in each summary match the cited
    METAR.
  - **hazards in notes:** every hazard on the route is named in a pilot note.
- Side measures per run: tokens, cost, latency, tool calls, turns.
- **Done when:** every check is tested with a passing and a failing hand-written briefing, a
  perfect briefing scores 100% and an empty or wrong one fails, with no Claude call.
- *As built:* six checks. Fuel and durations are already part of the guardrails, so they are
  not scored twice; **says what is missing** was added (when live weather or a hazard feed
  could not be read, the briefing must say so). An airport summary may only describe the METAR
  it cites, at its intensity ("light rain" needs `-RA`); notes may use any report of the
  airports they name, or a route hazard. Visibility and pressure are checked with wind and
  cloud. A code-written model answer for each case passes every check, and each kind of
  mistake fails only its own check. `pnpm eval:stored` grades the briefings in the dev
  database for free: 2 of the 4 recent `briefing-v3` ones failed (mist that only the TAF had,
  "light rain" for `RA`). Guardrail rejections now keep the rejected briefing for grading.

### OFP-37 · `pnpm eval`
- Runs every case (or `--case`, `--tag`) `--reps` times (default 3) on `--model` (default
  Haiku 5.5), a few at a time, with a time limit per run and retries with backoff on 429/529.
- Shows the plan and an estimated cost and asks before running; refuses past `--budget`.
- Writes `evals/runs/<prompt version>/<model>/`: one row per run (checks, tokens, cost,
  latency), a trace per run (system prompt, tool calls and results, answer), failed attempts
  separately, and resumes after a crash without repeating finished runs.
- Prints the pass rate per check and overall, with a margin of error, and builds a
  `report.html` linking every trace; compares prompt versions and models side by side.
- **Done when:** a fake-Claude run writes complete rows and traces (tested), and a real
  baseline run on Haiku 5.5 is recorded.

- *As built:* results in `packages/evals/runs/<prompt version>__<model>/` (`results.jsonl` with
  each answer, `errors.jsonl`, `meta.json` committed; traces and `report.html` rebuilt locally).
  A seventh check, **valid answer**: a run with no usable briefing fails it, and the other checks
  do not apply. `pnpm eval:regrade` grades stored answers again after a grader change and
  `pnpm eval:report` rebuilds the report, both free. API errors, timeouts and a different model
  answering are kept out of the scores and run again on resume.
- *Baseline, `briefing-v3` on Haiku 5.5 (21 cases × 3, $0.16, 12.7 s per run):* all checks
  76% (48/63); valid answer 98%, guardrails 98%, risk 95%, no invented weather 87%, numbers
  97%, hazards noted 100%, missing data said 100%. The mistakes: mist (`BR`) called fog (6
  runs), freezing rain and drizzle no report has, a TAF value in a METAR summary, a wrong wind
  direction, "block time" in a note, a headline over 140 characters (no briefing), and risk
  "moderate" with thunderstorms in the arrival TAF where the prompt's rule says low (3 runs; the
  rule, not the model, is probably what needs changing).

### OFP-38 · Baseline and first improvements
- Baseline on Haiku 5.5 (`briefing-v3`), and once on Sonnet 5.5 for comparison.
- Fix the prompt for what the checks find (e.g. invented weather), as `briefing-v4`, and keep
  it only if it scores better without making another check worse.
- **Done when:** the results for v3 and v4 (and Sonnet) are recorded here, and the app uses the
  better prompt.
- *As built:* `briefing-v4` adds a "weather words" section (BR is mist, never fog; freezing rain
  only for FZRA; RASN is rain and snow; "-" light, none moderate, "+" heavy), keeps forecasts out
  of airport summaries, asks for the METAR wind copied exactly, a headline of at most 110
  characters, and no fuel or time words at all. The risk rule now says thunderstorms in the
  destination TAF rule out "low" (the v3 model was right to say moderate); the grader follows it
  and grades every version by it.
- *Results (Haiku 5.5, 21 cases × 3):* `briefing-v3` 81% of runs pass every check (51/63, after
  the risk rule fix), `briefing-v4` **92% (58/63)**, $0.17. Better on 8 cases, worse on 1 (by
  one run); no check got worse (no invented weather 54/62 → 58/63, numbers 60/62 → 63/63,
  guardrails 61/62 → 63/63, valid answer 62/63 → 63/63). Left: mist still called fog in 3
  headlines or notes, and "rain showers" for RA twice. The app uses v4.
- *Sonnet 5.5 (`briefing-v4`, 21 cases × 1, $0.78):* 86% (18/21; interval 65–95%), 7.9 s per run
  against Haiku's 13.4 s, at $0.037 a run (14× Haiku). Not more accurate: a 10 SM visibility
  given as 10 km, mist called fog, a "high" risk where the rule says moderate, and six pilot
  notes (no briefing). Haiku 5.5 stays the default. Reading these failures also fixed two
  grader mistakes: notes naming US airports by their three-letter code ("JFK"), and advice
  ("check for icing") read as a weather claim.

---

## Extras

### OFP-34 · Countdown to pushback in the Times card
- At the top of the Times card, the time left to Out (pushback), then to Off (takeoff), then to
  On (landing), ticking every second by the computer's clock (not X-Plane's), with the target
  in Zulu and local time.
- **Done when:** it counts down and changes stage at each milestone, turns amber under ten
  minutes before pushback and takeoff, and is hidden for a plan more than a day ahead or
  already flown; tested with a fake clock.
- *As built:* milestones are rounded to the minute as the card shows them, so 0:00 matches the
  time on screen. The app cannot tell whether the pilot actually pushed back, so the takeoff
  stage also says how long ago pushback was planned.

### OFP-39 · Conditions now first in the Takeoff & landing card
- The card showed the live METAR wind under the planned values but not the temperature and
  QNH, so after a weather refresh the pressure still read as at dispatch.
- **Done when:** a saved plan shows "Now" temperature and QNH from the latest METAR under the
  planned values at both airports, updating with the weather refresh; sample pages show
  planning data only.
- *As built:* `decodeMetar` reads the temperature group (M for minus) and QNH (Q in hPa, A in
  inHg) from the observation only, never the remarks, so the same code reads the OFP's and
  live METARs. Every condition row (wind, headwind/tailwind, crosswind, temperature, QNH) shows
  the value now as the main one, with SimBrief's value at dispatch under it as "Before", since
  the value now is what the pilot sets and flies with. The headwind/tailwind row is named after
  the wind now, and a value 5 kt or more worse than planned is amber.

### OFP-42 · Pilot logins and multiple pilots
- Deployment step 3 ([DEPLOYMENT.md](DEPLOYMENT.md)): before anyone else uses the app, pilots
  sign in, and each one's plans, settings and briefings are theirs alone.
- **Done when:** two pilots each see only their own plans, and the limits are tested.
- *As built:* Sign in with Google (OpenID Connect) and GitHub (OAuth 2.0) through `arctic`,
  with state and PKCE; server-side sessions in Postgres (hash of the token only) in an
  HttpOnly, SameSite=Lax cookie; development sign-in by name, refused unless `PUBLIC_URL` is
  localhost, for local work and end-to-end tests. One hook requires a session on every `/api`
  route but health and sign-in; one checks ownership on every `/api/flight-plans/:id` route and
  answers 404 for another pilot's plan. The same SimBrief plan imported by two pilots is two
  copies. The first account to sign in takes over the pilot (and history) from before sign-in.
  AI briefings: 10 per pilot and 50 overall per 24 hours, counted atomically in a usage ledger
  that deleting plans does not reset; per-minute rate limits on SimBrief, weather, hazards,
  briefings and sign-in. Setup in [AUTH.md](AUTH.md); learnings in LEARNING.md, step 3.

### OFP-43 · Terraform bootstrap: budget, state bucket, image registry
- Deployment step 4a ([DEPLOYMENT.md](DEPLOYMENT.md)): what has to exist before any cluster,
  and stays when the cluster is destroyed.
- **Done when:** `infra/bootstrap` creates the budget alarm, the state bucket and the ECR
  repositories, its own state lives in that bucket, and CI checks the Terraform.
- *As built:* AWS Budgets with alerts at 50% and 100% actual and 100% forecast of $20; state
  bucket `ofplens-tfstate-<account id>` (versioned, AES-256, Block Public Access, owner
  enforced, TLS-only policy, 90-day old versions, `prevent_destroy`), S3-native locking (no
  DynamoDB); ECR `ofplens-api` and `ofplens-web` (immutable tags, scan on push, keep 15,
  untagged gone after a day). Credentials only from `AWS_PROFILE`; the email only in a
  git-ignored tfvars. CI: `terraform fmt -check` and `validate`, no AWS access.
  Run book: [infra/README.md](../infra/README.md).

### OFP-44 · The cluster on AWS: VPC, EKS, RDS, load balancer, External Secrets
- Deployment step 4b ([DEPLOYMENT.md](DEPLOYMENT.md)).
- **Done when:** `pnpm aws:up` creates the cluster and serves the app on the load balancer's
  address, and `pnpm aws:down` removes everything except the bootstrap, with no load balancer
  left behind.
- *As built:* `infra/aws` with the community VPC (2 AZs, public + database subnets, no NAT), EKS
  (1.37, two t4g.medium ARM nodes, managed add-ons) and Pod Identity modules; RDS Postgres 16
  `db.t4g.micro`, nodes-only security group, disposable; the AWS Load Balancer Controller and
  External Secrets as Helm releases with least-privilege Pod Identity roles. `ofplens/app` secret
  in bootstrap (kept), `ofplens/database` with the cluster. `deploy/aws` scripts and
  ExternalSecret; `values-aws.yaml` (ALB in IP mode, per-service health checks). Sign-in on AWS
  waits for a domain (step 5). Run book: [infra/aws/README.md](../infra/aws/README.md).

### OFP-45 · Nightly teardown with GitHub OIDC
- Deployment safety net, moved before the first cluster apply.
- **Done when:** a scheduled GitHub Actions job destroys `infra/aws` every night unless marked
  to stay, signed in to AWS through GitHub OIDC with no stored keys.
- *As built:* `infra/bootstrap/github.tf`: the GitHub OIDC provider and `ofplens-github-teardown`
  (trusts only `main` of this repository; PowerUserAccess + IAM read + deleting IAM tagged
  `Stack=aws`; denied reading `ofplens/app`). An EKS access entry for it in `infra/aws`.
  `nightly-teardown.yml` at 01:00 UTC and on demand, skipped when the variable
  `KEEP_CLUSTER=true`; runs `deploy/aws/down.sh`, which now fails if anything is left. Also
  switched off two EKS module defaults that cost money per session (a KMS key, control plane
  logs).

### OFP-46 · Domain and HTTPS: ofplens.app
- Deployment step 5 ([DEPLOYMENT.md](DEPLOYMENT.md)).
- **Done when:** `https://ofplens.app` opens the app on AWS, `http://` redirects to it, and
  Google and GitHub sign-in work there.
- *As built:* the domain bought by hand in Route 53. `infra/bootstrap/domain.tf`: reads the
  hosted zone, a DNS-validated ACM certificate for the apex and `www` (kept). `infra/aws`:
  ExternalDNS (Helm, Pod Identity limited to the one zone, `sync` with a TXT ownership
  registry). `values-aws.yaml`: host and `PUBLIC_URL` `https://ofplens.app`, HTTPS listener
  with certificate discovery, HTTP→HTTPS redirect, TLS 1.2/1.3 policy. `up.sh` waits for the
  record in Route 53's API before checking DNS (negative caching); `down.sh` waits for the
  record to be removed before destroying ExternalDNS.

### OFP-47 · Deploy on merge (CI/CD)
- Deployment step 6 ([DEPLOYMENT.md](DEPLOYMENT.md)).
- **Done when:** a merge to `main` builds and pushes the images, and reaches the running app on
  `ofplens.app` with no manual step; with no cluster, the images are still published.
- *As built:* `ofplens-github-deploy` in bootstrap (same main-only OIDC trust; ECR push on the
  two repositories and `eks:DescribeCluster` only) with an EKS access entry for `edit` in the
  `ofplens` namespace. `deploy.yml` on `workflow_run` of CI (push events on this repository
  only) and by hand: builds on the free ARM runner, tag = commit, skips existing tags, then
  `helm upgrade --rollback-on-failure --wait` and a health check when the app is installed.
  `aws:up` reuses CI's images on a clean checkout.

### OFP-48 · Favicon
- **Done when:** the browser tab shows an OFP Lens icon, locally and from the web image.
- *As built:* one SVG in `apps/web/public/favicon.svg` (a lens over a heading chevron, on a
  dark tile so it reads in light and dark tabs), linked from `index.html`. Vite copies `public/`
  into the build, so the nginx image serves it with no config change.

### OFP-49 · Logo in the header
- **Done when:** the header shows the logo beside "OFP Lens", signed in (as part of the home
  link) and on the sign-in page.
- *As built:* `routes/-components/Brand.tsx` shows `/favicon.svg` at 22 px with `alt=""`, so
  the home link is still named "OFP Lens" for screen readers and tests.

### OFP-50 · Hazards crossed outside the route's levels
- **Done when:** a SIGMET or G-AIRMET whose area the route crosses while it is valid, but only
  above or below its levels, is listed apart in the hazards card ("Outside your levels", with
  how the route passes it), and is still not counted as on the route.
- *As built:* `matchRouteAdvisories()` in `@ofplens/weather` returns `onRoute` and
  `outsideLevels` (with `passes`: above, below, above_and_below); `matchRouteHazards()` is its
  `onRoute`. Stored in `advisories` with a nullable `passes` column (null = on the route), served
  as `outsideLevels` next to `hazards`. The map draws them dashed and faint, with no coloured
  route stretch; the navlog marks and the briefing agent still use only the hazards on the route.

### OFP-51 · Screenshots in the README
- **Done when:** the README shows the main screens of a real plan, with nothing personal in them.
- *As built:* seven screenshots of a LEMD → LEBL plan in `docs/images/` (flight data, takeoff &
  landing, AI briefing, hazards, route map, navlog), each under a "Screenshots" heading.

### OFP-52 · Keep the database between AWS sessions
- **Done when:** `pnpm aws:down` keeps the flight history and the next `pnpm aws:up` brings it
  back (deployment step 7, first part).
- *As built:* `terraform destroy` takes a final RDS snapshot (a new name per session); `aws:up`
  creates the database from the newest one (`var.db_snapshot`, ignored once it exists), or
  empty with `FRESH_DB=1`; `aws:down` keeps the newest three. Documented in infra/aws/README.md.

### OFP-53 · Say "AI briefings are turned off" without pointing pilots at .env
- **Done when:** a server without `ANTHROPIC_API_KEY` tells pilots briefings are off (no setup
  instructions), and the API's startup log tells whoever runs it where the key goes.
- *As built:* new 503 message and card title; a startup warning names `.env` locally and the
  `ofplens/app` secret on AWS.

### OFP-54 · Account menu in the header (one row on a phone)
- **Done when:** at phone width the header is one row: logo, History and Settings on the
  left; the API status and the pilot's picture on the right. The picture opens a menu with
  the name and "Sign out" (room for more later).
- *As built:* `AccountMenu` (disclosure button: Escape and outside clicks close it) shows the
  Google/GitHub picture saved at sign-in, or initials; the API status is just its dot below `sm`.

### OFP-55 · How to look at the AWS database
- **Done when:** the docs show how to open Drizzle Studio on RDS through the cluster and close
  the tunnel again, and explain the pattern.
- *As built:* "Look at the database" in infra/aws/README.md (socat pod, port-forward, Studio with
  the URL from Secrets Manager, cleanup and checks); step 7 part 1b in docs/LEARNING.md.

### OFP-56 · Live CPU and memory (metrics-server)
- **Done when:** on AWS, `kubectl top nodes` and `kubectl top pods` answer, and k9s shows CPU
  and memory for pods (deployment step 7, part 2a).
- *As built:* the `metrics-server` EKS community add-on in `infra/aws/eks.tf` (no IAM, no
  chart to pin; the EKS module's node security group already allows the ports it needs).

### OFP-57 · Metrics and logs in Grafana Cloud
- **Done when:** on AWS, Grafana Cloud shows the cluster's nodes and pods (Kubernetes app) and
  the API's log lines, with the token only in Secrets Manager (deployment step 7, part 2b).
- *As built:* the k8s-monitoring chart 4.6.1 (`infra/aws/monitoring.tf`, values in
  `deploy/aws/monitoring-values.yaml`): one Alloy Deployment for cluster metrics, events, pod
  logs (through the Kubernetes API) and annotation autodiscovery; kube-state-metrics and
  node-exporter. Addresses, user ids and token come from `ofplens/grafana` (bootstrap, filled in
  by hand) through External Secrets. No Fleet Management. `NO_MONITORING=1 pnpm aws:up` skips it.


### OFP-58 · The API's own metrics, a dashboard and an alert
- **Done when:** Grafana shows the API's request rate, 5xx ratio and p95 latency per route, AI
  briefings and their cost, from a dashboard kept in git; an alert emails when more than 5 % of
  requests fail for five minutes; health checks no longer fill the logs.
- *As built:* `prom-client` in `plugins/metrics.ts`: `http_server_request_duration_seconds`
  (route pattern, method, status; health and `/metrics` not counted), `ofplens_briefings_total`,
  `ofplens_briefing_duration_seconds`, `ofplens_briefing_cost_usd_total` and Node.js defaults at
  `/metrics` (not routed from outside). Pod annotations for Alloy's autodiscovery
  (`job="ofplens-api"`). `/api/health` logs at warn only; log levels as words.
  `deploy/grafana/ofplens-api-dashboard.json`; the alert is set up by hand from
  infra/aws/README.md.

### OFP-59 · Runbook
- **Done when:** `docs/RUNBOOK.md` covers start, health check, stop, deploy, roll back, restore,
  key rotation and the 5xx alert, and you have done its drill once on AWS (deployment step 7,
  part 3: with that, step 7 is done).
- *As built:* the runbook (quick reference, numbered procedures, alert triage from symptom to
  cause, a symptom table, the drill checklist); `DB_SNAPSHOT=<name> pnpm aws:up` restores a
  chosen snapshot, and `up.sh` refuses `DB_SNAPSHOT`/`FRESH_DB` while a database is running.
  Linked from infra/aws/README.md and from the alert (Runbook URL).

### OFP-60 · Fixes from the drill
- **Done when:** what the runbook drill of 2026-11-27 found is fixed: `aws:down` no longer
  deletes the internet route before the cluster, the nightly teardown doesn't end a session
  that just started, and the docs cover what was missing or wrong.
- *As built:* the cluster gets its subnets through `terraform_data.public_subnets_online`, which
  references the internet route, so Terraform destroys the cluster (and its Helm releases)
  first; a scheduled teardown skips a cluster under 4 hours old (a run by hand never skips), at
  01:23 instead of 01:00 UTC; the dashboard only offers `-prom`/`-logs` data sources and shows
  0 % 5xx instead of nothing; the alert query returns 0 when quiet (no `DatasourceNoData`
  emails); Helm revisions are described with the image tag; README and runbook rows for the
  failed teardown and its recovery, `has no deployed releases`, DNS negative caching, a node
  replaced by AZ rebalancing, the missing email contact point and the two no-data dropdowns.

### OFP-70 · A wider page
- **Done when:** pages use up to 1280 px instead of 1024 px (`max-w-7xl` in the root layout), so the
  briefing cards and the navlog have more room, with no sideways scroll on a phone; takeoff and
  landing are two cards side by side instead of one.

---

## Phase 9 — Flight logs

> Design: [FLIGHT-LOGS.md](FLIGHT-LOGS.md). Record a flight in X-Plane 12 and see afterwards how
> it went against the plan. Steps that need X-Plane are yours; tests never need it.

### OFP-61 · The flight log plan
- **Done when:** `docs/FLIGHT-LOGS.md` describes the feature, the two ways to record, the data
  model, API and pages, and these tickets are written.

### OFP-62 · Record fixture flights
- `pnpm fixture:flight <name>`: a Node script you run on the sim PC while flying. It reads the
  datarefs in FLIGHT-LOGS.md over X-Plane's WebSocket and saves every sample (10 Hz, both clocks)
  to `fixtures/flights/<name>.json`. It contains no account data.
- You record at least: a normal flight, one with a bounce or go-around, and one with a pause and
  time acceleration. Use short hops.
- **Done when:** the fixtures are committed, and the datarefs that don't work in your aircraft are
  noted in FLIGHT-LOGS.md.

### OFP-63 · Spike: X-Plane from the browser
- A throwaway test page, served from the dev server and later from ofplens.app, that looks up
  the datarefs and subscribes to them.
- **Done when:** "Spike results" in FLIGHT-LOGS.md answers these questions, with the browser's
  console output: does Chrome allow ofplens.app to reach `localhost:8086`, and after which
  prompt? Does X-Plane accept the page's `Origin`? Can the REST lookup be read (CORS)? Does it
  hold up for a 30-minute flight? Recorder A or B is decided, and the page is deleted.

### OFP-64 · Finding the events
- A `packages/flightlog` package with `detectEvents(samples)` (the state machine) and
  `summarise(events, samples, plan?)` (times, fuel, landing, plan vs actual), both pure.
- **Done when:** for each fixture flight, the tests check the off-blocks, takeoff, landing and
  on-blocks times and the touchdown rate, which you confirm against what you saw in the sim.
  Bounces, go-arounds, pauses and time acceleration are handled.

### OFP-65 · Flight logs in the database and the API
- `flight_logs` and `flight_log_samples` (migration), the routes in FLIGHT-LOGS.md, the
  ownership check for `/api/flight-logs/:id`, limits, and abandoning a log after 30 minutes
  without samples. Metrics with fixed labels.
- **Done when:** a fixture flight uploaded in batches (with one batch sent twice) gives the same
  summary as OFP-64; another pilot gets 404; the integration tests run on real Postgres.

### OFP-66 · Flight log pages
- `/flight-logs` and `/flight-logs/:logId` (events, plan vs actual, the landing), a nav entry,
  links from the briefing and the history list, and dev sample logs from the fixtures.
- **Done when:** the pages show a fixture flight with no X-Plane running, in kg and lbs, with
  Zulu first, and a log without a plan shows only the measured part.

### OFP-67 · The recorder
- Option A or B, as the spike decided, plus a fake X-Plane (a WebSocket server replaying a
  fixture) for tests and `pnpm e2e`. It reconnects if X-Plane restarts, and retries uploads.
- **Done when:** an e2e test records a fixture flight through the fake X-Plane and opens its
  log, and you record a real flight on ofplens.app from pushback to shutdown.

### OFP-68 · The track on the map and the altitude profile
- The flown track over the planned route (the phase 6 route map) and altitude over time against
  the navlog's planned altitudes.
- **Done when:** a fixture flight shows both, and a 3-hour flight's track loads quickly
  (thinned out on the server).

### OFP-69 · AI debrief (optional)
- A short comment on the log by the agent, from the measured numbers only, with a guardrail that
  every number in it exists in the log. Counted in the same daily briefing limits.
- **Done when:** the debrief runs on the fixture flights with no guardrail failures, and its cost
  is measured with `briefing:try`-style runs (paid runs are confirmed first).
---

## Later phases (not ticketed yet)

| Next | Summary |
| --- | --- |
| 3b Deploy | Steps in [DEPLOYMENT.md](DEPLOYMENT.md): containers, Helm on kind, logins, Terraform + EKS, HTTPS, CI/CD, safety nets |
| 8 MCP | The `packages/agent` tools exposed to Claude Desktop / Claude Code (after phase 9) |
