# obsidian-notes

This repository is an [Obsidian](https://obsidian.md) vault — a folder of Markdown
(`.md`) notes that the Obsidian desktop application opens and renders. It is content,
not a software project.

## Cursor Cloud specific instructions

- There is **no application to build, run, or serve** from this repository, and **no
  dependencies, tests, lint config, or build system**. The "application" is the
  third-party Obsidian desktop app, which is not part of this repo and is not
  installed in the cloud VM.
- Work here is editing Markdown notes. Notes may use Obsidian-specific syntax such as
  `[[wiki-links]]`, `#tags`, callouts, and an optional `.obsidian/` config folder.
- The startup update script is intentionally a no-op because there is nothing to
  install. Do not add dependency-install steps unless this repo gains real tooling
  (e.g. a `package.json` or `requirements.txt`).
- To "verify" the vault, confirm Markdown files parse/render as expected; there is no
  server or test suite to run.
