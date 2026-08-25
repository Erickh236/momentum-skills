---
name: voice-profile-builder
description: >
  Build a voice-profile.md that makes AI writing sound like the person instead of like AI.
  Runs a short interview, or mines existing posts and transcripts when they exist, and outputs a
  structured profile that writing skills read before drafting. Use when asked to "build my voice
  profile", "make AI sound like me", "extract my writing voice", "my content sounds like ChatGPT",
  or "set up a voice file".
---

# Voice Profile Builder

Every writing skill that reads a voice file produces better work than one that guesses. This skill
produces that file.

The output is `voice-profile.md` in the project root. Writing skills look for it there.

## Rule zero: a corpus beats an interview

If the person has five or more pieces of their own writing, transcripts, voice notes, or even long
text messages, mine those and skip most of the interview.

People describe the voice they wish they had. Their actual writing shows the voice they have. When
the two disagree, the corpus wins, and you say so plainly when you deliver the profile.

Ask for the corpus first, every time. Only interview when there is nothing to read.

## What to pull from a corpus

Read the samples and extract, with examples quoted from the real text:

- Average sentence length, and whether they mix long and short or stay flat
- The words they use constantly that most people do not
- How they open an explanation, taken from the first line of several pieces
- How they handle a claim: do they prove it, hedge it, or just assert it
- Whether they use first person, second person, or hide behind "we"
- The moves they never make, which shows up as an absence you have to notice on purpose

Never invent a trait to fill a section. An honest gap is better than a fabricated preference.

## The interview, when there is no corpus

Seven questions. Ask them in one message, let the person answer in one message back.

1. Who are you writing to, specifically, and what do they already know?
2. What do you want them to feel: informed, pushed, calmed, or challenged?
3. What are three words or phrases you say constantly?
4. What are three words that would make you close the tab if you read them in your own content?
5. Tell me about a time you got something wrong in this field. Answer in your normal voice, not a
   polished one. This answer is the most useful sample in the whole interview.
6. Do you swear, joke, or stay clean?
7. Name someone whose writing you would be happy to be compared to, and one whose you would not.

Question 5 does more than the other six combined, because it is the only one that produces real
prose instead of a description of prose.

## The output format

Write `voice-profile.md` with these headings, in this order, unchanged. Writing skills read the
headings as a contract, so renaming one breaks the file.

1. `## Stance` - who the writer is on the page and who they are talking to
2. `## Reading level` - a target, defaulting to Flesch-Kincaid reading ease 60 to 70
3. `## Core traits` - four to six, each one a rule that can be broken visibly
4. `## Signature language` - real framing phrases, transitions, and verbs, taken from the corpus
5. `## Pronouns` - when first, second, and third person each apply
6. `## Rhythm` - sentence and paragraph length, and where the variation goes
7. `## Opening patterns` - three or four ways this person starts, plus what they never do
8. `## Evidence and specificity` - what counts as proof in their world
9. `## Never do` - the bans, stated as absolutes
10. `## Calibration sample` - one short off-voice passage and one on-voice passage, side by side

The calibration sample is the highest-value section. Two paragraphs on the same topic, one written
the generic way and one written their way, teaches more than the nine sections above it.

## Quality bar before delivering

- Every trait is stated as something checkable, not as an adjective. "Names the price of every tool
  mentioned" is checkable. "Authentic" is not.
- The signature language section quotes real phrases, not plausible ones.
- The bans list contains at least three things, and none of them are just "avoid jargon".
- The calibration sample is written in full, not described.
- Nothing in the file contradicts anything else in it.

Then say in one line which source the profile came from, corpus or interview, and how many samples
it read. That line tells the person how much to trust it.

## Keeping it alive

A voice profile is not finished. When something it wrote comes back wrong, the fix goes into the
file, not into a one-off correction. Three or four rounds of that and the file stops being wrong.
