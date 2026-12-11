# Tenderly Virtual Participant: Design Doc

**Proposal:** Tenderly for Canton: Transaction Simulation, Debugging, and SDLC Integration (RFP 20 / RFP 18)
**Target stack:** Canton 3.7.4 (open-source release, protocol version 36, Daml-LF 2.x)
**Status:** Design plus a working proof of concept (`canton-simulator-poc`)
**Updated:** 11 December 2026

---

## 1. Summary

**Simulation and the debugger this proposal commits to need no changes to the Daml compiler, Daml-LF, the Canton protocol, or the participant and synchronizer nodes.** The debugger is scoped to what Tenderly provides on EVM chains today: a call trace covering both ledger actions and **internal function calls**, each linked to its source definition, with decoded inputs and outputs, state changes, and errors pinned to the failing call. Line-by-line stepping, breakpoints and local-variable inspection are out of scope, because they would need new `damlc` debug output.

The engine already records the internal call tree (names, nesting, timing) for its profiler. Recording each internal call's **inputs and outputs** needs one small, opt-in engine addition: an observer at the two points in the Speedy interpreter where the profiler already fires (Section 10.4). Everything else runs on the unmodified 3.7.4 release.

A Canton participant processes a command in two steps:

1. It interprets the command with the Daml-LF engine, using its own contract store and package store.
2. It runs the protocol: confirmation request, mediator verdict and commit.

The Virtual Participant (VP) does step 1 only. It runs the same engine library, unmodified, and answers the engine's data requests from a snapshot taken through the Ledger API instead of from the participant's database. It never runs step 2, so it never touches the protocol.

We built a proof of concept to check this on today's stack:

- It compiles against the stock `canton-open-source-3.7.4.jar` and depends on nothing else. There is no fork, no patch and no extra build.
- It snapshots a live Canton 3.7.4 participant through the JSON Ledger API v2, runs commands offline, and compares the results with what the participant actually commits.
- **All 7 parity scenarios pass.** Successful transactions match node by node. Rejections produce the participant's exact error message, including authorization, precondition and visibility failures.
- **A warm simulation takes about 1 ms.** Section 6 has the results table.

Section 9 lists what we would like from Digital Asset. Section 10 defines the debugger scope and shows what the 3.7.4 compiler and engine already provide.

## 2. Where the boundary sits

```mermaid
flowchart LR
  subgraph Participant["Canton participant (unchanged)"]
    LAPI[Ledger API v2]
    CI["Command interpretation<br/>(Daml-LF engine)"]
    PROTO["Protocol: confirmation,<br/>mediator, commit"]
    STORE[(Contract & package stores)]
    LAPI --> CI --> PROTO
    CI <-->|contracts, packages, keys| STORE
  end

  subgraph VP["Tenderly Virtual Participant"]
    ING["Ingestion<br/>(read-only Ledger API client)"]
    SNAP[("Versioned snapshot<br/>ACS @ offset + packages")]
    ENG["Daml-LF engine<br/>(same library, unmodified)"]
    OVL["Overlay: candidate DARs,<br/>chained-scenario state, mocks"]
    OUT["Trace, diff, errors<br/>→ API / CLI / CI"]
    ING --> SNAP --> ENG
    OVL --> ENG
    ENG --> OUT
  end

  LAPI -. "GetActiveContracts (createdEventBlob), PackageService,<br/>UpdateService — CanReadAs only" .-> ING
```

The VP replaces only the store side of the engine's contract and package requests. Everything to the right of command interpretation is out of scope by design. Section 7 lists what that excludes and how each item is reported.

## 3. Engine integration

### 3.1 The engine API we use

The engine is `com.digitalasset.daml.lf.engine.Engine`, Apache-2.0, from `community/daml-lf/engine` in `digital-asset/canton`. The VP calls `Engine.submit` with the same parameters the participant's command interpreter uses:

