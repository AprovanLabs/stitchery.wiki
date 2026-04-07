# Approach: UTDK Doc Augmentation

## Strategy

Use a phased serial approach with one shared foundation partition, followed by the load pipeline, then the augmentation/output work, and finally a dedicated integration partition that wires the workflow into the existing bundler CLI and validates the full end-to-end experience.

This initiative is brownfield and touches the existing `packages/bundler` generation flow, so the strategy is to extend current module boundaries rather than replace them. The implementation should keep the docs pipeline explicit:

1. Establish shared cache paths, manifest types, hash/staleness rules, and typed error contracts.
2. Build the `load` phase that discovers, validates, and persists source material under `.registry`.
3. Build the `augment` phase after `load`, reading the cached corpus and rendering package-local docs plus additive metadata.
4. Wire both phases into the CLI and exported bundler entrypoints without regressing the existing `generate` flow.

Because this initiative uses no PR boundaries in the current lifecycle, feature branches can merge directly back into the initiative branch once reviewed and reflected. The partitions below are still required because they define branch scopes, conflict boundaries, and task ownership.

## Partitions (Feature Branches)

### Partition 1: Docs Foundation & Contracts -> `feat/docs-foundation`
**Modules**: `packages/bundler/src/provider.ts`, `packages/bundler/src/docs/types.ts`, `packages/bundler/src/docs/manifest.ts`, `packages/bundler/src/docs/hash.ts`
**Scope**: Establish the shared filesystem contract and metadata contract for the docs pipeline so later partitions can build against stable interfaces instead of inventing their own shapes.
**Dependencies**: None

#### Implementation Steps
1. Add path helpers for `.registry` cache roots, manifest locations, source directories, and package docs output targets.
2. Define shared TypeScript models for references, source files, manifests, package docs metadata, and typed pipeline errors.
3. Implement manifest read/write helpers plus versioning hooks for schema evolution.
4. Implement OpenAPI hash helpers and stale-detection primitives used by augmentation and safe overwrite logic.
5. Add focused unit tests for path resolution, manifest round-tripping, and hash behavior.

### Partition 2: Docs Load Pipeline -> `feat/docs-load-pipeline`
**Modules**: `packages/bundler/src/docs/discover.ts`, `packages/bundler/src/docs/validate.ts`, `packages/bundler/src/docs/fetch.ts`, `packages/bundler/src/docs/load.ts`, `packages/bundler/src/docs/*.test.ts`
**Scope**: Implement the maintainer-facing `load` phase that discovers candidate references from registry input, package metadata, and OpenAPI; validates them; fetches source pages; and writes `.registry/.../manifest.json` plus `index.md`.
**Dependencies**: Requires Partition 1

#### Implementation Steps
1. Implement source discovery precedence rules between registry seed input, existing package metadata, and OpenAPI-derived references.
2. Implement MVP validation logic using HTTP success plus canonical URL capture.
3. Normalize fetched source material into stored Markdown plus optional raw metadata snapshots.
4. Generate the orienting `index.md` from manifest data, warnings, and source categories.
5. Add tests for validation failures, partial-source success, source precedence, and index generation.

### Partition 3: Docs Augmentation & Package Outputs -> `feat/docs-augment-output`
**Modules**: `packages/bundler/src/docs/grouping.ts`, `packages/bundler/src/docs/prompt.ts`, `packages/bundler/src/docs/augment.ts`, `packages/bundler/src/render.ts`, `packages/bundler/prompts/*`, `packages/bundler/src/render.test.ts`
**Scope**: Implement the `augment` phase that reads cached docs inputs, applies a separate output-style prompt, maps output to OpenAPI groupings, and writes package `README.md`, `docs/**`, and additive `utdk.docs` metadata.
**Dependencies**: Requires Partition 2

#### Implementation Steps
1. Add prompt asset loading and hashing for the separate output-style prompt.
2. Implement deterministic grouping based on OpenAPI tags and access paths, with a documented fallback strategy.
3. Extend renderers so provider `README.md` and `package.json` can consume augmentation inputs and output metadata safely.
4. Implement package-local docs generation under `packages/utdk/<provider>/docs`.
5. Add tests for grouping behavior, metadata rendering, prompt loading, and README/docs output structure.

### Partition 4: CLI Integration & End-to-End Safety -> `feat/docs-cli-integration`
**Modules**: `packages/bundler/src/cli.ts`, `packages/bundler/src/index.ts`, `packages/bundler/src/docs/load.ts`, `packages/bundler/src/docs/augment.ts`, `packages/bundler/src/*.test.ts`, `packages/bundler/README.md`, `skills/bundle-api/SKILL.md`
**Scope**: Integrate `load-docs` and `augment-docs` into the existing bundler CLI, preserve the current `generate` command, add overwrite/staleness guardrails, and document the new workflow for local iteration.
**Dependencies**: Requires Partition 2 and Partition 3

