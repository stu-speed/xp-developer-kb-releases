# xp-developer-kb — releases

## What this is:

An MCP Server with a hybrid OKF/RAG knowledge base of datarefs, sdk-api, sample code and guides for XPPython3 and Xlua. This will help guide agents to write plugin code with optimal use of the sdk-api's and not hallucinate datarefs.

Debug a running plugin live in X-plane with MCP tools to place an aircraft in flight with configured weather and capture dataref telemetry data.  Automated test flights can run for hours.

Support for XPPython3 and Lua but only fully built out and tested for XPPython3.

> **Neo:** Can you code that thing?  
> **Trinity:** Not yet.  
> *— (Trinity calls up Huggingface)*  
>   
> **Tank:** Operator.  
> **Trinity:** Tank. I need a OKF/RAG for Xppython3. Hurry.  
> *— (Tank uploads the MCP, and Opencode's screen flutters as it absorbs the knowledge)*  
>  
> **Trinity:** Let's go.

## Highlights:

- **Hybrid lookup** — BM25 over the bundle (primary) fused with dense retrieval over the shipped RAG index (secondary); custom tuned to the dataset.
- **Language heat** — naming a host language re-ranks the corpus toward that host's examples and away from the other host's pages.
- **`lint_code`** — twelve XPPython3 rules distilled from the upstream guides (entry contract, lifecycle pairing, geometry, flight-loop return semantics, weather datarefs, …), each citing the concept that explains the rule. When serving with the corpus, it also validates usage against the dataset itself: an invented `xp.*` API name or a dataref path that isn't in the master list is an error before the plugin ever loads.
- **The brief** — every session starts with the exact tool syntax and the plugin entry contract (`PI_<Name>.py`, `PythonInterface`, triple start return, Enable returns 1).
- **Project mounts** — launch your session from a project that keeps its design notes as an OKF bundle (a `specs/` folder with an `index.md` declaring `okf_version`) and the server mounts it automatically: your project's own concepts join every search, read by name (`<project>/<concept>`). No copying, no config, no second server — and it stays clearly separated from the X-Plane corpus.
- **The live-sim FlightProbe** — deploy the bundled `PI_FlightProbe.py` into the sim's `PythonPlugins` folder and the same server gains eleven `sim_*` tools that drive the real running X-Plane: auto-typed dataref reads with build truth (`sim_read` — types, writable, owner per ref, arrays read whole), writes with readback (`sim_write`), one-shot commands, the placement trio (`sim_place` = the measuring-trip hop, `sim_locate` = a new ground flight at an airport or coordinate with ramp start, `sim_cruise` = a new flight IN THE AIR, one call, stabilized under the autopilot), `sim_freeze` (the observation platform), `sim_reenable`, `sim_watch` (one bounded deadband stream — a guaranteed ending, no orphan), and `sim_time` / `sim_weather` — which set the clock and the region weather through the official updateFlight API (a reload-grade operation: every update re-initializes the flight environment, ~25 s digest, so the tools treat it exactly like an init — exactly-once firing, digest wait, verify-after reads). No tool hangs: the probe and the sim are both optional, every command is one bounded wait, and a dead link fails fast with the phenomenon named.
- **Live-verified aircraft concepts** — Cessna 172 SP, Baron 58 (the de-ice boot set), Boeing 737-800 (the full MCP, packs and pressurization), Airbus A330-300 (the FCU, EPR limits, the trim-tank fuel system): each aircraft's own runtime namespace (`laminar/...` — registered by the aircraft's XLua, in no master list) plus the sim paths its systems actually use, verified against the running sim with the aircraft loaded, and searchable at rank 1 for their domain queries.

## Install:

Easiest way is to prompt your agent: *"Install the xp-developer-kb 1.1.0 tgz"*

```sh
curl -LO https://github.com/stu-speed/xp-developer-kb-releases/releases/download/v1.1.0/xp-developer-kb-1.1.0.tgz
tar xf xp-developer-kb-1.1.0.tgz && cd xp-developer-kb-1.1.0
uv tool install xp_developer_kb-1.1.0-py3-none-any.whl
opencode mcp add xplane-kb --global -- xp-developer-kb mcp
```

