# Owned npm empty-remove v2 — finite observation protocol

Feature slug: `candidate-catalog-parity`. Prepared 2026-12-03.
Basis: PR #33 merge commit `47682892eab84fc7c1a1bb91f1638f3c1ed3957b`
(`Add prospective optional-empty-remove npm contract v2`).
Status: **PREPARATORY CONTRACT ONLY; NO EXECUTION GRANT, HOOK, OR RESULT**.

This protocol defines one possible future observation of the already reviewed
`owned-empty-ci/v2` contract. It does not amend v2, change a predicate, authorize a runner,
archive, network request, runtime, npm, container, workflow, credential, or security setting.
An owner must make a separate explicit execution decision against the exact future source and
fresh admission evidence. No text, field, approval, review, or result from an earlier action is
that decision. PR #32's unretained output and all previous INDETERMINATE results remain unknown
and unchanged.

## Fixed v2 source binding

The following are the reviewed PR #33 source identities, not authorization to import or run them:

| Source | SHA-256 |
| --- | --- |
| `docs/spikes/fixtures/npm-preparation-probe-v2.mjs` | `2fe35ef9ae647b0cc506e615596a07dddc8b403a7900c4ba8c219aea4e8c0c68` |
| `docs/spikes/fixtures/npm-observation-v2.mjs` | `f85c038d6d188a6fc3d03bc3f34beab99ad679bbf093e2793d24223b9c20d385` |
| `docs/spikes/fixtures/run-npm-same-job-control.mjs` | `8eb8c1df036b5c762c9481f54bbb671bafb5049b65fbf77a290643dd0a4bffb6` |
| `docs/spikes/fixtures/run_npm_same_job.py` | `c498100727a2b7206ea82af4eac1ab3606ff1719e7551cc6cb87ee8f8f1c0126` |
| `docs/spikes/fixtures/test-npm-empty-remove-v2.mjs` | `be6b8f15560cd5716866573b4dd395e4448c9646d973fd98c470bb57c7155398` |
| `.github/workflows/quality.yml` | `4c57fbef9d95ef9fc53d5ee7a4046761554e9b7abaed08c13cbe54607cd5a2f7` |

Before any future decision, verify these identities against the exact candidate tree and its
native base/head/test-merge bindings. Preserve the v1/original pins, all prior evidence, and
the v2 pre-import pin checks. A changed byte, missing source, substituted checkout, unbound
test-merge parent, dirty source, or unexplained workflow difference is a pre-capture STOP.
Do not silently refresh this table; a source change requires new implementation review and a
new contract review. The selected version must remain `owned-empty-ci/v2`.

## Prerequisites: known and unset

| Admission fact | State in this preparation | Future gate |
| --- | --- | --- |
| v2 contract and five source hashes above | KNOWN from PR #33 review | Exact byte verification on candidate; otherwise STOP |
| Previous event shape | KNOWN as precedent only: same-repository first `pull_request.opened`, attempt 1, native checkout/test-merge parents | Require this shape only if the owner separately selects the existing `quality.local` route; do not treat precedent as an active trigger |
| Expected runtime/archive evidence | KNOWN as prior recorded evidence: Node 24.22.1/npm 11.19.1, fixed official archive SHA `eb6728e77c576a35162c122c45ccadf224d89ff00abc8dae46cc2897c6002d7c`, prior cache and runtime pins | Recheck exact existing source pins and availability during fresh admission; no substitute or fallback |
| v2 prior offline verification | KNOWN: implementation reports 10/10 synthetic groups; Bashir's PR #33 review is PASS for the amendment | Not an execution check or grant; preserve exact-head review/checks as separate gates |
| Next PR number, fresh branch, head, base, native test-merge SHA/ordered parents, event ID and run attempt | UNSET | Owner must bind all before any one-use capture path; require same-repository `opened`, attempt 1, exact identities; any mismatch or replay skips/stops |
| Explicit owner decision to run this one observation | UNSET | Must be new, explicit, finite, and tied to the reviewed exact source/event. No PR text or historical approval supplies it |
| Current runner availability, selected route/image, required tool/runtime inputs | UNSET | Verify on the selected existing route at admission. Missing or drifted prerequisite is a pre-capture STOP; no install/configuration or alternate route |
| Current CI/time budget and actual selected filesystem capacity | UNSET | Fresh in-owner checks before any owned mkdir or GET. Read `statvfs` once for each pinned anchor, `runner_temp` and `toolcache`; validate each independently, even if they share a device. Each snapshot must have integer non-boolean `1 <= fragmentBytes <= 4096`, integer non-boolean `0 <= availableBlocks <= 9223372036854775807`, and `availableBytes = fragmentBytes * availableBlocks >= 1,288,490,188`. Retain both `{label,fragmentBytes,availableBlocks,availableBytes}` entries. Old Mac/runner measurements are not current admission |
| Clean tracked tree and exact input manifest/lock hashes for the candidate | UNSET | Verify before capture and retain exact values; dirty or changed inputs STOP |
| One-use workflow hook, retention destination, and removal/retirement plan | UNSET and currently retired | Do not configure now. If separately authorized, exact-event one-use guard must be independently reviewed and retired immediately after its sole result |
| Secrets, credentials, security-setting changes, paid resources | NOT required by this protocol | Must remain absent; discovery that any is required is STOP and return for a new decision |

