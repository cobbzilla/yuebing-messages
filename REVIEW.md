# Code Review: yuebing-messages

Reviewed: 2026-11-29 (fresh clone of origin/master, 0ec3d90 / 2024-08-31). Scope: hand-written source (`src/message.ts`, `src/messages/index.ts`), structure of the generated bundles and email templates, `package.json`, `test/`, committed `lib/`.

A small package (the hand-written surface is ~85 lines); most findings are packaging/build. The generated bundles were spot-checked for structure, not proofread per-locale.

---

## YM1. Template copy lands at the wrong path; the `./templates` export can't resolve (HIGH, packaging)

Two related problems:

1. `package.json` `tsc` script: `copyfiles --error src/templates/**/*.hbs lib/esm/templates/` — copyfiles preserves the source path, so templates land at **`lib/esm/templates/src/templates/email/...`** (confirmed in the committed `lib/`: `lib/esm/templates/src`). Anything resolving `email/<locale>/<template>/<file>.hbs` against the templates root (zilla-msg's `fsResolver` layout) misses by two directory levels.
2. `"exports": { "./templates": "./lib/esm/templates" }` — a bare directory target doesn't resolve under Node's exports map at all (same dead-export issue fixed in zilla-msg ZM1). Consumers can't `import` it, and the only practical way to locate the templates is filesystem-path construction against the installed package — which then hits problem 1.

**Suggested change:** `copyfiles -u 2 --error "src/templates/**/*.hbs" lib/esm/templates/` (strips `src/templates`, yielding `lib/esm/templates/email/...`), delete the `./templates` exports entry, and export a helper instead so consumers stop guessing paths:

```ts
// src/templates.ts
import { fileURLToPath } from "url";
export const templatesDir = (): string => fileURLToPath(new URL("./templates/", import.meta.url));
```

(consumers then do `fsResolver(templatesDir())` — note zilla-msg's fsResolver expects `<root>/<transport.name>/...`, so either name transports `email` or point the helper one level deeper). Verify with a test that reads one template file through the helper from `lib/`.

## YM2. Build hygiene: no clean, stale committed artifacts, missing release gate (MEDIUM)

- `lib/esm` contains `locale.js`/`locale.d.ts` with **no `src/locale.ts`** — stale output committed to git (the `tsc` script never cleans). Same fix as the sibling repos: `"tsc": "rm -rf lib && tsc -p tsconfig.json && copyfiles ..."`.
- No `release` script and the `test` script lacks the `SKIP_TESTS` guard every sibling repo has; add `"release": "pnpm tsc && pnpm lint && pnpm prettier && pnpm test"` and the guard for consistency with the cascade tooling.
- `--module es2020` lives in the tsc CLI in some siblings but here it's in tsconfig — fine; just don't reintroduce the CLI override.

## YM3. Dependency floors are stale; zilla-util is declared but unused (MEDIUM)

- `dependencies`: `hokey-runtime ^1.0.34` — the workspace is on 1.1.4 (with the HR1–HR9 fixes); the caret range admits it, but when cascading the library updates, raise the floor so installs can't resolve a pre-fix copy (`^1.1.4`).
- `devDependencies`: `zilla-util ^1.0.75` — nothing in `src/` imports zilla-util (only hokey-runtime). Drop it, or if the generated bundles ever use it, declare it where it's actually needed.
- The committed `lib/` predates the current hokey-runtime — after bumping floors, rebuild and re-commit `lib/` (the repo's convention is committed build output).

## YM4. Hand-written source: minor notes (LOW)

- `src/messages/index.ts` — the 22 import/wrap/key lists are three hand-maintained parallel structures; a new locale touches all of them. Consider generating this index as part of the hokeylization run, or deriving `MESSAGES` from a single `{ locale: bundle }` literal so `YUEBING_LOCALES` and the `Hokey` constructor can't drift from the imports.
- `src/message.ts` — pure delegation to `HOKEY`; fine. `stopWords()` inherits hokey-runtime's cross-locale aggregation semantics (see hokey-runtime REVIEW.md HR8) — once that's fixed/trimmed upstream, nothing to do here.
- `HINT_MESSAGE_SUFFIX === DESCRIPTION_MESSAGE_SUFFIX` — if they're guaranteed-identical aliases, one constant with two names invites divergence; a comment saying they are intentionally the same would do.

## YM5. Tests (LOW)

Three specs, all against the `en` bundle via hokey-runtime's `parseMessage`/`fieldErrorMessage`. Worth adding, cheaply:

- a **bundle-consistency test**: every locale in `MESSAGES` has `id`, `emoji`, and (say) the keys the app hard-depends on (`error_field_required`, `locale_<id>`); and every locale in `YUEBING_LOCALES` has a corresponding email-template directory for the three templates — this is the test that would have caught YM1's path problem if it read through `lib/`.
- the specs import `../src`; the workspace convention is build-first `../lib/esm` — either is defensible here (pure data), but YM1's helper test must go through `lib/` to validate the copyfiles output.

---

## Suggested fix order

1. YM1 (template path + export helper) with its lib-reading test.
2. YM2 (clean build + release gate), then rebuild/re-commit `lib`.
3. YM3 (floors) as part of the workspace-wide dependency refresh; YM4/YM5 opportunistically.

Validation: `pnpm tsc && pnpm lint && pnpm prettier && pnpm test`, then `ls lib/esm/templates/email/en/invitation` must show the three `.hbs` files.