The tgz carries everything: the wheel (bundle + shipped RAG index), the FlightProbe plugin, the readme, the [developer docs](docs/corpus.md), and [`install.txt`](install.txt) for the sim-side setup.

The KB tools work now. **For the live-sim `sim_*` tools**, deploy the
probe plugin on the SIM machine:

1. Copy `PI_FlightProbe.py` from the tgz **FLAT** into the sim's
   `Resources/plugins/PythonPlugins/` folder. One file — no config, no
   dependencies beyond XPPython3 itself.
2. Start X-Plane, or run `XPPython3 -> Reload Scripts` if the sim is up.
   The log line `[xp-flightprobe] UDP commands on *:49002` confirms the
   channel is live.
3. If the sim runs on another machine, point the tools at it before
   starting the session:

   ```sh
   XPFLIGHTPROBE_HOST=<sim host>     # default 127.0.0.1
   XPFLIGHTPROBE_PORT=49002
   XPFLIGHTPROBE_TOKEN=<matches the plugin's TOKEN, if set>
   XPFLIGHTPROBE_TIMEOUT_S=5
   ```

The defaults are trusted-LAN only — for anything else set the TOKEN
constant near the top of the plugin file BEFORE deploying (the sim
reads the file only at plugin load). Full details:
[`docs/flightprobe.md`](docs/flightprobe.md).

## Documentation:

The detail docs ship in the tgz and are published here for reading
without downloading:

- [`docs/corpus.md`](docs/corpus.md) — the full reference for the
  knowledge corpus: what the bundle contains layer by layer, how the
  MCP tools serve it, how `lint_code` checks generated plugins, how
  retrieval works, and how the corpus is built.
- [`docs/flightprobe.md`](docs/flightprobe.md) — the full reference for
  the live-sim instrument: the FlightProbe plugin, the `sim_*` tools,
  and the raw datagram protocol underneath.
- [`install.txt`](install.txt) — the sim-side setup notes: what the tgz
  carries, the FlightProbe deploy steps, and the `XPFLIGHTPROBE_*`
  environment variables.

## Dataset:

### SOURCES

- Laminar's dataref master list (developer.x-plane.com): the complete datarefs layer, parsed row-for-row, no LLM.
- XPPython3 v4 (xppython3.readthedocs.io / pbuckner/x-plane_plugins): the full prose docs (verbatim, @pbuckner permission), the complete `xp.*` bindings reference, and 80 demo plugins carried verbatim (MIT).
- X-Friese/FlyWithLua (GitHub): the repo's documentation, and 117 example scripts cited by pinned link (no Lua text shipped).
- X-Plane/XLua (GitHub, MIT): XLua's full SDK documentation.
- developer.x-plane.com SDK technical articles (14): link-only cards — title, canonical URL, corpus cross-references; the unlicensed article prose stays at the source.
- Hand-written curated layer: human-verified, CC-BY-4.0.
- Not shipped: Laminar's C SDK reference (740 API entities) and technical article prose — unlicensed; the C-facing knowledge reaches consumers only distilled inside the bridges.

### COUNTS (Guns. Lots of guns.)

- Datarefs: 6,216 master-list rows (6,188 unique paths) in 119 namespace tables — name, type, access, units, first version, platform, accessor note for every row.
- API methods: 658 `xp.*` binding pages (every documented function, constant, and type, full signature) plus 28 module guides.
- Doc guides: 218 — 135 XPPython3 prose pages (author-granted, verbatim), 69 XLua SDK pages (MIT), 14 Laminar article link cards.
- Examples: 197 working plugins — 80 XPPython3 demos verbatim (MIT), 117 FlyWithLua scripts by pinned link — each cross-linked to every API and dataref its code uses.
- Curated: 43 concepts (17 patterns, 7 cross-host bridges, 13 canonical definitions, and the live-verified layer — the aircraft family plus the time/weather guide).
- Total: 1,654 shipped concepts; 341-test gate.

## What's new in 1.1.0 (2026-11-29):

