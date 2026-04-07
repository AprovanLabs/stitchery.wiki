# Tasks: UTDK Doc Augmentation

## Mode B: Feature (Vertical Slices)

### Feature: Docs Foundation & Contracts (`feat/docs-foundation`)
- [ ] Update `packages/bundler/src/provider.ts`: add helpers for docs cache roots, manifest paths, source directories, and package docs output targets under `.registry` and `packages/utdk/<provider>/docs` <!-- id: 100 -->
- [ ] Create `packages/bundler/src/docs/types.ts`: define shared types for discovered references, cached source files, manifests, package docs metadata, and typed pipeline errors <!-- id: 101 -->
- [ ] Create `packages/bundler/src/docs/manifest.ts`: implement manifest read/write helpers with explicit schema versioning and safe defaults for missing caches <!-- id: 102 -->
- [ ] Create `packages/bundler/src/docs/hash.ts`: implement normalized OpenAPI hashing and stale-detection helpers used by augmentation overwrite checks <!-- id: 103 -->
- [ ] Add focused tests under `packages/bundler/src/docs/*.test.ts`: verify path resolution, manifest round-tripping, version handling, and hash/staleness behavior <!-- id: 104 -->

### Feature: Docs Load Pipeline (`feat/docs-load-pipeline`)
- [ ] Create `packages/bundler/src/docs/discover.ts`: merge seeded references from registry input, existing package metadata, and OpenAPI-derived references with the approved precedence rules <!-- id: 200 -->
- [ ] Create `packages/bundler/src/docs/validate.ts`: implement MVP reference validation with HTTP success checks and canonical URL capture, returning explicit failed-reference metadata <!-- id: 201 -->
- [ ] Create `packages/bundler/src/docs/fetch.ts`: fetch validated source pages, normalize them into cached Markdown, and optionally persist raw metadata snapshots for inspection <!-- id: 202 -->
- [ ] Create `packages/bundler/src/docs/load.ts`: orchestrate discovery, validation, source persistence, manifest generation, and `.registry/<provider>/index.md` output for a single provider <!-- id: 203 -->
- [ ] Add load-phase tests under `packages/bundler/src/docs/*.test.ts`: cover source precedence, partial validation failures, cache output shape, and `index.md` generation from manifest warnings and categories <!-- id: 204 -->

### Feature: Docs Augmentation & Package Outputs (`feat/docs-augment-output`)
- [ ] Add prompt assets under `packages/bundler/prompts/`: create the separate output-style prompt and any supporting index guidance used by augmentation <!-- id: 300 -->
- [ ] Create `packages/bundler/src/docs/prompt.ts`: load prompt assets from disk and compute stable hashes for package metadata <!-- id: 301 -->
- [ ] Create `packages/bundler/src/docs/grouping.ts`: map OpenAPI tags and normalized access paths into deterministic package docs groupings with a documented fallback strategy <!-- id: 302 -->
- [ ] Create `packages/bundler/src/docs/augment.ts`: read the cache manifest and `index.md`, apply prompt-driven augmentation, and assemble generated README/docs/package metadata outputs for one provider <!-- id: 303 -->
- [ ] Update `packages/bundler/src/render.ts`: replace the fixed provider README renderer with augmentation-aware README, docs tree, and additive `utdk.docs` metadata rendering while preserving existing package fields <!-- id: 304 -->
- [ ] Add augmentation tests in `packages/bundler/src/render.test.ts` and `packages/bundler/src/docs/*.test.ts`: verify grouping, prompt loading, generated docs structure, and additive `package.json` metadata output <!-- id: 305 -->

### Feature: CLI Integration & End-to-End Safety (`feat/docs-cli-integration`)
- [ ] Update `packages/bundler/src/index.ts`: export docs pipeline entrypoints alongside the existing generate flow without regressing current provider generation behavior <!-- id: 400 -->
- [ ] Update `packages/bundler/src/cli.ts`: add `load-docs` and `augment-docs` commands with structured JSON output and phase-specific error reporting <!-- id: 401 -->
- [ ] Implement overwrite safety in `packages/bundler/src/docs/augment.ts` and CLI wiring: block non-stale README/docs overwrites unless `--overwrite-docs` is provided and report the stale reason explicitly <!-- id: 402 -->
- [ ] Add end-to-end bundler tests under `packages/bundler/src/*.test.ts`: cover happy-path `load-docs -> augment-docs`, cache-missing failures, and overwrite-required failures for non-stale outputs <!-- id: 403 -->
- [ ] Update `packages/bundler/README.md` and `skills/bundle-api/SKILL.md`: document the two-step docs workflow, local inspection paths, and overwrite behavior for maintainers <!-- id: 404 -->

## Global Verification

- [ ] Run the focused `packages/bundler` test suite and verify new docs pipeline coverage passes for foundation, load, augment, and CLI integration paths <!-- id: 900 -->
- [ ] Manually exercise one representative provider end to end: generate package, run `load-docs`, inspect `.registry/<provider>/index.md`, run `augment-docs`, and verify package `README.md`, `docs/**`, and `package.json` updates are grounded and inspectable <!-- id: 901 -->
