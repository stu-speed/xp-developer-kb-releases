# FlightProbe — the KB's live-sim instrument

**What it is:** an XPPython3 plugin (`PI_FlightProbe.py`) you copy flat
into the sim's `Resources/plugins/PythonPlugins/`. It opens a UDP JSON
command channel so anything on the LAN — your agent session, a script,
the release pipeline — can read and drive a *running* X-Plane 12:
typed dataref access, the official placement and flight-init APIs, the
autopilot, and a deadband telemetry stream. The KB's MCP server exposes
the surface as nine `sim_*` tools; this document is the full reference
for both layers and the raw datagram protocol underneath.

- Design decisions and live-proven build truths: `specs/FlightProbe.md`
  (the spec wins on any conflict with this doc).
- The MCP brief's live-sim section (`src/xpdeveloperkb/mcp-brief.md`)
  is the agent-facing summary.
- Tests: `tests/test_flightprobe.py` (the plugin core) and
  `tests/test_simtools.py` (the tool surface).

## Deploying

1. Copy `src/xpdeveloperkb/flightprobe/PI_FlightProbe.py` flat into
   `Resources/plugins/PythonPlugins/` on the sim host (from WSL the
   Windows disk is reachable at `/mnt/c/X-Plane 12/...`). It is one
   file — no config, no dependencies beyond XPPython3 itself.
2. **Set the token first** if the network is not fully trusted. The
   `TOKEN` constant near the top of the file is a shared secret: every
   command datagram must carry it. Empty (the default) means auth off —
   trusted-LAN only. The sim reads this file only at plugin load, so
   edit before deploying.
3. Start X-Plane (or run Reload Scripts — XPPython3 → Reload Plugins —
   if the sim is already up). The plugin log line
   `[xp-flightprobe] UDP commands on *:49002 (token: ...)` confirms the
   channel. Python plugins are invisible to `findPluginBySignature`,
   so `sim_reenable` cannot target them — a reload for a Python plugin
   is always Reload Scripts.

## The channel

UDP JSON, **one datagram per command**, the reply goes back to the
sender's address (tag `xp-flightprobe` on every reply). Port **49002**
(the plugin constant `COMMAND_PORT`). Maximum datagram 65,536 bytes.
Every command is answered — `ok: false` beats silence; the only way to
get nothing is a datagram lost in transit, which is why the client
resends once.

- **Threading:** the worker thread does socket work only (parse, park,
  send); the flight loop — phase `BeforeFlightModel`, main thread —
  runs the actual sim APIs. `initFlight` and the placement APIs are
  main-thread-only and forbidden from a post-flight-model callback.
- **Degrade law:** an absent plugin means no answer after the timeout.
  Any tool's "no reply" error IS the liveness check; there is no
  separate ping tool on the MCP surface (the raw `ping` datagram
  remains as an escape hatch).
- **No tool hangs** (owner, 2026-11-29: the probe and the running sim
  are both optional): a dead link fails FAST — the new-flight tools
  probe liveness with a ~3 s ping before their 150 s wait; every other
  command costs one bounded wait. Reads (measure) retry UDP loss;
  every non-idempotent command (write, command, init, freeze,
  reenable, watch) fires EXACTLY ONCE — a re-fired init is a whole
  second flight reload — and a lost init reply is an error naming the
  verify-with-sim_read-first law.
- **A relocation stalls everything** (~25 s reload digest: web API,
  plugin loop, all channels). An `init` reply arrives after the world
  is back — a long wait, never a lost reply.

## The raw datagram surface

