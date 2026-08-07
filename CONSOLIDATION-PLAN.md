# Trellis — consolidation plan

Status: PROPOSAL (2026-08-07). Implement Phase 1 only; Phase 2 is recorded, not scheduled.

## What trellis is

The shared Holochain library layer that `vines`, `files`, `where` and `snapmail` sit on:
Rust zome utilities, the delivery and files protocols, and the TypeScript cell-proxy /
view-model framework. It ships **libraries and DNAs, not apps**.

It replaces three repos owned outside LRL — `ddd-mtl/zdk`, `ddd-mtl/delivery-zome`,
`ddd-mtl/lit-happ` — which today form a serial upgrade chain: every Holochain minor
requires a branch in each, in order, before Vines can move. Consolidating turns that into
one workspace with one gate.

It also absorbs the **library half of `lightningrodlabs/files`** (`dna/` +
`webcomponents/`, 8,370 lines) — see §3a. `lightningrodlabs/files` keeps `webapp/` and
`we-applet/` (2,380 lines) and becomes a standalone Moss Tool consuming trellis.

**Get commit access or a transfer from Damien before starting** for the three `ddd-mtl`
repos. He develops against them; a fork leaves him maintaining a fork of his own work.
This plan assumes that content arrives with his agreement. `files` is already LRL-owned
and needs no such arrangement.

## Design constraint

As simple as possible but no simpler. Two rules follow:

- **No directory taxonomy that has to be argued about.** All Rust in `crates/`, all TS in
  `packages/`. The lib-vs-zome distinction is already visible in each `Cargo.toml`'s
  `crate-type`; encoding it in the tree adds a rule someone must maintain.
- **Every deletion in §3 is justified by a named absent consumer.** If the implementing
  agent finds a consumer this plan missed, keep the item and say so in the PR — do not
  delete on the strength of this document.

---

## 1. Target structure

```
trellis/
├── CLAUDE.md                  # §5 — create verbatim
├── README.md                  # what each package is, one line each
├── Cargo.toml                 # workspace root
├── package.json               # npm workspace root; holds the `verify` gate
├── tsconfig.base.json
├── vitest.config.ts
├── flake.nix / flake.lock     # holonix main-0.7 — the only toolchain source
├── rustfmt.toml
├── crates/
│   ├── zome_utils/            # from zdk/crates/zome_utils   (+ zome_core folded in)
│   ├── zome_path/             # from zdk/crates/zome_path
│   ├── zome_signals/          # from zdk/crates/zome_signals
│   ├── time_indexing/         # from zdk/crates/time_indexing
│   ├── path_explorer/         # from zdk/zomes/path_explorer
│   ├── path_explorer_types/   # from zdk/zomes/path_explorer_types
│   ├── profiles_alt_coordinator/   # from zdk/zomes/profiles_alt_coordinator
│   ├── delivery_types/        # from delivery-zome/crates/delivery_types
│   ├── delivery_integrity/    # from delivery-zome/crates/delivery_integrity
│   ├── delivery_coordinator/  # from delivery-zome/crates/delivery_coordinator
│   ├── delivery_api/          # from delivery-zome/crates/delivery_api
│   ├── files/                 # from files/dna/zomes/files
│   ├── files_integrity/       # from files/dna/zomes/files_integrity
│   ├── tagging/               # from files/dna/zomes/tagging
│   ├── tagging_integrity/     # from files/dna/zomes/tagging_integrity
│   └── profiles_integrity/    # 1-line wrapper; must stay (see §3a)
├── packages/
│   ├── cell-proxy/            # from lit-happ/packages/cell-proxy
│   ├── lit-happ/              # from lit-happ/packages/lit-happ
│   ├── we-utils/              # from lit-happ/packages/we-utils
│   ├── profiles-dvm/          # from lit-happ/dvms/profiles
│   ├── path-explorer-dvm/     # from lit-happ/dvms/path-explorer
│   ├── delivery/              # from delivery-zome/webcomponents
│   └── files/                 # from files/webcomponents
├── dna/
│   └── files/workdir/         # from files/dna/workdir — packs artifacts/files.dna
├── playground/                # ONE minimal happ — the integration-test host (§4)
├── scripts/
│   ├── download-hc.sh         # vendored from hc-prebuilt, ~40 lines
│   └── gen-bindings.sh        # zits; drives the wire-contract gate (§4)
└── .github/workflows/ci.yml   # ONE workflow, runs `npm run verify`
```

