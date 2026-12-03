## Thinking Path

> - Paperclip is the open source app people use to manage AI agents for work
> - The teams catalog ships ready-made teams with roles, skills, projects, and routines
> - Teams that build small mobile apps today must invent their own pipeline each time
> - A mobile app pipeline has repeatable stages: trend research, build, release, and review
> - This pull request adds an optional `app-factory` team with those stages built in
> - The benefit is a working mobile app pipeline on install, with store policy guardrails baked in

## Linked Issues or Issue Description

**Problem or motivation**

Small teams that publish many small apps have no shipped team template. They hand-write agent roles and routines, and they learn store policy rules by losing submissions or accounts.

**Proposed solution**

Add an optional team `app-factory` under `software-development`. It ships five agents (Factory Lead, Trend Scout, Flutter Builder, Store Publisher, Growth Analyst), one `app-pipeline` project, two recurring routines (`daily-trend-scout`, `weekly-portfolio-review`), and four local markdown-only skills: `trend-scouting`, `flutter-app-scaffold`, `store-release`, and `monetization-guardrails`. The skills encode store policy guardrails: the Play 12-tester closed-test requirement, App Store guideline 4.3, IAP rules for subscriptions, and ad placement and consent rules. The team is markdown-only and installs with `defaultInstall: false`.

**Alternatives considered**

- A full app template repository. This PR keeps scope to the team package; the scaffold skill defines the layout a template can follow later.
- Skills in `skills/`. That directory is for Paperclip runtime skills, so the team carries its own local skills.

**Roadmap alignment**

This change only adds catalog content. It touches no server, UI, or schema code, so it does not overlap planned core work in `ROADMAP.md`.

## What Changed

- Added `packages/teams-catalog/catalog/optional/software-development/app-factory/` with `TEAM.md`, five agents, one project, two recurring tasks, and four local skills
- Added the new optional key to `EXPECTED_OPTIONAL_KEYS` and the five agents to the role map in `shipped-catalog.test.ts`
- Regenerated `generated/catalog.json` (now six teams)

## Verification

- `tsx scripts/validate-catalog.ts` passes and reports six validated teams
- `vitest run --root packages/teams-catalog --config vitest.config.ts` passes 11 of 11 tests
- `pnpm --filter @paperclipai/teams-catalog typecheck` passes with no output
- I searched GitHub for duplicate or related PRs about an app factory or a new catalog team and found none

## Risks

- Low risk. The change adds catalog content only. The shipped-catalog test asserts the new keys, so a stale manifest fails CI if the manifest is not regenerated. The team installs only on demand.

## Model Used

Mistral AI, model ID `zai-glm-5-3-flash-vibe-free` (GLM family served through the Vibe Code agent), large context, tool use enabled. The model authored the team package and ran the catalog validation, tests, and typecheck.

## Checklist

- [x] I have included a thinking path that traces from project context to this change
- [x] I have specified the model used (with version and capability details)
- [x] I have checked ROADMAP.md and confirmed this PR does not duplicate planned core work
- [x] I have searched GitHub for duplicate or related PRs and linked them above
- [x] I have either (a) linked existing issues OR (b) described the issue in-PR following the feature template
- [x] I have not referenced internal/instance-local Paperclip issues or links
- [x] My branch name describes the change and contains no internal ticket ids
- [x] I have run tests locally and they pass
- [x] I have added or updated tests where applicable
- [x] I have updated relevant documentation to reflect my changes
- [x] I have considered and documented any risks above
- [ ] All Paperclip CI gates are green
- [ ] Greptile is 5/5 with no open P2s, recommendations, or follow-ups
- [ ] I will address all Greptile and reviewer comments before requesting merge