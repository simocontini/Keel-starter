# Changelog

All notable changes to this project. Format: Keep a Changelog; versioning: SemVer.

## [Unreleased]

### Added
- Verified plans. Review the complete plan before approval, then link each task and acceptance criterion to a named test and the observed result.
- Guided changes in plain language. The default balanced mode waits for plan approval before editing. The agent runs checks, collects runtime evidence and hands over a draft PR or local summary for human review.
- CI stays green in this template repository before the bootstrap: the job sets `FRAMEWORK_TEMPLATE_REPOSITORY` from `github.event.repository.is_template`, so the `project` gate accepts the missing `.framework/project.json` here and still requires it in products. A placeholder `test` script runs until `keel bootstrap` replaces it.

### Changed
- Framework on [Keel v0.9.0](https://github.com/simocontini/Keel/blob/v0.9.0/docs/releases/v0.9.0.en.md). `AGENTS.md` sends small changes to the `small-change` skill.
- Framework on [Keel v0.8.0](https://github.com/simocontini/Keel/blob/v0.8.0/docs/releases/v0.8.0.en.md).
- Framework on [Keel v0.7.0](https://github.com/simocontini/Keel/blob/v0.7.0/docs/releases/v0.7.0.en.md).
- Framework on [Keel v0.6.1](https://github.com/simocontini/Keel/blob/v0.6.1/docs/releases/v0.6.1.en.md). A pull request can no longer switch off its own checks, `keel bootstrap --owner` writes the product's code owner instead of `@simocontini`, and the MIT licence is in `.framework/LICENSE`, so it does not appear to cover the product.
- The framework package and the Claude Code marketplace now use the official [Keel v0.6.0 release](https://github.com/simocontini/Keel/releases/tag/v0.6.0). The lockfile records the exact commit for reproducible installs.
- Framework on the `v0.5.0` release tag (869d38f), installed over HTTPS. `.claude/settings.json` pins the Keel marketplace to `v0.5.0`. `keel bootstrap` puts the product name in the web app and starts the product's own `CHANGELOG.md`, `keel status` shows one notice for missing optional skill sets, and `bootstrap-mvp` guides the GitHub step for beginners or lets the user stay local.
- Framework pinned to 09fce73, which adds the `keel` Claude Code plugin: `.claude/settings.json` enables `keel@keel` next to `keel-guard@keel`, and Claude Code takes the Keel skills from the plugin, so `keel sync` removed `.claude/skills/`. Codex, Cursor, Copilot and Replit keep `.agents/skills/`. `AGENTS.md` points Claude Code to `/keel-new` for the bootstrap, and the README opens with "Inizia qui" / "Start here".
- Framework pinned to 15ac84e, which adds the `write-spec`, `plan-work`, `verify-done`, `review-change`, `adopt-keel` and `update-dependency` skills. `AGENTS.md` calls them, and the spec template numbers its acceptance criteria and has an optional Plan section, so the plan stays inside the one spec.
- Framework pinned to 45f9747, which adds the `tdd` and `debug-systematically` skills (adapted from Superpowers, MIT). `AGENTS.md` calls them in steps 4 and 6 and forbids fixing a bug without a root cause and a failing regression test. The spec in `docs/features/` stays the only one. Superpowers is now optional.
- Renamed from 86k to Keel, framework pinned to the rename commit (91a58a8). The package is `keel-starter` and the dependency is `@keel/ai-framework`. The commands are `keel` and `keel-check`, and the ESLint rules are `keel/*`. The Claude Code plugin is `keel-guard@keel` and the Cursor rule is `keel-framework.mdc`. README, `AGENTS.md`, CI and the managed files no longer mention 86k.
- Framework pinned to `simocontini/Keel` main (cde2673), which brings the updated `bootstrap-mvp` skill. The skill makes the starter's baseline commit on `main`, then installs and commits the bootstrap on a branch before the checks. It reruns the checks after each fix and pushes `main` first when the remote is empty.
- Framework updated: `replit.md` now says the repository is already the project, and agents starting from an empty folder can run `npx --yes --package github:simocontini/Keel keel new`. The README has ready prompts for both starts.
- Framework updated so the `bootstrap-mvp` skill always asks whether the user has a design system to load before the brand questions.
- Framework and template repositories renamed to `simocontini/Keel` and `simocontini/Keel-starter`: the dependency, approval, README links and the Claude Code marketplace source use the new names.
- First open for agents: the README has a section for AI agents (work in the project root, follow the `bootstrap-mvp` skill, ask every question, never copy components from the framework by hand), and `AGENTS.md` puts the bootstrap first with the skill's path.
- Framework pinned to the `v0.4.0` release commit (d3cbfd6): the bootstrap installs the shadcn web app and the Keel Admin UI components, and `keel-check specs` requires a spec with acceptance criteria before feature code. `docs/features/_template.md` is the spec template.
- The framework installs over HTTPS from the public repository on the `v0.4.0` tag; the lockfile pins commit d3cbfd6. The dependency is recorded in `.framework/approved-dependencies.json`.
### Fixed
### Removed
- CI deploy-key steps, the `FRAMEWORK_DEPLOY_KEY` secret requirement and `.github/ssh/github-known-hosts`: the framework repository is public.
### Security
