**Size:** S

## Why
This repo is public and has no licence, so by default nobody may reuse the kit, and it does not say which
third-party programs it downloads. The check that reads this data already exists in ai-hq (`scripts/licences.py`,
its `docs/licences.md`); today it reports this repo as incomplete.

## What Changes
- **ASP-121 · own licence:** `LICENSE` with the unmodified Apache License 2.0 text, and a "Licence" section in the
  README.
- **ASP-122 · inventory:** `licences.toml` (`hai.licences/1`).
- **ASP-123 · notices:** the generated `THIRD_PARTY_NOTICES.md`.
- **ASP-124 · generated files:** the files that `apply`, `scaffold`, `adr new` and `contract new` write in a user's
  repo belong to that user; the README says so.
- **Excludes:** `docs/standard.md`, `kit/workflow.yml.tmpl` and every other critical path; the content of the kit
  templates.

## Decisions
- **Apache-2.0 cannot be taken back** for copies already given out. Merging the PR publishes it, and only the owner
  merges.
- **`LICENSE` stays the standard text,** so tools recognise it; the sentence about generated files goes in the README.
- **When it is built:** after the approval of this change, when the owner says it may be built.

## Not to add
- No licence header in source files, CLA, SPDX or CycloneDX export, licence scanner, new dependency or CI job.
- No copy of a version number in `licences.toml`: `pin` names the file that holds it. No version of a component
  changes.
- No hand edit of a generated file, and no exception in `licences.toml` without the owner's answer.

## Prior art and reuse
- **Reuse:** the contracts `hai-licences/v1` and `hai-licences-packages/v1` and the `check`, `scan` and `notices`
  verbs of ai-hq. This repo gets data and text only, no code.
- **Search:** no open issue of this repo is about licences.
