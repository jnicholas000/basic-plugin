# Basic Plugin Roadmap

> Last reviewed: 2026-09-26  
> Repository: `jnicholas000/basic-plugin`

## Purpose

Basic Plugin is Jonathan's **Copilot customization incubation and marketplace lab**.

It has two primary jobs:

1. **Marketplace and website experimentation**
   - Clone useful Awesome Copilot site and marketplace patterns.
   - Test adaptive upstream synchronization, local branding, generated catalogs, marketplace publication, and GitHub Pages behavior.
   - Keep clone-specific synchronization and migration logic in this repository.

2. **Artifact incubation**
   - Store and exercise useful skills, agents, prompts, hooks, MCP configurations, and plugin experiments that do not belong in Starfleet.
   - Provide a neutral personal proving ground for capabilities that may later be adapted for work.
   - Keep experiments portable and free of work-specific credentials, source code, or private internal data.

Basic Plugin is **not** the reusable CI engine. Reusable quality checks belong in **AI Quality Control (AQC)**.

---

## Repository Ownership Boundary

### Basic Plugin owns

- Awesome Copilot-derived website structure and local site wrapper.
- Upstream website synchronization, change classification, and clone migration behavior.
- Generated marketplace/site artifacts and publication workflows.
- Plugin packaging and materialization behavior specific to this repository.
- Runtime experiments such as capability collision warnings and trust prompts.
- Official/Experimental presentation and artifact lifecycle metadata.
- Incubating skills and agents that do not fit Starfleet.
- Personal-environment smoke tests and integration fixtures.
- Research/prototypes for enterprise transfer patterns.

### AQC owns

Anything that is a **reusable quality or governance check** and could reasonably be consumed by another repository:

- artifact structure/schema validation;
- reference/link validation;
- security and malicious-behavior checks;
- provenance and immutable-reference checks;
- ownership/lifecycle validation;
- duplicate/collision analysis used as a CI check;
- behavioral evaluation harnesses;
- Waza or other evaluation adapters;
- scheduled semantic-health evaluation primitives;
- CI/check auditing;
- reusable marketplace/plugin validation profiles.

Basic Plugin should **consume AQC**, not fork copies of AQC checks.

### Clone-specific exception

Checks that exist only to safely maintain the Awesome Copilot website clone remain in Basic Plugin, including:

- upstream website diff classification;
- structural-change detection;
- framework migration detection;
- clone-specific generated-output comparison;
- branding-wrapper compatibility;
- upstream sync PR generation and auto-merge eligibility.

If a clone check later proves generally useful beyond this repository, promote the reusable portion into AQC and keep only the Basic Plugin adapter here.

---

# Roadmap

