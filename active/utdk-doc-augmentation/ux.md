---
next_section: 'Design Goals & Constraints'
---

# UX Design: UTDK Doc Augmentation

## Progress

- [x] Design Goals & Constraints
- [x] User Journeys & Touchpoints
- [x] Information Architecture
- [x] Key User Flows
- [x] UI States
- [x] Copy & Tone
- [x] Visual Design Direction
- [x] UX Consistency Patterns
- [x] Responsive & Accessibility

---

## Design Goals & Constraints

**Primary goal:** Make documentation augmentation feel inspectable, grounded, and low-anxiety. A maintainer should feel like they are steering a transparent pipeline with durable artifacts, not prompting an opaque black box.

**Design constraints:**
- Primary interaction is CLI-driven and filesystem-driven rather than a bespoke application UI.
- The generated user-facing artifacts are Markdown docs inside provider packages, especially `README.md`, `docs/**`, and the cache-side `index.md`.
- Existing generated packages already have a minimal structure; this initiative should extend that structure rather than invent a parallel experience inside another app.
- Cache artifacts live under `{repoRoot}/.registry` while publishable package docs live under `packages/utdk/<provider>/docs`.
- The system must separate `load` and `augment` so maintainers can inspect intermediate results and rerun one phase without forcing the other.
- Non-stale generated docs must not be overwritten accidentally; the UX must make stale-vs-overwrite state obvious.

**Skip condition:** Not applicable. This is not a traditional screen-based UI project, but it has meaningful user-facing UX across the CLI workflow and generated documentation artifacts.

---

## User Journeys & Touchpoints

### UTDK Maintainer - First Enrichment Run

**Entry point:** A maintainer runs a bundler command for a single provider after generating or refreshing a UTDK package.
**First touchpoint:** A phase-oriented command result that makes it clear whether the maintainer is loading sources or augmenting docs.
**Key moment:** They open `.registry/<provider>/index.md` and can immediately understand what sources were found, what was validated, and what the augmentation step will use.
**Exit state:** The package now has a concise `README.md`, a `docs/` tree, and enriched metadata, all traceable back to validated source material.
**Pain points to design around:** Not knowing what the crawler found, not understanding why a page was excluded, fear of clobbering edited docs, and uncertainty about where auth/setup information came from.

---

### Package Curator - Iterate Without Re-Crawling

**Entry point:** A curator revisits an existing provider after noticing missing examples, weak grouping, or tone problems.
**First touchpoint:** The local cache and existing generated docs, plus a clear augmentation entrypoint that can reuse cached material.
**Key moment:** They adjust the style prompt or cache inputs, rerun augmentation only, and see the package docs update without another expensive source-discovery pass.
**Exit state:** The docs improve incrementally, with provenance preserved and no surprise overwrites.
**Pain points to design around:** Unclear whether cache data is fresh enough, confusion about which prompt controls output style, and difficulty diffing what changed between generations.

---

### SDK Consumer - Find First Value Quickly

**Entry point:** A developer opens the generated package `README.md` from npm, GitHub, or the local package directory.
**First touchpoint:** A concise overview with registration/auth links, what this API package covers, and where deeper docs live.
**Key moment:** They jump from the README into the right grouped doc page and find an example or auth prerequisite that gets them to a first successful call.
**Exit state:** They understand the package's shape, the setup prerequisites, and where to go next without reading the raw OpenAPI spec.
**Pain points to design around:** Overly long READMEs, duplicated information across docs pages, broken links, and examples that are not tied to actual operation groups.

---

## Information Architecture

This initiative has two UX surfaces that must feel like one coherent system: a maintainer-facing phase-driven workflow and a consumer-facing generated docs tree.

### Site/App Map

```text
bundler provider workflow
├── load phase
│   ├── discover provider sources
│   ├── validate references
│   ├── write cache metadata
│   ├── write source markdown files
│   └── write .registry/<provider>/index.md
├── augment phase
│   ├── read cache index + source markdown
│   ├── apply separate style/structure prompt
│   ├── write packages/utdk/<provider>/README.md
│   ├── write packages/utdk/<provider>/docs/**
│   └── update package metadata / package.json
└── regeneration controls
    ├── stale check from stored OpenAPI hash
    ├── overwrite required when not stale
    └── warnings and provenance output
```

### Navigation Model

