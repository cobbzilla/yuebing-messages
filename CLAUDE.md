# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this package is

`yuebing-messages` is the i18n bundle package for the yuebing application: 22 hokeylization-generated locale message maps (`src/messages/*_messages.ts`, ~700 keys each — UI labels, admin strings, field labels, validation errors, locale names), wrapped with hokey-runtime's `wrapMessages` Proxy and exposed through a singleton `Hokey` instance (`HOKEY`, fallback locale `en`). Also ships the Handlebars **email templates** (`src/templates/email/<locale>/{invitation,resetPassword,verifyEmail}/` — subject/message.txt/message.html, 22 locales) consumed by zilla-msg's `fsResolver` convention.

Hand-written code is tiny: `src/messages/index.ts` (imports + `MESSAGES`/`YUEBING_LOCALES`/`HOKEY`) and `src/message.ts` (convenience wrappers bound to `HOKEY`: `accountLocale`, `currentLocaleForAccount`, `localeMessagesForAccount`, `localeEmoji`, `stopWords`). **The `*_messages.ts` bundles are generated** — fix translations upstream in hokeylization's pipeline, not by hand-editing (except `en`, the source language).

## Commands

- Build: `pnpm tsc` — compiles to `lib/esm/` and copies `src/templates/**/*.hbs` via copyfiles (**currently to the wrong nested path** — see REVIEW.md)
- Test: `pnpm test` (mocha + tsx; 3 small specs, importing `../src` — no build-first needed here, unlike the workspace convention). No `SKIP_TESTS` guard, no `release` script.
- Lint / format: `pnpm lint[:fix]`, `pnpm prettier[:fix]`

## Gotchas

- Adding a message key means adding it to `en_messages.ts` and regenerating the other 21 bundles; the `wrapMessages` Proxy means missing keys render as `???key` rather than throwing.
- `DESCRIPTION_MESSAGE_SUFFIX`/`HINT_MESSAGE_SUFFIX` (`_description`) are the convention for field-hint message keys used by yuebing-model's typedefs.
- Dependency floors are stale (`hokey-runtime ^1.0.34` in deps, `zilla-util ^1.0.75` in devDeps — and zilla-util appears unused in src); the workspace has moved to hokey-runtime 1.1.x / zilla-util 1.2.x. `lib/` is committed and contains stale artifacts (`locale.js` with no `locale.ts` source).
