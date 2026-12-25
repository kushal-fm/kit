# Spacing scale

The scale from the reel, ready to copy. Eight steps, so a spacing comment in review is a choice between two numbers, and so your AI tool can't invent a 7.

## The scale

| Token | Value | Use it for |
| --- | --- | --- |
| `space.1` | 4px | Small gaps: an icon and its label, a badge and its text |
| `space.2` | 8px | The base step: inside buttons, between related items |
| `space.3` | 12px | Inside small cards, list rows |
| `space.4` | 16px | Card padding, gaps between fields |
| `space.6` | 24px | Between groups inside a section |
| `space.8` | 32px | Between sections on a phone |
| `space.12` | 48px | Between sections on a large screen |
| `space.16` | 64px | Outer margins on large frames |

The names count 4px units (`space.2` is 2 × 4 = 8px), so you can see the value from the name. Above 16 the steps get bigger, because on a phone nobody can tell 40 from 44.

As design tokens (W3C format):

```json
{
  "space": {
    "$type": "dimension",
    "1":  { "$value": { "value": 4, "unit": "px" } },
    "2":  { "$value": { "value": 8, "unit": "px" } },
    "3":  { "$value": { "value": 12, "unit": "px" } },
    "4":  { "$value": { "value": 16, "unit": "px" } },
    "6":  { "$value": { "value": 24, "unit": "px" } },
    "8":  { "$value": { "value": 32, "unit": "px" } },
    "12": { "$value": { "value": 48, "unit": "px" } },
    "16": { "$value": { "value": 64, "unit": "px" } }
  }
}
```

In Figma, make these number variables in one collection and set every Auto layout gap and padding to a variable.

## The rule for your agent

Paste this into your `CLAUDE.md`, Cursor rules or project instructions:

```markdown
## Spacing
- Use only the spacing tokens: 4, 8, 12, 16, 24, 32, 48, 64 px (space.1 to space.16).
- Never type a spacing value by hand. If a design shows a value off the scale, use the nearest step and tell me which one you picked.
- Default gap between related items is 8. Between groups, 24.
```

## The check

Finds margin, padding and gap values in your CSS that aren't on the scale. Run it from your project folder:

```bash
grep -rnoE '(margin|padding|gap)[a-z-]*: *[^;}]*[0-9]px[^;}]*' --include='*.css' --include='*.scss' . | grep -vE ': *((0|auto|(4|8|12|16|24|32|48|64)px) *)+$'
```

Every line it prints is a value to move to the nearest step. It only reads plain CSS and SCSS, not styles written in JavaScript.

## When someone asks for two pixels

Offer four or eight.
