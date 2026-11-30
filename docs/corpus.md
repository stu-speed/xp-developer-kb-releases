# The corpus — the full reference

This is the developer doc for the knowledge corpus itself: what the
bundle contains layer by layer, how the MCP tools serve it, how
`lint_code` checks generated plugins, how retrieval works, and how the
corpus is built. The README stays high level; this doc carries the
detail. The design records are the specs (`specs/` — start at
`DesignOverview.md`); on any conflict, the spec wins.

- What it is: an [Open Knowledge Format](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf)
  bundle (via [okflib](https://github.com/gwenlake/okflib)) — a
  directory of markdown concepts with YAML frontmatter (trust signals,
  provenance links, staleness dates) cross-linked into a knowledge
  graph — served over MCP, with `lint_code` riding the same connection.

## The layers

```
patterns/dataref-lookup-once      the review checklist (curated)
bridges/flight-loops              same operation, four hosts
concepts/dataref                  canonical terms
datarefs/sim-flightmodel2-gear    5688 datarefs, namespace-grouped
sdk-api/xplmsetgraphicsstate      one concept per C SDK entity
xppython3-sdkapi/finddataref      one concept per Python binding
examples-xppython3/xppython3-demos/...  working code, linked to what it uses
corpus-card                       what this covers, fetched when
```

| Prefix | Contents |
|---|---|
| `concepts/` | Canonical definitions: the dataref model, each of the four hosts (`xppython3`, `flywithlua`, `xlua`), core terminology. |
| `patterns/` | The rules plugin code must follow — right vs wrong snippets side by side, encoding the mistakes AI-generated plugins actually make. |
| `bridges/` | **Porting aids.** One operation at a time (lookup, read/write, flight loops, menus, logging, lifecycle) shown in all four hosts side by side, so a sample written for one host can be translated into another — and the translator can check what changes and what doesn't. |
| `datarefs/` | The complete dataref master list, parsed row-for-row into namespace tables (`datarefs/sim-flightmodel2-gear`, …). No LLM anywhere in this layer. |
| `sdk-api/`, `xppython3-sdkapi/` | The C SDK reference and the Python bindings reference — parsed deterministically, one concept per entity. No LLM here either. The C pages are fetched for provenance and the bridges' contrast, but **never shipped** (owner policy, 2026-11-12: XPPython3 first, C reference-only). |
| `examples-xppython3/`, `examples-flywithlua/` | Every registered example code base, split per host language (owner decision, 2026-11-13) — parsed deterministically, one concept per file. |
| `guides/`, `xppython3/`, `flywithlua/` | Doc-derived prose **distills** of usage/development guides. **Not built by default**: they come only from the exceptional, owner-issued LLM ingest (`make help` → `corpus-ingest`). NB: this is the prose layer name — the XPPython3 *bindings reference* above (`xppython3-sdkapi/`) is a different, always-built layer. |
| `sdk-general/` | Laminar's 14 SDK technical articles as **link-only cards** (title, canonical developer.x-plane.com URL, cross-references to where the corpus distills the topic). The unlicensed article prose stays at the source — links and titles are facts (owner decision, 2026-11-13). |
| `corpus-card` | The vintage card: what the bundle covers and when it was assembled. |

The server's instruction brief (sent with the MCP handshake) names the
layers present and what each curated layer means — an agent connecting
to `xplane-kb` sees it before its first search.

## The dataref master list — provenance

Every one of the **5688 datarefs the build registers**, deterministically
parsed into namespace tables (no LLM, no drift). The source is the
**shipped `dataRefs.txt` of the configured X-Plane install** — the
per-build registry the sim regenerates at every launch. This corpus was
built from the current install, **X-Plane 12.4.4-r2** (log.txt: build
124419, `e8642cec`; the file's own header: build 1210, stamped
Nov 9 2026).

developer.x-plane.com's web master list (`datarefs.json`, annotated up
to **12.9.9**, beta-era entries included) only **enriches** the rows —
per-entry `version_min`/`version_max`, replacements, status. Its rows
the shipped build lacks are **docs ghosts: dropped (528 this build),
never served** — 6,216 web leaves − 5,688 shipped rows = the 528 the
generated concepts record.

Dataref concepts carry `stale_after` = fetch date + 120 days; the
corpus card states every family's fetch date. After an X-Plane
release: `make corpus-rebuild` (fetched families update), review the
diff, `make release` (`specs/DataSources.md`).

## The MCP tools

Four tools ride the same connection: `search_knowledge` (**hybrid
retrieval** — below), `read_concept`, `list_concepts`, and
**`lint_code`**. `read_concept` takes an optional `query`: a
case-insensitive regex whose matching lines ride back with their
section headers (a table row keeps its table) plus an omission note —
the greppable read for the big reference concepts; omit it for the
full text. Every generated concept carries `sources` back to its
origin; every example is **deterministically** cross-linked to the APIs
and datarefs its code actually calls. Retrieval quality is a regression
test (the golden query suite), XPLM coverage is a verified claim (every
documented symbol must appear), and dataref tables are checked against
the master list row-for-row.

## How `lint_code` checks generated plugins (XPPython3)

`lint_code` is the post-hoc attester the KB spec prescribes for agent
output: a deterministic, no-LLM walk over the *generated* code (stdlib
`ast` for Python, `luaparser` for Lua — a base dependency, no extra
needed), returning structured findings — each one naming the corpus
concept that explains the rule — rather than trusting the model's claim
of correctness. Lua additionally gets a regex trap layer (`os.execute`,
`io.popen`). Reports are deterministic: the same code always yields the
same findings.

It does two kinds of checking: the **pattern rules** (below), and —
when running with the corpus at hand, which the MCP server always
supplies — **usage validation against the corpus itself** (also
below). Every finding cites the concept that explains the rule. The
brief instructs every connected agent to run it on plugin code before
finishing.

The Python rules come in two families:

**The plugin contract** (from `xppython3-docs/development-skeleton`) —
enforced whenever the file declares a `PythonInterface` class or an
`XPlugin*` method, so snippet linting stays quiet:

- `pythoninterface-missing` — no/renamed `PythonInterface`, or missing
  `XPluginStart`/`XPluginEnable` ("that's how we get the plugin's
  entry point").
- `start-must-return-triple` — `XPluginStart` must return (name,
  signature, description), all three.
- `enable-must-return-one` — `XPluginEnable` must return an int.
  Returning `None` (no return, bare `return`) fails the enable
  silently: *"If you don't return 1, we'll assume the worse and never
  speak with you again."*

**The gotcha series** (upstream guides + curated patterns; severity
`error` unless noted):

| rule | source concept | catches |
|---|---|---|
| `widget-geometry-inverted` | `patterns/widget-screen-coordinates` | `top < bottom` or `left > right` — X-Plane widget boxes are y-UP (origin bottom-left); the classic web-toolkit muscle-memory bug |
| `flight-loop-return-kills` | `patterns/flight-loop-return-interval` | `return 0/0.0`, a bare `return`, or no return at all in a flight-loop callback — the loop dies silently ("never call me again") |
| `dataref-lookup-per-frame` | `patterns/dataref-lookup-once` | `xp.findDataRef` inside a flight-loop callback — look up once, reuse the handle |
| `write-without-cancheck` | `patterns/dataref-lookup-once` | a dataref write with no `xp.canWriteDataRef` guard in the same callback |
| `module-scope-work` | `concepts/plugin-lifecycle` | `xp.*` calls at import time instead of inside callbacks |
| `deprecated-weather-dataref` (warn) | `patterns/weather-datarefs-xp12` | flat `sim/weather/*` datarefs — XP12 splits weather into `sim/weather/aircraft/*` (read-only) and `sim/weather/region/*` (writeable) |
| `subprocess-sys-executable` | `xppython3-docs/development-multiprocessing` | `sys.executable` *is* the X-Plane binary inside the sim; `multiprocessing.Process` without `set_executable` |
| `register-refcon-fresh-object` (warn) | `xppython3-docs/development-callbacks` | a fresh mutable literal as refCon — the register/unregister pair must share one object or the sim crashes |
| `self-in-registration` (warn) | `xppython3-docs/development-changesfromp2` | the deprecated `self`-first registration prefix |
| `lifecycle-pairing` | `patterns/lifecycle-pairing` | Start without Stop (error), Enable without Disable (warn) |
| `enable-loop-leak` | `patterns/lifecycle-pairing` | an Enable-created flight loop with no `destroyFlightLoop` in Disable — `scheduleFlightLoop(id, 0.0)` only deactivates ("remains registered"); create-once-and-deactivate is the other valid idiom, mixing them leaks per enable cycle |

**The corpus-validated usage series** — when the linter runs with the
corpus at hand (the MCP server feeds it its own bundle), code is
checked against the corpus itself, not just the rule list. The
hallucination case this closes: the model's most characteristic
failure is inventing an API name or a dataref path, which the pattern
rules pass silently:

| rule | source concept | catches |
|---|---|---|
| `xp-name-unknown` | `concepts/xppython3` | an `xp.<name>` attribute that no `xppython3-sdkapi` binding page defines — hallucinated API or typo. Case-folded matching (`xp.WidgetClass_Caption` ↔ the `widgetclass-caption` binding) |
| `dataref-unknown` | `concepts/dataref` | a `sim/...` string literal missing from the datarefs master list — the finding comes with the pointer to the exact name, type, units, and version in the datarefs layer |

Without the corpus context these two rules stay silent, so the checker
degrades gracefully to the pattern series.

Every rule is a parametrized case in `tests/test_lint.py` (the
suite-is-the-linter rule applied to itself), and the series was
derived from the upstream docs' own stated contracts — the field case
that motivated it: a plugin whose `XPluginEnable` returned nothing,
which lint used to pass as "clean".

## The RAG layer (hybrid retrieval, engine included, index built locally)

The wheel ships the **engine** for a second retrieval surface over the
corpus: dense FAISS + SQLite FTS5 BM25, fused with reciprocal rank
fusion, optionally reranked by an ONNX cross-encoder. The **index never
ships** — it is built on your machine from the bundle (and your own
documents), so no third-party content ever leaves the workspace
(license posture below).

The local-build design stays the default. For a **published** variant,
`xp-developer-kb rag publish` (`make rag` — **slow**: it embeds every
chunk in the cleared set) builds the cleared-subset index under
`var/rag-publishable/` and stages it into the package
(`src/xpdeveloperkb/ragindex/`); `make package` then ships it inside
the **single wheel** — a fully functional RAG, all document embeddings
included. Consumers configure only the query embedding model (named in
the shipped `ATTRIBUTION.md`). The index build stays a separate step
because it needs an embedding backend, which the keyless
`make package` can never require; without a staged index the wheel is
unchanged (`specs/RagLayer.md`).

### How `search_knowledge` looks things up (hybrid retrieval)

The MCP search tool is **hybrid**: it fuses two independent signals and
returns concept-level results (owner decision, 2026-11-13;
`xpdeveloperkb/agentsearch.py`). The two sides are the corpus's two
standard artifacts: the **KB bundle** (the served concept corpus —
curated patterns, bridges, concepts, the deterministic reference and
example layers) and the **RAG index** (the shipped `ragindex/` — the
same concepts, chunked and embedded for dense retrieval):

1. **Lexical pool** — BM25 over the **KB bundle** (exact identifiers
   match here: `wind_now_speed_msc`, `Property_CaptionLit`).
2. **Semantic pool** — the query is embedded (the model the RAG index
   records; LM Studio server with a local fastembed fallback) and
   searched against the **RAG index**'s FAISS vectors, FTS5 keyword
   signal included, one global chunk-level reciprocal-rank fusion
   (k=60), then chunk hits grouped to their KB concepts.
3. The two concept rankings fuse with **weighted RRF**: the KB
   bundle's lexical signal is **primary (weight 1.0)**, the RAG index's
   semantic signal **secondary (weight 0.5)** — the best-practice
   hybrid shape for an identifier-heavy corpus, tuned over the golden
   suite (ties broken by signal count, then best rank).
4. **Language heat** — a query naming a host language lifts that
   host's example layer (×1.5) and sinks **every layer of the other
   host** (×0.35 — examples *and* reference pages: an XLua reference
   page must not lead an XPPython3 task). The heat is set by the first
   mention, **persists over later queries that name no language**,
   decays after 15 minutes, and a mention of the other language
   re-heats the other way. The boost is a preference among examples,
   not a lift above curated content, and never touches the named
   host's own reference layers.
5. **Rerank** — a cross-encoder stage is wired in but measured **off by
   default** (ms-marco-MiniLM shuffled API-sibling pages on the served
   corpus: 2/5 paraphrase probes better, 3 worse; `config.toml`
   documents the decision — flipping it on or swapping in a stronger
   reranker model is a config change, not code).

Degradation is the contract: whenever the dense side is unavailable (no
shipped index, embedder unreachable, model/index mismatch), the search
falls back to the BM25-only floor — never an error, and the mode is
visible in the golden suite's report. The golden query suite runs this
same hybrid path offline (local fastembed backend) as a retrieval
regression test, so a corpus change that quietly breaks findability
fails `make check` instead of shipping. The one-off alternative —
retuning concept titles per observed phrasing — was tried and removed
again the same day: the semantic layer made it unnecessary.

### What the scores mean (and when they say "bad")

Agents see a **0–100 relevance** number, never a raw negative score
(a negative cross-encoder logit read as a malfunction once cost a
session its trust in the tool). Each regime presents honestly:

- **rerank logits**: `sigmoid(logit)` ×100 — the trained relevance
  probability; 50 = borderline, so an all-weak set reads all-weak.
- **fusion / BM25 scores**: relative strength vs the top hit (they
  carry no absolute magnitude).

The absolute verdict is separate: each query carries its best honest
signal (top dense cosine, or the rerank probability), and when
*everything* is genuinely weak the answer leads with
**"weak matches overall — rephrase or search by API name"** instead of
dressing the results up. Deliberately off-corpus golden probes ("what
is the capital of France"…) pin this contract: the measured cosine gap
(real goldens 0.63+, off-corpus probes <0.56) sets the bar, and any
real golden that ever gets flagged weak fails the suite too.

### What the index contains

`rag build` indexes **exactly what the bundle serves over MCP** — the
same concepts, one chunk per concept section with its frontmatter
lead-in (title · type · tags), so both retrieval surfaces see the same
knowledge:

| In the index | Layers |
|---|---|
| ✅ Curated rules | `patterns/`, `bridges/`, `concepts/` — every rule, right/wrong snippets |
| ✅ XPPython3 API reference | `xppython3-sdkapi/` — the full XPPython3 v4 bindings reference (every `xp.*` function, one page each), parsed from upstream |
| ✅ XPPython3 upstream prose | `xppython3-docs/` — the usage + development guides (120 rst pages) carried **verbatim** from the author's repo (commit-pinned), cleared by the author grant (owner-reported, 2026-11-12) — the full XPPython3 documentation set ships: bindings reference + prose |
| ✅ Deterministic references | `datarefs/` (all 5688, split by header-carrying row-groups) — the C `sdk-api/` pages are fetched for provenance but never published (language policy) |
| ✅ Example code (as links + what it uses) | `examples-xppython3/` (verbatim Python demos), `examples-flywithlua/` (Lua, link-back) — the backlink layers |
| ✅ Publishable upstream docs | e.g. `xlua-api/` — XLua's full SDK docs, MIT-cleared |
| ✅ Laminar articles as links | `sdk-general/` — the 14 SDK technical articles as link-only cards (title + canonical URL; the unlicensed prose stays at the source) |
| ✅ **Your own documents** | anything `docs add`ed — PDFs, notes, CSVs, code (private, never committed) |
| ❌ Not indexed | the LLM-ingest **prose distill** layers (`guides/`, `xppython3/`, `flywithlua/` — note: that is the never-built prose layer name, **not** the bindings reference above, which is always included) until a gated run builds them; anything else on your machine that you haven't `docs add`ed |

Retrieved blocks carry layer/title/tags provenance, so answers can
cite where each chunk came from — corpus concept or your own document.

```sh
xp-developer-kb rag build            # index every bundle layer (needs an embedding backend)
xp-developer-kb rag query "how do timers actually work"
xp-developer-kb docs add paper.pdf --description "vendor notes"   # your own files
xp-developer-kb docs list
xp-developer-kb docs forget paper.pdf
```

Configuration, the docs-rag way in TOML: the tracked **`config.toml`**
(safe defaults) overlaid by the gitignored **`config.private.toml`**
(real endpoint/token), with `KBLIB_RAG_*` environment variables
winning over both. Any OpenAI-wire embedding server works (LM Studio
`http://localhost:1234/v1`), with fastembed as the offline fallback
backend. `make corpus-rag` runs the build stage. The user documents
live under `var/documents/` and never enter the bundle — if something
proves corpus-worthy, promote it through a corpus channel
(`specs/RagLayer.md`).

**Paste-ready prompts** (tell an OpenCode session — this is all it
takes; the server instructions tell the agent what each phrase
resolves to):

```
Add my.pdf to xplane-kb docs
```

```
Add my-script.py to xplane-kb examples
```

```
Add https://github.com/me/my-xplane-scripts to xplane-kb examples
```

(`docs` works from an installed wheel anywhere; `examples` additions
run in the repository checkout — the build is dev-only.)

What the agent runs (manual equivalent):

```sh
$HOME/.local/bin/xp-developer-kb docs add my.pdf --description "..."
$HOME/.local/bin/xp-developer-kb rag query "..."
```

```sh
xp-developer-kb codebase add my-script "$PWD/my-script.py"   # one file
xp-developer-kb codebase add my-scripts /home/me/my-xplane-scripts
xp-developer-kb codebase add my-scripts https://github.com/me/my-xplane-scripts
make corpus-rebuild    # regenerates examples-xppython3/ and examples-flywithlua/ with backlinks
```

### Private projects

Drop a project checkout into
`var/raw-private/<project>/` (lower-kebab name) and
`make corpus-rebuild-private` injects it — code into
`examples-xppython3-private/` / `examples-flywithlua-private/`
(verbatim, auto-linked like the public examples), markdown docs into
`documents-private/`. The tree's presence is the whole registration:
no registry entry, no path, and no project name ever reaches a
committed file — the directory lives inside the gitignored `var/`
working area, and **nothing private goes to GitHub**. Two surfaces —
public first, private additive, **separate locations**: `var/bundle`
stays **public-only by construction**, and a private build starts from
it and derives `var/bundle-private` — the **local integrated surface**:
dev serving of that copy, the linking backlinks written onto it
(public API/dataref pages list private examples there), the lint
name-universe, and the local combined index
(`make corpus-rag-private` → `var/rag`, public + private). **The
package is the public dist**: the wheel and its publishable RAG index
carry no private concept and no private reference — nothing is
stripped, because public artifacts derive from the public-only bundle
(`policy.assert_public` + `policy.assert_no_private_backlinks` are
loud backstops for a polluted public bundle). The private build is
**opt-in, never the default**: `make corpus-rebuild-private` for a
fresh pass (public rebuild + derivation), `make corpus-private` to
re-derive after private-tree edits. Private content is searchable the
moment the private pass runs (BM25); the dense side picks it up on the
next `make corpus-rag-private`.

Inside this repo, the OpenCode wiring is **`xplane-kb-private`** (the
repo `.venv` binary, serving the private surface). **One KB server is
wired at a time** — the private surface is the default; to browse the
release wheel instead, swap the `mcp.servers` entry in `opencode.json`
for the installed public release. The server's own MCP instructions
stamp which surface they serve (release vs local), so sessions can
tell them apart. Plain browsing also works:

```sh
poetry run okflib -C var/bundle view      # interactive graph in a browser
poetry run okflib -C var/bundle query "gear dataref"
```

## Building the corpus

The standard build is deterministic — no keys, no LLM, no network
beyond the upstream sources:

```sh
make install          # Poetry .venv (WSL)
make corpus-rebuild   # fetch -> format -> process -> gen -> linking -> assemble
make corpus-validate  # conformance + golden queries + coverage
```

Its stages, if you want them individually:

```sh
make corpus-fetch     # all sources (including codebase registries) -> var/sources/raw
make corpus-format    # markdown/rst/code wrappers
make corpus-process   # split SDK references: one file per API entity
make corpus-gen       # dataref layer + both SDK layers + examples (deterministic)
make corpus-examples  # example code -> API/dataref backlinks
make corpus-rag       # the hybrid index over the bundle (needs the embedding backend)
make release          # corpus-rebuild + gate + wheel (no key needed)
```

The RAG index is deliberately **outside** `corpus-rebuild` too (like
the LLM ingest): the standard build stays keyless and network-free;
`corpus-rag` talks to your embedding server.

The LLM ingest is deliberately **outside** the standard build
(owner decision: code and datarefs refresh every build, curated docs
stay stable). It exists as an exceptional run:

```sh
make corpus-sample    # ONE file per family -> var/sample-bundle (review!)
make corpus-ingest    # GATED: needs --approve AND a key after that review
```

Ingestion is gated (owner, 2026-11-09): `sample` translates one
representative file per family into `var/sample-bundle` for review;
`ingest` refuses to run without `--approve`; the ingest model was
decided by A/B: `glm-5.3` (full; Flash writes monoliths).

### Anthropic setup (only for that exceptional run)

The LLM pass needs an Anthropic key in the `ANTHROPIC_API_KEY`
environment variable (any Anthropic-compatible key — e.g. the OpenCode
console key):

```sh
ANTHROPIC_API_KEY=sk-... make corpus-ingest       # one run
# or export it first for a working session: export ANTHROPIC_API_KEY=sk-...
```

The key lives only in the environment — the config file never carries
secret values.

`ANTHROPIC_BASE_URL` redirects the calls to any Anthropic-compatible
gateway (LiteLLM, a corporate proxy, an OpenCode plan). Every run
starts with a 1-token **preflight** that validates the key, the model
and the endpoint — a ~335-file run fails in seconds with the API's own
message (plus the endpoint's available model IDs on a bad model)
instead of an hour in.

### The config file: endpoint, model, headers

The run is config-driven, the docs-rag way: the tracked
**`config.toml`** carries safe defaults and documented profiles
(Anthropic direct, the OpenCode Go plan, a local LM Studio) for the
gated `[ingest]` pass, plus the `[rag]` defaults; the gitignored
**`config.private.toml`** carries the private values (real endpoint,
token, header overrides) and is deep-merged over it. Environment
variables (`ANTHROPIC_BASE_URL`, `KBLIB_MODEL`, `KBLIB_RAG_*`)
override per setting; the files fill whatever the environment leaves.

Example — driving the ingest off an OpenCode **Go** plan (verified
live; `x-opencode-session` is mandatory on those endpoints): the
values live in `config.private.toml`, the profile docs in
`config.toml`:

```toml
# config.private.toml (gitignored overlay)
[ingest]
base_url = "https://opencode.ai/inference/go/anthropic"
model = "glm-5.3-flash"

[ingest.headers]
x-opencode-session = "xp-developer-kb-ingest"
```

The Go path bills the plan's allowance (`billing_source: go-plus`),
not a pay-as-you-go balance — about $0.50 of the $180 monthly
allowance for the whole corpus at Flash pricing.

### Anthropic model choice

`KBLIB_MODEL=claude-haiku-5-5` for the bulk pass — the whole corpus
ingests for well under $1; `claude-sonnet-5-5` for a higher-quality
pass at roughly 20x the cost.

### Adding publishable docs (license-cleared, attribution automatic)

Sources whose license permits verbatim redistribution (MIT-family —
verified per repo) enter through a second registry table; the build
fetches the selected paths from the GitHub repo every run, pins the
commit, and stamps attribution mechanically (every concept carries
`license:` + a commit-pinned source link, and the repo's license text
ships as a concept):

```toml
[[docs]]
name = "xlua-api"                      # -> becomes the layer: xlua-api/
repo = "X-Plane/XLua"                  # github repo as source
path = "SDK/Documentation/xlua"        # the selection ("." = repo root)
license = "MIT"                        # required: MIT-family or BSL-1.0
```

`make corpus-rebuild` then generates the layer; remove the entry and
the layer vanishes on the next rebuild. Sources without a license that
permits verbatim redistribution are refused here by design — Laminar's
web prose entirely; XPPython3 only has the author's RAG-scoped grant
(2026-11-12), so it stays out of this published-corpus table too
(`specs/CurationPolicy.md`, `specs/DataSources.md`).

### Adding example code (yours or any repo)

All example code enters through one registry: `sources.toml` in the
repository root. The two built-in code families (FlyWithLua scripts,
XPPython3 demo plugins) are ordinary entries there, and you add yours
the same way:

```sh
xp-developer-kb codebase add my-examples https://github.com/me/my-xplane-scripts
#   …or point at a local folder:
xp-developer-kb codebase add my-examples /home/me/my-xplane-scripts
#   …or a single file (an explicit selection - no suffix/pattern filtering):
xp-developer-kb codebase add my-snippet "$PWD/my-script.py"

xp-developer-kb codebase _list      # what's registered
xp-developer-kb codebase remove my-examples
```

```toml
[[codebase]]
name = "my-examples"
location = "git+https://github.com/me/my-xplane-scripts"   # or a folder path, or a single file
pattern = ""                      # optional regex over relative paths
strip = ""                        # optional path prefix trimmed from ids
suffixes = [".py", ".lua", ".fwl", ".c", ".h", ".cpp", ".hpp"]
```

The standard build then consumes it exactly like every built-in source
through the same stages: `fetch` snapshots it (shallow git clone,
plain folder copy, or single-file snapshot — pattern/suffix rules
apply to git and folder locations; a single file is an explicit
selection and is kept as-is, sha256 recorded in the manifest, git
snapshots pinned with a `.gitcommit` marker), `format` wraps each file
in a language fence, and `gen` emits one example concept per file
under `examples-xppython3/<name>/…` or `examples-flywithlua/<name>/…`
(split per host language) — git sources **link back to the code**
(commit-pinned GitHub URL, no third-party code in the wheel), local
sources (your own code) stay verbatim. `linking` then scans every
concept for the APIs and datarefs the code actually uses and writes
the backlinks both ways — it reads the workspace snapshot, so it works
the same for both shapes — and `datarefs/sim-flightmodel-position`
ends up listing the scripts that read it, while each script lists what
it demonstrates. No LLM, no gates, identical on every rebuild (a git
URL re-clones and the links re-pin, so the corpus follows upstream).

Documents are the RAG-track sibling of this pattern:
`xp-developer-kb docs add <files...>` (see "The RAG layer").

## License posture

- Pipeline code: **Apache-2.0** (`LICENSE`); the RAG engine (ported
  from the author's own `docs-rag`) is included in that.
- Curated corpus concepts: **CC-BY-4.0** (`LICENSE-CORPUS`) — reuse
  with attribution. The package's SPDX expression is
  `Apache-2.0 AND CC-BY-4.0`: code under Apache, the knowledge content
  under CC-BY.
- Generated concepts distill upstream material (mixed licenses); each
  carries `sources` links to its origin. Registered example code is
  **link-back by default** (commit-pinned, no third-party code in the
  wheel); sources whose license is verified to permit redistribution
  (MIT-family, e.g. the XPPython3 demos) carry their code verbatim
  with the attribution riding along — see `specs/CurationPolicy.md`.
- **XPPython3 — author permission granted (owner reports,
  2026-11-12):** the author of XPPython3 (`pbuckner/x-plane_plugins`)
  has permitted publishing **everything in that repo to the RAG**. The
  repo's docs and demo code were otherwise unlicensed; this grant is
  what allows XPPython3 material in a *published* (distributed) RAG
  index. Its scope is the RAG — the wheel's corpus keeps its distill
  rule unless the owner extends it — and other unlicensed sources
  (Laminar's web prose) are not covered.
- **Distribution rule (owner, 2026-11-12):** the RAG publishes
  **everything cleared by license or permission** — the cleared set
  (curated layers, datarefs-as-facts, `sdk-api`, `xlua-api`,
  `cgunits`, `xppython3-sdkapi` + XPPython3 docs under the grant) is
  the default content of any distributed index, with the attribution
  artifacts (license texts, `_attribution` concepts, the grant record)
  riding along. Excluded: the article prose itself (the `sdk-general/`
  layer carries link-only cards since 2026-11-13) and user documents.
  The local-build design is unchanged until a publishable-index build
  mode lands (`specs/RagLayer.md`).
- The RAG layer's **local** index and your user documents never ship —
  workspace-only, gitignored, never in the wheel — so no third-party
  content is redistributed through them either. What *does* ship is
  the publishable cleared-subset index built by `make rag` (the
  single-wheel decision, 2026-11-12: it stages into the package and
  `make package` ships it — `specs/RagLayer.md`).