| Parameter | What the VP passes | What the participant passes |
| --- | --- | --- |
| `packageMap` | Packages in the snapshot, plus any candidate DARs | Packages vetted on the participant |
| `packagePreference` | The user's chosen package for each package name (a candidate DAR when testing an upgrade) | Preferred packages for the submitters |
| `submitters` | `actAs` from the request | `actAs` |
| `cmds: ApiCommands` | Built from the Ledger API v2 command format (Create, Exercise, CreateAndExercise; ExerciseByKey is next) | Same |
| `ledgerEffectiveTime` | Snapshot time by default, or user-supplied for time-travel tests | Participant clock |
| `submissionSeed`, `participantId` | Simulation seed, a VP identifier | Random seed, the participant's ID |
| `contractIdVersion` | `ContractIdVersion.V1` | `V1` |
| `interpretationConfig` | `InterpretationConfig.V36` for PV 36, chosen from the synchronizer's protocol version recorded with the snapshot | The config for the synchronizer's protocol version |

The engine then asks for data. The VP answers each request as follows:

| Engine request (`Result.Need.*`) | VP answer | Participant equivalent |
| --- | --- | --- |
| `Package(id)` | Package from the snapshot or a candidate DAR | Package store |
| `Contract(cid)` | `FatContractInstance` from the snapshot, if a stakeholder is among the `actAs`/`readAs` parties. The hashing method comes from `CantonContractIdVersion`. | Contract store, with the same visibility rule |
| `Key(key, limit, token)` | Paged lookup in a key index built from the snapshot. This supports the non-unique key lookups present in 3.7. | Key lookup in the contract store |
| `ExternalCall(...)` | Recorded response or user mock; with neither, an explicit error | External call handler |
| `Prefetch`, `Interruption` | Resume immediately | Async prefetch, or a cooperative yield |

The POC driver is about 60 lines of `Simulator.scala`. It has the same shape as Canton's own `TestSubmissionService`, which drives the engine directly in Canton's integration tests. That is the precedent: driving the engine outside the participant is already an internal pattern.

### 3.2 Rendering

`Enricher.enrichVersionedTransaction` is the same component the Ledger API uses for verbose output. It adds record field names and type constructors. The POC renders values in the JSON Ledger API v2 encoding, so a simulated tree and a committed tree can be compared directly.

### 3.3 Debugging hooks already in the engine

- `EngineConfig.stackTraceMode`: Daml source locations in errors. The POC turns it on.
- `EngineConfig.profileDir`: the engine's built-in profiler. It records every call into a top-level Daml function, including internal ones, as a speedscope call tree with timing. The POC exposes it as `--profile-dir`.
- `EngineConfig.checkAuthorization = false`: interpretation without the authorization check. This is the basis for "authorization mocking". It is a supported engine flag; Canton's `TestSubmissionService` exposes it the same way.

## 4. Ingestion and snapshots

| Data | Ledger API v2 call | Notes |
| --- | --- | --- |
| Active contracts | `StateService.GetActiveContracts` with `include_created_event_blob`, at a chosen `active_at_offset` | `created_event_blob` is the participant's serialized `FatContractInstance`, the same bytes used for explicit disclosure. The VP decodes it with `ContractInstanceCoder.decodeFatContractInstance`, so contracts are bit-exact with no re-encoding. The POC does this. |
| Packages | `PackageService.ListPackages` / `GetPackage` | Package IDs are content hashes, so caching is safe. |
| Incremental updates | `UpdateService` from the snapshot offset | Advances a snapshot without a full ACS re-read (M2). |
| Protocol version and synchronizers | `StateService.GetConnectedSynchronizers`, plus synchronizer parameters | Selects the `InterpretationConfig` and records which synchronizer each contract is on. |

**Rights.** The VP needs only `CanReadAs` for the parties whose view is being simulated. It never needs `CanActAs` and never submits. A user can simulate as party P only with data that P can already read.

**Versioning.** A snapshot is identified by (participant, parties, offset, package set). Every simulation records the snapshot it ran against, so results reproduce. Historical offsets work down to the participant's pruning offset; below that, a snapshot exists only if the VP captured it earlier.

## 5. Features and the mechanism behind each