An unmet or unverifiable prerequisite stops before the next phase. The decision owner may
decline execution; silence, elapsed time, stale budget observations, successful prior runs,
documentation wording, and absent fields mean **unset**, never satisfied.

## Sole bounded observation, if separately authorized

Before capture, the existing pure policy/capacity, corrected-mode, and failure-witness checks
must pass on the exact candidate; these are admission checks, not substitutes for the later
observation. If any fail, stop before acquisition. At most one exact first-open event and
attempt 1; no synchronize/reopen/manual rerun, duplicate
capture, replay, retry, redirect, resume, mirror, fallback, reacquisition, or second observation.
Use only the already reviewed owner/controller and existing restricted child on the separately
selected existing route. No change to v2 acceptance or any execution/cleanup gate is allowed.

Keep the approved fixed limits: one anonymous GET of the pinned official archive, at most
96 MiB and 60 seconds; zero retries/redirects/substitutions; exact archive digest, three cache
file hashes and nine runtime records; total admitted peak <=1,288,490,188 bytes; one CI step
<=240 seconds and overall deadline <=235 seconds; preparation <=120 seconds; child <=90 seconds
plus its independent <=10-second cleanup; owner cleanup <=15 seconds. Observe actual statvfs
and overlap accounting on the selected runner. Capacity snapshots are not reservations, and
logical Docker reserves/image size are not measured physical Docker usage. Retain the existing
network-none, non-root, read-only child, resource limits, exact mounts/environment, owned empty
graph, and fixed input/output/source checks without expansion.

Require the unchanged v2 probe and full-observation validator. The only schema delta remains:
optional `remove` is accepted only as an empty array; `removed` remains a safe nonnegative
integer, including positive values; every other key, predicate, required field, ordering,
output/source check, and cleanup gate is unchanged. No raw ci stdout/body or arbitrary
environment/configuration is retained.

## Stop, retry, and reconciliation rules

Stop at the first mismatch, missing prerequisite, failed check, timeout, limit, unavailable
observation, unexpected result, or uncertainty. Record the first stage/exit/signal/timeout and
bounded v2 witness when available. Do not retry or repair in place. Any later attempt requires a
new explicit owner decision and fresh review/admission; this protocol itself permits zero runs.

Regardless of outcome, run only the already-reviewed bounded cleanup for acknowledged owned
objects. Before closeout, reconcile: retire the one-use hook and restore the normal workflow;
verify child and owner cleanup both complete, uncertainty false, and no remaining owned paths;
verify no cache, marker, archive, stage, runtime, image, container, or temporary fixture
persists; verify source and tracked inputs against their pre-capture bindings; retain only the
allowed inert evidence; preserve historical receipts byte-for-byte; and record the consumed
event/attempt so it cannot be replayed. Cleanup uncertainty, residual objects, source drift,
failed hook retirement, or incomplete reconciliation stays unresolved and blocks any further
action. Never infer cleanup from a client exit alone.

Retain a first receipt <=64 KiB, sanitized failure witness <=2,048 bytes, npm inventory <=4 MiB,
and archive manifest <=2 MiB, each bound to source hashes, candidate/base/head/test-merge, event,
attempt, run/job, `npmContractVersion`, actual reached checkpoints, raw controller status,
limits, source preservation, and both cleanup records. Full inert inventory/manifest retention
is seven days; preserve the small receipt as durable evidence. Upload no executable, archive,
installed runtime, or persistent cache. Retention failure is itself recorded and cannot turn a
failed capture into success. Do not rewrite earlier receipts or populate fields from inference.

## Outcome rubric under unchanged v2

Report the controller's literal status and this protocol classification separately; never
rewrite the original oracle result or claim qualification beyond this owned empty graph.

- **PASS (this observation only):** complete accepted v2 observation; exact version and all
  original and v2 checks pass in order; required observer/version/empty-ci checkpoints pass;
  input/output/lifecycle and pre/post source checks pass; all bounds hold; both cleanups and
  reconciliation complete without uncertainty; all required evidence is retained and bound.
- **FAIL (observed v2 rejection):** a specific v2 or unchanged predicate is reached and
  explicitly rejects the observation, with the failing stage and bounded evidence retained and
  cleanup/reconciliation complete. This is a negative result, never a qualification. Preserve
  the controller's recorded status even if it says `INDETERMINATE`.
- **INCONCLUSIVE:** a required predicate/checkpoint is not reached or not retained; an input,
  source/event binding, admission fact, or outcome is missing/ambiguous; an infrastructure or
  timeout failure prevents judgment; evidence or retention is incomplete; or cleanup/reconciliation
  is uncertain. Do not infer a pass/fail predicate from absent fields, byte counts, prior runs,
  or external material.

Every outcome consumes the sole event/attempt. Historical observations remain as recorded.
Dependencies, nonempty installs, upstream package/config/build execution, browser/site parity,
production promotion, security changes, and full Missions 9/10 remain outside this protocol.

## Preparatory review receipt

Independent Bashir review of this docs-only candidate: **PASS**, 2026-12-03. The initial review
required separate `runner_temp`/`toolcache` capacity records and the full PR #33/workflow source
reference; both were resolved in this document. Delta rereview found no remaining actionable
issues. Review scope was this preparatory contract and its PROJECT pointer; no tests or execution
actions were run by Bashir.
