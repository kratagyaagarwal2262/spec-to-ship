---
name: deepen-modules
description: Find where a codebase is hard to change or test, propose modules with more behaviour behind a smaller interface, and refactor the one the user picks. Use when a file has grown too large, when one change touches many files, when code is hard to test, when deciding where an interface goes, or when asked to review or improve architecture.
---

# Deepen modules

*Adapted from `improve-codebase-architecture` and `codebase-design` in
[mattpocock/skills](https://github.com/mattpocock/skills) (MIT).*

Use these words exactly:

- **Module:** anything with an interface and an implementation, from a function to a package.
- **Interface:** everything a caller must know, including order, errors, configuration and cost.
- **Deep:** much behaviour behind a small interface. **Shallow:** the interface is nearly as complex
  as what it hides.
- **Seam:** where an interface sits, and behaviour can be swapped without editing there.
- **Adapter:** something concrete that fits a seam.

Three tests:

- **Deletion.** Imagine the module gone. If the complexity vanishes, it was a pass-through. If it
  reappears in every caller, the module earned its place.
- **Test surface.** Tests use the same interface callers do. Needing to reach past it means the shape
  is wrong.
- **Two adapters.** One adapter is a guess at a seam. Two make it real, and a test fake counts.

## 1. Look where it hurts

Take the area the user named, or the files that change most:

```bash
git log --since=6.months --name-only --format= | sort | uniq -c | sort -rn | head -30
```

Read `GLOSSARY.md` and `docs/adr/` first, and leave a recorded decision closed unless the friction is
worth reopening it. Then note where one idea is spread over many small modules, where
callers have to know an order or a flag, where helpers are tested but their use is not, and what has
no test. A long file is a hint, not a finding: a long module with a small interface may be fine.

Done when each finding cites the files and a change that was harder because of it.

## 2. Offer candidates

Give at most five, each with files, the problem, what would move, a before and after of the
interface, what gets easier to change and test, the risk, and a strength: strong, worth exploring or
speculative. Recommend one and ask which to take.

Done when the user has picked.

## 3. Design it twice

Sketch two interfaces that differ in kind and compare them on what a caller must know, where changes
land, and how it is tested. Name the module after its term in `GLOSSARY.md`. By dependency:

| It depends on | Test through the new interface with |
|---|---|
| Only computation | nothing extra; merge the modules |
| Something with a local stand-in, such as a database | the stand-in, kept inside |
| Your own service over a network | an adapter in memory |
| Someone else's service | a fake adapter passed in |

Done when the user agrees one interface. Where they turn a candidate down for a reason that will still
hold next time, call the Skill tool with `domain-glossary` to record it, so it is not proposed again.

## 4. Move in green steps

Mid-sprint, a refactor larger than the ticket in hand becomes its own ticket: call the Skill tool with
`project-tracker` to file it with the agreed interface, and stop here.

Pin current behaviour with tests at the new interface, and run them on the old code. Move one piece at
a time with the suite green between. Then delete the old path and the tests of internals that the new
ones replace, listing each test deleted and what now covers it. Public contracts keep their shape.

## Completion criterion

Hand back the interface before and after, the steps with the suite's result at each, the tests removed
and their replacements, and an `rg` command showing that nothing uses the old path.