| Feature (proposal ref.) | Mechanism | In POC |
| --- | --- | --- |
| Simulate a command against real state (A1) | `Engine.submit` against a snapshot | ✅ |
| Readable trace (A1, A3) | Enriched transaction tree with inputs, fetches, created and archived contracts, and results | ✅ |
| Failure diagnosis (A2) | Engine error plus Daml stack trace (`stackTraceMode`); errors are identical to the participant's | ✅ |
| Replay a failed or committed command (A2) | Re-run the original command against the ACS at the offset just before it | ACS-at-offset ✅; command capture: M1 |
| Candidate packages and upgrade testing (A1, B2) | Add the candidate DAR to `packageMap` and prefer it in `packagePreference`. Nothing is uploaded or vetted anywhere. | M1 |
| Chained scenarios (A1) | Overlay store: step N's created and archived contracts update the snapshot for step N+1. Created contract IDs get suffixed in Canton's format so later steps can reference them. | M1 |
| Authorization mocking (A1) | `checkAuthorization = false`, with `actAs` set to any party | ✅ (scenario 08) |
| External calls | Replay recorded `externalCallResults` from committed exercise nodes, or user mocks | Explicit error: ✅; replay: M2 |
| CI integration (B1–B3) | The same request JSON as `submit-and-wait`; a CLI exit code from the result or a golden-trace diff | Request format ✅ |

## 6. Parity: method and POC results

**Method.** For each scenario, `scripts/parity.py`:

1. Snapshots the participant's ACS through the JSON Ledger API.
2. Simulates the command offline against that snapshot.
3. Submits the identical request to the participant.
4. Compares the two results.

**Pass criteria:**

- **Success:** the trees match node by node on kind, template, choice, consuming flag, acting parties, signatories, observers, arguments and results. Contract IDs present in the snapshot must match exactly. Contract IDs created by the transaction are compared by position, because the participant assigns their final suffix at commit.
- **Rejection:** the simulator's error must equal the participant's error cause, character for character.

**Results.** Local Canton 3.7.4 node (1 sequencer, 1 mediator, 1 participant), `CantonExamples.dar` from the release:

| Scenario | Simulator | Ledger | Parity | Cold (ms) | Warm (ms) |
| --- | --- | --- | --- | --- | --- |
| 01 create | success | success | PASS: 1 event identical | 591 | 0 |
| 02 exercise `Share` on existing contract | success | success | PASS: 2 events identical | 623 | 1 |
| 03 create-and-exercise `Call` (nested) | success | success | PASS: 3 events identical | 613 | 1 |
| 04 `ensure` violation | failure | failure | PASS: identical `DAML_FAILURE` | 596 | 0 |
| 05 missing authorization | failure | failure | PASS: identical `DAML_AUTHORIZATION_ERROR` | 594 | 0 |
| 06 contract not visible to submitter | failure | failure | PASS: identical `CONTRACT_NOT_FOUND` | 626 | 0 |
| 07 exercise `Transfer` (consuming) | success | success | PASS: 2 events identical | 691 | 1 |
| 08 what-if: authorization off | success | n/a | simulator-only | 613 | 1 |

"Cold" includes compiling the package to Speedy code, which is cached once per package. "Warm" is the median of 20 runs on a cached engine.

**Scaling the suite.** M1 needs ≥30 cases; M2 needs ≥80, all passing or documented. The corpus will add:

- contract keys (`ExerciseByKey` and paged non-unique lookups);
- interfaces;
- exceptions and rollback nodes;
- package upgrades;
- multi-party `readAs`;
- explicit disclosure;
- Splice/Amulet DARs against a LocalNet snapshot.

The suite runs in CI against every Canton release we support. A failure blocks the release of that engine version in the VP.

## 7. Fidelity boundary

The VP reproduces interpretation, which is where application-level failures occur. It does not reproduce these, and every result says so:

| Not simulated | Why | How it is surfaced |
| --- | --- | --- |
| Contention (the contract was archived in the meantime) | Depends on other submitters after the snapshot offset | The result shows its snapshot offset; the CLI can re-check inputs are still active |
| Confirmation and mediator verdicts | Other participants' validation, timeouts | Listed under `notSimulated` in every result |
| Topology and vetting on other participants | The VP sees only the submitter's view | Warns when a used package isn't known to be vetted by the counterparties' participants (from topology, M2) |
| Ledger time bounds and skew | Set at sequencing | Ledger time is an explicit input |
| Traffic and fees | Synchronizer-level accounting | Not in scope |

## 8. Security and privacy

- **Read-only rights.** The VP uses read-only Ledger API rights (`CanReadAs`) and never holds signing keys or `CanActAs`.
- **Hosted service.** Snapshots are encrypted at rest and scoped per tenant, and they contain only contracts the tenant's parties can already see.
- **Self-hosted.** The same engine and ingestion run inside the operator's environment, and no data leaves it.
- **Snapshot integrity.** The POC trusts its own snapshot and accepts contract IDs as given. Canton contract IDs commit to the contract's contents, so the product will check each snapshot contract against its ID before use. A tampered snapshot then can't produce a misleading result.

