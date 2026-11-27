# Taste file

One page that tells an AI tool what your work looks like, so it stops falling back on its defaults. Left alone, models reach for Inter, a purple gradient on white and a centred hero ([Anthropic wrote about this](https://claude.com/blog/improving-frontend-design-through-skills)). Every line below replaces a guess with your call.

Fill it in once. Paste it at the top of your prompt, or save it where your tool reads it every time:

- **Claude:** project instructions, or `CLAUDE.md` in your repo
- **Cursor:** a rules file in `.cursor/rules/`
- **Figma Make, v0, Lovable and similar:** the project's custom instructions or guidelines field
- **ChatGPT:** a project's instructions, or custom instructions

Keep it short. One page gets read. Ten pages get skimmed, by people and by models.

---

```markdown
# Taste file: <your product or brand>

## Colour
Use colours by name only. Never invent a hex value.
- Background: <name> (<value>)
- Text: <name> (<value>)
- Accent, for the one main action: <name> (<value>)
- Error: <name> (<value>)
No gradients unless I ask for one.

## Type
- Headlines: <font>, <weight>
- Body: <font>, <weight>, <size> minimum
- Never use any other font. If one of these isn't available, stop and ask.

## Layout
- <for example: left-aligned by default. Centre only a single short message>
- <for example: spacing steps of 4: 4, 8, 12, 16, 24, 32, 48>
- <for example: one primary button per screen>

## Icons and images
- <for example: our icon set only, 1.5px stroke. No emoji as icons>
- <for example: real product screenshots, never stock people>

## Never
- <the thing you always end up fixing by hand>
- <the thing that makes it look like everyone else's>
- <the thing your brand would never do>

## When unsure
Ask me. Don't guess.
```

---

## How to fill the "Never" list

Open the last three things an AI tool made for you. Write down every fix you made by hand. Those fixes are your never list.

## Check it worked

Run the same brief twice: once with the taste file, once without. If you can't tell the two apart, the file is too vague. Make the vague lines more specific and try again.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