The plugin speaks these `cmd` values (the MCP tools map onto a subset;
`ping`/`status`/`info`/`autopilot` remain as raw escape hatches — the
release pipeline's batched probe speaks `info` directly). One JSON
object per datagram; every datagram carries `token` when the plugin's
`TOKEN` is non-empty.

| `cmd` | Request fields | Reply |
|---|---|---|
| `ping` | — | `ok` |
| `status` | — | uptime, served/bad-datagram counters, watch-active, the default measure set |
| `measure` | `names` (a `"sim/..."` string or a `[name, index]` pair; omit for the default set), `type` (escape hatch, default `auto`) | `refs` (name → typed value), `meta` (name → `types`, `writable`, `owner`, `resolved`), `missing` (absent names answer null there — never an error) |
| `write` | `name`, `value`, `index?`, `type` (escape hatch) | resolved `type`, `wrote`, `index`, **`readback`** |
| `info` | `name` | type names, writable, owner (`xp.getDataRefInfo`) |
| `command` | `name` | `ok` with the command echoed |
| `place` | `lat`, `lon`, `elev_m?`, `heading_deg_true?`, `frozen?` (default true) | `placed` (geodetic + local), `surface_m` + `is_wet` in probe mode, the freeze reply |
| `init` | `init` (the Flight Initialization structure), `frozen?` | `result`, the freeze reply; rejections relay the API's own code + message |
| `update` | `update` (the updateFlight structure — time, weather, failures, AI; NO start key, NO aircraft change) | `result`; rejections relay the API's own code + message. RELOAD-GRADE: the ~25 s digest applies to every update |
| `freeze` | `on` | `frozen` |
| `autopilot` | `heading_deg?` | heading bug, engagement readbacks (`status`), `skipped` |
| `reenable` | `signature` | `enabled` (1 when the plugin came back) |
| `watch` | `names`, `cadence_hz?`, `delta?`, `max_s?` | the start confirmation; pushes then arrive as `{"type": "watch", seq, tick, values, missing}` datagrams |
| `watch_off` | — | `was_active` |

### Auto-typing

No caller-side type declarations: each getter/setter is dispatched from
the ref's own `getDataRefInfo` bitfield (int 1, float 2, double 4,
float_array 8, int_array 16, data 32 — scalars win in dispatch order;
a `data`-only ref has no typed accessor and reports cleanly). An
explicit `type` in the datagram overrides — the escape hatch, not the
surface.

- **Reads:** a scalar ref reads as a number; an array ref with no index
  reads the whole array (a list, up to 256 elements); `[name, index]`
  reads one element. **XPPython3 has no double `_v` accessor** —
  double-array elements are not indexable in this host; the clean
  error says so.
- **Writes** mirror the dataref write contract: a scalar number writes
  a scalar ref; a scalar + `index` writes ONE array element; a LIST
  writes the WHOLE array. Mismatches (a list for a scalar ref, a bare
  scalar for an array ref) are descriptive errors, not silent no-ops.
- **The readback is the truth:** a write the sim's own system logic
  reasserts shows right in the reply. A timed-out write is therefore
  NEVER blind-retried (`write` is not idempotent) — verify by reading.

### The placement laws

`place` moves the CURRENT flight through `xp.placeUserAtLocation` —
the sim performs any scenery loads and settles the aircraft itself.
No reload digest, no state reset; this is the measuring-trip hop
between nearby locations.

- `elev_m` given → place at that height. **Omitted → probe mode:** the
  terrain Y-probe (`createProbe(0)` — 0 IS the Y-probe type in
  XPPython3; the named constant does not exist) answers the surface —
  terrain or water — and the plane places at the hit height. The reply
  carries `surface_m` and `is_wet`.
- A probe miss (outside the loaded ~300×300 km scenery, or a terrain
  hole) is a DESCRIPTIVE error naming the alternatives — pass a fixed
  `elev_m`, or use a new-flight tool. No distance guards; the error
  relays the probe's own result code meaning (1 = errored, 2 = miss).
- `frozen` defaults TRUE: the freeze override writes in the same loop
  pass — a placed, UNfrozen plane is left stationary mid-air and
  falls. Freeze-on-place is the observation platform from the first
  frame; `frozen: false` is the raw move.
- The heading defaults to the current magnetic heading converted to
  true through the sim's own variation API (`degMagneticToDegTrue`).
- One-shot only: continuous repositioning thrashes the physics.

### The Flight Initialization leg

`init` starts a NEW flight through `xp.initFlight` — the sim configures
the aircraft state itself (no manual engine/altitude state to write).
The structure rides through untouched: **exactly one start key** plus
the required `aircraft` key; anything else is validated by the sim,
whose errors relay verbatim (`code` + `message`).

| Start key | Required fields | What the sim does |
|---|---|---|
| `ramp_start` | `airport_id`, `ramp` | parked at a ramp — engines off |
| `lle_ground_start` | `latitude`, `longitude`, `heading_true` | on the ground at any coordinate — the sim computes the terrain; **the water start for a seaplane** |
| `runway_start` | `airport_id`, `runway` (optionally `final_distance_in_nautical_miles`) | threshold or final |
| `lle_air_start` | `latitude`, `longitude`, `elevation_in_meters`, `heading_true`, `speed_in_meters_per_second` **or** `speed_mode` | in flight — `speed_mode: "cruise"` is the nearly-stopped spawn; an explicit `speed_in_meters_per_second` is the smooth arrival |
| `boat_start` | `boat_name` (`carrier` \| `frigate`) | catapult/deck starts |

