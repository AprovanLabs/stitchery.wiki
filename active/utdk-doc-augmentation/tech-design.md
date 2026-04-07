---
next_section: 'Overview & Context'
---

# Tech Design: UTDK Doc Augmentation

## Progress

- [x] Overview & Context
- [x] Tech Stack & Dependencies
- [x] Project / Module Structure
- [x] Architecture Decisions (ADRs)
- [x] Data Models
- [x] API & Interface Design
- [x] Implementation Patterns & Conventions
- [x] Security & Performance
- [x] Implementation Sequence

---

## Overview & Context

**Summary:** This initiative extends the existing `packages/bundler` TypeScript generation pipeline with a two-phase documentation subsystem: a deterministic `load` phase that discovers, validates, and caches provider documentation under `{repoRoot}/.registry`, and an `augment` phase that consumes the cached corpus plus OpenAPI data to generate package-facing docs and metadata updates. The design intentionally builds on the current bundler model, where `src/index.ts` orchestrates provider-specific generation and `src/render.ts` owns artifact rendering, rather than introducing a separate service or application.

The architecture favors explicit intermediate artifacts over hidden agent state. The load phase produces durable Markdown source files, a machine-readable manifest, and a human-readable `index.md`; the augment phase reads those artifacts, applies a separate style prompt, computes grouping from OpenAPI structure, and writes `README.md`, `docs/**`, and package metadata updates. This gives maintainers a clear inspection boundary, supports isolated reruns, and provides a foundation for later quality/eval work without blocking MVP.

### Cross-Cutting Concerns

1. **Grounding and provenance** - Every generated README or docs page must be traceable back to validated URLs and cached source files; unsupported guidance should be omitted or flagged rather than invented.
2. **Phase isolation** - Load and augment must be independently runnable and testable; augment cannot silently perform discovery work if the cache is missing or invalid.
3. **Overwrite safety** - Existing generated docs must be protected by a staleness check based on stored OpenAPI hashes and an explicit overwrite flag for non-stale content.
4. **Brownfield compatibility** - Existing `generate` behavior and package layout must keep working; new docs functionality should layer onto current bundler/package conventions.
5. **Filesystem transparency** - Cache files, manifests, warnings, and generated outputs must live in obvious repo paths and remain inspectable without bespoke tooling.

### Brownfield Notes

This design touches `packages/bundler/src/cli.ts`, `packages/bundler/src/index.ts`, `packages/bundler/src/render.ts`, and provider/package metadata conventions already emitted by `renderProviderPackageJson()`. It must preserve:

- Existing provider resolution and output directory rules from `src/provider.ts`
- Existing OpenAPI and UTCP loading paths from `src/openapi.ts` and `src/utcp.ts`
- Existing package generation outputs such as `openapi.json`, `metadata.ts`, and base `package.json`
- Existing JSON-result CLI style, where commands print machine-readable results to stdout

What must not change in MVP:

- The current package root naming and namespace behavior for nested providers
- The current OpenAPI-backed SDK generation path for providers that do not use docs augmentation
- The existing `utdk` metadata structure unless changes are additive

---

## Tech Stack & Dependencies

| Category | Selection | Rationale |
|----------|-----------|-----------|
| **Language/Runtime** | TypeScript on Node.js ESM | Matches the existing bundler implementation and avoids introducing a second runtime. |
| **Framework** | None | The bundler is already a filesystem-oriented CLI tool; a framework would add indirection without solving a current need. |
| **Database** | None | All state is local filesystem state under generated packages and `.registry`. |
| **ORM / Query** | None | Not applicable. |
| **Auth** | Existing provider auth metadata plus validated docs references | We are documenting auth, not authenticating bundler users. |
| **Testing** | Vitest | Already used in `packages/bundler`; keeps tests colocated with current patterns. |
| **Key Libraries** | Existing repo stack plus Node built-ins and current `yaml` support | Reuse current OpenAPI parsing and file I/O patterns before adding new dependencies. |

**New dependencies introduced:**

- None required for MVP by default. Prefer Node built-ins (`fetch`, `URL`, `crypto`) and the existing TypeScript/Vitest toolchain.

**Dependencies explicitly rejected:**

- `commander` or other CLI frameworks - current CLI needs only structured subcommand parsing, which is simple enough to implement directly without locking the tool into a new abstraction.
- A database or embedded store - local manifests and Markdown files are sufficient for inspectability and deterministic reruns.
- Headless browser crawling for MVP - too heavy, harder to test, and unnecessary for the first pass focused on OpenAPI-linked pages and validated references.
- Automatic HTML-to-Markdown SaaS or external hosted conversion pipeline - would reduce transparency and complicate local testing.

