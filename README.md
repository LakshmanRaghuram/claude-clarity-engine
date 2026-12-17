# Claude Clarity Engine

A Claude skill that helps Claude think clearly on any plan, decision, goal, problem, habit, learning or people question.

- **7 always-on thinking traits**: metacognition, pattern recognition, bold ambition, admitting wrongs, strategic detachment (niṣkāma karma), relentless curiosity and calm discernment.
- **179 frameworks** in 8 reference files: deciding, planning and focus, solving and creativity, habits and mind, learning, people, strategy and risk, and wisdom traditions (Stoic, Indian and more).
- **Balance check** for plans across Health, Relationships, Career and Money.
- For each task Claude picks **at most 3 frameworks**, uses them to improve the answer, and adds a short Lens note: *tool – why it fits → benefit*. Ask "why this?" to get the source, fit, benefit and how to use it.
- Universal: it holds no personal rules and respects each user's own saved non-negotiables.

## Install

1. Download `clarity-engine.zip` from the [latest release](https://github.com/LakshmanRaghuram/claude-clarity-engine/releases/latest).
2. In Claude, open **Settings → Capabilities → Skills** and upload the zip.
3. Ask for help with any plan or decision. The skill loads on its own.

For Claude Code, copy the `clarity-engine` folder into `~/.claude/skills/`.

## Try it

Once it's installed, ask Claude things like:

- "Help me decide between a weekend teaching job and keeping my Saturdays free."
- "Plan my next 90 days for finishing my thesis."
- "Why do I keep procrastinating on my book chapter?"
- "Pre-mortem my launch plan: what could make it fail?"

Claude picks the 2–3 frameworks that fit, ends with a one-line **Lens** note, and runs the balance check on plans. Ask "why this?" to learn the tool it used.

## Layout

```
clarity-engine/
├── SKILL.md            core traits, balance check, selection rules
└── references/         decide, plan-focus, solve-create, habits-mind,
                        learn, people, strategy-risk, wisdom
```

## Changes

- **1.1.0:** 9 new frameworks from Prof. B. Mahadevan's talk on the Bhagavad Gītā and the mind (mind-game loop check, untag the "I", take back the remote, moderation, 30-minute sit, desire–anger cascade, who's steering, validate then prescribe, lift yourself by yourself). Framework count fixed to 179 everywhere.
- **1.0.0:** first release, 170 frameworks.

## Licence

MIT. See [LICENSE](LICENSE).