**Primary nav:** Command-first workflow for maintainers, document-first navigation for consumers.
**Secondary nav:** `index.md` inside the cache as the maintainer's orienting summary; README links and group-level docs for consumer drill-down.
**Key entry points:** Bundler command for maintainers, package `README.md` for consumers, `.registry/<provider>/index.md` for inspection and reruns.

---

## Key User Flows

### Flow 1: Load Sources for a Provider

1. Maintainer runs the load phase for a specific provider.
2. The system reports that it is collecting OpenAPI-adjacent sources and validating references.
3. The system discovers candidate pages from seeded registry input and current package metadata.
4. Each reference is validated for HTTP success and canonical URL resolution.
5. The system writes Markdown source files plus `.registry/<provider>/index.md`.
6. The maintainer opens `index.md` to inspect source categories, validation results, and notable gaps.

**Alternate path A:** If some URLs fail validation, the run completes with warnings and marks those references as excluded or failed.
**Alternate path B:** If little useful source material is found, `index.md` calls out the gap and points the maintainer toward adding seeded inputs before augmentation.

---

### Flow 2: Augment From Cache

1. Maintainer runs the augmentation phase for the same provider.
2. The system reads `.registry/<provider>/index.md`, cache metadata, and the stored source Markdown files.
3. The system applies the separate style/structure prompt for output generation.
4. The system generates a concise package `README.md`, grouped docs under `docs/`, and metadata updates.
5. The maintainer reviews the written files directly in the package directory.

**Alternate path A:** If the cache is missing or incomplete, the system blocks augmentation and points the maintainer back to the load phase.
**Alternate path B:** If the grouping is ambiguous, the system uses the fallback grouping strategy and records that decision in generated artifacts or metadata.

---

### Flow 3: Safe Regeneration

1. Maintainer reruns augmentation or a full pipeline for a provider that already has generated docs.
2. The system compares the current OpenAPI hash to the stored hash.
3. If the content is stale, regeneration proceeds normally.
4. If the content is not stale, the system refuses to overwrite README/docs unless an explicit overwrite flag is provided.
5. The maintainer either aborts safely or reruns with overwrite intent.

**Alternate path A:** If only metadata or prompt inputs changed, the system still explains why overwrite is needed for non-stale package docs.
**Alternate path B:** If the stored hash is missing or corrupt, the system treats the package as needing manual confirmation before overwrite.

---

## UI States

### Load Phase Run

| State | Trigger | What the User Sees |
|-------|---------|-------------------|
| **Empty** | No prior cache exists for the provider | Clear message that a first source load is required, with target cache path shown |
| **Loading** | Source discovery or validation in progress | Phase label, provider name, current source or validation activity, and durable output location |
| **Populated** | Cache written successfully | Summary of validated sources, failed sources, written files, and link/path to `index.md` |
| **Error** | Load run fails before producing a usable cache | Direct error with the failing URL, source step, or output path and suggested next action |
| **Success** | Load completes with a usable cache | Confirmation that augmentation can now run from the cache |
| **Disabled** | Provider configuration is incomplete | Message explaining which seeded inputs are missing and where to add them |

---

### Augmentation Phase Run

| State | Trigger | What the User Sees |
|-------|---------|-------------------|
| **Empty** | No cache or `index.md` is available | Blocked message: run the load phase first |
| **Loading** | Augmentation generation is in progress | Phase label plus output targets for README, docs tree, and metadata |
| **Populated** | Docs and metadata were generated | File summary with changed artifact paths and any grouping notes |
| **Error** | Prompt/config issue or generation failure | Error explaining whether the issue is cache content, prompt configuration, or write failure |
| **Success** | Generation completed and files were written | Confirmation with the paths to inspect first, especially README and key docs pages |
| **Disabled** | Existing docs are non-stale and overwrite was not requested | Explicit stale/overwrite notice with the hash-based reason and the required override action |

---

### Generated Package Docs

| State | Trigger | What the User Sees |
|-------|---------|-------------------|
| **Empty** | Provider has no validated supporting docs yet | Minimal README that explains the package is schema-generated and identifies missing augmentation inputs |
| **Loading** | Not applicable in static output | No loading state in final docs; generation-time state only |
| **Populated** | README and docs pages are generated | Concise overview plus grouped deep links, auth guidance, examples, and gotchas where supported |
| **Error** | Some doc sections could not be grounded confidently | Visible note or omission rather than fabricated content |
| **Success** | Consumer lands on the right page and finds next steps | Clear links between README, docs pages, and source references |
| **Disabled** | Certain setup paths are unavailable to the user | Plain-language note that a feature or auth path requires external registration or unavailable credentials |

