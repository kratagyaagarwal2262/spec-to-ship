---
name: create-verification-skill
description: Generate a project-local skill that launches the real app and drives it the way a user does, with a map of its features and proof captured for each. Use when a project has no scripted way to prove its running app, service or command line works, when verification stops at tests, or when asked for a verify or control skill for a repo.
---

# Create a verification skill

*Adapted from `create-verification-skill` in [pstack](https://github.com/cursor/plugins/tree/main/pstack)
by Lauren Tan (MIT).*

Writes a `verify-<app>` skill into the project, for an agent that has never seen the app and arrives
mid-task. `verify` climbs to it for the rungs that need a running build.

Where the component's stack kit has its own way to drive the app, use that instead: call the Skill
tool with `project-stack` for the component's `verify` slot and see what it offers. Continue only
where it offers none.

Put the skill where the project's agents look for skills: `.agents/skills/` for most harnesses,
`.claude/skills/` for Claude Code. Where both are in use, keep the files in `.agents/skills/` and
link `.claude/skills/verify-<app>` to them, so there is one copy.

## 1. Read the repo

| Answer | From |
|---|---|
| **Surface:** what a user touches | screens, endpoints, commands |
| **Run:** how it starts from nothing, with migrations and seed data | the component's Run command in `docs/agents/project.md`, README, CI |
| **Drive:** how a script operates it | an existing harness first, then a browser or simulator driver for screens, plain HTTP for a service, a terminal session for a command line |
| **Observe:** what counts as proof | screenshots, response bodies, stored rows, logs |
| **Isolate:** whether two can run at once | ports, data folders, environment variables |
| **Sign in:** how a test gets a session without a real inbox | demo mode, seeded token, local auth server |

Ask the user only what the repo cannot answer. If the app does not start, fix or report that first.
Adding a driver as a dependency is the user's choice: ask.

## 2. Write the skill

`SKILL.md`, with a `name` and a `description` saying which app and when to use it, and:

- **Launch.** The exact command, reaching a usable app from an empty data folder, on the environment
  `docs/agents/project.md` marks safe and its own port. How to tell it is ready for use, not only answering. How to stop it.
- **Doctor.** One read-only check: is this our process, this build, this database, signed in?
- **Drive.** Real roles, accessible names and paths from this repo, never coordinates. Each width or
  device size the project supports.
- **Evidence.** What to capture and where. Record the action and its result, and check stored data as
  well as the screen. Look at each screenshot.
- **Cleanup.** Stop only what was started, by its process id, and keep the evidence.
- **Helpers.** Each script the skill ships, with the command that runs it.

## 3. Map the features

`features/README.md` plus one file for each of the three to five most important features, in the
shape of [references/feature-map-example/](references/feature-map-example/README.md). Each says what
the feature is, every way a user reaches it, how to drive it, and what end state proves it. Where the
seed data cannot support a journey, record that under Gotchas and let the journey fail.

## 4. Prove it

Follow the new skill's own text once, start to finish: launch, doctor, drive one feature, capture,
clean up. Confirm the evidence outlived the cleanup and no process or port was left behind. Then
break the feature on purpose and confirm the run reports it. Restore it.

Done when that run passed from the written instructions and the deliberate break was caught.

## Completion criterion

Hand back the skill's path, the features mapped, the evidence from the proving run, and what the
harness cannot reach. Record the path in the Verification table of `docs/agents/project.md`, where
`verify` reads it. For later upkeep, name `maintain-verification-skill`.
