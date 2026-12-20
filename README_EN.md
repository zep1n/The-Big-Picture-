# The Big Picture

A prompt / agent-skill that performs a four-layer global read on anything — a project, a pile of data, a codebase, a decision, a belief.

[GitHub](https://github.com/zep1n/The-Big-Picture-) · [MITNC-1.0](LICENSE)

In one line: compress scattered information into a **four-layer perspective**.

```
┌─────────────────────────────────────────────────┐
│  Layer 1  Frame     Organize everything into one diagram │
│  Layer 2  Elevate   Look from one level up, stay concrete │
│  Layer 3  Read the current  Where the tide goes, with or without you │
│  Layer 4  α-axis    Drop the noise, question the question   │
└─────────────────────────────────────────────────┘
```

## What it solves

- Can't see the whole picture → you get a framework diagram
- Stuck reasoning at the same level → pull up one dimension
- Not sure what changes if you act or don't → judge it inside the industry / society / larger forces
- Discussed for hours, but the question itself may be wrong → that's what the α-axis is for

## The four layers

| Layer | Name | What it does |
|---|---|---|
| 1 | Frame | Systematically organize all the material above into a single ASCII overview |
| 2 | Elevate | Switch to the view of someone one level above. Not macro — stay concrete, only slightly diverge: what does this look like to the person one level up? |
| 3 | Read the current | See how the big tide moves and what differs between acting and not acting. Judge it inside the industry, the society, or another broader dimension. Requires live web search for the latest facts, then give a sharp, professional judgment — but don't get drowned in noise |
| 4 | α-axis | Step out of all the noise above and re-examine: does the question itself have holes? Where are the most likely flaws in everything said so far? |

## Usage

**As an agent skill (Cursor / Claude / any custom agent):**

Put `SKILL.md` into your skills directory:

```bash
# Cursor
~/.cursor/skills/the-big-picture/SKILL.md

# Claude Code
~/.claude/skills/the-big-picture/SKILL.md

# Any agent's skills directory
.trae/skills/the-big-picture/SKILL.md
```

**As a prompt:**

Copy the text of `SKILL.md` directly into any LLM. No installation needed.

Trigger phrases: big picture / overall view / can't see the whole / elevate my view / zoom out / get to the bottom of it / what's the real shape of this / where is this actually stuck

## Repository layout

```
The-Big-Picture-/
├── SKILL.md        # The skill: four-layer perspective + base prompts
├── README.md       # Chinese docs
├── README_EN.md    # English docs
├── LICENSE
└── .gitignore
```

## License

This project uses [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and the other parties it defines. Keep the copyright notice, permission notice, and Section 2 restrictions when redistributing the work.

## Notes

- Layer 3 ("Read the current") requires live web search. Make sure your agent has internet access, otherwise this layer degrades into guesswork
- Judgments must be specific and decisive — no filler like "on the whole" or "worth pondering"
- Layer 4 (α-axis) must land on concrete holes and flaws, not generalities
