# English-only artifacts

Everything written into the repository or its history MUST be in **English**:

- Code comments and docstrings.
- Commit messages (subject and body), branch names, PR titles/descriptions,
  issue and review comments posted via `gh`.
- Markdown and documentation files (`.specs/**`, `README.md`, `CHANGELOG.md`,
  `docs/**`, `.claude/**`).
- Identifiers, log/error messages, test names, and fixture descriptions.
- Configuration comments (`Cargo.toml`, `package.json`, workflows, YAML).

This applies to both submodules (`modules/blutils`, `modules/blutils-ui`) and to
the monorepo itself.

## What is not covered

- Conversational replies to the user may follow the user's language.
- Quoting existing non-English text verbatim (e.g. a user message or an external
  source) is allowed, but the surrounding prose stays in English.

- **Translations are content, not artifacts written about the project.** Two
  places hold text in other languages on purpose:
  - the viewer's message files, `modules/blutils-ui/src/i18n/locales/<locale>/`
    (keys and comments stay in English);
  - the translated chapters of the book,
    `modules/blutils/docs/book/<locale>/` (`pt-BR`, `es`, `zh-CN`). The English
    chapters in `docs/book/` are the source: change them first, then update the
    three translations in the same change. Code blocks, parameter defaults and
    file names are identical in every language; screenshots exist in English
    only.

## Existing non-English content

When editing a file that already contains non-English text, write new content in
English. Translate the existing text only when explicitly asked, so diffs stay
focused.