#### Implementation Steps
1. Extend the CLI to support explicit phase commands and structured JSON outputs.
2. Export docs entrypoints from bundler orchestration without breaking existing generation flows.
3. Enforce overwrite-block behavior for non-stale README/docs outputs and make stale reasons explicit in command results.
4. Add end-to-end tests for happy-path load -> augment, cache-missing failures, and overwrite-required failures.
5. Update developer-facing usage docs and the `bundle-api` skill to reflect the two-step docs workflow.

## Sequencing

Partition 1 must land first because it defines the shared contract for cache structure, manifests, and staleness logic. Partition 2 must land next because augmentation depends on a real cache contract and load-phase artifact shape. Partition 3 follows once the load pipeline is available, and Partition 4 is intentionally last because it integrates the previous branches and carries the highest regression risk for the existing `generate` flow.

```mermaid
graph LR
    P1[feat/docs-foundation] --> P2[feat/docs-load-pipeline]
    P2 --> P3[feat/docs-augment-output]
    P2 --> P4[feat/docs-cli-integration]
    P3 --> P4
```

### Partitions DAG

> This block is machine-readable. It drives automatic worktree creation in `branch.py`.
> - `depends_on: []` -> partition runs in parallel (gets its own git worktree)
> - `depends_on: [feat/other]` -> partition is sequential (plain branch, waits for dependency)
> - Omit this block entirely to fall back to sequential-only behavior (backward compatible).

```yaml partitions
- name: feat/docs-foundation
  modules: [bundler/provider, bundler/docs/types, bundler/docs/manifest, bundler/docs/hash]
  depends_on: []

- name: feat/docs-load-pipeline
  modules: [bundler/docs/discover, bundler/docs/validate, bundler/docs/fetch, bundler/docs/load]
  depends_on: [feat/docs-foundation]

- name: feat/docs-augment-output
  modules: [bundler/docs/grouping, bundler/docs/prompt, bundler/docs/augment, bundler/render, bundler/prompts]
  depends_on: [feat/docs-load-pipeline]

- name: feat/docs-cli-integration
  modules: [bundler/cli, bundler/index, bundler/docs/integration, bundler/docs/e2e, skills/bundle-api]
  depends_on: [feat/docs-load-pipeline, feat/docs-augment-output]
```

## Migrations & Compat

This is a filesystem and metadata compatibility initiative rather than a data migration initiative.

- Existing generated packages without docs caches or `utdk.docs` metadata must continue to behave as valid packages.
- The current `generate <provider>` flow must keep working even before docs augmentation is run for a provider.
- `package.json` changes are additive only: add `utdk.docs`, do not remove or rename existing `utdk` fields.
- Existing README generation remains the fallback behavior when no augmentation cache exists.
- The cache schema must be versioned so future changes can trigger targeted cache rebuilds instead of breaking older providers silently.

## Risks & Mitigations
| Risk | Mitigation |
|------|------------|
| Partition 2 and 3 drift on manifest assumptions | Lock the manifest/types/hash contract in Partition 1 and test against fixtures shared across later partitions |
| CLI integration regresses existing `generate` behavior | Keep Partition 4 last, add focused end-to-end coverage, and preserve current command output contracts where possible |
| `render.ts` becomes a dumping ground for non-render logic | Keep discovery, validation, grouping, and prompt concerns in `src/docs/*`; only rendering and metadata formatting belong in `render.ts` |
| Weak provider docs create uneven package output quality | Make warnings explicit in cache/index artifacts, prefer omissions over invention, and preserve provenance in metadata |
| Hash-based staleness is misunderstood by maintainers | Surface stale reason clearly in command output and document when `--overwrite-docs` is required even without OpenAPI changes |

## Alternatives Considered

- **Single partition implementation**: Rejected because it would blur boundaries between cache contracts, loading, rendering, and CLI integration, making parallel work and conflict detection much harder.
- **Load and augment in one feature branch**: Rejected because these touch different module clusters and deserve clear ownership, even though the chosen plan executes them in serial.
- **CLI integration first**: Rejected because it would force unstable command surfaces before the load and augment services are real, leading to churn and rework.
- **Package-local cache storage instead of `.registry`**: Rejected because it mixes internal generation state with publishable artifacts and makes cleanup and inspection less clear.
