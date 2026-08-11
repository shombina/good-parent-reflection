# Good Parent Reflection

*by Grains of Good*

**Talk about what happened. See the patterns over time.**

A voice-first, ABA-informed reflection prompt for parents.

Talk naturally to ChatGPT, Claude, Gemini, or another capable conversational AI about something that happened with your child. Good Parent Reflection helps reconstruct the episode, notice behavioral patterns, identify small signs of progress, and decide what might be useful to observe or try next.

**No worksheets. No ABA terminology required. Just talk.**

## What It Is

Good Parent Reflection is a small open-source prototype centered on one idea:

Parent speaks naturally -> AI helps reflect -> useful structure is extracted -> patterns can become visible over time.

The parent does not need to fill out forms, manually label behaviors, or know clinical language. The AI does the organizing work and returns a clearer picture of what happened.

This first version is intentionally simple. It is primarily:

- a reusable prompt
- a reusable skill
- a Claude-compatible skill ZIP for upload through `Customize -> Skills`
- a structured reflection schema
- a few realistic examples

The intended product direction is simple on purpose:
- first capture clear ABC diary entries for parents
- only later, if useful, analyze or group those entries in a separate step

The diary should be lightweight and parent-friendly first. Statistics, clustering, and pattern extraction are optional downstream layers, not the core parent experience.

## Recommended Prompt Files

If you want to use this with Claude or ChatGPT directly, start with:

- [Good Parent Prompt universal.txt](./Good%20Parent%20Prompt%20universal.txt) for plain copy-paste use across tools
- [Good Parent Prompt mobile.md](./Good%20Parent%20Prompt%20mobile.md) for a mobile-friendly version with QR access
- [PROMPT.md](./PROMPT.md) for the fuller repository version

For Claude custom skills, upload [Good Parent Reflection Claude Skill.zip](./Good%20Parent%20Reflection%20Claude%20Skill.zip) in `Customize -> Skills`. The ZIP contains the required `good-parent-reflection/skill.md` package. For Gemini, use the prompt files rather than this Claude skill package.

QR for downloading the universal `.txt` prompt on your phone:

