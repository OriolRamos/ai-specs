# licences Specification

## Purpose
Say under which licence this repo is given and what it uses from third parties, as data that the HAI licence check
can verify before a release.

## Requirements

### Requirement: ASP-121 — The repo states its own licence
The repo root SHALL have a `LICENSE` file with the unmodified Apache License 2.0 text. `licences.toml` SHALL name it
`Apache-2.0`, with the holder the owner chose. The README SHALL have a "Licence" section that says in one or two
sentences what a reader may do and links to `LICENSE` and `THIRD_PARTY_NOTICES.md`.

#### Scenario: Somebody opens the repo
- **GIVEN** a checkout with this change
- **WHEN** the licence check runs on it
- **THEN** it prints no `own-licence` finding for `ai-specs`, and the README section links to a `LICENSE` that exists
- **Proof:** `python3 "$AI_HQ/scripts/licences.py" check --repo ai-specs --path .` exits 0 and `grep -n "(LICENSE)" README.md` finds the link

### Requirement: ASP-122 — Everything from third parties is listed
`licences.toml` SHALL follow `hai.licences/1` with `delivery = "distributed"` and list every third-party thing the
repo ships, adapts, downloads, connects to or runs on. Each licence SHALL be read from the component's own source,
never guessed; one that the policy does not know is asked to the owner.

#### Scenario: Nothing is missing or unknown
- **GIVEN** a checkout with this change
- **WHEN** the licence check runs on it
- **THEN** its last line is `1 repos, 0 findings` and it exits 0
- **Proof:** `python3 "$AI_HQ/scripts/licences.py" check --repo ai-specs --path .`

### Requirement: ASP-123 — Third parties are credited
`THIRD_PARTY_NOTICES.md` SHALL be the unedited output of the `notices` verb: licence, source, terms and way of
arriving for each component. It SHALL hold a full licence text only for what is `bundled`.

#### Scenario: The notices match the data
- **GIVEN** a checkout with this change
- **WHEN** `notices --check` runs on it
- **THEN** it exits 0 and writes nothing
- **Proof:** `python3 "$AI_HQ/scripts/licences.py" notices --repo ai-specs --path . --check` exits 0

### Requirement: ASP-124 — Generated files belong to the user
The README "Licence" section SHALL say that the files that `apply`, `scaffold`, `adr new` and `contract new` write
in a user's repo belong to that user, who may use them under any terms, with no duty to keep our licence or credit.

#### Scenario: A user asks who owns the generated files
- **GIVEN** the README of this change
- **WHEN** a user reads its "Licence" section
- **THEN** one sentence there answers it
- **Proof:** `grep -n "belong to you" README.md` finds the sentence inside the "Licence" section
