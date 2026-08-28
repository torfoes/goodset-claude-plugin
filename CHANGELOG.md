# Changelog

All notable changes to the GoodSet Claude Code plugin. Versions follow SemVer; users
receive an update only when the manifest `version` is bumped.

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