---

## Project / Module Structure

```text
packages/bundler/
├── src/
│   ├── cli.ts                           # [MODIFIED] parse subcommands for generate/load/augment
│   ├── index.ts                         # [MODIFIED] keep SDK generation orchestration and expose docs entrypoints
│   ├── render.ts                        # [MODIFIED] render README/docs/package metadata using augmentation data
│   ├── provider.ts                      # [MODIFIED] add helpers for cache roots, manifest paths, and metadata merging
│   └── docs/
│       ├── load.ts                      # orchestrates provider doc loading phase
│       ├── augment.ts                   # orchestrates cache-driven augmentation phase
│       ├── discover.ts                  # derive candidate references from registry input, package metadata, and OpenAPI
│       ├── fetch.ts                     # fetch and normalize remote pages into local markdown sources
│       ├── validate.ts                  # HTTP success + canonical URL validation logic
│       ├── manifest.ts                  # read/write manifest and index source metadata
│       ├── grouping.ts                  # map OpenAPI tags/paths into package docs tree
│       ├── prompt.ts                    # load separate output-style prompt assets
│       ├── hash.ts                      # compute OpenAPI hash and freshness checks
│       └── types.ts                     # shared docs pipeline TypeScript interfaces
├── prompts/
│   ├── docs-output-style.md             # explicit style/structure prompt for generated artifacts
│   └── docs-index-guidance.md           # optional prompt/guidance for orienting index synthesis
└── src/*.test.ts or src/docs/*.test.ts  # focused tests for load, augment, manifest, and hash safety

.registry/
└── <provider>/[<subprovider>]     # [] indicated optional
  ├── manifest.json                # machine-readable cache/source manifest
  ├── index.md                     # human-readable orientation doc for next runs
  ├── sources/
  │   ├── overview.md              # normalized source markdown
  │   ├── auth.md                  # normalized auth/setup markdown
  │   └── ...                      # additional validated pages
  └── raw/
      └── *.json                   # optional fetched metadata snapshots or validation details

packages/utdk/<provider>/
├── README.md                            # [MODIFIED] concise generated package overview and primary docs entry point
├── docs/
│   ├── auth.md                          # generated auth/setup page when applicable
│   ├── faq.md                           # generated FAQ page when applicable
│   └── <group>/*.md                     # generated group-aligned docs pages
└── package.json                         # [MODIFIED] additive utdk.docs metadata block
```

**Key structural decisions:**

- Keep docs-specific logic in a dedicated `src/docs/` subtree so existing SDK generation logic remains readable and parallel work stays well-bounded.
- Preserve `render.ts` as the artifact renderer, but move docs discovery/validation/grouping concerns out of render functions and into docs services.
- Store cache state under `.registry/<provider>` so it mirrors package paths while staying clearly non-publishable.
- Keep prompt assets as checked-in Markdown files instead of long inline strings in TypeScript modules.

---

## Architecture Decisions (ADRs)

### ADR-1: Use a persisted two-phase pipeline instead of a single generation pass

**Decision:** Implement docs augmentation as two explicit phases, `load` and `augment`, with durable cache artifacts between them.

**Rationale:** This is the only design that directly satisfies the need for local inspection, deterministic reruns, and isolated testing. A single-pass generate-and-augment workflow would be simpler to wire initially but would make debugging source quality, link validation, and prompt behavior much harder.

**Affects:** `src/cli.ts`, `src/index.ts`, `src/docs/load.ts`, `src/docs/augment.ts`, tests, and user-facing workflow docs.

---

### ADR-2: Treat `.registry/<provider>` as the canonical docs cache root

**Decision:** Persist all non-publishable docs corpus artifacts under `.registry/<provider>` with both machine-readable and human-readable views.

**Rationale:** The cache must be parallel to `packages/utdk/<provider>` but clearly distinct from publishable SDK/package outputs. A sibling `docs-cache` inside each package would blur the line between generated deliverables and internal generation state; `.registry` keeps the boundary explicit while still mirroring provider structure.

**Affects:** `src/provider.ts`, `src/docs/manifest.ts`, `src/docs/load.ts`, `src/docs/augment.ts`, repo documentation.

---

### ADR-3: Keep prompt configuration as versioned file assets, with a distinct prompt for output style