npm packages publish as `@lightningrodlabs/<dir-name>`. Package names stay as they are —
renaming is churn with no gate behind it. `@ddd-qc/*` versions stay published and
unchanged; they are not deprecated as part of this work.

## 2. Crate and package inventory

Rust consumers, verified against `Cargo.toml`s on 2026-08-07:

| crate | used by | note |
|---|---|---|
| `zome_utils` | vines, files, delivery, where | **Trim.** 45 pub fns, ~13 used; take the union across consumers, delete the rest |
| `zome_path` | vines, files | 20 exports, 10 used by vines |
| `zome_signals` | vines, files, delivery | Cross-language protocol — see the wire gate in §4 |
| `time_indexing` | vines | Real algorithm; keep whole |
| `path_explorer{,_types}` | vines | Dev tool. Keep the crate; **vines should stop shipping it in its production DNA** (out of scope here) |
| `profiles_alt_coordinator` | vines, files | Fork of holochain-open-dev profiles |
| `delivery_{types,integrity,coordinator,api}` | files | Whole delivery protocol |
| `files{,_integrity}` | files.dna | 489 lines |
| `tagging{,_integrity}` | files.dna | 697 lines |

`hc_zome_profiles_integrity` stays an external git dep on
`holochain-open-dev/profiles` — it tracks upstream releases and is not in the cascade.

## 3a. The wrapper zomes — delete nine of them

`files/dna/zomes/` contains five crates that are entirely `extern crate X; pub use X::*;`:
`delivery` (3 lines), `delivery_integrity` (3), `path_explorer` (3), `profiles` (1),
`profiles_integrity` (1). Vines has the same shape in `dna/zomes/path_explorer`,
`dna/zomes/profiles` and `dna/zomes/profiles_integrity`.

They exist for one reason: the real crate lived in another repo and a wasm target had to
be declared locally. That is also what produced the collision recorded in vines'
`UPGRADE-0.7.md` — "two path deps with one lib name cannot coexist", forcing the
`path_explorer_zome` / `delivery_zome` renames.

Once the wrapped crate is a workspace member it can carry
`crate-type = ["cdylib", "rlib"]` itself and the wrapper is dead weight. **Delete
`delivery`, `delivery_integrity`, `path_explorer` and `profiles`; add the `cdylib` target
to `delivery_coordinator`, `delivery_integrity`, `path_explorer` and
`profiles_alt_coordinator`; update `dna/files/workdir/dna.yaml`'s wasm paths.**

`profiles_integrity` is the exception and **stays**: it wraps
`hc_zome_profiles_integrity`, an external git dep whose `crate-type` we cannot change.
One 1-line wrapper is the correct residue; nine are not.

Vines' three wrappers are deleted when vines migrates (Phase 2), not here.

## 3. Deleted on arrival

Each with the consumer search that justifies it. Re-run each search before deleting.

**From zdk:**
- `zomes/agent_directory`, `zomes/agent_directory_integrity` — referenced only by
  `delivery-zome/playground/`, which is itself deleted below.
- `zomes/shared_ownership_coordinator`, `zomes/shared_ownership_integrity` — no consumer
  in vines, files, delivery-zome, where or snapmail.
- `crates/sweettest_utils` — already commented out of zdk's own workspace members.
- `crates/zome_integrity_utils` — 21 lines; the only references are zdk's own
  `Cargo.toml` and the crate itself.
- `zomes/zome_core` — 18 exports, 5 used, and all five are plain serde input structs
  (`GetAhInput`, `GetManyAhInput`, `GetLhInput`, `GetManyLhInput`,
  `get_record_from_local`). **Fold those five into `zome_utils`** and drop the crate.
  This removes a workspace member and a dependency edge for ~40 lines of types.

**From lit-happ:**
- `playgrounds/we-applet`, `playgrounds/webapp`, `playgrounds/webapp_tasker` — three demo
  apps, zero tests among them. Replaced by one `playground/` (§4).
- `dvms/agent-directory`, `dvms/shared-ownership` — no consumer in any of the four apps.
- `example/`, `artifacts/`, `bin/` — build output and scratch, all gitignored elsewhere.

