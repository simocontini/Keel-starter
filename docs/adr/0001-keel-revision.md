# 0001 — Pin the Keel package and Claude marketplace together

**Status** Proposed · 2026-12-28

## Context
The previous release bundled a plan procedure that started implementation. Testing the guided workflow requires the same instructions in the project and in Claude Code.

## Options
1. Keep the stable tag until release. This prevents testing the new flow from the template.
2. Pin both sources to the same reviewed upstream commit and later adopt its release tag. The pin must be refreshed when the release is available.

## Decision
Use the full official HTTPS Git revision in `package.json`, the dependency approval and the lockfile. Let `keel sync` set the matching Claude marketplace revision. Request CODEOWNERS review before merging.

## Consequences
The preview is reproducible. Refresh the dependency, recheck the project-owned templates and run `keel sync` on upgrade. Verify a frozen install, the policy, a clean sync and an isolated product bootstrap.

## Rules affected
DEP-1, DEP-4, DEP-6, DOC-5. No exception.