**Decision:** Store output-style guidance in checked-in prompt files and load them at runtime, with `docs-output-style.md` explicitly separate from any source-orientation or index guidance.

**Rationale:** The user explicitly wants style/structure prompting to be independent from loading logic. File-backed prompts are inspectable, diffable, and easy to iterate on in local development; embedding prompt text in code would make style tuning noisy and harder to review.

**Affects:** `src/docs/prompt.ts`, `src/docs/augment.ts`, prompt asset files, tests for prompt loading.

---

### ADR-4: Extend `package.json` with additive `utdk.docs` metadata instead of creating a second package-side manifest

**Decision:** Record docs generation state, OpenAPI hashes, validation provenance summaries, and source references inside an additive `utdk.docs` block in each generated package `package.json`.

**Rationale:** Package metadata already carries `utdk.openapi`, `utdk.auth`, and generation fields, so package-local docs state belongs in the same additive namespace. A separate package-side manifest would duplicate lifecycle state and make downstream tooling check two files for package identity.

**Affects:** `src/render.ts`, `src/docs/hash.ts`, `src/docs/augment.ts`, generated package `package.json`, tests.

---

### ADR-5: Group generated docs by OpenAPI-first structure with deterministic fallbacks

**Decision:** Generate docs trees primarily from OpenAPI request groupings, preferring tags and normalized access paths, and only falling back to path-based buckets when grouping is ambiguous.

**Rationale:** The generated SDK already reflects OpenAPI structure, so the docs should align to the same mental model. Purely source-site-based grouping would be easier for crawling but would produce package docs that drift from the SDK surface users actually call.

**Affects:** `src/docs/grouping.ts`, `src/docs/augment.ts`, generated `docs/**`, index generation, tests.

---

### ADR-6: Enforce a hash-based write barrier for README/docs overwrites

**Decision:** Compute and persist an OpenAPI content hash and require `--overwrite-docs` when README/docs would be rewritten for a package whose stored hash still matches the current source.

**Rationale:** Maintainers need to iterate safely and avoid accidental clobbering of non-stale outputs. Using the OpenAPI hash as the primary stale signal is deterministic, cheap, and directly tied to the package API surface; it is also explicit enough to reason about during local development and CI.

**Affects:** `src/docs/hash.ts`, `src/docs/augment.ts`, `src/cli.ts`, generated package metadata, tests.

---

## Data Models

### New Models

```ts
export type ProviderDocReference = {
  kind: "overview" | "reference" | "auth" | "examples" | "gotchas" | "rate-limits" | "other";
  label: string;
  url: string;
  discoveredFrom: "registry" | "package-metadata" | "openapi" | "index" | "manual";
  validation: {
    ok: boolean;
    statusCode: number | null;
    canonicalUrl: string | null;
    checkedAt: string;
    error: string | null;
  };
};

export type ProviderDocSourceFile = {
  id: string;
  referenceUrl: string;
  canonicalUrl: string;
  title: string | null;
  category: ProviderDocReference["kind"];
  relativePath: string;
  contentHash: string;
  fetchedAt: string;
  summary: string | null;
};

export type ProviderDocManifest = {
  provider: string;
  packagePath: string;
  cachePath: string;
  openapi: {
    sourceUrl: string;
    hash: string;
    title: string | null;
    version: string | null;
  };
  references: ProviderDocReference[];
  sourceFiles: ProviderDocSourceFile[];
  sourceIndexVersion: number;
  warnings: string[];
  generatedAt: string;
};

export type ProviderDocsMetadata = {
  version: 1;
  openapiHash: string;
  promptAsset: string;
  promptHash: string;
  cachePath: string;
  indexPath: string;
  generatedAt: string;
  stale: boolean;
  sources: Array<{
    url: string;
    canonicalUrl: string | null;
    category: ProviderDocReference["kind"];
    validated: boolean;
  }>;
};
```

**Key field decisions:**

- `discoveredFrom` preserves seed provenance because registry input and package metadata have different precedence semantics.
- `canonicalUrl` is required on successful validation so generated docs can prefer normalized links over raw discovered ones.
- `openapi.hash` lives in both cache manifest and package metadata so stale checks do not require regenerating or reopening every cache file.
- `sourceIndexVersion` gives a lightweight migration hook if the cache/index format evolves.

### Modified Models

