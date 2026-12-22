---
name: prototype-options
description: Build a throwaway prototype that answers one design question, either several different layouts on a real page or a clickable model of rules and states a non-developer can try. Use when the user is unsure what a screen should look like, wants options to compare, or wants to check that a workflow or data model feels right before it is built.
---

# Prototype options

*Adapted from `prototype` in [mattpocock/skills](https://github.com/mattpocock/skills) (MIT).*

A prototype answers one question and is then removed. Write the question at the top of it.

- "What should this look like?" is a **layout** prototype.
- "Do these rules make sense?" is a **rules** prototype.

For every screen of a feature and how they connect, `screen-flows` draws them. This is for the one
decision a drawing cannot settle.

## Layout

1. Put the options on the existing screen, so each is judged among real navigation and data: chosen
   by a `?variant=` address parameter on the web, or a debug-only setting in an app. Add a new screen
   only where no existing one could hold it. Where the app has no code yet, use one HTML page.
2. Build three, five at most, that differ in structure: what comes first, what is grouped, what the
   main action is. Three colourings of one layout are one option.
3. Add a small bar at the bottom with previous, next and the option's name. Where there is a
   keyboard, left and right arrow keys move too, except while typing. It appears in development builds only.
4. Use real, awkward content: the longest name, the empty list, the failure. Replace writes with
   stubs.

## Rules

1. Put the rules in one pure function, state and action in, new state out, with no page code in it.
2. Make one HTML file that opens by double-click, with everything inline, in the business's words.
3. Show the whole current state after every action and mark what changed. Offer every action as a
   button, including the ones that should be refused.
4. Add walkthroughs that start from a known state: the normal path, an awkward case, and one that must
   be refused.

## Finish

Give the address or file, one line on what differs between the options, and which you would pick and
why. "The top of B with the side of C" is a normal answer.

Once decided, write the choice and its reason in the spec, the ticket or `docs/agents/design.md`,
rebuild the winner properly with tests, and remove the prototype from the main code. Keep it on its own branch only
where the user wants it.

## Completion criterion

The question has an answer the user gave, it is written down, and `rg` finds no prototype code on the
branch that ships.
