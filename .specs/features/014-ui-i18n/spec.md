# 014 — Interface languages for the viewer (i18n)

## Problem statement

The viewer is English-only. Its users include Portuguese, Spanish and Chinese speakers.

## Goals

- [x] The whole interface of the viewer can be read in English (default), Brazilian Portuguese
      (`pt-BR`), Spanish (`es`) and Simplified Chinese (`zh-CN`).
- [x] Adding a language later is one folder of message files and one line in the registry.

## Decisions (taken without a discussion round; revisit if they are wrong)

| ID | Decision | Reason |
|---|---|---|
| D-01 | "Mandarin" is delivered as Simplified Chinese, `zh-CN` | Mandarin is spoken; the written default for it is Simplified Chinese |
| D-02 | No i18n library; a small typed layer in `src/i18n` | No backend, ~5.6k lines of UI; typed keys make a missing translation a compile error; no new dependency or ESM/Jest friction |
| D-03 | Language = stored choice, else first supported browser language, else English | Readers get their language on first visit and can override it |
| D-04 | The choice is kept in `localStorage` (`blutils-ui:locale`), not in the URL | Shared links keep showing each reader their own language |
| D-05 | Data is never translated: taxon names, ids, CLI commands, the filter syntax, the reference database catalog (`group`, `description`) | The catalog is a byte-for-byte contract with the engine; the rest is data |
| D-06 | (superseded on 2026-12-14 by user decision) The book is translated into the three languages in `docs/book/<locale>/`; screenshots stay English-only and chapter 03 apologizes for it; a missing translation falls back to English with an apology | User request |
| D-07 | English text is unchanged, so every existing test keeps passing untouched | Regression safety |

## Acceptance criteria

1. WHEN the reader picks a language in the navigation bar THEN every interface text SHALL switch
   to it without a reload, and `<html lang>` SHALL follow. (I18N-01)
2. WHEN the reader returns THEN the chosen language SHALL be restored. (I18N-02)
3. WHEN there is no stored choice THEN the first supported browser language SHALL be used, else
   English. (I18N-03)
4. WHEN a message has a count THEN it SHALL use the plural form of the language. (I18N-04)
5. WHEN numbers are shown THEN they SHALL be formatted for the language. (I18N-05)
6. WHEN a locale lacks a message of the English source, or its placeholders differ, THEN the
   type check or the test suite SHALL fail. (I18N-06)
7. WHEN the language is not English THEN data values (taxa, ids, commands) SHALL be unchanged.
   (I18N-07)

## Design

- `src/i18n/index.tsx`: `I18nProvider`, `useI18n()` (`t`, `rich`, `formatNumber`, `locale`,
  `setLocale`), `translate`, `detectLocale`, types `Translation<T>` and `MessageKey` (dotted
  paths derived from the English source).
- `src/i18n/locales/<locale>/<namespace>.ts`; namespaces `shell`, `results`, `records`,
  `charts`, `databases`, `docs`. English is the source; other locales are typed
  `Translation<typeof source>`.
- Plain functions that build text take a last optional `t: Translate = translateEnglish`.
- `src/components/LanguageSelector.tsx` in the navigation bar.

## Tasks

| # | Task | Status |
|---|---|---|
| T1 | i18n core, shell namespace, language selector, tests | Done |
| T2 | Explorer pages (`results`) | Done |
| T3 | Shared record components and helpers (`records`) | Done |
| T4 | Charts (`charts`) | Done |
| T5 | Databases and Docs pages (`databases`, `docs`) | Done |
| T6 | Integration: callers of functions that gained `t`, full gates, browser check in 4 languages | Done |

## Results (2026-12-14)

- 6 namespaces, about 280 messages, in four languages. Existing tests untouched except the two
  that named the navigation label "Bioinformatics Tools" (renamed to "Tools" on request).
- Gates: `tsc` clean; 50 suites / 702 tests; `craco build` compiles.
- Browser check in `pt-BR`, `es` and `zh-CN`: home, table, by-taxonomy list, charts, record
  details, Databases, Docs. No console errors; `<html lang>` follows the language.
- Navigation bar, on request: language selector shows symbols only (EN, PT, ES, 中文); the two
  status badges are icons whose text hangs below on hover or focus; short navigation names.

## Open points

- Rank names that come from the data (`SPECIES` badge, `Kingdom`…`Species` in the record
  details and the taxonomy tree) stay in English, while the rank selector of the charts is
  translated. Translating data ranks is a separate decision.
- The `rule:` filter only matches the English rule kinds (`rule:unanimous`), while the badges are
  translated.
- "bean" and "hits" are kept as terms in `pt-BR`/`es`; "reads" in `pt-BR`/`zh-CN`.
- The `mutated` flag is translated as "modified/adjusted"; check it against the engine's meaning.
- The translations were not reviewed by native speakers.

## Translated book (2026-12-14, user request)

- `modules/blutils/docs/book/{pt-BR,es,zh-CN}/` hold the four chapters with the English file
  names. Fenced blocks and parameter `default` values are identical to the source (checked by
  script); parameter labels are translated; images are shared through `../images/`.
- Chapter 03 opens with an apology that the screenshots exist in English only.
- Viewer: `docDir(locale)`, localized fetch with English fallback and an apology line,
  `resolveDocAsset(src, dir)`. Gates: `tsc` clean, 50 suites / 723 tests, build compiles.
- Browser check: the four chapters in the four languages, 15 images each in chapter 03, none
  broken, parameter labels translated.
- Known source issue: the English description of `mutated` in chapter 02 mentions "mycelium",
  which looks like a mistake; the translations describe the flag without it. The engine
  currently never sets `mutated` to true.

