# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository**
(an OpenClaw skill specification).
It contains only Markdown files — no source code,
no build system, no runtime services.

### Repository structure

- `SKILL.md` — Main skill definition
  (trigger patterns, behavior, quality rules)
- `references/` — Supporting docs: workflow,
  Mealie API notes, localization, failure modes,
  output templates, configuration

### Lint

```bash
markdownlint '**/*.md'
```

`markdownlint-cli` is installed globally via npm.
Existing files have pre-existing style warnings
(line length, blank lines around lists/headings)
— these are known upstream.

### Tests

There are no automated tests. Validation consists of:

1. Running `markdownlint` on all `.md` files
2. Verifying that all file references in
   `README.md` and `SKILL.md` resolve to
   existing files

### Build / Run

There is nothing to build or run. The skill is
consumed by the OpenClaw agent runtime, which
reads the Markdown files directly.

### Configuration

If testing the skill end-to-end against a Mealie
instance, set `MEALIE_BASE_URL` and
`MEALIE_API_TOKEN` as environment variables.
See `references/configuration.md` for details.