Optional keys ride through: `aircraft` (path + livery — REQUIRED for a
new flight; the API's own 400 says so), `weight`,
`engine_status.all_engines.running`, `failures`, time, weather.

**The build truth about speed:** the API requires one of
`speed_in_meters_per_second` or `speed_mode` — the article's
`speed_enum` name is stale (live-verified 2026-11-28: an init with
`speed_enum` 400s). And a frozen or fresh air spawn reads
`indicated_airspeed` 0 for the first moments — the speed dial defaults
must come from a live read (see the cruise tail).

**The reload digest:** every init is a flight RELOAD — ~25 s in which
ALL channels stall. `frozen: true` parks the freeze write so it lands
in the same loop pass as the arrival: the plane comes back already the
observation platform, no spawn-stall fall during the digest gap. The
sim's web server must be enabled (it is by default) — `init` in this
build goes through `xp.initFlight`, not the web API, but the digest
stall applies either way.

### The autopilot laws

The `autopilot` datagram (an internal leg of the composed tools, kept
raw for the pipeline) drives the sim's GENERIC autopilot through the
command system — power chain (`battery_1_on`, `generator_1_on`,
`avionics_on`, `electric_master_on`), then `servos_on`, heading-SELECT,
ALT HOLD. Only the heading bug is a dataref write. The hard-won rules:

- **The dials are the AP's truth — set them BEFORE the engage.**
  `sim/cockpit2/autopilot/altitude_dial_ft`,
  `airspeed_dial_kts_mach`, `heading_dial_deg_mag_pilot` are ordinary
  writable datarefs; every "failure" in the live sessions was a wrong
  target. Bug and `mag_psi` are both degrees MAGNETIC.
- **The A/T engage re-dials the speed window** (the "stop now"
  analog): `autothrottle_enabled` = 1 captures the CURRENT speed.
  Write the speed dial AFTER the A/T enable — the re-assert is part of
  every composed tail.
- **The A/T write can drop the AP servos on airliner panels** (live,
  the A330): the tail verifies `servos_on` after and re-engages on
  drop. (`sim_reenable` cannot target Python plugins — and note an
  airliner's own MCP may be cockpit-internal: its button datarefs
  discard external writes and its MCP has no commands; the answer
  there is "click the panel", detected early.)
- **Judge the FLIGHT STATE, not the annunciators.** Aircraft with
  their own AP systems may not reflect the generic modes (the 737's
  `cockpit2` readbacks read 0 while the generic AP flew it
  perfectly): phi / vh / heading / altitude are the verdict.
- **The state-bitfield route maps badly on airliner APs** — the
  article's `autopilot_state` bit table is for the generic AP; the
  command path captured and held where writing bits one at a time did
  not.

### The cruise tail (the composed procedure)

`sim_cruise` = `init` (air start at speed, `frozen: true`) + a tail
whose order was settled live (2026-11-29) after the unfreeze-first
variant ballooned ~250 m:

1. `measure` the pre-init state; `init` with
   `lle_air_start` at `alt_ft` (converted to meters) and — with
   `ias_kt` given — `speed_in_meters_per_second` (kt → m/s). Without
   `ias_kt` the init falls back to `speed_mode: "cruise"` (the
   nearly-stopped quirk).
2. Read the frozen spawn (a VALID read: heading holds, attitude holds;
   IAS reads 0).
3. **With `ias_kt`: the whole tail runs FROZEN** — the three dials
   (heading default = the spawn's magnetic heading; altitude = the
   argument; speed = the argument) → engage HDG SEL + ALT HOLD →
   A/T enable → speed re-assert → **unfreeze LAST**. The AP is already
   holding when physics resumes: live-proven peak excursion ~18 m,
   arrested in ~2 s, heading dead-on the bug from the first frame.
4. **Without `ias_kt`:** valid-frozen dials in, then **unfreeze
   FIRST** and read the live IAS for the speed dial (a frozen spawn
   reads IAS 0) → the rest of the tail unfrozen.
5. Both endings: verify `servos_on`, re-engage on drop, settle, and
   return the VERIFIED flight state.

### The watch

`watch` is an observation-grade deadband stream, NOT lossless
per-frame telemetry (that is a reliable-transport problem — a TCP link,
which this channel deliberately is not):

- The flight loop samples the watched set each pass; the worker fires
  one datagram per tick carrying the whole set (`seq`, `tick`,
  `values`, `missing`).
- **The deadband lives plugin-side:** a float reports only when it
  moved ≥ `delta` (the ref's own units) from its last REPORTED value —
  jitter suppressed, drift tracked in `delta` steps. Ints report on
  any change; the baseline always reports. Whole arrays report on any
  change (elementwise deadbands are beyond the single band).
- A quiet deadband means no datagram — the consumer reads `tick`
  continuity as "no change". `tick` gaps are DROPPED datagrams, not
  silence (UDP loss stays real; a dropped tick is gone).
- **One subscriber at a time, newest wins:** the push target is the
  WATCH command's sender address (the channel's reply-to rule), so a
  second listening socket sees nothing. `watch_off` or a fresh `watch`
  replaces the stream.
- **Guaranteed ending:** `max_s` (default 300 s, the plugin-side cap)
  stops the stream itself — no orphan pusher survives an absent
  consumer. Cadence caps at 50 Hz (the loop runs per frame, ~60 Hz).

## The MCP tool surface

Eleven tools (`flightprobe/mcp.py`), served beside `lint_code` by the
same MCP server. The tool descriptions are the usage instructions —
what each does, when to reach for it, the one gotcha that matters.
The summary table; the descriptions carry the detail:

| Tool | Datagram(s) | One line |
|---|---|---|
| `sim_read(names, timeout?)` | `measure` | auto-typed reads; `meta` folds in the build truth; `missing` answers absent names with null |
| `sim_write(name, value, index?)` | `write` | auto-typed write + readback; scalar / scalar+index / whole-array list |
| `sim_command(name)` | `command` | "press the button" — beats writes for cockpit interactions |
| `sim_place(lat, lon, alt_ft?, frozen?)` | `place` | locate-and-FREEZE the current flight; probe mode when `alt_ft` omitted |
| `sim_locate(icao? \| lat, lon, ...)` | `init` | NEW flight on the ground — airport ramp or any coordinate |
| `sim_cruise(lat, lon, alt_ft, ...)` | `init` + tail | NEW flight in the air, stabilized — the composed procedure above |
| `sim_freeze(on)` | `freeze` | the observation platform; also the safe harbor |
| `sim_reenable(signature)` | `reenable` | disable + enable one plugin by signature (C plugins — Python reloads via Reload Scripts) |
| `sim_watch(names, cadence_hz?, delta?, timeout_s?)` | `watch` + `watch_off` | one bounded window; the samples ride the reply |
| `sim_time(hour_utc? \| hour_local?, preset?, date?, use_system_time?)` | `update` | the sim clock via updateFlight — the ~25 s reload digest applies |
| `sim_weather(preset? \| real_weather? \| direct values)` | `update` | the region weather via updateFlight — the ~25 s reload digest applies |

Cuts from the earlier 14-tool surface (owner, 2026-11-29):
`sim_ping`/`sim_status` (any tool's degrade reply IS the liveness
check), `sim_info` (folded into `sim_read`'s `meta`),
`sim_autopilot` (subsumed by `sim_cruise`'s tail), `sim_relocate`
(split into `sim_locate`/`sim_cruise`), and the watch trio (one
bounded `sim_watch`).

**Config** by environment, read when the tool set is first constructed:

| Variable | Default | Meaning |
|---|---|---|
| `XPFLIGHTPROBE_HOST` | `127.0.0.1` | the sim host (a remote sim needs the override) |
| `XPFLIGHTPROBE_PORT` | `49002` | the command channel |
| `XPFLIGHTPROBE_TOKEN` | `""` | must match the plugin's `TOKEN` when set |
| `XPFLIGHTPROBE_TIMEOUT_S` | `5.0` | the reply wait |

## The client half

`xpdeveloperkb.flightprobe.client.send_command(host, port, command,
token=..., timeout=...)` — stdlib only, one resend on timeout (UDP
loss gets exactly one retry), binds an ephemeral port and waits on it
(the reply-to rule). The curated aircraft keys for the init leg live
in the same module as `DEFAULT_AIRCRAFT` — verified against the sim
install:

| Key | `aircraft.path` |
|---|---|
| `c172` | `Aircraft/Laminar Research/Cessna 172 SP/Cessna_172SP.acf` |
| `c172-g1000` | `.../Cessna_172SP_G1000.acf` |
| `c172-seaplane` | `.../Cessna_172SP_seaplane.acf` |
| `baron` | `Aircraft/Laminar Research/Beechcraft Baron 58/Baron_58.acf` |
| `b737` | `Aircraft/Laminar Research/Boeing 737-800/b738.acf` |
| `a330` | `Aircraft/Laminar Research/Airbus A330-300/A330.acf` |

The plugin itself never supplies or interprets the aircraft key — it
is a pure relay. To pass an aircraft NOT in the table, send its
`aircraft` object straight through the datagram.

`tools/spikes/apiprobe_client.py` is the no-MCP live-test client used
to validate the surface against a running sim (deploy
`tools/spikes/PI_ApiProbe.py` beside FlightProbe for the instrument's
own port); the spike is session tooling, not part of the shipped
surface.

## Live-proven build truths (the short list)

- `createProbe(0)` IS the Y-probe; `xp.xplm_ProbeY` does not exist.
- A far probe (outside loaded scenery) returns a clean MISS — the
  descriptive error, never a blind place.
- A frozen spawn reads `indicated_airspeed` 0; heading and attitude
  read valid.
- `true_airspeed` reads 0 in the first minute after an air start
  (computation latency, live 2026-11-28) — read the velocity vector
  (`local_v*`) instead.
- `commandOnce` takes a command REF, not the name string (the
  name-string call dies with SystemError) — the plugin resolves via
  `findCommand` first.
- `findPluginBySignature` sees only non-Python plugins — `sim_reenable`
  targets C plugins; Python plugins reload via Reload Scripts.
- `[name, index]` shapes are JSON pairs — bracket-suffixed strings do
  not resolve.
- The sim spawns an in-air flight nearly stopped under
  `speed_mode: "cruise"` and accelerates under cruise power — the ALT
  hold arrests the resulting climb; the explicit-speed init is the
  smooth start.
- Piston aircraft have no autothrottle — speed settles where
  thrust/drag balance (~108–135 kt on the Baron).
- The master `dataRefs.txt` drop does not exist at runtime as the docs
  claim (528 docs ghosts) and internals families (`sim/private/...`,
  `fft_*`) are absent — the probe resolves both classes in the moment;
  this is the leg's reason to exist.
- ONLY `sim/time/zulu_time_sec` moves the sim clock — a write to
  `local_time_sec` is silently ignored even though the runtime's
  `sim_info` reports it writable (the registry says read-only; the
  runtime lies for this one). A local hour converts through the
  zulu↔local offset; `use_system_time=0` first (live 2026-11-29).
- `updateFlight` is RELOAD-GRADE (live 2026-11-29): every update —
  time, weather, anything — re-initializes the flight environment
  (the ~25 s digest; a date change re-tiles seasons). The sim_time /
  sim_weather tools wait INIT_TIMEOUT_S out and verify after; a
  re-fired update is a second reload (the init-leg law).
- The ramp start needs BOTH keys: `airport_id` AND `ramp`, and
  `ramp` is an AIRPORT-SPECIFIC STRING designation (`"1"` at KSEA;
  not listable a priori; a wrong one is a fail-fast
  `Init_MissingRamp` 5) — live 2026-11-29.
- The plugin-reload command is `XPPython3/reloadScripts` (capital S;
  the lowercase guess does not resolve). It stops/restarts ALL
  Python plugins — the reply is lost by design; ping after ~10 s.
- The real-weather dataref switch is `sim/weather/region/change_mode
  = 7` (`weather_source` then reads 1) — `sim/operation/
  real_weather_download` does not exist in XP12; `sim/operation/
  regen_weather` exists and is the full reset (live 2026-11-29).
- A `weather_preset` DATAREF write can hold the plugin's reply ~20 s
  (the Convective cloud regen stalls the plugin loop) — the write
  lands; verify with a read, never re-write on a timeout (live
  2026-11-29). The updateFlight weather path makes presets a
  reload-grade change instead.

## Safety posture

- The shared-secret `TOKEN` gates every command; empty means trusted
  LAN only. Set it before anything but a fully trusted network.
- **No `reload_plugins`** in the public build (verified deadly with
  XPPython3 loaded). One-plugin re-enable via `reenable` is the
  sanctioned scope.
- Writes are not idempotent: retry reads, never blind-retry writes
  (the readback contract).
- Every command is answered; a dead link is a clear timeout error, and
  a placement timeout may still have landed — verify by reading.