The stable mission IDs below retain the numbered missions and their original outcome,
scope and priority. The bounded Mission 1 register is reconciled against repository
main `2fe9ab9f2a9ecad7619d3fe1dfd76fc58fb17737` (PR #34). Checked Tasks mean only
the stated, evidenced scope is complete; they do not imply Mission acceptance,
live runtime qualification or permission to execute. Missions 2–9 retain their
existing outcome/planning bullets pending source-evidence Task decomposition;
no overall completion fraction is inferred.

[PROJECT.md](PROJECT.md#one-next-action) owns the operative One Next Action.
This register does not select a new live action, change approval gates or
supersede that pointer.

## Mission 1: Adaptive Awesome Copilot Site Clone

**Mission ID:** `BP-M1`

**Outcome:** Basic Plugin hosts a recognizable local marketplace experience from a reproducible vendored Awesome Copilot website while absorbing safe upstream changes with minimal maintenance.

### Evidence-backed Task register (BP-M1)

The historical foundation, baseline, in-progress, next and acceptance sections
below are retained as design and delivery history. The Task register records the
current bounded checkpoints without changing that acceptance boundary.

#### Phase BP-M1-P1: Structural baseline and guardrails

- [x] {#BP-M1-P1-T1} **Record the original tiered sync guardrail.**
  [PR #7](https://github.com/jnicholas000/basic-plugin/pull/7)
  implemented routine/review/architecture classification and the regression
  suite. The original automated routine path is historical; current automatic
  advancement remains stopped. This is not proof of today's live sync.
- [x] {#BP-M1-P1-T2} **Establish the local structural adapter.**
  [PR #10](https://github.com/jnicholas000/basic-plugin/pull/10) completed the
  bounded migration from the prior Holo prototype to the current upstream page
  structure. The local catalog remains the resource source; reviewed architecture
  identity and mapping are retained in [website/UPSTREAM.md](website/UPSTREAM.md)
  and [website/upstream-baseline.json](website/upstream-baseline.json).
  This remains the production structural baseline, not vendored-site parity.

#### Phase BP-M1-P2: Inert candidate preparation

- [x] {#BP-M1-P2-T1} **Establish the first bounded vendoring foundation.**
  [PR #12](https://github.com/jnicholas000/basic-plugin/pull/12) and
  [the bounded slice](docs/vendor-slice.md) implement neutral copy/prune/keep
  configuration, a three-file exact-SHA seed with deterministic provenance,
  required local catalog overlay and read-only four-state static preflight.
  Secret-free generation, trusted data-only AQC validation and artifact-promotion
  separation are implemented; the seed is not a candidate build or parity result.
- [x] {#BP-M1-P2-T2} **Materialize the reviewed candidate source as inert data.**
  [PR #18](https://github.com/jnicholas000/basic-plugin/pull/18) and
  [candidate materialization](docs/candidate-materialization-plan.md) record
  121 inventoried files, all twelve required inputs and 11/11 focused vendor
  tests. Result: `MATERIALIZED_UNVALIDATED_SITE`. The throwing catalog guard,
  accepted inputs/outputs and production structural adapter remain unchanged.
- [x] {#BP-M1-P2-T3} **Project the local catalog from committed HEAD as data.**
  [The implemented projection](docs/candidate-catalog-projection-implementation.md)
  and [consumed-field contract](docs/candidate-catalog-field-contract.md) derive
  plugin, agent, skill and search payloads from the same local Git inventory,
  requiring complete local history and no implicit object fetch. Result:
  `LOCAL_CATALOG_PROJECTED_UNVALIDATED_SITE`. No website activation, install
  action or site parity has been established.

#### Phase BP-M1-P3: Prospective owned npm v2 observation boundary

- [x] {#BP-M1-P3-T1} **Implement the prospective empty-remove npm contract v2.**
  [PR #33](https://github.com/jnicholas000/basic-plugin/pull/33) and
  [the offline amendment](docs/spikes/candidate-npm-empty-remove-v2-implementation.md)
  permit optional `remove` only as an empty array; ten synthetic groups verify
  the bounded amendment. V1 and all six historical receipts remain unchanged;
  prior INDETERMINATE outcomes are not reclassified. No actual npm/runtime qualification
  or retry is established.
- [x] {#BP-M1-P3-T2} **Document and review the finite v2 observation protocol.**
  [PR #34](https://github.com/jnicholas000/basic-plugin/pull/34) and
  [the protocol](docs/spikes/candidate-npm-empty-remove-v2-observation-contract.md)
  preserve the exact source pins, fresh admission conditions, independent
  review, one-observation limit, cleanup and outcome rubric. Preparatory only:
  no execution grant, active hook or result.
- [ ] {#BP-M1-P3-T3} **Bind fresh source, event, resource and owner decision.**
  **Blocked / unset.** Before any separately selected observation, establish
  the exact future source and native test-merge/event/attempt identities,
  current runner and tool/runtime evidence, CI/time budget and both independently
  checked capacity anchors, clean inputs, reviewed one-use guard and retention/
  retirement plan. Require a new explicit finite owner decision; a prior
  approval, successful control, document or elapsed time is not that decision.
  Follow the exact [protocol prerequisites](docs/spikes/candidate-npm-empty-remove-v2-observation-contract.md#prerequisites-known-and-unset).
- [ ] {#BP-M1-P3-T4} **If separately authorized, observe the one exact owned v2
  empty graph and retain its literal outcome.** **Blocked by BP-M1-P3-T3;
  not executed.** Preserve the bounded admission checks, no retry/fallback,
  first failure witness, post-input preservation, both cleanups and hook
  retirement. A PASS applies only to this observation, not a dependency or
  upstream build. A FAIL or INCONCLUSIVE remains nonqualifying; do not
  reclassify historical INDETERMINATE results. See the
  [protocol outcome rubric](docs/spikes/candidate-npm-empty-remove-v2-observation-contract.md#outcome-rubric-under-unchanged-v2).

#### Phase BP-M1-P4: Candidate integration and parity

- [ ] {#BP-M1-P4-T1} **Prepare candidate-only asserted local source/install/nav
  overlays against the inert projection.** **Gated / not selected.** Preserve
  overlay/source identity and the throwing guard until the separate execution
  boundary is supported; the raw projection does not activate a website.
  See [catalog-parity plan](docs/candidate-catalog-parity-plan.md).
- [ ] {#BP-M1-P4-T2} **Prove credential-free candidate dependency/build and
  browser/site parity.** **Gated / not selected.** Require the separate reviewed
  npm and upstream execution gate, then exact candidate build/browser/clone
  evidence; do not infer parity from prior structural publication.
- [ ] {#BP-M1-P4-T3} **Prove the full trusted validation and artifact-promotion
  path for the vendored site.** **Gated / not selected.** Require the candidate
  build/smoke output, trusted artifact-only AQC and validated-artifact promotion
  evidence, including both pre/post-merge paths. Preserve accepted pins,
  production adapter and automatic-baseline stop unless the existing acceptance
  gates are met. See [vendoring direction](docs/upstream-vendoring-direction.md).

### Completed foundation

- PR #7 classifies upstream website changes as `routine`, `review`, or `architecture`.
- Routine changes remain eligible for automated validation and merge.
- Broader non-architectural changes require human review.
- Architecture migrations preserve the reviewed pin and create a durable manual path.
- The first live architecture comparison identified the September 2026 Astro 7 + React 19 + Primer Brand rewrite as an architecture migration, recorded in issue #9.

### Completed baseline

- PR #10 established the thin structural adapter as the proven baseline for the current Awesome Copilot architecture.
- Basic Plugin's local marketplace data is the only displayed artifact source.
- The reviewed architecture identity and source mapping are recorded in `website/upstream-baseline.json` and `website/UPSTREAM.md`.
- Clone-specific validation detects generated-site drift and protects the no-upstream-catalog boundary.

### In progress

- Define and implement the vendored-upstream trust boundary, beginning with read-only static candidate preflight and neutral vendor configuration.

### Target architecture

The next implementation should replace hand-authored upstream-like UI with:

```text
resolve candidate Awesome Copilot SHA
  → read-only static preflight
  → routine/review only: credential-free vendoring + overlay + build
  → browser smoke + clone checks
  → trusted artifact-only AQC validation
  → final classification + write-capable orchestration
```

See [docs/upstream-vendoring-direction.md](docs/upstream-vendoring-direction.md).

### Next

- Add neutral vendor configuration with a full accepted SHA plus copy/prune/keep rules.
- Add a read-only static candidate preflight before any upstream candidate code can execute.
- Run candidate vendoring/build/smoke validation only in a credential-free sandbox.
- Run private AQC in a separate trusted job against sandbox-produced artifacts as data; do not execute candidate scripts there.
- Redesign post-merge quality/publication so credential-bearing jobs promote validated artifacts instead of rebuilding vendored code.
- Keep write-capable orchestration separate and make it consume evidence/validated artifacts only.
- Keep automatic merge limited to an explicit non-executable allowlist, and disabled entirely until the post-merge boundary is proven.
- Treat the vendored tree as generated state and record provenance plus a deterministic tree digest.
- Move local site customization into fail-closed overlay rules rather than a long-lived fork.
- Derive classifier integration points from named overlay rules.
- Upgrade change classification to `routine`, `review`, `architecture`, and `indeterminate`.
- Make `routine` an explicit non-executable allowlist; implementation/config/dependency/build-tooling changes require human review regardless of size.
- Keep classification policy and architecture thresholds in reviewed configuration.
- Add production-build browser smoke coverage before enabling routine baseline advancement.
- Keep framework-migration and clone-specific validation logic local to Basic Plugin.

### Acceptance

- Routine upstream changes can land with no manual code edits when all required validation passes.
- Architecture changes create an explicit migration task instead of silently rewriting the site.
- Local branding/customization remains intact after routine syncs.
- No Awesome Copilot resource catalog is silently imported.

---

## Mission 2: Marketplace and Publication Reliability

**Mission ID:** `BP-M2`

**Outcome:** Authored artifacts produce a deterministic installable plugin, marketplace branch, and site projection.

### Work

- Preserve `main` as authored source.
- Preserve `marketplace` as generated/materialized distribution output.
- Keep materialization deterministic and remove stale generated content.
- Validate all capabilities survive packaging, including hooks, MCP configuration, agents, and skills.
- Keep publication serialized.
- Resolve the outstanding Pages deployment problem.
- Verify Git author identity requirements for generated publication commits.
- Distinguish successful marketplace publication from successful Pages deployment.
- Add end-to-end evidence for install, package generation, marketplace publication, and Pages.

### Publication evidence reconciliation (not Mission acceptance)

- The historical [Pages run 35241623140](https://github.com/jnicholas000/basic-plugin/actions/runs/35241623140)
  failed during job setup before deployment. Preserve that failure.
- Later structural-only publication succeeded: marketplace
  [run 42164138215](https://github.com/jnicholas000/basic-plugin/actions/runs/42164138215)
  completed prepare/validate/publish and Pages
  [run 42164210875](https://github.com/jnicholas000/basic-plugin/actions/runs/42164210875)
  completed the deploy action. These job observations do not establish candidate
  parity or a current hosted site check. The connector did not expose those job
  source heads; the exact prior PR #33 merge `47682892eab84fc7c1a1bb91f1638f3c1ed3957b`
  separately records successful marketplace
  [run 42217819263](https://github.com/jnicholas000/basic-plugin/actions/runs/42217819263)
  and Pages [run 42217915497](https://github.com/jnicholas000/basic-plugin/actions/runs/42217915497).
- On current main at the PR #34 merge `2fe9ab9f2a9ecad7619d3fe1dfd76fc58fb17737`,
  marketplace [run 47209914066](https://github.com/jnicholas000/basic-plugin/actions/runs/47209914066)
  completed prepare/validate/publish, but Pages
  [run 47210066204](https://github.com/jnicholas000/basic-plugin/actions/runs/47210066204)
  failed at `actions/deploy-pages` after configuration and artifact upload passed.
  Current Pages deployment is therefore not established. The cause and current
  site behavior were not inspected here; no rerun or publication is selected.

These are scoped historical workflow observations for the structural adapter.
They do not establish end-to-end installation/runtime, vendored candidate parity,
current Pages success or Mission 2 acceptance. The existing Mission 2 work and
acceptance remain in scope, with Task-level decomposition pending.

### Acceptance

- Re-running generation from the same source produces equivalent output.
- Generated content is never the canonical authored source.
- Publication cannot silently omit declared capabilities.
- Successful CI does not falsely imply that the public site deployed.

---

## Mission 3: Official and Experimental Artifact Lifecycle

**Mission ID:** `BP-M3`

**Outcome:** The repository can safely host both stable artifacts and work-in-progress contributions without pretending they have equal trust.

### Lifecycle

```text
Contribution
   ↓
Deterministic validation
   ↓
Experimental
   ↓
Usage + evaluation + health evidence
   ↓
Promotion review
   ↓
Official
```

### Work

- Use a central repository-path registry for Experimental lifecycle metadata rather than inventing format-specific frontmatter.
- Candidate metadata includes owner, lifecycle status, added date, optional review date, and notes.
- Present **Official** and **Experimental** distinctly on the site.
- Require an owner for contributed artifacts.
- Treat the contributor as owner only when that is explicitly represented by repository policy/metadata.
- Add collision/duplicate checks before admission.
- Define promotion criteria from Experimental to Official.
- Define deprecation/retirement behavior.
- Ensure artifacts can remain Experimental without becoming invisible or implicitly Official.
- Treat `reviewBy` as metadata only until an explicit policy defines what happens when the date arrives; do not silently remove, block, promote, or deprecate an artifact.

### AQC dependency

Reusable lifecycle, schema, security, provenance, and promotion checks belong in AQC. Basic Plugin owns the metadata conventions, site presentation, workflow wiring, and experiment fixtures.

---

## Mission 4: Trust and Third-Party Capability Safety

**Mission ID:** `BP-M4`

**Outcome:** A user can experiment with third-party capabilities without confusing "I chose to trust this" with "this is enterprise approved."

### Trust states to prototype

- **Approved**: reviewed under the governing repository/process.
- **User accepted**: explicitly accepted by the user for a specific artifact identity.
- **Unverified**: discovered but not approved or accepted.
- **Blocked**: explicitly disallowed by policy or evidence.

### Work

- Bind trust to a meaningful artifact identity such as version, source ref, and/or content hash rather than display name alone.
- Prototype a user-acceptance registry that does not modify the third-party artifact.
- Extend trust handling from individual skills to installed plugins containing multiple capabilities.
- Preserve the ability for users to author normal local/workspace skills without forcing them through central publication.
- Continue the Capability Sentinel/collision work as advisory rather than mutation/blocking.
- Investigate whether current Copilot hook surfaces can reliably provide pre-use warnings.
- Keep trust warnings separate from quality certification.

### Research

- Compare artifact-level trust with complementary controls such as managed plugin settings, Artifactory-style distribution, and network/security controls.
- Treat those systems as additional layers, not replacements for artifact provenance and review.

---

## Mission 5: Artifact Health and Relevance

**Mission ID:** `BP-M5`

**Outcome:** Experimental and Official artifacts do not quietly fossilize while the surrounding ecosystem changes.

### Work

- Run a health review approximately every two weeks.
- Detect deterministic staleness such as:
  - broken links/references;
  - missing dependencies;
  - renamed/deprecated APIs;
  - invalid schemas;
  - abandoned ownership;
  - security/provenance failures.
- Add AI-assisted semantic review for questions deterministic checks cannot answer, such as:
  - Does the skill still describe the current tool?
  - Are its instructions still meaningful?
  - Has the ecosystem made the artifact redundant?
  - Does the artifact conflict with newer platform behavior?
- Record health state separately from lifecycle state.
- Flag stale artifacts for review rather than silently deleting them.

### AQC dependency

The reusable health/evaluation engine belongs in AQC. Basic Plugin owns scheduled orchestration, fixtures, displayed status, and artifact-specific remediation work.

---

## Mission 6: Behavioral Evaluations

**Mission ID:** `BP-M6`

**Outcome:** Promotion decisions rely on behavior evidence, not merely valid Markdown and optimistic vibes.

### Work

- Preserve portable evaluation scenarios and expected behavior.
- Keep manual smoke testing as a separate activity from automated behavioral evaluation.
- Use AQC as the intended reusable evaluation entry point.
- Keep scenarios runner-neutral so the repository can adopt Waza without rewriting the evaluation contract.
- Treat Waza as the likely long-term runtime once its maturity is sufficient; pin/checksum pre-1.0 versions used experimentally.
- Do not build a permanent custom Copilot CLI evaluation framework merely to work around temporary Waza maturity limits.
- Run deeper behavioral evaluations primarily for Experimental → Official promotion and periodic health review rather than making every early contribution expensive.
- Keep evaluation evidence attached to the artifact/version tested.

### AQC dependency

Evaluation runners, scoring contracts, adapters, reusable scenarios, and CI integration belong in AQC. Basic Plugin provides artifact fixtures and consumes results.

---

## Mission 7: Customization Collision and Environment Doctor

**Mission ID:** `BP-M7`

**Outcome:** Users can understand which skills, agents, MCPs, plugins, instructions, and hooks overlap before debugging an invisible precedence problem for three hours.

### Work

- Continue `capability-collision-detection` and Capability Sentinel experiments.
- Detect exact duplicates, naming collisions, path shadowing, and likely semantic overlap.
- Surface precedence and origin where the host exposes enough evidence.
- Keep runtime warnings read-only.
- Separate:
  - reusable static CI collision checks → AQC;
  - local/runtime inventory and advisory diagnostics → Basic Plugin.
- Explore a broader "Customization Doctor" report that inventories the active customization environment.

---

## Mission 8: Incubate Skills and Agents Outside Starfleet

**Mission ID:** `BP-M8`

**Outcome:** Useful capabilities have a home even when they are not part of the Starfleet architecture.

### Candidate areas

- Jira ACLI automation guidance and safety boundaries.
- Tool-selection guidance that keeps ACLI, TWG CLI, and Rovo MCP responsibilities separate.
- Plugin companion/trust guidance.
- Marketplace/catalog maintenance helpers.
- Site/clone migration helpers.
- Artifact ownership and lifecycle helpers.
- Health/relevance review agents.
- Enterprise customization discovery/diagnostic agents.
- Other bounded capabilities that are useful for work experimentation but do not belong in Starfleet.

### Rules

- Check the existing inventory before adding another artifact.
- Extend an existing capability when that is cleaner than creating a near-duplicate.
- Use neutral examples and fixtures.
- Keep work secrets, internal source, private endpoints, and company-only data out of the personal repository.
- Do not duplicate tool-vendor skills when the installed tool already supplies the capability unless a demonstrated gap exists.

---

## Mission 9: Enterprise Portability Experiments

**Mission ID:** `BP-M9`

**Outcome:** Personal experiments can inform a work implementation without pretending the personal repo is the enterprise production system.

### Research/prototypes

- Enterprise baseline plugin plus team-specific extensions.
- Managed marketplace/plugin settings.
- MCP allowlists and policy boundaries.
- Artifactory/distribution integration patterns.
- Network/security control interaction.
- User trust versus enterprise approval.
- Automatic update behavior.
- Companion/builder experiences for producing team-specific extensions from approved foundations.

### Boundary

Basic Plugin proves portable patterns. Enterprise identity, credentials, internal registries, private URLs, proprietary data, and production policy remain work-environment concerns.

---

# Priority Order

1. **Preserve the merged adaptive clone guardrails and structural-adapter baseline as migration evidence.**
2. **Migrate Mission 1 to vendored upstream + assertive overlay and prove the full preflight/sandbox/trusted-validation/artifact-promotion path.**
3. **Fix Pages and complete end-to-end marketplace/site publication evidence.**
4. **Define Official/Experimental lifecycle metadata and display it on the site.**
5. **Wire missing reusable governance checks through AQC rather than implementing them locally.**
6. **Add trust identity/user-acceptance experiments and expand collision diagnostics.**
7. **Add scheduled artifact health review using AQC evaluation primitives.**
8. **Expand the incubated skill/agent catalog only as concrete needs arise.**
9. **Use the resulting system as the proving ground for enterprise portability experiments.**

---

## Decision Rule for New Work

When a new idea arrives:

1. **Is it a reusable CI/evaluation/security/governance check?**  
   Build it in AQC and consume it here.

2. **Is it specific to cloning, synchronizing, branding, generating, or publishing this marketplace/site?**  
   Keep it in Basic Plugin.

3. **Is it a runtime skill/agent/hook/plugin experiment that does not fit Starfleet?**  
   Incubate it in Basic Plugin.

4. **Is it work-specific configuration, policy, identity, private data, or enterprise deployment?**  
   Keep the portable pattern here, but adapt and validate the real implementation at work.