---

## Copy & Tone

**Voice:** Direct, technical, and calm. The system should sound confident about what it knows, explicit about what it does not know, and never theatrical about generation.

**Key principles:**
- Never imply a source was validated if it was only inferred or seeded.
- Prefer concrete file paths, provider names, and next actions over vague status language.
- When information is missing, state the gap plainly instead of inventing filler content.

**Critical copy samples:**

| Context | Copy |
|---------|------|
| Primary CTA | `Load provider docs` |
| Empty state headline | `No cached documentation found for this provider` |
| Primary error message | `Augmentation stopped because the provider cache is incomplete or invalid.` |
| Success confirmation | `Generated package README, grouped docs, and updated metadata from validated sources.` |
| Onboarding headline | `Start with the package README, then drill into grouped docs by API area.` |

---

## Visual Design Direction

**Style:** Terminal-first for maintainer workflows; clean, information-dense Markdown for generated artifacts.
**Color palette:** No bespoke palette required for MVP. CLI output should use semantic emphasis sparingly and never rely on color alone. Generated Markdown should remain neutral and compatible with GitHub and future registry rendering.
**Typography:** Plain text and standard Markdown semantics; monospace for commands, paths, flags, and code examples.
**Spacing & density:** Compact but scannable. Summaries first, detail below, with headings that support quick navigation.
**Existing design system:** Reuse existing repo documentation conventions and package README patterns; do not invent a separate visual identity for this workflow.

**Mood reference:** Practical and inspectable, closer to high-quality build tooling and reference docs than to a consumer product onboarding flow.

---

## UX Consistency Patterns

### Button Hierarchy

- **Primary action:** The next valid phase action, such as loading docs first or rerunning augmentation.
- **Secondary action:** Inspect local artifacts such as `index.md`, cached Markdown files, or generated docs.
- **Destructive action:** Overwrite non-stale generated docs; must require explicit confirmation via flag rather than implicit replacement.

### Feedback Patterns

- **Success:** Short summary naming the provider, phase completed, and artifacts written.
- **Error:** Immediate, specific, and tied to a URL, file, hash check, or prompt/config problem.
- **Warning:** Non-blocking warnings for failed references, partial source coverage, or fallback grouping decisions.
- **Info:** Orientation pointers to `index.md`, package `README.md`, and the package `docs/` folder.

### Form Patterns

- **Validation timing:** Validate phase prerequisites before doing expensive work; validate references during the load phase; validate overwrite safety before writing output.
- **Error placement:** Put the most actionable failure reason first, followed by affected file path or URL.
- **Required fields:** Provider target is always required; overwrite intent is required only when the package is not stale.

### Navigation Patterns

- **Active state:** Every command/result should make the current phase explicit: `load`, `augment`, or `safe overwrite blocked`.
- **Back navigation:** Recovery is command-driven: inspect artifacts, adjust inputs, rerun the relevant phase, do not force users through a monolithic full pipeline.

### Modal & Overlay Patterns

- **When to use modals:** Not applicable in MVP; interactions are CLI and Markdown based.
- **Dismissal:** Not applicable; confirmations and override intent are expressed through explicit command flags.

---

## Responsive & Accessibility

**Breakpoints:**

| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | N/A for CLI; narrow markdown readers | README and docs should remain readable with short headings, short tables, and no dependency on wide layouts |
| Tablet | N/A | Same markdown-first structure; links and sections should still scan cleanly |
| Desktop | N/A | Primary maintainer workflow remains CLI plus filesystem inspection |

**Accessibility standards:** Generated Markdown and any future rendered surfaces should target WCAG 2.1 AA where applicable.

**Key requirements:**
- Keyboard navigation: Full for CLI and file-based workflows
- Screen reader support: Required for Markdown structure, headings, and link text
- Color contrast: Do not rely on color-only status cues in command output or rendered docs
- Touch targets: Not applicable for MVP CLI surfaces; future rendered docs should follow host platform defaults
- Reduced motion: Not applicable for MVP; avoid motion-dependent feedback in future rendered surfaces