## 9. What we need from Digital Asset or core engineering

**Required for simulation:** nothing. Everything above uses public, Apache-2.0 code from the Canton release and the documented Ledger API v2.

**Requested for the debugger:** the opt-in call observer in Section 10.4, so internal function calls can show their inputs and outputs. Tenderly would write it, as a contribution under the interpreter team's review.

**Helpful, in order of value:**

1. **Engine artifacts per release.** Maven Central's `com.daml:daml-lf-engine_2.13` stops at a 3.4.0 snapshot from June 2025. Since the engine moved into the Canton repo, it ships only inside the release jar. We build against that jar, which works, but published per-release artifacts would make the dependency cleaner.
2. **Notice of engine API changes.** The `Result.Need` protocol is not a documented stable API. One example: `Need.Key` now does paged non-unique lookups. We absorb changes in an adapter layer, gated by the parity suite. A heads-up in release notes, or a line in the Daml-LF governance process, would help.
3. **A review of this boundary.** A DA engineer could confirm that interpretation parity, as defined in Section 6, is the right acceptance bar and that Section 7's list is complete.

## 10. Debugging: scope, and what the compiler gives us today

**Scope.** The debugger matches what Tenderly's transaction debugger provides on EVM chains:

- a **call trace**: every create, exercise, fetch and key lookup, nested as executed;
- **internal function calls** inside those actions (user helpers, `ensure`/`signatory`/`observer` evaluation, library calls), nested in the same trace, with their **inputs and outputs**;
- each call **linked to its source definition** (template or choice) in the verified Daml source;
- **decoded inputs and outputs** for every call;
- **state changes**: contracts created and archived, with their stakeholders;
- **errors pinned to the failing call**, with the participant's exact error and the authorization or visibility rule that failed;
- a **per-call execution profile**, standing in for gas.

**Out of scope:** stepping through Daml statements line by line, breakpoints inside a choice, and inspecting local variables by their source names. These are the features that would need new compiler output.

Mapping execution back to source is debug information, and it can only come from the compiler. We measured what `damlc` produces today with the POC's `DebugProbe` (`src/DebugProbe.scala`), run on `CantonExamples.dar` from the 3.7.4 release. Section 10.2 lists the gaps; Section 10.3 shows that none of them block the scope above.

### 10.1 What exists today

| Debug data | Where | Evidence |
| --- | --- | --- |
| **Source locations in the compiled package.** `ELocation(Location(package, module, definition, start, end))` nodes in Daml-LF | Inside the `.dalf`, so the package ID covers them and they are available from the ledger | 138 nodes in the main package. `damlc` compiles with GHC `debugLevel = 1` (`daml-opts/.../Options.hs`) and turns GHC `SourceNote` ticks into `ELocation` (`LFConversion.hs`, `convertExpr`). |
| **Source code** (`.daml`) | In the DAR next to the `.dalf`, but not on the ledger: `GetPackage` returns only the `.dalf` | All 9 modules present |
| **GHC `.hie` files**: typed source AST with spans and real identifier names | In the DAR | All 9 modules present. The format is GHC-version-specific binary. |
| **Runtime location tracking** | Speedy interpreter: `ELocation` compiles to `pushLocation`. The machine exposes `getLastLocation`, the continuation stack and the environment stack. | Present in the 3.7.4 jar. These are internal Scala APIs, not part of `Engine.submit`. |
| **Call-level profile** | `EngineConfig.profileDir`: a speedscope JSON call tree with timing for each transaction | Works through `Engine.submit` (POC `--profile-dir`) |
| **Failure trace** | `Error.Interpretation.transactionTrace` | Works; the POC appends it to errors |

### 10.2 What is missing, measured (affects stepping, not the call trace)