**From delivery-zome:**
- `playground/` entirely — `webapp`, `we-applet`, and the `secret` / `agent_directory`
  demo zomes.
- `sweettest/` — already commented out of the workspace members; its content informs the
  new `tests/` (§4) rather than moving verbatim.

**From files:**
- The nine wrapper zomes per §3a.
- `dna/zomes/notifications`, `dna/zomes/notifications_integrity` — already commented out
  of the workspace members.
- `webapp/`, `we-applet/`, `assets/`, `testdata/` — these **stay in
  `lightningrodlabs/files`**, which keeps its own `package.json`, workflows and release
  path and depends on `@lightningrodlabs/files` + the published `files.dna`. Do not copy
  them here.

**Across all four:**
- `build-webhapps.yml`, `release-manually.yml`, `release-on-tag.yml`, and `test.yml`.
  Note `test.yml` runs `build-webhapps.yml` and then `ls -la` on the artifacts directory.
  It runs no tests. Replaced by one `ci.yml` (§4).
- The `@ddd-qc/hc-prebuilt` devDependency and the `install:rust` / `install:hash-zome`
  scripts. `download-hc.sh` already fetches from `holochain/holochain` releases and
  contains no ddd-mtl content — vendor it to `scripts/`. `install-rust.sh` is four lines
  of `rustup target add wasm32-unknown-unknown`; `nix develop` covers it.
  `download-hash-zome.sh` pulls `ddd-mtl/hash_zome`, and neither `hash_zome` nor
  `unpack_webhapp` is invoked anywhere in vines, files, delivery-zome or lit-happ — the
  only other mention is a `.gitignore` line. Drop it.
- `bin/`, `artifacts/`, `node_modules/`, `target/` — gitignore, don't migrate.

Note holonix `main-0.7` provides `hc`, `holochain`, `lair-keystore`, `rust` and
`bootstrap-srv` — but `bootstrap-srv` resolves to `kitsune2-bootstrap-srv-0.5.0`, whose
only binary is `kitsune2-bootstrap-srv`. The `-iroh-relay` variant that serves bootstrap
and relay from one process is **not** in holonix and must come from the GitHub release.
That is why `download-hc.sh` survives at all.

## 4. Gates — build these in Phase 1, not later

Presence's §3.6 finding: 315 tests that passed in under two seconds and guarded nothing,
because no CI ran them and the root `test` script ran zero of them. Trellis starts with
less than that — no TS tests at all. The gate is the deliverable, not a follow-up.

**One command.** `npm run verify` at the root, and CI runs *that command*, not a
reimplementation of it:

```
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
tsc --noEmit          # every package, strict + noUnusedLocals + noUnusedParameters
vitest run
scripts/gen-bindings.sh --check
```

Never record the test count anywhere. The run's output is the authority; stale copies of
counts went false twice in presence and needed a dedicated drift test to stop.

**The wire-contract gate is the highest-value test here, and it is nearly free.**
`packages/cell-proxy/src/zomeSignals.types.ts` opens with
`/* This file is generated by zits. Do not edit manually */` — it is generated from
`crates/zome_signals`. That makes the signal protocol a single concept with two homes,
which is the exact shape that produced presence's worst defects. Make
`scripts/gen-bindings.sh --check` regenerate and fail on any diff, and the two homes
become one authority enforced by a build failure.

**Where the first real tests go.** Pure functions, no mocks, table-driven — the shape
presence converged on. All of these are currently untested:

- `crates/zome_path` — `path2anchor`, `str2tag`, `ts2Tag`/`tag2Ts`, `hash2comp`/`comp2hash`.
  Pure conversions with round-trip properties. Start here.
- `crates/time_indexing` — `SweepInterval` boundaries, `convert_timepath_to_timestamp`.
- `packages/cell-proxy` — `hash.ts`, `hcl.ts`, `holochain-id-map.ts`, `datum-map.ts`,
  `ringBuffer.ts`, `time-map.ts`. All pure, all zero-coverage today.
- `crates/files` — `splitFile` / chunk-boundary arithmetic and the manifest round-trip.
  `crates/tagging` — tag validation against the DNA property bounds.
- `crates/delivery_*` — one holochain `sweettest` covering a full parcel round-trip.
  This is the one test that needs a conductor; keep it in `playground/` and run it in CI
  as a separate job so a slow conductor never blocks the fast gate.

