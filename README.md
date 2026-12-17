# Claude Clarity Engine

A Claude skill that helps Claude think clearly on any plan, decision, goal, problem, habit, learning or people question.

- **7 always-on thinking traits**: metacognition, pattern recognition, bold ambition, admitting wrongs, strategic detachment (niṣkāma karma), relentless curiosity and calm discernment.
- **170 frameworks** in 8 reference files: deciding, planning and focus, solving and creativity, habits and mind, learning, people, strategy and risk, and wisdom traditions (Stoic, Indian and more).
- **Balance check** for plans across Health, Relationships, Career and Money.
- For each task Claude picks **at most 3 frameworks**, uses them to improve the answer, and adds a short Lens note: *tool – why it fits → benefit*. Ask "why this?" to get the source, fit, benefit and how to use it.
- Universal: it holds no personal rules and respects each user's own saved non-negotiables.

## Install

1. Download `clarity-engine.zip` from the [latest release](https://github.com/LakshmanRaghuram/claude-clarity-engine/releases/latest).
2. In Claude, open **Settings → Capabilities → Skills** and upload the zip.
3. Ask for help with any plan or decision. The skill loads on its own.

For Claude Code, copy the `clarity-engine` folder into `~/.claude/skills/`.

## Layout

```
clarity-engine/
├── SKILL.md            core traits, balance check, selection rules
└── references/         decide, plan-focus, solve-create, habits-mind,
                        learn, people, strategy-risk, wisdom
```

## Licence

MIT. See [LICENSE](LICENSE).
