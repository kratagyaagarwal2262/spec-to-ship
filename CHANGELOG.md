# Changelog

What changed in each Spec-to-Ship version, and what a project or an install has to do about it. A
**Migration** line means something you already have stops working until you act on it.

## 1.1.0

Four skills for proving, trying out and restructuring work, on any stack.

- `create-verification-skill` writes a project skill that launches the real app, drives it as a user would and keeps the proof. `verify` offers it when nothing can reach a running build, and `maintain-verification-skill` corrects it before `/fk-sprint qa`.
- `prototype-options` builds throwaway layouts, or a clickable model of the rules, when `/fk-plan` meets a decision talking cannot settle.
- `deepen-modules` finds code that is hard to change and refactors the part the user picks. `/fk-sprint close` offers it and `plan-change` uses it.
- `/retro` takes a single repeated mistake, such as `/retro it keeps editing generated files`, without waiting for the end of a round.

**Migration:** none needed. A project set up earlier can add a `Verification skill` row to the Verification table of `docs/agents/project.md`; `create-verification-skill` adds it when it runs.

## 1.0.0

First release: the stack-free half of what used to be one large kit.

- Eight commands: `/fk-setup`, `/fk-plan`, `/fk-sprint`, `/fk-build`, `/fk-feedback`, `/fk-change`, `/fk-release` and `/retro`, plus `/ask-kit` to say which comes next.
- Project delivery: proposal, feature list, drawn screens, backlog in GitHub Issues, flow-sized sprints, QA gate, feedback sorting, memory vault and `prune-context`.
- The agent loop (`kit loop run`): builder and reviewer agents drive a sprint's tickets to ready-for-human pull requests on models the user chooses.
- Stack-free by check: no skill or agent names a stack. `project-stack` reaches one through a stack kit's slot skills when installed, and falls back to each component's commands.
- One hook, a prompt-time secrets guard, with an opencode plugin equivalent.
- Installs once per user for Claude Code, Codex, opencode, Antigravity and Cursor.

**Migration:** none. This is the first release.