**Keep `verify` fast.** `cargo build --target wasm32-unknown-unknown` and `hc dna pack`
belong in the slow CI job with the sweettest, not in `verify`. But the slow job must
exist from branch 9 onward — a `files.dna` that stops packing has to fail something.

**Coverage of decisions, not lines.** Presence measured ~90% on the library and 0% on the
orchestrator, with every production bug in the orchestrator. Do not add a coverage
threshold to CI.

**Every important mock gets a negative control** — a test that fails if the mock cannot
reproduce the bug the mock exists to catch. Mocks written alongside the code they test
converge to tautology.

## 5. CLAUDE.md

Create this **verbatim**. It is deliberately about one page.

Presence's own §10 meta-review found that its ~32KB `CLAUDE.md` and ~800-line assessment
became "surfaces someone must keep true indefinitely," with drift the loop had to police
twice. A new repo has no defect history to record and should not pre-write one. This file
grows only when a gate cannot carry an invariant — and shrinks when a gate takes one over.

````markdown
# Trellis

The shared Holochain library layer under vines, files, where and snapmail: Rust zome
utilities, the delivery protocol, and the TypeScript cell-proxy / view-model framework.
It ships libraries, not apps.

- Communication style: no emotional tags or exclamation points. Test claims; be
  evidence-based. Don't be agreeable.
- Commit hygiene: no AI co-author footers.
- Run everything through `nix develop -c`.

## The gate

`nix develop -c npm run verify` — clippy, cargo test, `tsc --noEmit` on every package,
vitest, and the generated-bindings check. CI runs this exact command on push and PR.
If a rule matters, it fails this command. A disabled workflow, an unrun typecheck and an
unenforced `strict` flag are all recorded intentions, not constraints.

Never write a test count, line count or coverage number in this file. The run's output is
the authority.

## Where knowledge goes

**Types > tests > this file > prose.** Push every invariant as far up that list as it
will go. Anything resting in prose is temporary and will rot silently — it reads as
current fact long after it stops being true.

## The unit of change

Decisions go in pure functions: snapshot in, tagged union out, carrying a `reason`.
Table-driven tests, no mocks.

- **Exhaustive `match`/`switch` over a union**, so an unhandled case is a compile error
  rather than a silent drop.
- **One authority per concept, one exported name.** A second implementation must delete
  the first. Adding a parallel path is the cheap wrong move.
- **An abstraction not used as a type annotation gets deleted or made real.** An
  interface that constrains nothing invites reasoning from a fiction.
- **Every important mock needs a negative control** — a test that fails if the mock
  cannot reproduce the bug the mock exists to catch.
- **Chase decision coverage, not line coverage.**

## The two-home hazard

The zome-signal protocol is defined in `crates/zome_signals` and consumed as generated
TypeScript in `packages/cell-proxy/src/zomeSignals.types.ts`. That file is zits output —
never edit it by hand. `scripts/gen-bindings.sh --check` regenerates and fails on any
diff; that check is what keeps one concept from acquiring two homes.

## Working agreements

1. **Replace or declare.** Every change names the mechanism it replaces, or states that
   it adds a parallel one and why. "Runs in parallel with X; X remains the source of
   truth" requires a justification, not a passing mention.
2. **Prose cites code or gets deleted.** An invariant comment names the `file:line` it
   constrains. Active documents are corrected in place or deleted — no status ritual;
   superseded or historical documents MUST carry a `Status:` header. Cite files and
   tests, not commit hashes: a rebase invalidates hashes.
3. **Decisions become pure functions before they become complicated.** Any decision worth
   a second `if` is worth extracting first.
4. **One intent per branch.**
5. **A conclusion may not dismiss field evidence on the strength of passing tests.**
   Passing tests bound what the suite can see, never what the field can do.
6. **A fix names the symptom's previous fixes** — `supersedes <hash>` in the message.
7. **Every consumer-facing change gets a review by a session that did not write it**,
   reading only the diff. A self-review converges to agreement with itself.

## Downstream

vines, files, where and snapmail consume this repo. A breaking change here is a
coordinated release; say which consumers you checked in the PR.
````

## 6. Order of work

One branch each, `--no-ff`, reviewable in isolation. **No API changes in Phase 1** — every
commit is a move, a delete, or a gate.

