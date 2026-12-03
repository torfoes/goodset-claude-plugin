# Changelog

## 1.5.2 - 2026-12-02

- Added a documentation link to the manifest. It points at this README, which
  Anthropic's directory shows on the listing.
- No skill or MCP configuration changes.

## 1.5.1 - 2026-12-02

- Moved the icon into the manifest folder, where Anthropic's directory looks for it
  first. The directory's validation asked for this.
- No skill or MCP configuration changes.

## 1.5.0 - 2026-12-02

- Unfamiliar exercise names: when a name does not identify one exercise, Claude selects
  the same movement under another name, asks one short question when the choices differ
  in something the user did not say, or adds the exercise with `exercise_create` and says
  so. Added evals 27 to 29.
- Training locations: the workout skill no longer tells Claude to keep coordinates or
  provider IDs. GoodSet's location tools take a name and an optional kind, and Claude
  passes nothing else.
- Added the GoodSet app icon and the privacy policy, terms of service, and support links
  that Anthropic's directory reads from the manifest.
- The published package now holds only what Claude loads or the listing shows: the
  manifest, the marketplace entry, the MCP configuration, both skills, the icon, the
  README, this changelog, and the license. Contract tests, eval cases, and review
  collateral stay in GoodSet's own repository.
- Rewrote the README for people who install the plugin. It says what to ask, what the
  plugin sends to GoodSet, and how to install, sign in, and fix a broken connection.
- No MCP configuration changes.

## 1.4.0 - 2026-11-03

- Saved routines: read them with `workout_routine_find`, save, rename, replace, or
  archive them with `workout_routine_manage`, and start a live workout from one. A
  routine is a plan; only sets the user reports are logged.
- Change a past workout: add, correct, or remove sets in a finished workout by its
  reference, always behind an explicit confirmation.
- Reopen a just-finished workout when the user says they were not done, and ask before
  continuing or starting a new one after a `recently_finished` outcome.
- Set removal uses `remove_set`, optionally with a `set_number`, instead of
  `remove_latest_set`.
- Food logging stages into the same hourly meal list the GoodSet app shows, including
  foods added in the app, with `unstage`, `discard`, and `draft_changed` handling.
- Nutrition trends: weight, average intake, and targets over weeks or months through
  `nutrition_history` `view` `trends`.
- Added routine evals 25 and 26 and four meal-list nutrition evals.

## 1.3.2 - 2026-11-01

- Updated the reviewer cases for the tools-only GoodSet MCP server: an opened workout
  is summarized from the returned active workout without a follow-up read, and no case
  expects an Active Workout view.
- No skill or MCP configuration changes.

## 1.3.1 - 2026-10-31

- Listed food tracking in the marketplace submission copy and added nutrition review
  cases: logging a spoken count through a returned portion, recalling today's intake,
  and declining planned meals and diet advice.
- No skill or MCP configuration changes.

## 1.3.0 - 2026-10-30

- Tuned the nutrition skill for voice: "Good Set" aliases, one log per spoken meal,
  counted foods through returned portions, read-back of misheard foods, and short
  replies that read well aloud.

## 1.2.0 - 2026-10-18

- Add food search, measured nutrition logging, corrections, history, and export.
- Add a nutrition skill with separate read/write permission guidance.

All notable changes to the GoodSet Claude Code plugin. Versions follow SemVer; users
receive an update only when the manifest `version` is bumped.

## 1.1.4 - 2026-08-30

- Identified Treetap LLC as the plugin publisher while keeping GoodSet as the
  product name.

## 1.1.3 - 2026-08-30

- Added a package-level marketplace manifest so the published mirror can be
  added directly with `/plugin marketplace add torfoes/goodset-claude-plugin`
  and installed as `goodset@goodset-claude-plugin`, as the README instructs.

## 1.1.2 - 2026-08-30

- Made the package self-contained for the public distribution mirror: the
  contract tests now derive the plugin identity from the manifest and skip the
  monorepo-only checks (staging sync, local marketplace, publish workflow) when
  the package is tested standalone.
- Rewrote the README validation and installation instructions to work from the
  package root in both the monorepo and the published mirror.

## 1.1.1 - 2026-08-30

- Pointed marketplace submission metadata at the public distribution mirror and
  its repository root.
- Excluded generated Python cache files from mirror releases.

## 1.1.0 — 2026-08-29

- Broadened skill activation: trigger phrases now say workout, lift, or run
  instead of strength workout, and cover the record, log, and track verbs.
- Added the `when_to_use` frontmatter field with the "Good Set" spoken aliases,
  body-part training days, and exercise-history phrasing.
- Kept two routing negatives in the description (bare travel/arrival/readiness
  phrases, requests for another app); moved hypothetical plans, gym logistics,
  directions, and general fitness advice into the skill body.
- Dropped the "strength" qualifier from the manifest description.
- Plain-language pass over the skill body: straight quotes, no em dashes.

## 1.0.0 — 2026-08-29

- First production release candidate for community-marketplace submission.
- Added `displayName`, `homepage`, and author URL to the manifest.
- Added marketplace submission collateral under `review/` (listing metadata and
  reviewer test cases).
- MIT-licensed the package and pointed `repository` at the public distribution
  mirror `torfoes/goodset-claude-plugin`.
- Aligned activation with the OpenAI skill: bare travel, arrival, or readiness
  phrases no longer activate the skill; explicit tracking, history, progress, or
  location-management intent is required. Eval cases 07–09 grade the suppression.

## 0.1.0 — 2026-08-20

- Initial package: `track-workout` skill, production MCP server declaration
  (`https://mcp.goodset.app/mcp`, host-managed OAuth), 24 activation eval cases,
  and the package contract test suite.
