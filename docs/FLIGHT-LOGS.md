# OFP Lens — Flight logs plan (phase 9)

Record a flight in X-Plane 12 from pushback to shutdown, then see afterwards how it went against
the SimBrief plan: block and air time, fuel used, the landing, and the track flown. It replaces
the "Stretch — live flight with X-Plane 12" line in [PLAN.md](PLAN.md). Tickets: OFP-61 to
OFP-69 in [TICKETS.md](TICKETS.md). **For flight simulation only**, like the rest of the app.

Phase 9 comes before phase 8 (MCP): pilots asked for flight logs first.

**Who does what:** as in [DEPLOYMENT.md](DEPLOYMENT.md). Claude writes the code, tests and
instructions. You run X-Plane: Claude can't, so every step that needs the simulator (the spike,
recording fixture flights, trying the recorder) is yours.

---

## What a flight log shows

Everything is **measured from the recording by code**, following the project's rule "numbers come
from code, judgement comes from the agent". An LLM never produces a time, a fuel figure or a
landing rate.

| Part        | What                                                                                        | Compared with (when linked to a plan)            |
| ----------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Times       | Off blocks, takeoff, landing, on blocks; block time, air time, taxi out, taxi in             | SimBrief's `est_out/off/on/in`, block and air time |
| Fuel        | Fuel at off blocks, takeoff, landing and on blocks; fuel used for taxi, trip and block      | Planned taxi, trip and landing fuel              |
| Landing     | Touchdown rate (fpm), G at touchdown, bounces                                               | —                                                |
| Track       | The route flown on the map, and the altitude profile                                        | The planned route and the navlog's altitudes     |
| Debrief     | Later (OFP-69): a short AI comment on the measured numbers, never producing them            | —                                                |

A log can exist without a plan (a quick circuit); then it shows only the measured part.

---

## How the data gets from X-Plane to the app

```
X-Plane 12 ──WebSocket──▶ recorder on the sim PC ──HTTPS, batches──▶ /api/flight-logs ──▶ Postgres
 (localhost:8086)          (browser page or small app)                (events computed here)
```

### X-Plane's web API (checked 2026-12-01)

