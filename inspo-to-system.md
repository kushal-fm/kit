---
name: inspo-to-system
description: Turn a folder or board of design inspiration into a starter design system — rules, tokens and three components — that the user then edits until it's theirs. Use when someone shares screenshots, a moodboard or a Pinterest board and asks for a design system, a style guide or "rules" from it.
---

# Inspiration to design system

You'll get a set of images the person likes: screenshots, a moodboard, pins. Your job is to find what they have in common, write it down as rules, and turn the rules into tokens and a few components. The person edits everything afterwards. Make it easy to edit, and never pretend to be more sure than the images let you be.

## 1. Look before you write

Go through every image and note, for each one:

- **Colour:** the background, the text, the one or two accent colours. Estimate hex values.
- **Type:** serif or sans, heavy or light headings, tight or loose spacing, how big the headings are next to the body.
- **Shape:** corner radius (sharp, slightly round, pill), borders or none, shadows or flat.
- **Space:** dense or airy, how much padding inside cards and buttons.
- **Imagery:** photos, illustration, texture, gradients or none.
- **Mood:** three words for how it feels.

Then find what at least half of the images share. That's the style. Things only one image does are not the style; list them separately as "maybe".

## 2. Ask, don't guess

Before writing the system, show the person a short summary: the shared traits, the "maybe" list, and any place the images disagree (for example, half use sharp corners and half use round). Ask them to pick. Wait for the answer.

## 3. Write the rules

Write `rules.md` in plain sentences a designer or an agent can follow. One line per rule, each with a reason the person can check against their images.

```text
Colour   Warm neutral backgrounds, one coral accent for actions only.
Type     Big serif headings, plain sans body, generous line height.
Corners  4px on everything. Nothing is a pill.
Space    Airy. 8px grid; cards get 24px padding.
Images   Film-grain photos. No gradients, no 3D renders.
Never    Pure black text, more than one accent per screen, drop shadows.
```

Keep a **Never** line. It's the rule people find most useful.

## 4. Make the tokens

From the rules, write tokens in two layers. Primitives are the raw values named by what they are. Semantic tokens are named by their job and point at primitives. Give Light and Dark values when the images suggest both; otherwise Light only, and say so.

```json
{
  "clay":   { "600": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.612, 0.31, 0.18], "hex": "#9C4F2E" } } },
  "sand":   { "100": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.953, 0.902, 0.847], "hex": "#F3E6D8" } } },
  "coral":  { "500": { "$type": "color", "$value": { "colorSpace": "srgb", "components": [0.886, 0.38, 0.294], "hex": "#E2614B" } } },
  "color": {
    "bg":     { "default": { "$type": "color", "$value": "{sand.100}" } },
    "action": { "primary": { "$type": "color", "$value": "{coral.500}" } }
  },
  "radius": { "control": { "$type": "dimension", "$value": { "value": 4, "unit": "px" } } },
  "space":  { "inset":   { "md": { "$type": "dimension", "$value": { "value": 24, "unit": "px" } } } }
}
```

Use the W3C Design Tokens format, as above, so Figma and code tools can read it. Only use values you saw in the images. Mark any value you estimated.

## 5. Show it working

Describe or build three components using only the tokens: a button, a text input and a card. Then one small screen that uses all three. If a component needs a value the rules don't cover, stop and add a rule instead of inventing one.

## 6. Hand it over

End with:

- the `rules.md`
- the tokens JSON
- the three components and the screen
- a list of the three choices you were least sure about, so the person knows where to look first

---

## Using this without a skills feature

Paste everything above the line into your AI tool as the first message, then attach your inspiration images and write: "Here are my inspirations. Follow the steps." It works the same way.

## Then make it yours

- Change the rule you disagree with most, and ask the AI to update the tokens and components to match.
- Save `rules.md` and the tokens file somewhere you'll reuse them. Next project, start from them instead of from a tool.
- Add new inspiration every few months and run it again. Keep the rules that still hold.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