| Model | Change | Migration Required? |
|-------|--------|-------------------|
| `RegistryProvider` | No schema break; add optional docs-related options only if needed later | No |
| Generated provider `package.json` `utdk` block | Add `utdk.docs` metadata subtree | No - additive |
| Generated `README.md` behavior | From fixed one-line render to augmentation-aware render | No filesystem migration; file content changes only |

### Schema / Migration Notes

There is no database migration. Migration risk is filesystem and metadata compatibility only. MVP should treat missing cache manifests or missing `utdk.docs` blocks as "not yet augmented" and recover by running `load` first, then `augment`. If the manifest schema changes later, bump `sourceIndexVersion` and rebuild the cache for that provider.

---

## API & Interface Design

### New Endpoints / Commands

The bundler remains a CLI. Existing `generate <provider>` stays intact, with additional phase-specific commands:

```text
pnpm --filter @aprovan/utdk-bundler generate <provider>
Request:  provider name only
Response: {
  "provider": "github",
  "outputPaths": ["..."],
  "toolCount": 123
}
Errors:   invalid provider, UTCP discovery failure, OpenAPI load failure
```

```text
pnpm --filter @aprovan/utdk-bundler load-docs <provider> [--refresh]
Request:  provider name, optional refresh flag
Response: {
  "provider": "github",
  "cachePath": ".registry/github",
  "indexPath": ".registry/github/index.md",
  "validatedCount": 8,
  "failedCount": 1,
  "warningCount": 2
}
Errors:   provider not found, fetch failure, manifest write failure
```

```text
pnpm --filter @aprovan/utdk-bundler augment-docs <provider> [--overwrite-docs]
Request:  provider name, optional overwrite flag
Response: {
  "provider": "github",
  "packagePath": "packages/utdk/github",
  "readmePath": "packages/utdk/github/README.md",
  "docsPaths": ["packages/utdk/github/docs/auth.md", "..."],
  "updatedPackageJson": true,
  "staleReason": "openapi_hash_changed" | "force_overwrite" | null
}
Errors:   cache missing, index missing, overwrite blocked, render failure
```

Optional post-MVP convenience command:

```text
pnpm --filter @aprovan/utdk-bundler docs <provider> [--refresh] [--overwrite-docs]
Request:  provider name plus pass-through phase flags
Response: composition of load-docs + augment-docs results
Errors:   any phase failure bubbles with phase context
```

### Interface Contracts

```ts
export type LoadProviderDocsOptions = {
  provider: RegistryProvider;
  outputRoot?: string;
  refresh?: boolean;
};

export type LoadProviderDocsResult = {
  provider: string;
  cachePath: string;
  manifestPath: string;
  indexPath: string;
  references: ProviderDocReference[];
  warnings: string[];
};

export type AugmentProviderDocsOptions = {
  provider: RegistryProvider;
  outputRoot?: string;
  overwriteDocs?: boolean;
};

export type AugmentProviderDocsResult = {
  provider: string;
  packagePath: string;
  readmePath: string;
  docsPaths: string[];
  packageJsonPath: string;
  staleReason: "openapi_hash_changed" | "missing_hash" | "force_overwrite" | null;
};

export interface DocsPromptLoader {
  loadOutputStylePrompt(): Promise<{ path: string; contents: string; hash: string }>;
}

export interface ProviderDocsGrouper {
  group(openApi: OpenAPIV3.Document, manifest: ProviderDocManifest): GeneratedDocGroup[];
}
```

### Backward Compatibility

- Existing `generate <provider>` must continue to work for packages that do not use docs augmentation yet.
- Existing consumers of generated packages are unaffected because `README.md` and `package.json` changes are additive and package entrypoints remain stable.
- The `utdk` metadata subtree in `package.json` must stay backward compatible; `utdk.docs` is additive and optional.
- Existing minimal README behavior can remain the fallback when no cache exists or augmentation has not been run.

---

## Implementation Patterns & Conventions

### Naming Conventions

| Construct | Convention | Example |
|-----------|-----------|---------|
| Functions | `camelCase` | `loadProviderDocs()` |
| Types / interfaces | `PascalCase` | `ProviderDocManifest` |
| Constants | `UPPER_SNAKE_CASE` | `DOCS_CACHE_VERSION` |
| Files | `kebab-case` or existing repo flat module style | `load.ts`, `grouping.ts` |

### Error Handling Pattern

```ts
export class DocsPipelineError extends Error {
  constructor(
    message: string,
    readonly code:
      | "CACHE_MISSING"
      | "OVERWRITE_REQUIRED"
      | "REFERENCE_VALIDATION_FAILED"
      | "PROMPT_LOAD_FAILED"
      | "WRITE_FAILED",
    readonly details: Record<string, unknown> = {},
  ) {
    super(message);
  }
}
```

