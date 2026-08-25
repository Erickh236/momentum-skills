# Momentum Skills

Claude Code skills for people building an audience, a community, and a business with AI.

Every skill here is one folder with a `SKILL.md` file inside it. That file is a set of instructions
in plain English that teaches [Claude Code](https://claude.com/claude-code) how to do one job the
same good way every time. No code, nothing to configure, nothing to pay for.

Maintained by [Momentum AI](https://www.skool.com/momentum-ai). New skills get added as they get
built and tested on real work.

---

## Install one in about ten seconds

Open your terminal, move into your project folder, and run the line for the skill you want:

```
npx skills@latest add Erickh236/momentum-skills --skill skool-post
npx skills@latest add Erickh236/momentum-skills --skill content-repurpose
npx skills@latest add Erickh236/momentum-skills --skill voice-profile-builder
```

Then start Claude Code with `claude` in that same folder and ask for the job in plain English. You
never type the skill's name. Claude reads what is installed and picks the right one.

New to all of this? The full walkthrough, written for people who have never opened a terminal, is
free inside [The Toolbox](https://www.skool.com/momentum-ai).

---

## What's in here

### `skool-post`

Writes community posts for [Skool](https://www.skool.com) that actually get comments. Covers the six
post types that carry a community, how to write the first line (the only line most people see), and
how to design the question at the bottom so people answer it.

Built around one fact most people miss: Skool member levels come from likes, so a post with forty
comments is a post that handed out forty chances for your members to rank up.

**Ask for it like this:** "Write a Skool post about the mistake I made with my first offer."

### `content-repurpose`

Turns one idea into five platform-native posts: a TikTok script, an Instagram carousel, a LinkedIn
post, a Facebook post, and a Medium article. Not the same caption pasted five times. Same claim,
same proof, five different shapes, because five algorithms want five different things.

**Ask for it like this:** "Take this video transcript and repurpose it for all five platforms."

### `voice-profile-builder`

Builds the `voice-profile.md` file that makes AI writing sound like you instead of like AI. It asks
for your existing writing first and mines that, because people describe the voice they wish they had
and their writing shows the voice they have. Falls back to a seven-question interview if there is
nothing to read.

Output plugs straight into writing skills that read a voice file, including `lesson-writer` below.

**Ask for it like this:** "Build my voice profile. Here are eight of my posts."

---

## Skills built by other people that we actually use

These are not mine. They are good, they are what this community's courses and art are made with, and
they are worth installing.

**[NulightJens/jensai-skills](https://github.com/NulightJens/jensai-skills)** by Jens Heitmann (MIT):

```
npx skills@latest add NulightJens/jensai-skills --skill lesson-writer
npx skills@latest add NulightJens/jensai-skills --skill skool-course
npx skills@latest add NulightJens/jensai-skills --skill course-infographics
```

`lesson-writer` writes course lessons that do not all read the same, in a voice you define.
`skool-course` publishes finished lessons into a Skool classroom through browser automation.
`course-infographics` generates lesson graphics and short motion graphics.

Anthropic also ships skills with Claude Code itself, and more get added over time. Type `/` inside
Claude Code to see everything currently available to you, and read the
[skills documentation](https://code.claude.com/docs/en/skills) for how they work under the hood.

---

## Frequently hit problems

**"Unknown command" or the skill does not show up.** You are in a different folder than the one you
installed into. Claude Code loads skills from the folder it was started in, with no memory of where
you were last time. Type `/exit`, `cd` back into the folder that contains `.claude`, and run
`claude` again. This is the cause roughly nine times out of ten.

**You want a skill everywhere, not just one project.** Install it into your home folder as well. It
costs one extra command and makes that skill available from anywhere.

**You want to change what a skill does.** Open its `SKILL.md` in any text editor and change it.
Nothing is locked. That is the whole point of the format.

---

## Contributing

Pull requests welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the bar a skill has to clear
before it goes in.

## License

MIT. Use them, change them, ship them in your own work. See [LICENSE](LICENSE).

Skills in the "built by other people" section keep their own authors' licenses and are linked, not
copied, so you always get the maintained version.