From [developer.x-plane.com/article/x-plane-web-api](https://developer.x-plane.com/article/x-plane-web-api/):

| | |
| --- | --- |
| Versions | v1 in X-Plane 12.1.1, v2 in 12.1.4, v3 in 12.4.0. `GET /api/capabilities` says which the sim has |
| Address | `http://localhost:8086/api/v3/...` and `ws://localhost:8086/api/v3`; the port can be changed with `--web_server_port=` |
| Who can connect | Only the same machine for now, without authentication (an X-Plane developer's comment, not the article) |
| On or off | On by default; Settings → Network → "Disable Incoming Traffic" turns it off (everything answers 403) |
| Reading datarefs | Look up the id by name first (`GET /api/v3/datarefs?filter[name]=...`); ids only hold for one sim session, and the list is empty until a flight is loaded |
| Live values | WebSocket `dataref_subscribe_values` with those ids; X-Plane sends `dataref_update_values` **at 10 Hz**, with only the values that changed after the first message |
| Flight events | None: no "flight started" or "flight ended" message, so the recorder works out the phases itself |
| Not documented | CORS, `Origin` checks, and whether a web page may connect at all |

That last row is the open question the spike answers.

### Two ways to record

| | **A. A record page in the browser** | **B. A small recorder app** |
| --- | --- | --- |
| How | `ofplens.app/flight-logs/record`, open on the sim PC, connects to `ws://localhost:8086` | `ofplens-recorder`, a Node program on the sim PC; uploads to the API |
| Install | Nothing | Node 24 and the program |
| Sign-in | The browser's session | A device code: the program shows a code, the pilot approves it on ofplens.app, the program gets its own revocable token |
| Risks | Chrome asks before a public site reaches `localhost` (Local Network Access); X-Plane may refuse a web page's `Origin` or have no CORS headers for the REST lookup; the tab must stay open for the whole flight | More to build, ship and keep working; a second sign-in path to secure |

**A is preferred** (one button, no install), if the spike shows it works. B is built only if A
doesn't. A is also an exception to the rule "the browser only calls `/api`", allowed because
X-Plane runs on the pilot's own machine and has no address the API could reach.

### Datarefs to record

X-Plane's default datarefs, which most add-on aircraft also keep up to date. **The names are
expected, not confirmed:** the spike checks each one in the aircraft you fly, the same way OFP
field paths are checked against fixtures before coding.

| What | Dataref | Unit |
| --- | --- | --- |
| Position | `sim/flightmodel/position/latitude`, `.../longitude` | degrees |
| Altitude | `sim/flightmodel/position/elevation` (MSL), `.../y_agl` (above ground) | metres |
| Speeds | `sim/flightmodel/position/groundspeed`, `.../indicated_airspeed` | m/s, knots |
| Vertical speed | `sim/flightmodel/position/vh_ind_fpm` | ft/min |
| Heading | `sim/flightmodel/position/true_psi` | degrees |
| Fuel on board | `sim/flightmodel/weight/m_fuel_total` | kg |
| On the ground | `sim/flightmodel/failures/onground_any` | 0/1 |
| Parking brake | `sim/cockpit2/controls/parking_brake_ratio` | 0–1 |
| Engines running | `sim/flightmodel/engine/ENGN_running` | array of 0/1 |
| G load | `sim/flightmodel/forces/g_nrml` | g |
| Sim clock | `sim/time/zulu_time_sec`, `sim/time/local_date_days` | seconds, day of year |
| Paused, speed | `sim/time/paused`, `sim/time/sim_speed_actual` | 0/1, × real time |
| Aircraft | `sim/aircraft/view/acf_ICAO` | bytes |

---

## Design decisions

- **Samples are uploaded, events are worked out on the server.** The recorder sends raw samples;
  the API detects off blocks, takeoff and so on with one pure function. The client is never
  trusted for the results, and when detection improves, old logs are worked out again from their
  samples (like `raw_ofp` for plans). Each log stores the detector version it was computed with.
- **Phases come from a state machine** over the samples: parked → taxi out → airborne → taxi in
  → parked.
  - **Off blocks:** parking brake released and moving (pushback included).
  - **Takeoff:** off the ground for more than a few seconds.
  - **Landing:** on the ground for more than a few seconds. A second touchdown soon after counts
    as a bounce, not a new landing; a touch-and-go or go-around goes back to airborne.
  - **On blocks:** stopped with the parking brake set, or all engines off.
  - The thresholds are tuned on recorded fixture flights, not guessed.
- **Touchdown rate** is the lowest vertical speed in the last second or two before the wheels
  touch, not the value at the touch sample. At 10 Hz, the touch sample can already show the
  gear absorbing the impact.
- **What is kept:** one sample per second, plus every 10 Hz sample from 10 seconds before to 5
  seconds after each change of on-ground. That's the detail the landing needs. A 3-hour flight
  is about 11,000 rows.
- **Durations are in sim time.** Time while paused doesn't count, and 2× time acceleration counts
  double. That's the time the aircraft flew, which is what compares with the plan. Each sample
  keeps both clocks: real UTC (when the recorder read it) and the sim's Zulu time. Event times
  are shown in sim Zulu (what the cockpit showed) first and real UTC second, following the app's
  "Zulu first" rule.
- **Units:** samples are stored in X-Plane's units (kg, metres, m/s), as weights are stored in
  the OFP's own unit. They're converted only for display or comparison, with the shared
  `convertWeight` helper (`packages/ofp`).
- **Uploads come in batches** of about 30 seconds. Each sample has a sequence number that is
  unique per log, so a retried batch never duplicates rows, and a crash or closed tab loses at
  most one batch. A log that stops getting samples for 30 minutes is marked abandoned, but
  what it has is kept.
- **Linking to a plan:** the record page suggests the pilot's latest plan whose origin is the
  airport where recording starts. The pilot can choose another or none, and change it later.
- **Ownership:** `/api/flight-logs/:id/...` routes get the same check as plans in
  `apps/api/src/auth/sessions.ts`: 404 for another pilot's log.
- **Limits:** samples per batch, 24 hours per log, and recordings per pilot per day. All are
  enforced in the API.
- **Metrics:** `ofplens_flight_logs_total{status}` and a samples-received counter. No ids in
  labels.
- **Tests never need X-Plane.** Real flights are recorded once into `fixtures/flights/`, like the
  OFP fixtures. The detector is tested against them, and a **fake X-Plane** (a small WebSocket
  server replaying a fixture) drives the recorder in unit tests and in `pnpm e2e`.

---

## Data model

```
pilots 1─n flight_logs n─0..1 flight_plans
flight_logs 1─n flight_log_samples
```

| Table | Columns (main ones) |
| --- | --- |
| `flight_logs` | `id`, `pilot_id`, `flight_plan_id` (nullable, set null when the plan is deleted), `status` (`recording`, `finished`, `abandoned`), `aircraft_icao`, `xplane_version`, `started_at`, `finished_at`; computed: `off_blocks_at`, `takeoff_at`, `landing_at`, `on_blocks_at` (real UTC and sim Zulu), `block_time_s`, `air_time_s`, `taxi_out_s`, `taxi_in_s`, fuel at each event (kg), `touchdown_fpm`, `touchdown_g`, `bounces`, `detector_version` |
| `flight_log_samples` | `flight_log_id`, `seq` (unique per log), `received_at`, `sim_zulu_s`, `lat`, `lon`, `elevation_m`, `agl_m`, `groundspeed_ms`, `ias_kt`, `vs_fpm`, `heading_deg`, `fuel_kg`, `on_ground`, `parking_brake`, `engines_running` (count), `g_normal`, `paused`, `sim_speed` |

Samples get one row each, not a JSON blob per batch. That keeps them queryable in SQL, and it's
the time-series practice this phase is for. A BRIN index on `received_at` is worth a look only if
it gets slow.

## API

| Method | Path | What |
| --- | --- | --- |
| `POST` | `/api/flight-logs` | Start a log (optional `flightPlanId`); returns its id |
| `POST` | `/api/flight-logs/:id/samples` | A batch of samples (idempotent by `seq`) |
| `POST` | `/api/flight-logs/:id/finish` | End it; works out the events and the summary |
| `GET` | `/api/flight-logs` | The pilot's logs, newest first (paged, like plans) |
| `GET` | `/api/flight-logs/:id` | One log with its events, summary and plan comparison |
| `GET` | `/api/flight-logs/:id/track` | Positions for the map and altitude profile, thinned out |
| `PATCH` | `/api/flight-logs/:id` | Link to another plan or none |
| `DELETE` | `/api/flight-logs/:id` | Delete with its samples |

## Pages

| URL | What |
| --- | --- |
| `/flight-logs` | List: date, route, aircraft, block time vs planned, fuel used vs planned, touchdown fpm |
| `/flight-logs/:logId` | Timeline of events; plan vs actual for times and fuel; the landing; the map (the phase 6 route map, with the flown track over the planned route); the altitude profile |
| `/flight-logs/record` | Option A only: connection to X-Plane, the current phase, start and stop, how many samples were sent |

The briefing page links to the plan's logs, and the history list shows which plans were flown.

---

## You learn

WebSockets and live data, finding events in noisy data with a state machine, idempotent batched
uploads, storing time-series data in Postgres, and browser security (mixed content, Chrome's
Local Network Access, CORS). If it ends up as option B, also OAuth's device code flow.

## Spike results

_Filled in by OFP-63._
