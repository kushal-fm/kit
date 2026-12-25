# Do lines

A taste skill can tell an AI tool what to avoid: no Inter, no purple gradient, no centred hero. It can't tell it what you'd pick instead. So the model drops one default and reaches for the next one, and everyone using the same skill gets the same next one.

A do line closes that gap. For every "don't" in the skill you use, write what goes there instead, with your own values. The skill keeps you off the defaults. Your do lines put you somewhere specific.

## 1. Find the don't lines

Open the taste or design skill you use (a `SKILL.md`, a rules file or the custom instructions in your tool). Copy out every line that says avoid, don't, never or no.

## 2. Write the do next to each one

| Don't line in the skill | Your do line |
| --- | --- |
| Don't use Inter or the usual default fonts | Headlines: <font>, <weight>. Body: <font>, <weight>, <size> minimum |
| No purple gradients | Background: <colour name>. Accent, for the one main action: <colour name>. No gradients unless I ask |
| Don't centre everything | Left-aligned by default. Centre only <the one case you allow> |
| Avoid identical rounded cards with soft shadows | Corners: <radius> on controls, <radius> on containers. Shadows: <none, or which one, where> |
| No all-caps labels or eyebrows above every heading | Labels: <sentence case or your rule>. Eyebrows only on <where you actually use them> |
| No numbered markers unless it's a sequence | Steps get numbers. Everything else gets <what you use instead> |
| Avoid fade-and-slide on every section | Motion: one moment, <which one>. Everything else <stays still / how it moves> |
| Don't use the new AI look (cream, big serif, terracotta) | <the look that's yours, in one line, with colour names> |

Leave out any row that doesn't apply to you. Add a row for every don't line your skill has that isn't here.

## 3. Use your values, by name

A do line points at a value you own: a colour from your palette, a font you've chosen, a spacing step you use. "A warm neutral" is still a guess. "paper-100" isn't.

If you don't have names yet, write the value and give it a name in the same line: `Accent: coral-500 (#E2614B)`. Next time, use the name only.

## 4. Put them where the agent reads first

Paste the do lines at the top of the file your tool loads before anything else:

- **Claude Code:** `CLAUDE.md` in your repo, or the top of your own skill
- **Claude projects:** the project instructions
- **Cursor:** a rules file in `.cursor/rules/`
- **Figma Make, v0, Lovable and similar:** the project's guidelines or custom instructions

Keep the skill if it helps. Your do lines go above it, because the brief's own words win.

## Check it worked

Run one brief twice: with the skill only, then with the skill and your do lines. If you can't tell the two apart, a do line is still vague. Make it more specific and run it again.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
