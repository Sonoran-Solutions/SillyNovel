# Post-Gate-C daily-driver and repository cleanup plan

**Planning proposal — NOT approved. Authorizes nothing.**
**Base revision:** `4fe65a7ea5fae957859b63b9a0b01a392f98fb90` (`main` after PR #97 merge).
**Date:** 2026-11-28, America/Phoenix. **Owner:** Dylan.

This document changes no runtime code, storage schema, test registration, git branch, or human gate. On 2026-11-28, Dylan merged PR #97 (`4fe65a7`), adopted M3.3 PR C Choice 12 (holder-only `imported`), closed PR #90 as superseded into Gate C, and directed going straight into Gate C (freeze PR queued separately). Gate C remains `NOT_RUN`: the host choice (with DYL-58 backup and schema-v3 plugin upgrade if using the regular install), the owner's real-backend Gate C session, the read-only capture, and the Gate C verdict each require their own explicit owner authorization. Nothing below starts before Gate C settles unless the owner explicitly re-orders it.

---

## 0. Authority separation

Per [AGENTS.md](../AGENTS.md), user-stated scope, verified repository facts, settled rulings, and unapproved proposals are kept distinct:

| Category | Status at `4fe65a7` |
| --- | --- |
| **User-stated direction (2026-11-28)** | (1) **Primary goal:** make SillyNovel a comfortable personal daily driver for SillyTavern roleplay ([VISION.md §6](VISION.md#6-definition-of-success)). (2) **Secondary goal:** clean up accumulated repository debt (stale branches/worktrees, `docs/evidence/` bloat, stale `README.md` / plugin docs, the 1,134-line `src/stage-view.mjs` monolith, and test-harness `ponytail:` debt / ~32-minute serial campaign runtime). |
| **Settled owner rulings** | Gate A PASS (`e8e9cf6`), Gate B PASS (`6799a5e`, session lines skipped by owner choice), M1/M2/M3.1/M3.2/M3.3 rulings (`D1`, `D4`, `D5`, `D7`, `O03`–`O08`, `E1`–`E14`, `F1`–`F10`, `G1`–`G14`, `H1`–`H11`, `I1`–`I10`, `J1`–`J9`) in [DECISIONS.md](DECISIONS.md). None is reopened without an explicit owner ruling. |
| **Verified repository facts** | Branch counts, `.git` and `docs/evidence/` sizes, README drift, `src/stage-view.mjs` line boundaries, `ponytail:` comments, `context.request` keep-alive call sites, port `8128` collisions, and M3.3 PR C campaign timings inspected directly in this worktree at `4fe65a7`. |
| **Proposed defaults (unapproved)** | Evidence-retention rules, `stage-view.mjs` split boundaries, parallel campaign pool sizing, `DYL-56` hint storage/UX contract, P2/P3 feature scoping, Wave 1/Wave 2 orchestration, and owner decisions **K1–K6** (§4). |

---

## 1. Repository and branch cleanup audit (verified at `4fe65a7`)

### 1.1 Stale merged vs. unmerged branches and worktrees

Inspected via `git branch --merged main`, `git branch --no-merged main`, `git branch -r --merged origin/main`, `git branch -r --no-merged origin/main`, and `git worktree list`:

| Scope | Raw lines | Active / baseline refs | Deletable stale merged | Unmerged (require review) |
| --- | --- | --- | --- | --- |
| Local branches (`git branch`) | 77 (`71` merged + `6` unmerged) | `3` (`main` + active `orch/20261128T201920Z-586943/daily-driver-plan` and `gate-c-freeze`) | **68** (`claude/*` 18, `codex/*` 18, `orch/*` 12, `research/*` 10, `feat/*` 3, `test/*` 3, `docs/*` 1, `m2-4/*` 1, `planning/*` 1, `dyl-206-*` 1) | **6** (listed below) |
| Remote branches (`git branch -r`) | 91 (`89` merged + `2` unmerged) | `2` (`origin/main`, `origin/HEAD -> origin/main`) | **87** (`codex/*` 26, `docs/*` 22, `claude/*` 15, `research/*` 10, top-level PR branches 5, `feat/*` 3, `test/*` 3, `planning/*` 2, `m2-4/*` 1) | **2** (listed below) |
| Stale local worktrees (`git worktree list`) | 4 stale under `/home/dq/Projects/SillyNovel/.claude/worktrees/` | — | `eloquent-lalande-2ef985` (`19b2a82`), `fervent-tereshkova-0a0540` (`7b53890`), `nervous-hypatia-a73027` (`62a1f16`), `m21-director` (`05f0f57`, locks branch `codex/m21-director`) | Verify clean status before `git worktree remove` |

**Unmerged branches flagged for explicit owner review before deletion:**

1. **`docs/m3-2-real-run` & `origin/docs/m3-2-real-run` (`8f48cf6`, PR #90 — closed as superseded on 2026-11-28):** Added `docs/M3_2_REAL_BACKEND_RUN.md` (protocol and empty record for the standalone M3.2 real-backend run). Superseded into Gate C's real-backend session on 2026-11-28; safe to delete once Gate C finishes (or keep as a reference until Gate C PASS).
2. **`codex/m0-shell` & `origin/codex/m0-shell` (`4b64515`, `cb6936f`):** Early 2-commit M0 compatibility-shell prototype superseded by the merged M0 history on `main`. Safe to delete only if the owner wants no archive ref kept.
3. **Four local-only `orch/*` worker draft branches:**
   - `orch/20261104T032506Z-083036/cleanup` (`cd85779`, `2aa55a2`) — pre-rebase draft of post-Gate-B cleanup before PR #77 (`6f8cf24`).
   - `orch/20261109T002318Z-2f14a3/t7-astra` (`3fc4d58`) — intermediate worker record draft before M3.2 PR A (`3665f6e`).
   - `orch/20261109T013047Z-03ffde/prb-review2` (`46612e4`) — intermediate worker record draft before M3.2 PR B (`2bc9fea`).
   - `orch/20261109T023540Z-2b2b79/prc-review` (`4613898`) — intermediate worker record draft before M3.2 PR C (`d31254a`).
   All four were superseded by rebased/amended PRs on `main`, but `git branch -D` must wait for owner approval (**K1**).

### 1.2 `docs/evidence/` and `.git` footprint + proposed retention policy

**Verified sizes:**
- Shared repository object store (`/home/dq/Projects/SillyNovel/.git`; worktree `.git` is a `4.0K` gitdir pointer): **`130M`**.
- Working-tree `docs/evidence/`: **`172M`** across **37 subdirectories** and **2,526 files**:
  - `1,210` `.png` screenshots: **98.52 MiB**
  - `475` `.json` dumps (including ten ~0.96 MiB `native-integrity-branches/evidence.json` copies and multi-MB research dumps): **49.93 MiB**
  - `187` `.log` files (including ~0.96–0.98 MiB `director/host.log` per campaign): **10.30 MiB**
  - `31` `.xz` (2.13 MiB), `380` `.txt` (2.08 MiB), `118` `.yaml` (1.89 MiB), misc (0.40 MiB).
- **Largest directories:** `dyl60` (`32M`, including `development/` and `keyboard/`), `m2-4-d` (`17M`, including `failed-f74423d/`), eleven per-PR full campaign trees at `7.3M`–`8.5M` each (`m3-3-a`, `m3-3-b`, `m3-3-c` `8.5M` each; `m3-1-b`, `m3-2-c`, `post-gate-b-cleanup` `8.4M` each; `m2-4-c` `7.9M`; `m2-4-b` `7.6M`; `m2-3-b`, `m2-3-c` `7.4M` each; `m2-2` `7.3M`), `dyl46` (`6.4M`), `dyl45` (`6.1M`), `dyl193` (`4.0M`), `native-groups` (`4.0M`). By contrast, `gate-b` is **`160K`** and `m3-3-d` is **`76K`**.

**Proposed evidence-retention policy (**K2**):**
1. **Going forward (all post-Gate-C PRs):** Stop committing multi-MB raw campaign screenshots, `host.log` files, and full `evidence.json` trees into `main` on ordinary implementation PRs. Keep raw campaign output in local `scratch-root` during review and commit only:
   - Human gate records (`docs/evidence/gate-*/record.md` and compact fixture/proof outputs like `gate-b/` `160K` and `m3-3-d/proof/` `76K`);
   - Compact campaign metadata (`pins.json`, `runs.json`, `inputs.json`, `artifacts.json` / `SHA256SUMS`, ~15–25 KiB per run) plus the concise Markdown implementation record. Update `validate.py` (or add `validate.py --manifest-only`) so manifest verification checks hashes cleanly when raw `.png`/`.log` blobs are stored out-of-tree.
2. **Existing `172M` in `docs/evidence/` (reversible options — NO git history rewrite unless explicitly ordered):**
   - **Option K2-A (Recommended — normal `git rm` prune of intermediate working-tree bloat, zero history rewrite):** Keep `gate-b/` (`160K`), `dyl193/` (`4.0M`), `m3-3-d/` (`76K`), future `gate-c/`, and each campaign's compact JSON manifests (`pins.json`, `runs.json`, `inputs.json`, `artifacts.json`), while `git rm`-ing superseded intermediate `.png`, `.log`, `development/`, and `failed-*` trees from `HEAD`. Working-tree checkouts drop from `172M` to `<8M`; every historical file remains intact and inspectable at its recorded commit SHA (`git checkout <sha>`) without invalidating any SHA cited in `DECISIONS.md` or `STATUS.md`.
   - **Option K2-B (Leave `HEAD` untouched; enforce compact policy on future commits only):** Preserves `validate.py` against old directories directly on `HEAD`, at the cost of keeping `172M` in every checkout/worktree.
   - *(Explicitly not proposed unless owner-initiated: `git filter-repo` history rewriting, which would invalidate every commit SHA recorded across `DECISIONS.md`, `STATUS.md`, and `TESTING.md`.)*

### 1.3 Stale documentation items in `README.md` and `plugins/sillynovel-storage/README.md`

| File & location | Verified stale text at `4fe65a7` | Proposed correction (Wave 1A / 1C) |
| --- | --- | --- |
| [README.md](../README.md) `L7`, `L17` | Calls SillyNovel *"a planned SillyTavern extension"* and says an optional director *"can eventually interpret completed messages"*. | Describe the shipped experimental extension (M1 manual stage + saved projects, M2 opt-in scene director, M3.1–M3.3 manual & loopback ComfyUI image workflow; human Gates A & B PASS, Gate C status current). |
| [README.md](../README.md) `L9` | Outdated status banner (*"experimental manual stage with optional saved global projects"*), stopping at Gate B PASS (2026-11-03) and omitting M3.1, M3.2, and M3.3 PRs A–D. | Replace the 380-word run-on banner with a concise current capability/gate summary pointing to [STATUS.md](STATUS.md) and [DECISIONS.md](DECISIONS.md). |
| [README.md](../README.md) `L87` | Instructs users to `check out codex/m12-d0-session-stage in the extension clone` and states *"Visual choices are unsaved"*. | Remove the obsolete `codex/m12-d0-session-stage` instruction; document current `main` usage covering Project attachment, Scene/Library controls, M2 Director ("Why this visual?", movable locks, ceiling), and M3 Image workflow. |
| [README.md](../README.md) `L89–95`, `L101–105` | Lists only `node --test tests/m0.test.mjs tests/m1-reader-source.test.mjs`; frames storage/bundles as early M1 review candidates; omits the plugin's **absolute `dataRoot`** requirement in `config.yaml` (`./data` fails with `STORAGE_UNAVAILABLE`) and schema v3 setup. | Document `python3 tests/probes/dyl60/run.py --list-tests`, Node/storage/browser test commands, plugin setup (`enableUserAccounts`, `enableServerPlugins`, CSRF, and **absolute `dataRoot`**), and current portability/recovery limits. |
| [README.md](../README.md) `L57–75` | Documentation table lists early M0/M1 prototype prompts (`prompts/FIRST_TASK.md`, `M1_TRANSIENT_STAGE.md`) while omitting M2/M3 contracts and gate records. | Update the documentation index to link current M1/M2/M3 contracts, recovery/cleanup guides, and Gate records. |
| [plugins/sillynovel-storage/README.md](../plugins/sillynovel-storage/README.md) `L105` | Documents `POST jobs/cleanup` reply as `{deletedIds,deletedCount}`, omitting `deletedSessions` returned by [image-ledger.mjs](../plugins/sillynovel-storage/image-ledger.mjs) `L173` and read by [stage-view.mjs](../src/stage-view.mjs) `L654` ([M3_3_COMPLETION_IMPLEMENTATION.md](M3_3_COMPLETION_IMPLEMENTATION.md) `L266`). | Update `L105` to `{deletedIds,deletedCount,deletedSessions}` and note ended-session pruning (`LEDGER_FULL` ceiling 500). |
| [plugins/sillynovel-storage/README.md](../plugins/sillynovel-storage/README.md) `L3–7`, `L29–46`, `L71` | Retains stacked PR #29 / DYL-22 review-candidate headers and lists `API/schema v1` / `{schemaVersion:1,...}` in the main route table (`L29`, `L33`, `L39`) while live SQLite is v3 and project API is `schemaVersion: 2, catalogVersion: 1, imageLedgerVersion: 1` (`L15` already carries the absolute `dataRoot` note). | Consolidate historical slice banners into a clean v3 storage reference while preserving exact migration (`v1 -> v2` offline CLI, `v2 -> v3` startup additive), quota, and operator-backup rules. |

---

## 2. Code and harness stabilization (unlocking clean parallel work)

### 2.1 Modularizing `src/stage-view.mjs` (1,134 lines, zero behavioral change)

Currently [src/stage-view.mjs](../src/stage-view.mjs) places the entire visual stage UI inside one 1,127-line `mountVisualStage` closure (`L8–1134`), making concurrent edits to project controls, stage transitions, director evidence, and image generation collide in one file.

**Verified logical sections in `src/stage-view.mjs` and proposed extraction boundaries:**

| Proposed module | Source lines in `src/stage-view.mjs` | Approx. size | Responsibility (zero DOM, selector, ARIA, or behavioral change) |
| --- | --- | --- | --- |
| `src/stage-image-workflow.mjs` *(new)* | `L198–855` | ~660 lines | Self-contained **Image workflow** & **Generate on this host** disclosure: manual prompt/reference export (`L200–224`, `L745–755`), PNG result preview & holder-authorized `applyResult`/`authorizeImport` (`L756–834`), durable ledger outcome queue `writeOutcomes`/`record` (`L291–353`), session lease/heartbeat/takeover & unresolved/stranded recovery (`L354–548`), cache hit/host-copy delete/inspect/cleanup (`L549–657`), `submitGeneration` (`L658–744`), and `renderWorkflow`/`renderGeneration` (`L549–574`, `L838–855`). Exposes `{ element, render, endSession, clearPreview }`. |
| `src/stage-director-why.mjs` *(new)* | `L34–41`, `L875–1007` | ~145 lines | Director status bar (`directorBar`, `Resume`, ceiling note), pure `explanation(view, actors, media, director, catalog)` builder (`L885–965`), per-decision `Revert` / `Override` / `Release` row actions (`L967–977`), and focus-preserving `renderDirectorEvidence` (`L980–1007`). |
| `src/stage-project-controls.mjs` *(new)* | `L70–130`, `L856–864`, `L1067–1095`, `L1118–1122` | ~185 lines | **Project** fieldset (`openProject`, Create/Open/Reopen/Save/Detach), `.sillynovel` portable bundle import/export (`portable`, `L107–129`), initial `client.capabilities()` bootstrap (`L130`), and **Unused Project Assets** preview/removal (`L856–864`, `L1079–1092`). Gives Wave 2 `DYL-56` an isolated home. |
| `src/stage-view.mjs` *(retained entry)* | `L1–69`, `L131–197`, `L865–874`, `L1008–1066`, `L1096–1134` | ~220 lines | Keeps `mountVisualStage({ document, stage, actions })` signature unchanged; owns Web Crypto guard, stage background/3-slot sprite DOM & `image()` swapper, manual **Scene** & **Artwork Library** controls, O08 `renderMovable` toggles, top-level `render()`, `update(snapshot)`, and `dispose()`. Gives Wave 2 M4 stage transitions/layout an isolated home. |

### 2.2 Test harness cleanup and campaign parallelization

Inspected across [run.py](../tests/probes/dyl60/run.py), [check-discovery.py](../tests/probes/dyl60/check-discovery.py), [harness.mjs](../tests/probes/m2-director/harness.mjs), [demo.mjs](../tests/probes/m3-gate-c/demo.mjs), [m3-image-route/host.mjs](../tests/probes/m3-image-route/host.mjs), [project-portability/host.mjs](../tests/probes/project-portability/host.mjs), and [runs.json](evidence/m3-3-c/campaign/runs.json):

1. **Fix `createHarness()` teardown leak on failed setup ([harness.mjs](../tests/probes/m2-director/harness.mjs) `L46–128`):**
   - `createHarness()` spawns `child` (`server.js`, `L46`) and `provider` (`m2-director-endpoint.mjs`, `L55`), launches `browser` (`L62`), and runs CSRF/login (`L67–68`) outside any `try / catch`. If setup throws mid-flight, spawned processes leak ([demo.mjs](../tests/probes/m3-gate-c/demo.mjs) `L406` `ponytail:`; [M3_3_COMPLETION_IMPLEMENTATION.md](M3_3_COMPLETION_IMPLEMENTATION.md) `L353`).
   - **Fix:** Define `close()` before process startup and wrap `L46–128` in `try { ... } catch (err) { await close(); throw err; }` (`TERM` -> 5 s -> `KILL`, reaping both `child` and `provider`), fixing all callers (`m2-director/host.mjs`, `m3-image-route/host.mjs`, `m3-gate-c/demo.mjs`) at the shared source.
2. **Add `Connection: close` (`CLOSE`) to remaining `context.request` probes (Node 26 6-second keep-alive race):**
   - Playwright's request agent reuses idle sockets across Node 26's 6 s `keepAliveTimeout + keepAliveTimeoutBuffer` boundary, causing intermittent `ECONNRESET` / `socket hang up` ([M3_3_COMPLETION_IMPLEMENTATION.md](M3_3_COMPLETION_IMPLEMENTATION.md) `L260`).
   - **Exact remaining call sites verified without `CLOSE`:**
     - [tests/probes/m2-director/host.mjs](../tests/probes/m2-director/host.mjs) (`L467`, `L530`, `L995` — export GETs)
     - [tests/probes/project-portability/host.mjs](../tests/probes/project-portability/host.mjs) (`L35`, `L36`, `L38`, `L92`, `L93`, `L146`, `L148`, `L180`)
     - `tests/probes/project-storage/host.mjs` (`L35`, `L36`, `L38`, `L91`, `L92`)
     - `tests/probes/project-cleanup/host.mjs` (`L29`, `L77`)
     - `tests/probes/m3-image-folder/host.mjs` (`L33`, `L35`, `L106`, `L121`)
     - `tests/probes/dyl193/device.mjs` (`L174` — `/csrf-token` and `/export` GETs)
     - `tests/probes/m2-gate-b/run.mjs` (`L70`, `L71` — `/csrf-token` and `/api/users/login`)
3. **Register Gate C Node tests and extract shared image-workflow page helpers:**
   - Register [tests/probes/m3-gate-c/gate-c.test.mjs](../tests/probes/m3-gate-c/gate-c.test.mjs) (19 tests) in [run.py](../tests/probes/dyl60/run.py) and update [check-discovery.py](../tests/probes/dyl60/check-discovery.py) from `18/6/1` to **`19/6/1`**, fulfilling the `ponytail:` upgrade path in [tests/probes/m3-gate-c/README.md](../tests/probes/m3-gate-c/README.md) `L35` (and optionally also register `tests/probes/m3-image-seam/endpoint.test.mjs` for `20/6/1` if desired under **K4**).
   - Extract the duplicated page helpers (`images`, `button`, `field`, `status`, `problems`, `used`, `untilStatus`, `ledgerJobs`, `select`, `openProject`, `openWorkflow`, `sessionOn`) shared between [demo.mjs](../tests/probes/m3-gate-c/demo.mjs) `L176–230` and [m3-image-route/host.mjs](../tests/probes/m3-image-route/host.mjs) `L53–120` into `tests/probes/m3-image-route/page-helpers.mjs`.
4. **Parallelize independent steps in `run.py` on ephemeral ports (~32 min serial -> ~12–13 min critical path):**
   - **Verified M3.3 PR C timings ([runs.json](evidence/m3-3-c/campaign/runs.json), 1,903 s / 31.7 min total):**
     - Non-8128 suites: `node` (`7.0 s`), `storage` (`188.7 s`), `browser` (`198.1 s`, ephemeral loopback port).
     - Native probes currently sharing hardcoded synthetic text port `8128`: `director` (`730.4 s`), `image-route` (`280.0 s`), `stage-library-migration` (`108.4 s`), `groups` (`92.0 s`), `cleanup` (`89.0 s`), `native-integrity-branches` (`85.9 s`), `expressions` (`62.8 s`), `recovery` (`58.8 s`).
   - **Verified port constraints:**
     - Every probe already runs SillyTavern `server.js` and `m3-comfy-endpoint.mjs` on **ephemeral ports** (`listen(0, '127.0.0.1')`).
     - `tests/fixtures/m2-director-endpoint.mjs:8,77` *already* honors `SN_ENDPOINT_PORT` and prints `server.address().port`; updating `harness.mjs` to allocate an ephemeral port when `SN_ENDPOINT_PORT=0` (keeping `8128` default for standalone CLI runs) decouples `director` and `image-route`.
     - Updating `tests/fixtures/dyl18-openai-endpoint.mjs` and `project-portability/host.mjs` (plus `tests/probes/dyl60/host.mjs:26,126`, where `native-integrity-branches` seeds and asserts `custom_url` on `8128`) to accept an allocated ephemeral text-endpoint port decouples all six `project-portability` steps (or, if `dyl60/host.mjs` is kept fixed on `8128`, `native-integrity-branches` is the single step holding `8128` while the other seven native steps use ephemeral ports).
   - **Supervision & `ORCH_HEAVY` compliance:** Run the campaign inside a single heavy-slot reservation (`ORCH_HEAVY=1` / `heavy_slot.py`), cap `run.py` internal concurrency at `SN_CAMPAIGN_JOBS=3` (matching the 3-slot heavy ceiling, with `SN_CAMPAIGN_JOBS=1` serial fallback), launch longest-first (`director` `730 s` immediately in worker 1 while workers 2–3 drain `image-route`, the 6 portability runs, `browser`, `storage`, and `node`), reap all active child process trees (`TERM` -> 5 s -> `KILL`) on first failure or timeout, and write `runs.json` in canonical 11-step order so [validate.py](../tests/probes/dyl60/validate.py) (`len(runs) == 11`, `runs[3:]`) passes unchanged.

### 2.3 Small M3.3 polish items from `docs/M3_3_COMPLETION_IMPLEMENTATION.md`

1. **Allow `Delete the host's copy` on `stale` rows with a `hostPath` ([M3_3_COMPLETION_IMPLEMENTATION.md](M3_3_COMPLETION_IMPLEMENTATION.md) `L265`):**
   - Currently [image-ledger.mjs](../plugins/sillynovel-storage/image-ledger.mjs) (`POST .../jobs/:jobId/host-deleted`) and [stage-view.mjs](../src/stage-view.mjs) (`L320`, `L615`) permit host-copy deletion only for `['discarded', 'imported', 'abandoned']`. A cancelled or timed-out request whose late image still arrived settles as `stale` with a `hostPath` (`L709–710`, `L718`, `L722`), leaving that host file undeletable from SillyNovel. Adding `'stale'` in `image-ledger.mjs`, `plugins/sillynovel-storage/README.md:102`, and the UI's `ack`/`retained` checks closes this gap (**K3**).
2. **Clear the stale `strandedFailed` ledger-problem status on heartbeat recovery ([M3_3_COMPLETION_IMPLEMENTATION.md](M3_3_COMPLETION_IMPLEMENTATION.md) `L225`):**
   - In `loadStranded(held_)` ([stage-view.mjs](../src/stage-view.mjs) `L367–373`), a failed `client.imageJobs` read sets `held_.strandedFailed = true` and `wfStatus.textContent = ledgerProblem(error.code)`. When the next 30 s `beat()` (`L389`) succeeds and `loadStranded` recovers, the rows render cleanly, **but the old error stays in `wfStatus.textContent`**. Clearing `wfStatus.textContent` when `wfStatus.textContent === held_.strandedError` removes the lingering false error without overwriting newer status messages.
3. **Note on PR C Choice 12 (`plugins/sillynovel-storage/README.md`):** Already adopted as an owner ruling on 2026-11-28 (holder-only `imported` transition); Wave 1C updates `plugins/sillynovel-storage/README.md` to reflect the adopted ruling (kept untouched during Gate C to preserve `plugins/` byte identity).

---

## 3. Personal daily-driver feature priorities (post-Gate-C, ordered by roleplay value)

### P1 — `DYL-56` Remembered project association hints (confirm-to-open)

- **Daily-driver friction solved:** Today, every reload and every native chat switch (`A -> B -> A`) detaches the project (`update()` at [stage-view.mjs](../src/stage-view.mjs) `L1118–1122`) and forgets which project went with that conversation, requiring the user to open `Manual scene controls`, scroll the project dropdown, and re-attach manually every time.
- **Proposed bounded contract (**K5**, honoring [M1_INDEPENDENT_PROJECT_STORAGE.md](M1_INDEPENDENT_PROJECT_STORAGE.md) `L48,66` and [AGENTS.md](../AGENTS.md)):**
  - **Confirm-to-open only — never silent auto-attach.** Reloading, switching chats, or opening copied/renamed/imported chats never automatically attaches a project, stages artwork unprompted, or mutates canonical chats, cards, `settings.json`, or `chatMetadata`.
  - **Storage:** Additive SQLite schema v4 table `project_hints (owner, locator_sha256, project, updated_at)` in `plugins/sillynovel-storage` (account-incarnation scoped, `NOT_FOUND`-concealed, excluded from portable `.sillynovel` bundles, cascading on project removal, capped e.g. 500 hints per owner with LRU pruning). Storing only a SHA-256 digest of the verified host conversation locator (`character:<avatar>:<chatId>` or `group:<groupId>:<chatId>`, noting `characterId` alone is a mutable array index per [STATE_AND_DIRECTOR.md](STATE_AND_DIRECTOR.md) `L50`) keeps character/chat names out of the database.
  - **UX:** When the user explicitly opens/creates a project for a supported conversation, record the hint (and clear it on explicit `Dismiss hint` or `Forget for this chat`). When viewing a detached conversation whose locator matches a still-existing owned project, surface a compact one-line prompt in the visible project status bar (outside the collapsed `<details>` controls): `Last used here: <Project Name> · [Reopen project] [Dismiss]`. Clicking **Reopen project** runs the existing explicit `openProject` path with full `sessionEpoch` / `projectEpoch` validation.

### P2 — Director and stage ergonomics (informed by Gate C and real-session play)

- **Real-session signal first:** Because the owner skipped the Gate B real-session lines (`NOT_RUN` in [gate-b/record.md](evidence/gate-b/record.md) `L51–75`) and the optional `H8` director session has not run, P2 prioritizes concrete friction observed during Gate C and actual daily roleplay (such as control-panel clutter, E16 single-slot backend overlap notices, or the friction of re-importing temporary expressions on every attachment under E11/G11—where an optional project-saved expression catalog slice can be planned if real play demands it).
- **Verified Gate B fixture baseline ([gate-b/record.md](evidence/gate-b/record.md) `L29–41`, candidate `6799a5e`, `PROMPT_VERSION` `0ef22635aed99352`, OpenRouter `Xiaomi MiMo-V2.6-Pro` via DeepInfra, no fabricated accuracy target):**
  - **40 sent, 36 scored, 4 refused as `NOT_SINGLE_JSON`** (`hypothetical travel` 1, `group authorship` 1, `user locks` 2), 0 failed, 0 not run; latency 542 ms min / 1,681 ms median / 12,889 ms max.
  - **Background:** 34 correct, **2 incorrect** (both in `flashbacks`: 3 correct / 2 incorrect), 0 abstained.
  - **Presence:** 79 correct, **1 incorrect** (in `flashbacks`: 9 correct / 1 incorrect), 0 abstained.
  - **Expression:** **65 correct, 15 incorrect** (`presence` 10/2, `mentions` 9/3, `negation` 7/3, `hypothetical travel` 7/1, `flashbacks` 7/3, `outfit continuity` 9/1, `group authorship` 12/0, `user locks` 4/2), 0 abstained.
  - **Outfit & locks:** outfit 10 correct / 0 incorrect (1 outfit update noted); 4 locked skips in `user locks`.
- **Optional bounded director tuning (only if real-session play warrants it):** Tighten [src/director-request.mjs](../src/director-request.mjs) system instructions on (1) bare single-JSON output with no markdown/commentary (`NOT_SINGLE_JSON`), (2) restraint against assigning emotional expressions on neutral, negated, or quoted text, and (3) past-tense memory/flashback framing where current scene location/presence has not moved. Any `PROMPT_VERSION` change requires an owner-authorized 40-case fixture re-measurement against `ada4ff1e…cacf5`, reported as raw per-category counts with no percentage claim. Also add the missing dedicated regression assertion for the removed-art read-out noted in [POST_GATE_B_CLEANUP.md](POST_GATE_B_CLEANUP.md) `L57`.

### P3 — Selected M4 daily-driver polish (with explicit non-goals deferred)

1. **Smooth background and sprite transitions honoring `prefers-reduced-motion` ([UX_SPEC.md §4](UX_SPEC.md#4-background-and-sprite-behavior), [style.css](../style.css) `L94`):**
   - Preload replacement `Image` (`decode()`) in `stage-view.mjs` before swapping `src` so art transitions never flash empty frames; apply a restrained ~180 ms opacity cross-fade when motion is allowed, and guarantee an **instantaneous swap** when `@media (prefers-reduced-motion: reduce)` matches (`style.css:94` already zeroes transitions and must remain enforced and browser-tested).
2. **Refined stage layout and collapsed-mode ergonomics ([UX_SPEC.md §1, §3](UX_SPEC.md#1-presentation-modes)):**
   - Condense the four stacked status paragraphs (`unsaved`, `projectStatus`, `scope`, `cast` in [stage-view.mjs](../src/stage-view.mjs) `L66–69`) into a compact status strip when `Manual scene controls` are closed so the illustration stage and dialogue reader get maximum vertical space, plus subtle active-speaker emphasis when explicitly mapped without inferring card-to-actor identity, while keeping `#send_textarea`, `Backlog`, and `Back to Chat` immediately reachable.
3. **Optional paged dialogue beats ([UX_SPEC.md §2](UX_SPEC.md#paged-dialogue--deferred), bounded opt-in slice):**
   - Off-by-default paragraph-boundary paging inside `src/reader-view.mjs` for long multi-paragraph replies: preserves exact canonical spans without splitting active formatting/code blocks, retains source/backlog anchors, holds the prior visual snapshot across intermediate pages and displays any end-of-message scene update only on the final page, and never fires extra model/image requests on page turns.
4. **Explicitly deferred unless the owner re-prioritizes them:**
   - **M3.4 cloud / RunPod / paid image API adapters** ([ROADMAP.md](ROADMAP.md#m3--optional-asset-generation)): local loopback ComfyUI + M3.1 manual prompt/reference export & PNG import already cover personal daily-driver needs without new API key or per-image billing surfaces.
   - **Full `DYL-61` public-beta / multi-user production hardening** ([M1_2_STORAGE_COMPLETION_AND_READINESS.md](M1_2_STORAGE_COMPLETION_AND_READINESS.md) `L237–271`): power-loss/disk-full certification, raising experimental 6 MiB / 4.19M-pixel portable bundle ceilings, administrative account-recreation tooling, and multi-host release matrices remain deferred while SillyNovel targets personal daily-driver play.

---

## 4. Parallel orchestration blueprint and owner decisions (K1–K6)

### 4.1 Two-wave execution map (post-Gate-C)

Wave 1 splits `src/stage-view.mjs` and parallelizes the campaign runner **first** with strictly disjoint file ownership across four parallel workers, so Wave 2 features build on small modules and validate in ~12–13 minutes instead of ~32 minutes.

```text
[Gate C freeze / owner session / verdict (separate owner gates)]
                              |
                              v
=== WAVE 1: Stabilization & Cleanup (4 parallel workers, disjoint files) ===
  |-- W1A: Repo & README hygiene        (README.md, docs/TESTING.md, evidence policy)
  |-- W1B: Harness fixes & fast run.py  (tests/probes/**, tests/fixtures/**)
  |-- W1C: Plugin M3.3 small fixes      (plugins/sillynovel-storage/**)
  +-- W1D: stage-view.mjs 4-way split   (src/stage-view.mjs + 3 new src/stage-*.mjs)
                              |
              (Coordinator merge + fast campaign + branch prune)
                              |
                              v
=== WAVE 2: Personal Daily-Driver UX (parallel workers on split modules) ===
  |-- W2A: P1 DYL-56 confirm-to-open project hints (plugins/**, src/project-client.mjs,
  |                                                 src/host-adapter.mjs, src/stage-project-controls.mjs)
  |-- W2B: M3.3 UI polish + P2 director/ergonomics (src/stage-image-workflow.mjs,
  |                                                 src/director-request.mjs, src/stage-director-why.mjs)
  +-- W2C: P3 M4 transitions & stage chrome        (src/stage-view.mjs, src/reader-view.mjs, style.css)
                              |
              (One integrated Wave 2 campaign + owner daily-driver check)
```

| Wave & worker | Owned paths (disjoint within each wave) | Required verification |
| --- | --- | --- |
| **W1A** (`docs-hygiene`) | `README.md`, `docs/TESTING.md`, optional `docs/evidence/` `git rm` per **K2** (post-merge branch/worktree cleanup per **K1**) | Markdown link check, `git diff --check`, `validate.py` manifest check |
| **W1B** (`harness-fast`) | `tests/probes/dyl60/{run.py,check-discovery.py,validate.py,host.mjs}`, `tests/probes/m2-director/{harness.mjs,host.mjs}`, `tests/probes/m3-image-route/{host.mjs,page-helpers.mjs}`, `tests/probes/m3-gate-c/{demo.mjs,README.md}`, `tests/probes/{project-portability,project-storage,project-cleanup,m3-image-folder}/host.mjs`, `tests/probes/dyl193/device.mjs`, `tests/probes/m2-gate-b/run.mjs`, `tests/fixtures/dyl18-openai-endpoint.mjs` | `check-discovery.py` (`19/6/1`), `gate-c.test.mjs` (19/19), parallel `run.py` under `ORCH_HEAVY` (~12–13 min) + `validate.py` PASS |
| **W1C** (`plugin-m33`) | `plugins/sillynovel-storage/{image-ledger.mjs,README.md,test/image-ledger.test.mjs}` | `cd plugins/sillynovel-storage && npm test` |
| **W1D** (`stage-split`) | `src/stage-view.mjs`, `src/stage-image-workflow.mjs`, `src/stage-director-why.mjs`, `src/stage-project-controls.mjs` | Zero behavior change: Node suite + `tests/m1-reader-browser.test.mjs` (157/157), then integrated Wave 1 campaign |
| **W2A** (`dyl56-hints`) | `plugins/sillynovel-storage/**` (v4 `project_hints`), `src/project-client.mjs`, `src/host-adapter.mjs`, `src/stage-project-controls.mjs`, `tests/m1-project-hints.test.mjs` | Storage v3->v4 + recovery tests, Node unit tests, browser confirm-to-open/never-auto-attach tests |
| **W2B** (`m33-ui-director`) | `src/stage-image-workflow.mjs` (`stale` host-copy delete + `strandedFailed` clear), `src/director-request.mjs`, `src/stage-director-why.mjs`, focused `tests/m2-*` / `tests/m3-*` | Node + browser regressions; 40-case fixture re-measurement only if `PROMPT_VERSION` changes (owner-authorized) |
| **W2C** (`m4-stage-polish`) | `src/stage-view.mjs`, `src/reader-view.mjs`, `style.css`, `tests/m1-reader-browser.test.mjs` | Preload/cross-fade + `prefers-reduced-motion` instant-swap browser tests, narrow/keyboard reachability, integrated Wave 2 campaign |

> **Why W1C and W1D stay conflict-free:** W1C adds `'stale'` to `plugins/sillynovel-storage/image-ledger.mjs` in Wave 1 while W1D performs a pure zero-behavior-change split of `src/stage-view.mjs`; the two-line UI counterpart in `src/stage-image-workflow.mjs` (`stale` host-copy button + `strandedFailed` status clear) lands cleanly in W2B (or in the Wave 1 merge integration commit) with zero merge conflict.

### 4.2 Owner decisions (K1–K6)

To authorize post-Gate-C execution in one turn once Gate C is settled, rule on **K1–K6** (or reply *"Record K1–K6 as recommended"*):

| ID | Decision and options | Concrete recommendation |
| --- | --- | --- |
| **K1** | **Branch & worktree cleanup:** **A**, delete the 68 merged local branches (after removing the 4 clean `.claude/worktrees/*` checkouts), the 87 merged `origin/*` branches, the 4 superseded local `orch/*` worker branches, `codex/m0-shell` (`origin/codex/m0-shell`), and `docs/m3-2-real-run` (`origin/docs/m3-2-real-run`, closed PR #90, superseded into Gate C); **B**, delete only the 68 local + 87 remote `--merged` branches and leave all unmerged branches untouched. | **A.** Removes 160+ obsolete refs and 4 leftover worktrees cleanly now that PR #90 is superseded into Gate C. |
| **K2** | **Evidence retention (`172M` `docs/evidence/`, `130M` `.git`):** **A**, commit only gate records + compact JSON manifests/SHA-256 summaries on future PRs (keeping raw campaign PNGs/logs in `scratch-root`), **and** `git rm` superseded intermediate campaign screenshots/logs/`failed-*` directories from `HEAD` (keeping `gate-b/`, `dyl193/`, `m3-3-d/`, future `gate-c/`, and manifests; **no git history rewrite**); **B**, apply compact manifests to future PRs only and keep all `172M` in `HEAD`; **C**, rewrite git history with `git filter-repo`. | **A.** Cuts checkout/worktree size from `172M` to `<8M` and stops `.git` bloat without rewriting history or breaking a single SHA in `DECISIONS.md` / `STATUS.md`. |
| **K3** | **M3.3 follow-ups (Choice 12 already adopted 2026-11-28):** **A**, extend `Delete the host's copy` (`host-deleted` route + UI) to `stale` rows with a `hostPath`, clear `strandedFailed` error text on heartbeat retry recovery, and update `plugins/sillynovel-storage/README.md` (`deletedSessions` + adopted Choice 12); **B**, fix `strandedFailed` and README only, keeping J5 restricted to `discarded`/`imported`/`abandoned`. | **A.** Closes the retained-file privacy gap for cancelled/timed-out jobs that wrote a late host image and cleans up the PR C review nit + README drift. |
| **K4** | **Harness cleanup & campaign parallelization:** **A**, fix `createHarness()` setup leak, add `CLOSE` to the 7 remaining `context.request` probes, extract shared image-route page helpers, register `gate-c.test.mjs` (`19/6/1` discovery; or `20/6/1` with `m3-image-seam/endpoint.test.mjs` -> recommend `20/6/1` so zero `.test.mjs` files remain unregistered), and parallelize `run.py` (`SN_CAMPAIGN_JOBS=3`, ephemeral text-endpoint ports, canonical `runs.json` order, `ORCH_HEAVY` compliant); **B**, land the fixes and registration (`20/6/1`) but keep `run.py` strictly serial (~32 min). | **A** (with `20/6/1` discovery, registering both `gate-c.test.mjs` and `endpoint.test.mjs`). Cuts full campaign turnaround from ~32 min to ~12–13 min without dropping any checkpoint. |
| **K5** | **`DYL-56` remembered project hints (P1):** **A**, additive SQLite schema v4 `project_hints` in `plugins/sillynovel-storage` keyed by hashed verified conversation locator (`character:<avatar>:<chatId>` / `group:<groupId>:<chatId>`), surfacing a one-click **confirm-to-open** action + `Dismiss` in the visible project bar (**never silent auto-attach**, zero native/settings writes, excluded from bundles); **B**, store hints in `extensionSettings.sillynovel`; **C**, defer `DYL-56`. | **A.** Eliminates the #1 daily-driver friction while keeping strict account isolation, zero native host writes, and explicit attachment authority. |
| **K6** | **Post-Gate-C scope & sequencing:** **A**, complete Gate C first on the untouched runtime, then execute **Wave 1** (4 parallel cleanup/split/harness workers) followed by **Wave 2** (`DYL-56` + Gate C-informed P2 ergonomics/director polish + P3 restrained cross-fades honoring `prefers-reduced-motion` and compact stage chrome; paged dialogue beats as a bounded opt-in follow-up), deferring M3.4 cloud adapters and `DYL-61` public-beta hardening; **B**, run Wave 1 only after Gate C and re-plan Wave 2 separately. | **A.** Delivers clean module boundaries and fast campaigns first, then lands the highest-value daily-driver improvements with one integrated Wave 2 campaign. |
