# TDD Skill

This is a coding agent skill for Test-Driven Development (TDD), which I have been practicing for 25 years.

I used [Lada Kesseler’s TDD skill](https://github.com/lexler/skill-factory/blob/main/output_skills/testing/tdd/SKILL.md) for some time, because it combines

- Kent Beck’s [Canon TDD](https://newsletter.kentbeck.com/p/canon-tdd)
- James Grenning’s [ZOMBIES](https://blog.wingman-sw.com/tdd-guided-by-zombies)
- Ted M. Young’s [Predictive TDD](https://ted.dev/articles/2021/03/05/clarifying-the-goal-of-behavior-change/)

It’s a great starting point, but Claude kept tripping over itself and doing the wrong steps. In particular:

- Claude often wrote tests in the wrong order. Tests would pass because the implementation was already present.
- Claude often over-implemented, jumping straight from “it doesn’t compile” to “it does everything.”
- Claude often failed to pause to let me review code changes.

Over a number of live coding sessions starting from [Primitive TDD with Extra Backfilled Tests (Swift + AI)](https://www.youtube.com/watch?v=kTI_KVhE3Zg) I worked with [my Twitch viewers](https://www.twitch.tv/qcoding) to figure out how we could improve the skill. This repo is the outcome.

I’ve only used it with Claude, but these failures are common across AI coding agents. Nothing in the skill is specific to Claude, so it should work with your coding agent.

## What It Does

The skill walks your agent through these phases:

| | Phase | What it does |
|---|---|---|
| 📝 | Test Planning | Write the test list, check completeness with ZOMBIES, and order the tests to avoid accidental green. |
| 🔴 | Red | Write one failing test. Predict how it will fail, then confirm. Stage changes so you can see what changed in each phase. |
| 🌱 | Green | Write minimal code to pass, then commit. |
| 🧹 | Refactor | Improve the design one refactoring at a time, committing after each. If tests fail, revert and retry in smaller steps. |
| 🏁 | Completion Check | Look for missing tests and remaining design improvements. |

It tells apart different kinds of red and green:
- **Expected red**: The new test fails the way the agent predicted.
- **Unexpected red**: The new test fails for some other reason, so the agent stops and diagnoses the surprise.
- **Forced green**: A new test passes because the language forced earlier code to handle its case too. Rare, and declared during planning.
- **Accidental green**: Any other new test that passes on its first run. It points to a planning mistake, so the agent stops.

It has two modes:
- **human** (default): Stops for your review at every step, so you understand every change.
- **auto**: Runs without asking for approval. Ask for it explicitly, like `mode: auto`.

Even in auto mode, it stops for unexpected red, accidental green, or a requirement that seems wrong.

## Installation

Easiest: use the [skills CLI](https://github.com/vercel-labs/skills), which works with Claude Code, Codex, Cursor, and many other agents:

```
npx skills add jonreid/TDDSkill
```

This installs into your current project. Add `-g` to make it available across all projects.

Alternatively, you can clone this repo and symlink the skill into your agent’s skills folder. For example, for Claude Code:

```
git clone https://github.com/jonreid/TDDSkill.git
ln -s "$PWD/TDDSkill/skills/tdd" ~/.claude/skills/tdd
```

Update with `git pull`.

### Optional: commit skill

When the TDD skill commits, it uses your commit skill if you have one. Otherwise, it follows the commit message style in your `git log`.

## STARTER_CHARACTER

This skill defines various `STARTER_CHARACTER = [emoji]` throughout the TDD process. It gives you a visual indicator to see which phase of TDD you are in. On every reply, it also shows that your AI tool is still following the skill’s instructions.

To activate this, add the following to your global AGENTS.md or CLAUDE.md:
```
Always start replies with STARTER_CHARACTER + space (default: 🍀). Stack other markers after it, never replace it:
- Running skill's STARTER_CHARACTER: from invocation through the reply reporting its task done
```

Pick any default emoji you like — it confirms your tool is reading your ground rules. When a skill activates, its emoji appears after the default starter character until it’s done using that skill.

Without this line in your global AGENTS.md or CLAUDE.md, your agent may show the phase emojis inconsistently or not at all.

## See Also

- [Discovery Tree Skill](https://github.com/jonreid/DiscoveryTreeSkill): Instead of a flat to-do list, see your work as a tree. Break tasks into subtasks (and sub-subtasks) only as you discover what they need, and see at a glance what’s done, in progress, or blocked.

## About the Author

Jon Reid is the author of _[iOS Unit Testing by Example](https://iosunittestingbyexample.com)._  
Find more at [Quality Coding](https://qualitycoding.org).

[![Bluesky](https://img.shields.io/bluesky/followers/qualitycoding.org)](https://bsky.app/profile/qualitycoding.org)
[![Mastodon](https://img.shields.io/mastodon/follow/109765011064804734?domain=https%3A%2F%2Fiosdev.space)](https://iosdev.space/@qcoding)
[![GitHub](https://img.shields.io/github/stars/jonreid)](https://github.com/jonreid)
