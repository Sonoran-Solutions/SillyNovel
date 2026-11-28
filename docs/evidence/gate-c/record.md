# Gate C record — candidate 4fe65a7 — started 2026-11-28

**Gate C NOT_RUN.** This record was started from the template at candidate freeze and carries the human gate record and the seven roadmap demonstrations. [Template](../../GATE_C_RECORD_TEMPLATE.md) · [Human gate record](../../TESTING.md#6-human-gate-record) · [Gate C roadmap](../../ROADMAP.md#gate-c--image-workflow) · [Freeze decision](../../DECISIONS.md#gate-c-candidate-frozen-choice-12-adopted-pr-90-superseded--2026-11-28)

The synthetic evidence uses fake ComfyUI on the disposable pinned host. Every owner line and real-session line awaits evidence from its own step. Real-provider policy refusal is NOT_TESTED (J7). The record uses counts, hashes, error codes, versions and observations the owner explicitly marks as non-sensitive. Keep private chat and review text, connection settings, raw logs, live capture output, backups and private filenames outside the repository. [Repository guidance](../../../AGENTS.md)

```text
Gate: C
Candidate full SHA: 4fe65a7ea5fae957859b63b9a0b01a392f98fb90
SillyTavern release and full SHA: synthetic disposable host, 1.19.0 7e8663cd9c184a550b37238218bdd32c6efc68e9
Browser and device: synthetic Chromium 151.0.7922.34. Campaign platform Linux 7.0.0-42-generic x86_64 (pins.json). Physical device checks NOT_TESTED
Relevant extensions/configuration: synthetic SillyNovel with the schema-v3 storage plugin and SillyTavern's Image Generation extension on the disposable pinned host
Assets/providers used: synthetic fixture PNGs, fake ComfyUI and a loopback text fixture
Scenarios exercised: PR C frozen campaign and PR D automated synthetic proof. All seven loopback demonstrations matched expected results
Automated checks actually run: reproduced on 2026-11-28 from 4fe65a7:
  git diff --quiet 5518a51 4fe65a7 -- src index.js style.css manifest.json plugins (exit 0, runtime byte-identical)
  git diff --quiet 69dc4cb 4fe65a7 -- src tests index.js style.css manifest.json plugins (exit 0, runtime and tests byte-identical)
  python3 tests/probes/dyl60/validate.py docs/evidence/m3-3-c/campaign (PASS, 152 frozen inputs, Node 521, storage 283, browser 157, eight native campaigns, 84 native inventory files, 119 artifact hashes)
  python3 tests/probes/dyl60/check-discovery.py (PASS, 18/6/1; gate-c.test.mjs stays unregistered per PR D Choice 1, which remains an unreviewed proposal)
  node --test --test-isolation=none tests/probes/m3-gate-c/gate-c.test.mjs (PASS, 19/19)
  (cd docs/evidence/m3-3-d/proof && sha256sum -c SHA256SUMS) (PASS, all five OK)
  The campaign ran on 5518a512114183f70264deb68e65387721f79515. The automated demo.mjs --proof-loopback ran on 69dc4cb73398691067e39881425810279d246679. Both runs are reused by SHA on 4fe65a7.
Owner feedback (verbatim or clearly attributed, non-sensitive only): NOT_RUN
Owner verdict: NOT_RUN
Remaining blockers: owner host choice and, for the regular install, authorization for a DYL-58 database backup and schema-v3 plugin upgrade. The real-backend session, read-only capture and verdict await separate owner authorization.
Known limitations: synthetic coverage only. Physical gates NOT_TESTED. A real-provider policy refusal is NOT_TESTED (J7). PR D's twelve implementation choices remain unreviewed proposals.
Evidence locations: docs/evidence/m3-3-c/campaign/ and docs/evidence/m3-3-d/proof/

--- Authorizations (DECISIONS entries) ---
Frozen Gate C candidate: Dylan directed "go straight into gate c" on 2026-11-28 (America/Phoenix), recorded as freezing main 4fe65a7 on reused evidence (confirmed by merging the freeze PR). See “Gate C candidate frozen; Choice 12 adopted; PR #90 superseded — 2026-11-28” in DECISIONS.md.
Owner's Gate C session (real backend): NOT_RUN
Read-only capture on the owner's install (capture.mjs), owner's word recorded first: NOT_RUN

--- Host and backend for the real session (decided by the owner before the session) ---
Host used (owner's install, version and SHA, or another named by the owner): NOT_RUN
Deviation from the pinned 1.19.0 7e8663c, if any, and why: NOT_RUN
Storage plugin on that host is the candidate's (schema v3): NOT_RUN
Database backup taken before the plugin first ran there (DYL-58 tool, SHA-256 only, kept outside the repository): NOT_RUN
ComfyUI version and URL as the review shows them: NOT_RUN
Workflow name and SHA-256 as the review shows them: NOT_RUN
Seed policy (fixed / random), as the owner set it in the host: NOT_RUN
ComfyUI embeds its prompt metadata in saved PNGs (observed by capture): NOT_RUN

--- Hard gates, synthetic (reused by SHA) ---
Campaign evidence location and SHA: docs/evidence/m3-3-c/campaign/ on 5518a512114183f70264deb68e65387721f79515, reused by SHA (see runtime diff above, frozen inputs verified by validate.py). artifacts.json SHA-256 d3dfbe71567013e9fa28a31d638623614181bfd99ce9e69c38fe6d51d1b5a082. Package SHA-256 over sorted per-file hashes (find docs/evidence/m3-3-c/campaign -type f | LC_ALL=C sort | xargs sha256sum | sha256sum, Gate B recipe): 4cb377fac34715d6f36b720303f3bf44fa06bf9b2a2dfc5651d32113a239e928.
Synthetic demo observations file and SHA-256: docs/evidence/m3-3-d/proof/observations.json, 73c72ee6ccc2a5c738e055b66c5e7ac2acc20b2a98db83ea401b82b9b78bce4e. Proof ran on 69dc4cb73398691067e39881425810279d246679 and is reused by SHA (see runtime and test diff above).
One eligible request never becomes duplicate jobs (campaign J, M, N and proof cancelled-or-stale reload): PASS. 12 Submit clicks = 12 /prompt = 12 ledger rows. noDuplicateJobs: true, unresolved: 0.
A late image never replaces a newer scene (campaign D, G, M, N and proof timeout and cancelled-or-stale): PASS. Late results stayed stale and the newer scene was kept.
Data actually sent equals the review (campaign B and C wire, T74): PASS. The fixture /prompt body deep-equaled the independently substituted workflow and the reviewed text matched the wire text.
Reading and replying continue: PASS. Four synthetic replies across new background, timeout, cancelled-or-stale and policy refusal (the refusal reply followed the failure).
Canonical files unchanged (campaign O and proof): PASS. canonicalFilesChanged: [], earlierChatMessagesUnchanged: true, imageSettingsUnchanged: true, ledgerHoldsNoChatText: true.
No automatic CGs or outfit batches: PASS. Every fixture /prompt followed a Submit click. noAutomaticGeneration: true.
The 8188 guard: PASS. Tampered requests aborted, sentinelConnections: 0, both fixture logs unchanged during the tamper check.
Capture proof pipeline (synthetic recovery backup and inspect, then capture.mjs --proof-loopback): PASS. 9 files = 9 expected, signatures: true, textFree: true, rowsHashChecked: 6, rowsWhoseHashDiffers: 0. Fixture backend graphs were absent. filesWithoutRow: 0, filesWithSeveralRows: 0, rowsWhoseFileIsMissing: 0, rowsDeleted: 1, rowsDeletedButPresent: 0.

--- Synthetic demonstrations (demo.mjs --owner, the owner watching and clicking) ---
Owner's headed walkthrough: NOT_RUN. The automated --proof-loopback passed on 69dc4cb.
For each block: fixture step | /prompt | ledger rows and states | host files net | replies during the job | matches expected | owner's words
New background: NOT_RUN
Cache hit: NOT_RUN
Rejected candidate (Discard, Delete the host's copy): NOT_RUN
Timeout (held 120 s, then the late image): NOT_RUN
Policy refusal (synthetic, J7): NOT_RUN
Cancelled or stale job (Cancel, a newer scene, a reload and takeover): NOT_RUN
Configured usage limit (five, the sixth refused, still five after reload): NOT_RUN

--- Real session (owner's install, owner's ComfyUI): counts, hashes and the owner's words only ---
Date and time window (the capture's --since): NOT_RUN
New background (Submit to candidate time, import result, usefulness): NOT_RUN
Cache hit (fixed seed, new host files and ledger rows both 0): NOT_RUN
Rejected candidate (host copy deleted, rowsDeletedButPresent must be 0): NOT_RUN
Timeout (owner slowed ComfyUI and 120 s passed, late image applied must be no): NOT_RUN
Policy refusal: NOT_TESTED on a real provider (J7)
Cancelled or stale job (Cancel, newer scene, second tab, reload, anything applied late must be no): NOT_RUN
Configured usage limit (sixth Submit refused, count after reload): NOT_RUN
Reading and replying throughout (owner): NOT_RUN
Canonical text, cards, lorebooks, personas unchanged (owner's report): NOT_RUN
Anything generated that the owner did not submit (owner, must be none): NOT_RUN

--- Real data actually sent (capture.mjs, read-only, outside the repository) ---
Capture command (paths abbreviated, no user or character names), output file SHA-256 (the file stays outside the repository): NOT_RUN
Review texts the owner copied (count and SHA-256 of each, text only if the owner says so): NOT_RUN
New host files (count, each SHA-256, size and PNG signature, names stay outside the repository): NOT_RUN
Backend graph per file (present / absent / unreadable, matched review SHA-256): NOT_RUN
Fields compared (positive, negative, seed if fixed, steps, CFG, sampler, scheduler, denoise, size, model, match / mismatch per field): NOT_RUN
Not in the graph (VAE, clip skip under the six-node workflow): NOT_RUN
Unexplained text inputs (must be 0), node types all on the allowlist (must be yes): NOT_RUN
Ledger (recovery backup then inspect, rows by state, files without a row, files with several rows, rows whose file is missing): NOT_RUN
ComfyUI's own queue history during the window (owner reads in ComfyUI, entries and equality to ledger rows that reached the host): NOT_RUN
Host server log (image request count, error codes and excerpt SHA-256, raw lines stay outside the repository): NOT_RUN
```

A PASS requires the synthetic hard gates on the frozen candidate, every real line shown or explicitly NOT_RUN or NOT_TESTED, zero late applications or duplicate or unrequested jobs, and zero lost canonical text or saved-project changes in the session. Only the owner supplies the verdict and the owner's lines.

Synthetic evidence files: [PR C campaign](../m3-3-c/campaign/) · [PR D observations](../m3-3-d/proof/observations.json) · [PR D checksums](../m3-3-d/proof/SHA256SUMS)
