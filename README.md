# My Claude Skills

A collection of my custom Claude skills. Each folder in `skills/` is one skill with a `SKILL.md`.

## Skills

| Skill | What it does |
|---|---|
| `contextualize` | Run only when the user explicitly calls it, before implementing a feature. Puts the work on its own branch and gathers only the context needed. Does not implement anything. |
| `difficulty-ramp` | Practice a topic in 3 rising levels, from easy to exam level. Use when the user asks for a difficulty ramp, to build up to exam problems, or to start a topic easy. |
| `grill-me` | A relentless interview to sharpen a plan or design. |
| `grilling` | Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. |
| `handoff` | Turn an idea into a handoff file for Cursor or another coding agent. Use only when the user asks for a handoff (e.g. "/handoff", "make the handoff"), never while they are just brainstorming. |
| `mastery-grill` | Relentless one-question-at-a-time testing with longer word problems. Use when the user asks to be grilled, quizzed or tested on a topic, slides, homework or practice questions. |
| `practice-exam` | Turn notes and exam questions into a new practice exam. Use when asked for a practice exam, mock test, or new versions of given exam questions. |
| `rules-vault` | Create, update, hook up and follow the user's global vault of rules for coding, game design and studying. Use whenever the user gives a definite standing rule ("always...", "never...", "add a rule"), asks to see, change or remove rules, wants the vault set up in a tool, or starts coding, game design or study work and has a rules vault. |
| `study-compress` | Compress a study chat into one small copyable block per subject. Use only when asked, e.g. "compress this" or "update my physics block". |

## How to use

- **Claude (web/app):** zip a skill folder (so `SKILL.md` sits at the top level or inside one folder) and upload it under Settings > Capabilities > Skills.
- **Claude Code:** copy the folders into `~/.claude/skills/` (all skills) or `.claude/skills/` in a project.
- **Download everything:** use the green **Code** button > **Download ZIP**.