[![QR code for downloading Good Parent Prompt universal.txt](./assets/good-parent-prompt-universal-qr.png)](https://raw.githubusercontent.com/shombina/good-parent-reflection/main/Good%20Parent%20Prompt%20universal.txt)

Direct download: [Good Parent Prompt universal.txt](https://raw.githubusercontent.com/shombina/good-parent-reflection/main/Good%20Parent%20Prompt%20universal.txt)

Important: for Claude and ChatGPT, it usually works better to copy and paste the prompt text itself than to paste a raw GitHub URL. If you only give the model a URL, it may summarize the page instead of following the prompt as instructions.

The prompts are designed to work for both Russian- and English-speaking parents. The model should answer in the same language the parent is using, including the ABC diary entries and all headings inside them.

The current onboarding direction is also lightweight: help with the first real incident first, then gather only the smallest useful child context such as name, age, and whether the notes are meant to be shared with a therapist or BCBA.

## What It Is Not

Good Parent Reflection is not:

- a diagnostic tool
- an AI BCBA
- a therapist
- a medical product
- a replacement for professional support
- a behavior treatment plan

It is an educational and reflective tool designed to help a parent think more clearly about a difficult or meaningful episode.

## Why Voice-First Matters

Parents often notice useful details while talking, not while filling out a form. Voice input is especially important because real parenting stories are usually messy:

- details arrive out of order
- feelings and facts get mixed together
- the same moment gets retold twice
- the parent may be upset, tired, or guilty

Good Parent Reflection is designed for that kind of input. The parent can ramble. The AI should reconstruct the episode without turning the conversation into an assessment.

## What "Grains of Good" Means

"Grains of good" are small, observable signs of progress that are easy to miss in daily life.

Examples:

- the protest ended faster
- the child asked for help once
- there was less aggression than last time
- a transition needed fewer prompts
- recovery came sooner
- the parent noticed the trigger earlier

The goal is not forced positivity. A grain of good should be behaviorally meaningful and supported by what actually happened.

## How To Use

1. Open [Good Parent Prompt universal.txt](./Good%20Parent%20Prompt%20universal.txt) for the simplest Claude/ChatGPT workflow.
2. Copy the prompt into your AI tool of choice.
3. Talk or type naturally about a specific episode with your child.
4. Let the AI reflect the episode back to you.
5. Save only the compact structured reflection if it feels useful to keep.

The interaction works best when the parent describes one concrete episode at a time.

If you want a short record for an analyst, the current prompts are set up to prefer a human-readable `Context / A / B / C / Hypothesis / What to try next` note rather than raw JSON, unless JSON is explicitly requested.

If you want the AI to function like an ongoing diary, the current prompt files can also run in `ABC diary mode`: after each meaningful episode, the model adds a short diary note in `Date / Context / A / B / C / Hypothesis / Next step / Grain of good` format.

If the goal is to share entries with a therapist or BCBA, the preferred direction is an even cleaner therapist-ready ABC note: `Date / Time / Context / A / B / C`, with `Hypothesis` and `What to try next` only when useful.

Current diary behavior is intended to be:
- diary-first when the user asks for a diary
- no duplicated reflection plus diary block
- follow-up details update the latest entry instead of creating a duplicate
- if the parent does not give a different date, the diary uses today's date by default

## How The Reflection Works

Under the hood, the prompt uses an ABA-informed lens without requiring ABA language from the parent.

It tries to clarify:

- what happened right before
- what the child observably did
- what happened after
- how the parent responded
- what may be worth noticing next

When useful, it also records:

- possible function hypotheses
- a likely replacement skill
- one small experiment
- one grain of good

Hypotheses are kept tentative. Missing details should stay unknown rather than being invented.

## Memory And Patterns Over Time

The long-term value is not generic parenting advice. It is the ability to notice patterns across multiple reflections.

Over time, a system built on these reflections may be able to surface observations such as:

- difficult transitions often follow screen time
- one strategy seems to shorten recovery
- a replacement skill is starting to appear
- intensity is changing even when hard days still happen

This repository does not build that memory layer yet. It only creates the prompt and structure needed to test whether the interaction is valuable.

Important limitation: today this works best as an automatic ABC diary inside one continuing chat or project thread. It is not yet a dedicated app with guaranteed persistent storage across every session.

## Privacy And Data Minimization

Good Parent Reflection should preserve the smallest useful artifact.

That means:

- do not save every conversation by default
- do not save unrelated venting
- do not store full transcripts unless explicitly needed
- do not fabricate details to complete a record

The goal is to retain compact, meaningful reflections rather than broad personal histories.

## Limitations And Safety

This tool does not diagnose autism, ADHD, anxiety, developmental disorders, or other medical or psychological conditions.

It does not replace a pediatrician, psychologist, therapist, BCBA, or other qualified professional.

It should not recommend punishment, humiliation, unsafe extinction, withholding essentials, or restrictive interventions.

If a situation involves serious self-injury, aggression, elopement, choking, dangerous ingestion, suspected abuse, acute medical symptoms, or any immediate safety risk, parents should seek appropriate professional or emergency help.

## Repository Contents

```text
good-parent-reflection/
├── Good Parent Prompt universal.txt
├── Good Parent Prompt mobile.md
├── README.md
├── PROMPT.md
├── LICENSE
├── skill/
│   └── good-parent-reflection/
│       ├── SKILL.md
│       └── agents/
│           └── openai.yaml
├── assets/
│   └── good-parent-prompt-mobile-qr.png
├── schema/
│   └── reflection.schema.json
└── examples/
    ├── transition.md
    ├── bedtime.md
    └── denied-access.md
```

## Examples

The examples show the intended flow:

- messy voice-like parent input
- conversational AI reflection
- extracted structured reflection

See:

- [examples/transition.md](./examples/transition.md)
- [examples/bedtime.md](./examples/bedtime.md)
- [examples/denied-access.md](./examples/denied-access.md)

## License

This repository uses the MIT License so the prompt, examples, and schema can be reused, adapted, and tested easily.