1. **Choice bodies carry no locations.** None of the DAR's 16 user-written choices (excluding the built-in `Archive`) has a single `ELocation` in its body, even after following the compiler-generated helpers the body is lifted into. `Swap.Accept` has two `fetch`es, two `assert`s and two `exercise`s across seven source lines, and compiles to zero locations. Locations survive only in `ensure`, `signatory`, `observer`, field selectors and top-level functions, not in the template and choice code a debugger most needs.
2. **Choice bodies are lifted into generated helpers.** A choice's update is `EApp(EVal(Swap:$$$$sc_Swap_10), self, this, arg)`. The real body lives in a compiler-generated top-level value, and nothing records that `$$$$sc_Swap_10` *is* `Swap.Accept`. The profiler shows the same names (`Iou:$$sc_Iou_4`), so its call tree can't be labelled with source names.
3. **Local variable names are lost.** In the compiled body, `iou2data` and `iou1data` become `ds`, `ds1`, … with no mapping back.
4. **The failure trace stops at the command.** It says "in create command Iou:Iou", with no source line, because ledger commands have no commit location. Only Daml Script supplies one.
5. **No Ledger API path to sources.** The ledger stores only the `.dalf`. Sources and `.hie` files exist only in the developer's DAR.

### 10.3 The committed debugger, built with no compiler change

| Feature | How it is built on today's stack | In POC |
| --- | --- | --- |
| Call trace (creates, exercises, fetches, key lookups, rollbacks) | The engine's transaction tree, enriched with field names | ✅ |
| Decoded inputs, outputs, signatories, observers, acting parties | `Enricher` output in the Ledger API JSON encoding | ✅ |
| State changes | Created and archived contracts from the tree, against the snapshot | ✅ |
| Error on the failing call, with the exact participant error | Engine error plus `transactionTrace`; identical to the ledger (Section 6) | ✅ |
| Authorization failures explained ("requires Bank, only Alice given") | Engine authorization error | ✅ |
| Call → source definition | Template and choice spans from the `.daml` and `.hie` files in the user's DAR, matched by module, template and choice name. The source is **verified** by checking that the DAR's `.dalf` hashes to the on-ledger package ID, like contract verification on Etherscan. | M1 |
| `ensure`, `signatory`, `observer` failures pinned to the exact line | The `ELocation`s `damlc` already emits for these | M1 |
| Internal function call tree | The engine profiler's open and close events: one per call into a top-level Daml function, nested, with timing. Merged into the ledger-action trace by position. | Raw profile ✅; merged trace: M1 |
| Internal call inputs and outputs | The call observer in Section 10.4 | Needs 10.4 |
| Per-call execution profile | The same profiler timings, with `$$sc_*` helpers relabelled to their choice through the template's choice table | Raw profile ✅; relabelling: M1 |

**Known limits, from 10.2.** Today's compiler output doesn't include the call-site line inside a choice (which `exercise` statement produced a child call), or the line of a failing `assert` inside a choice body. The trace places these at the right choice, shows the failure message, and highlights candidate lines found by matching the choice's source (for example the `exercise … Transfer` statements in the parent choice). Exact lines would need the compiler addition in 10.5. That is an improvement we can propose later, not a dependency.

### 10.4 Internal call inputs and outputs: one engine addition

**What exists.** With profiling on, the Speedy compiler labels every top-level definition, and the interpreter records an event when a labelled function is entered and when it returns. The POC's profile of scenario 03 (`results/profiles/`) shows the internal calls a single `CreateAndExercise` makes:

```
create @Iou:Iou
  ensures @Iou:Iou → Iou:$censure
  signatories @Iou:Iou → Iou:$csignatory2 → DA.Internal.Template.Functions:$ctoParties
  observers @Iou:Iou → Iou:$cobserver2 → …:$ctoParties1, DA.Internal.Prelude:++, <lambda>
exercise @Iou:Iou Call
  Iou:$$sc_Iou_4 → Iou:$$sc_Iou_6, Iou:$$sc_Iou_5
  create @Iou:GetCash → ensures, signatories, observers …
```

So names, nesting and timing are already available through the public `Engine` API. Generated names (`$c*`, `$$sc_*`) map back to source through the template and choice tables (Section 10.2). Local lambdas and `let`-bound functions are not labelled, so they appear only inside their enclosing function.

**What is missing.** The profiler stores only the label and a timestamp. The values are in the interpreter at that moment, but nothing outside the engine can read them:

- on entry, `Machine.enterApplication` (`Speedy.scala`, line 1064 in 3.7.4) has just set `this.actuals`, the call's arguments;
- on return, `KLeaveClosure.execute` (`Speedy.scala`, line 1681) receives `v`, the return value.

`Profile` is a `final` class with no callback, so this can't be done from outside.