- **The FlightProbe ships with the wheel** (`PI_FlightProbe.py`, flat-deployed into `Resources/plugins/PythonPlugins`): a UDP-commanded probe on the sim host that adds the eleven `sim_*` tools to the same MCP server — auto-typed everywhere (no int/float argument anywhere; the plugin dispatches each getter/setter from the dataref's own type bitfield), altitude always feet, errors always descriptive.
- **Time and weather through the official updateFlight API** (`sim_time`, `sim_weather`): presets, real-weather (METAR) switching, custom definitions at the aircraft's position, UTC/local clock forms — with the verified truths recorded (only `zulu_time_sec` moves the clock; a re-fired update is a second reload).
- **The placement trio** — `sim_locate` (ramp start needs BOTH `airport_id` and the airport's ramp string), `sim_cruise` (the init arrives at speed, the arrival is frozen so there is no spawn-stall fall, the autopilot is engaged while frozen, unfreeze last, `servos_on` verified with re-engage on drop), `sim_place` (move the current flight, terrain Y-probe on the surface).
- **The live-verified aircraft family** lands: each aircraft's own namespace was extracted from its XLua scripts, then every curated path was resolved live in the running sim with the aircraft loaded — c172 (20/20), Baron 58 (39+8), 737-800 (102), A330-300 (62, zero misses).
- **`read_concept` filtered queries** — on the big reference pages (the dataref tables, the per-aircraft sets) pass a query and the reply is only the matching lines with their section headers.
- **The shipped search index is published over the exact bundle it ships with** — the dense pool matches the wheel's corpus, so the curated concepts surface properly in hybrid search.

## What's new in 1.0.2 (2026-11-18):

- **Project mounts: your own project's knowledge joins the session.** Launch
  a session from a directory whose design notes are an OKF bundle (the
  bundle at `specs/`, or the bundle root itself) and the server discovers
  it at spawn, checks it for conformance, and mounts it beside the corpus
  — zero wiring, nothing copied into the knowledge base. It covers both
  launch geometries (a session started inside the bundle walks upward for
  it; the served shape — project root as cwd, bundle one level down —
  uses the immediate-children scan). The mount is namespaced by the
  project directory name, so its concepts read as
  `<project>/<concept-id>` and `search_knowledge` appends its matches
  after the corpus's own. The separation is deliberate: mount hits are
  ranked within their own bundle's scale and never numerically merged
  with the corpus's, and a mount never joins the code-usage lint
  universe — a project's own prose cannot bless an invented `xp.*` name
  or dataref path. A non-conformant bundle is refused with a message on
  stderr rather than served, and no bundle simply means corpus-only.
  The gate is strict: the bundle must load whole, so a concept that lost
  its required `type` — or any stray markdown file — makes the project
  invalid and it is *not* included, with the reason on stderr. No silent
  partial mounts. Keep an OKF conformance sweep in your project's own
  build (e.g. `make check` running okflib's `validate()` over `specs/`)
  so a broken bundle fails your make before it can fail the mount.
  Like every bundle-derived signal, the mount is read at spawn.
- **Usage is per-dataref and language-weighted.** The ~400 datarefs the
  corpus's example code actually uses have their own
  `datarefs/used/<name>` pages, each carrying the master-list row and
  its `Used in examples` section grouped `Python:` / `Lua:` / `C:`
  (Python first). A Python host's `xp.*` calls link the served
  per-method binding pages (`xppython3-sdkapi/*`) instead of the C
  `sdk-api` reference (provenance-only, not published here). At
  retrieval time, usage-matched language boosts those pages and
  exclusively-other-language usage demotes them — scoped to the
  datarefs and sdk-api layers only; curated concepts, patterns, and
  bridges are host-agnostic and never weighted.
- **Explicit language tags** on every example concept (python / lua /
  c) — language is on the concept, not just in the layer name.
- **RAG doc identity is the bundle-relative path** — same-named files
  in different subdirectories no longer silently delete each other's
  chunks; incremental sync re-embeds exactly what changed.
- **Builds never encode locally**: an unreachable embedding server
  fails the build loudly instead of downgrading to slow in-process
  encoding; builds refuse a plain-HTTP WAN embedding URL (payloads
  travel only over the encrypted transport).

## License:

Pipeline code **Apache-2.0**; knowledge-corpus content **CC-BY-4.0** (both texts ship in the wheel). Third-party content rides on per-source clearance, documented in the shipped `ATTRIBUTION.md`.