1. `chore/scaffold` — root `Cargo.toml`, `package.json`, `tsconfig.base.json`,
   `vitest.config.ts`, `flake.nix` (holonix `main-0.7`), `CLAUDE.md`, `.gitignore`.
   `npm run verify` exists and passes trivially.
2. `chore/import-rust` — `crates/` from zdk and delivery-zome, with §3's deletions applied
   and `zome_core` folded into `zome_utils`. Preserve history with `git subtree add` or
   `git filter-repo` if practical; a plain copy with the source commit recorded in the
   message is acceptable — say which you did.
3. `chore/import-ts` — `packages/` from lit-happ and delivery-zome/webcomponents, §3's
   deletions applied. `tsc --noEmit` green under `strict`.
4. `chore/import-files` — `crates/files*`, `crates/tagging*`, `packages/files`,
   `dna/files/workdir`. Its own branch because it is the only one that changes a shipped
   artifact: `hc dna pack` must produce a `files.dna` here.
5. `refactor/drop-wrapper-zomes` — §3a. Nine crates deleted, four `cdylib` targets added,
   `dna.yaml` wasm paths updated, `files.dna` still packs. Separate from branch 4 so the
   diff shows the deletion against a working baseline.
6. `feat/bindings-gate` — `scripts/gen-bindings.sh` + `--check`, wired into `verify`.
   Verify it actually fails: hand-edit `zomeSignals.types.ts` and confirm red.
7. `feat/first-tests` — the pure-function suites in §4. Not exhaustive; enough that
   `verify` has something to protect.
8. `feat/ci` — one `.github/workflows/ci.yml` running `nix develop -c npm run verify` on
   push and PR. Confirm it runs the same command, not a copy of its contents.
9. `feat/playground` — one minimal happ plus the delivery sweettest, as a separate CI job.

## 7. Exit criteria — what the review will check

- `nix develop -c npm run verify` is green from a clean clone, and CI runs that exact
  command. I will run it firsthand.
- **The bindings gate is mutation-checked.** I will hand-edit `zomeSignals.types.ts` and
  expect `verify` to go red. A gate not verified red is not known to be a gate.
- Every §3 deletion has a re-run consumer search behind it, and anything kept against this
  plan is named in the PR with its consumer.
- `zome_core` is gone and its five used types live in `zome_utils`.
- **`files.dna` packs**, and `hc dna unpack` on it lists the same zomes as the DNA built
  from today's `lightningrodlabs/files`. A DNA that packs but has lost a zome is the
  failure mode this checks for.
- Nine wrapper zomes are gone and only `profiles_integrity` remains, with the reason
  stated in the PR. No crate is named `*_zome` — those renames existed to dodge the
  collision §3a removes.
- No `@ddd-qc/hc-prebuilt` dependency, no `install:hash-zome`, no `test.yml` that runs no
  tests. `scripts/download-hc.sh` is vendored and still fetches
  `kitsune2-bootstrap-srv-iroh-relay`.
- `CLAUDE.md` matches §5, contains no test/line/coverage count, and every `file:line` it
  cites resolves.
- `tsc --noEmit` passes under `strict` + `noUnusedLocals` + `noUnusedParameters` for all
  six TS packages. If a package needs an exception, it is declared in the PR, not silently
  loosened.
- No API changes. A diff that renames an export or changes a signature belongs in Phase 2.

## 8. Phase 2 — recorded, not scheduled

Do not start these with Phase 1.

- **Merge `cell-proxy` into `lit-happ`.** All four consumers use both; none uses
  `cell-proxy` alone. The boundary is unenforced, which is the shape worth removing — but
  it touches ~75 import sites in vines alone and deserves its own branch.
- **Trim `zome_utils` further.** After the consumer union it will still carry functions
  used once. Not worth a branch on its own; fold into whatever touches it next.
- **Migrate consumers.** vines first, then `lightningrodlabs/files` reduced to
  `webapp/` + `we-applet/`, then snapmail. Vines' migration is where the payoff lands:
  `scripts/install-submodules.sh`, the `submodules/` directory, `npm run build:files` and
  its own three wrapper zomes all disappear, and `Cargo.toml`'s commented-out git-dep
  block goes with them.
- `where` is on `hdk 0.2.1` and pulls `zome_utils` from the pre-zdk `ddd-mtl/zome-utils`
  repo. It is stale, not coupled — assess it separately rather than assuming it is a
  consumer.
