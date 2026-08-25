# Contributing

Skills go in as `skills/<name>/SKILL.md`. That path matters, since it is where the
[skills CLI](https://github.com/vercel-labs/skills) looks.

## The frontmatter

Every `SKILL.md` opens with this, and both fields are required:

```
---
name: your-skill-name
description: >
  What it does, then the phrases a person would actually say when they want it.
  Claude matches a request against this text, so plain trigger phrases beat a polished summary.
---
```

Lowercase and hyphens in the name. No spaces.

## The bar

A skill goes in when it clears all five:

1. **It does one job.** Two jobs means two skills.
2. **It has been used on real work,** not just written and admired.
3. **It teaches decisions, not just steps.** Anyone can list steps. The value is in what to do when
   the situation is ambiguous.
4. **It names real things.** Real tools, real prices, real limits of the platform it touches.
   "A popular scheduling tool" is not a skill, it is a placeholder.
5. **It says what not to do.** The bans are usually more useful than the instructions.

## Length

Aim for 100 to 200 lines. Under 50 and it is a prompt, not a skill. Over 400 and it should be split,
or the long reference material should move into a `references/` folder next to the `SKILL.md` so
Claude only reads it when it needs it.

## Testing before you open the PR

Install your own skill from your branch, start Claude Code in a clean folder, and ask for the job
using words a normal person would use. If the skill does not fire, the description is the problem,
not the body. Rewrite the description with the actual phrases people say.

Run it three times on three different inputs. If the output quality swings wildly, the skill is
missing a decision rule somewhere.

## What gets rejected

- Skills that wrap a single prompt in ceremony
- Skills that require a paid tool without saying so in the first paragraph
- Skills that scrape, spam, or automate something a platform's terms forbid
- Copies of skills that are actively maintained somewhere else. Link those instead, so people get
  the current version rather than a frozen fork.