**The addition.** An optional observer, passed in through `EngineConfig` like `profileDir`, called at those two points with the label, the arguments and the return value. Both points sit inside the existing `label != null` branch, which runs only when profiling is on, so participants pay nothing. The values are `SValue`s; the VP converts them with `toNormalizedValue`, or shows `<function>` for closures and typeclass dictionaries. This is roughly 20 lines in `community/daml-lf/interpreter`, with no compiler, Daml-LF or protocol change.

**Until it is merged** the VP can add the same observer to the stock release jar by bytecode instrumentation of those two methods, pinned per Canton release and gated by the parity suite. This works without a Canton change but depends on internals, so we treat it as a bridge, not the product.

### 10.5 Out of scope: statement-level debugging

Stepping, breakpoints and locals by source name would need two additions. We record them here so the boundary is clear; **the proposal does not depend on them.**

- **`damlc` debug info** (`sdk/compiler/damlc`): `ELocation` coverage for every statement in choice bodies; a map from generated definitions (`$$sc_*`) to their template and choice; and a map from `ds_n` binders to source names. To keep package IDs unchanged, this would go in a debug sidecar in the DAR, outside the hashed `.dalf`.
- **An engine hook** (`community/daml-lf/interpreter`): a no-op-by-default observer on Speedy's `pushLocation`, with read access to the current environment, so a debugger can pause at a location.

Neither would change the Daml-LF format, the protocol or participant behavior. If the community later wants statement-level debugging, Tenderly could contribute both under DA's language-team review, as separate work outside this grant.

## 11. Corrections to the proposal text

Writing this doc on the current stack surfaced two things the proposal should change:

- **Debugger scope.** The proposal should state that the debugger matches Tenderly's EVM transaction debugger: a call trace including internal function calls, source definitions, decoded inputs and outputs, state changes and errors (Section 10.3). Line-by-line stepping and breakpoints are not part of it, so the proposal needs no compiler work. The only engine work is the opt-in call observer in Section 10.4.
- **Contract keys.** The proposal defers them. The 3.7 engine already resolves keys through `Need.Key` with paged, non-unique lookups, and the VP's key index handles it. Keys therefore move into the M1/M2 parity corpus instead of being deferred.

## 12. Questions for engineering review

1. Is `TestSubmissionService` the right model, or would you rather we mirror `StoreBackedCommandInterpreter` exactly (for example, its prefetch and contract-authentication behavior)?
2. What is the supported way to authenticate a `FatContractInstance` against its contract ID outside the participant, so the VP can pass a real `idValidator` instead of accepting every ID?
3. Is there anything in PV 36 or 37 interpretation, beyond Section 7, that depends on participant-local state the Ledger API doesn't expose?
4. Would the interpreter team accept an opt-in call observer at the profiler's entry and exit points (Section 10.4), passed through `EngineConfig`? Is there a preferred shape for it?
5. Are `damlc` builds reproducible, i.e. does the same source with the same SDK always give the same package ID? Source verification (Section 10.3) relies on it for packages that are already deployed.

---

## Appendix: running the POC

```bash
# 1. Canton 3.7.4 open-source release (no other dependencies; Docker provides Java 21)
curl -LO https://github.com/digital-asset/canton/releases/download/v3.7.4/canton-open-source-3.7.4.tar.gz
tar xzf canton-open-source-3.7.4.tar.gz && export CANTON_HOME=$PWD/canton-open-source-3.7.4

# 2. Start a local participant + synchronizer (JSON Ledger API on :7575)
scripts/start-canton.sh &          # wait for SANDBOX-READY

# 3. Build against the release jar (it bundles scalac, the engine and circe)
scripts/build.sh

# 4. Run the parity suite (writes results/*.json and results/parity-report.json)
scripts/parity.py

# Or simulate any request by hand:
scripts/sim.sh simulate --dar /canton/dars/CantonExamples.dar \
  --acs results/07-transfer.acs.json --request results/07-transfer.request.json
```

| File | What it is |
| --- | --- |
| `src/Simulator.scala` | DAR loading, ACS decoding, JSON-to-LF command translation, the engine driver loop, and trace output |
| `src/DebugProbe.scala` | Measures the debug information in a DAR: `ELocation`s per definition and choice, plus shipped sources and `.hie` files |
| `scripts/parity.py` | Snapshot, simulate, submit, compare |
| `results/` | Every request, snapshot, simulated trace and committed transaction from the last run |