**Rules:**

- Throw typed domain errors for expected pipeline failures; reserve raw exceptions for truly unexpected conditions.
- Every user-facing failure must name the provider and the failing phase.
- Never silently downgrade from `augment` to `load`; missing prerequisites should block with an actionable message.
- Preserve warnings separately from thrown errors so partial validation failures remain inspectable without masking usable output.

### Testing Pattern

```ts
describe("augmentProviderDocs", () => {
  it("blocks overwriting non-stale docs without an explicit flag", async () => {
    await expect(augmentProviderDocs({ provider, overwriteDocs: false })).rejects.toMatchObject({
      code: "OVERWRITE_REQUIRED",
    });
  });
});
```

**Coverage expectations:** Focused coverage on phase boundaries, manifest read/write behavior, hash/staleness rules, grouping decisions, and metadata rendering. Do not try to snapshot every generated paragraph.
**Mocking strategy:** Mock network fetches and source content at the docs service boundary; keep render and manifest tests deterministic with fixture inputs.

---

## Security & Performance

### Security

| Concern | Mitigation |
|---------|-----------|
| Untrusted remote content | Treat fetched docs as untrusted input; normalize and sanitize before storing or using in generation |
| Broken or malicious references | Validate via HTTP success and canonical URL capture; exclude failed links from trusted metadata |
| Secret leakage | Never persist runtime secrets in docs metadata; auth docs can reference setup flows and environment variable names, not concrete secret values |
| Prompt-based overclaiming | Require provenance-aware generation inputs and omit unsupported claims rather than filling gaps confidently |
| Unsafe overwrite behavior | Enforce explicit overwrite flags when docs are not stale |

### Performance

| Concern | Target | Approach |
|---------|--------|---------|
| Single-provider augment rerun | Faster than fresh load by avoiding all network fetches | Read manifest + cached Markdown only |
| Load phase network churn | Avoid repeated fetches when source metadata is unchanged unless `--refresh` is set | Reuse cached manifest and source hashes where possible |
| Filesystem cost | Keep per-provider artifacts bounded and path-local | Write provider-scoped manifests and docs only |
| Hash computation | Low overhead relative to generation | Hash only the normalized OpenAPI content used for generation |

### Observability

- **Logs:** Phase start/end, provider name, cache path, validated/failed reference counts, overwrite-block reasons, docs paths written.
- **Metrics:** For MVP, return structured counts in command result JSON rather than adding a metrics backend.
- **Traces:** Not required for MVP; phase boundaries and structured logs are sufficient.

---

## Implementation Sequence

1. **Foundation** *(blocking)* - Introduce docs pipeline types, cache path helpers, manifest read/write helpers, OpenAPI hash helpers, and typed pipeline errors.
2. **Load phase core** *(depends on 1)* - Implement reference discovery, validation, fetch-to-Markdown normalization, manifest generation, and `index.md` generation.
3. **Augment phase core** *(depends on 1 and 2)* - Implement prompt loading, grouping logic, README/docs rendering, additive package metadata updates, and overwrite/staleness checks.
4. **CLI integration** *(depends on 2 and 3)* - Extend `cli.ts` and exported entrypoints with `load-docs` and `augment-docs` commands while keeping `generate` stable.
5. **Renderer integration** *(depends on 3)* - Refactor `render.ts` so package README and package.json generation can consume docs metadata without breaking current generation.
6. **Testing and polish** *(parallel with 2-5, finalized last)* - Add focused tests, fixture sources, warning messaging, and developer-facing usage docs.

**Parallel work opportunities:** Prompt asset authoring and test-fixture preparation can proceed alongside the main engineering path, but the core implementation sequence is intentionally serial: foundation -> load -> augment -> CLI integration.

**Known implementation risks:**

- HTML-to-Markdown normalization quality may vary across provider docs; keep normalization simple for MVP and avoid pretending the source is cleaner than it is.
- Some providers may have weak or misleading OpenAPI tags, making doc grouping noisy; fallback grouping needs to be deterministic and easy to inspect.
- Hash-based staleness is tied to OpenAPI changes, not every possible prompt/source change; the CLI must explain that overwrite may still be required for non-OpenAPI-driven doc refreshes.
- Source discovery precedence between registry input and current package metadata must be implemented carefully so seeded overrides do not silently disappear on later runs.
