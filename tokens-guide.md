# Turn your design library into tokens

A token is a named value, like `color.primary`, that lives in Figma and in code at the same time. A tokenised library is one where every colour, space and radius in every component comes from a name, not a number someone typed. Change the name's value once and it moves everywhere: in Figma, in code, in light and dark.

This is the order I'd do it in. Work on a branch or a copy of the library, not the live one.

## 0. Run the search first

Before you touch Figma, find out what code already does.

1. In Figma, note your brand primary colour's style or variable name, and its hex.
2. Search your team's codebase for the name: `color-primary`, `colorPrimary`, `color.primary`, `primary`.
3. Search for the hex too, with and without the `#`, in capitals and lower case.

If code already has tokens, use their names in Figma and skip arguing. If the raw hex is everywhere, the work below is your first design system job, and it helps code as much as Figma.

## 1. Take stock

List what the library uses today. You'll merge most of it.

- [ ] Every colour, text and effect style
- [ ] Every raw value inside components: select all components on a page and read **Selection colors** in the right panel
- [ ] Spacing and padding in auto layout, corner radius, stroke widths
- [ ] For each value: where it's used and how many times

Put it in one table. You'll find near-duplicates (`#1E66F5` and `#1E67F5`) and one-offs nobody remembers adding. Most of them are one value.

## 2. Primitives: the palette

Make a variables collection called **Primitives**. It holds every raw value once, named by what it is.

| Group | Example names |
| --- | --- |
| Colour | `blue/50` … `blue/900`, `grey/0` … `grey/950`, `red/600` |
| Space | `space/0`, `space/4`, `space/8`, `space/12`, `space/16`, `space/24`, `space/32`, `space/48` |
| Radius | `radius/4`, `radius/8`, `radius/12`, `radius/full` |
| Size | `font-size/14`, `font-size/16`, `font-size/20` |

- Use one spacing scale. Multiples of 4 cover almost everything.
- Set the **scope** of every primitive to nothing, and **hide them from publishing**. Designers shouldn't pick `blue/600` by hand. They pick the job.

## 3. Semantic tokens: the jobs

Make a second collection called **Semantic**, with a mode for each theme: **Light** and **Dark**. Every semantic token points at a primitive (an alias), never at a raw value.

| Token | Light | Dark |
| --- | --- | --- |
| `color/bg/default` | `grey/0` | `grey/950` |
| `color/bg/subtle` | `grey/50` | `grey/900` |
| `color/text/default` | `grey/950` | `grey/50` |
| `color/text/muted` | `grey/600` | `grey/400` |
| `color/border/default` | `grey/200` | `grey/800` |
| `color/action/primary` | `blue/600` | `blue/400` |
| `color/feedback/danger` | `red/600` | `red/400` |
| `space/inset/md` | `space/16` | `space/16` |
| `radius/control` | `radius/8` | `radius/8` |

- Name by the job, not the look: `color/feedback/danger`, never `color/red`. When the brand changes, the names stay and only the aliases move.
- Scope each one to where it belongs: `color/bg/*` to fills, `color/text/*` to text, `color/border/*` to strokes. The picker then only offers the right ones.
- Keep the list short. If two tokens always point at the same thing, you need one.

## 4. Component tokens: only where needed

Most components can use semantic tokens directly. Add a component token only when a component has to differ from the system, or when you know it will change on its own.

```text
button/primary/bg     → color/action/primary
button/primary/text   → color/text/on-action
input/border/focus    → color/action/primary
```

If you're making one for every property of every component, stop. That's a second library, not a system.

## 5. Bind the library

Replace every raw value in your components with a semantic token. Go one component at a time, starting with the button, then inputs, then everything else.

- [ ] Fills and strokes → `color/*`
- [ ] Auto layout padding and gap → `space/*`
- [ ] Corner radius → `radius/*`
- [ ] Text styles: point font size and line height at number variables, then use the styles
- [ ] Shadows and gradients stay as styles. Bind the colours inside them to variables wherever Figma offers it

**Check your work:** select a component and look at the right panel. Any value showing a raw hex or a plain number isn't bound. Read **Selection colors** again: every entry should be a token name.

**Test the modes:** put a few screens in a frame and switch the frame's mode from Light to Dark. Whatever doesn't change was missed.

## 6. Get it into code

- Set the **code syntax** on each semantic variable (for web, `var(--color-action-primary)`), so Dev Mode shows developers the same name they'll type.
- Export the collections. Figma exports variables as JSON in the W3C Design Tokens format, one file per mode. Plugins that read and write that format work too.
- Build the code files from that JSON with a tool like Style Dictionary: CSS variables for web, plus Swift and Kotlin if you ship apps.

The same token, in each place:

```text
Figma          color/action/primary   →  blue/600  (#1E66F5)

tokens.json    "action": { "primary": { "$type": "color", "$value": "{blue.600}" } }

CSS            --color-action-primary: var(--blue-600);
               background: var(--color-action-primary);
```

Then ask a developer to swap one file's raw values for the tokens. The button again.

## 7. Keep it true

- **No raw values in components.** Make it a review check, in Figma and in code.
- **Values change at the bottom.** To change the brand blue, change `blue/600`. Components never get a new value directly.
- **Deprecate, don't delete.** Move an old token to a `deprecated/` group, point it at its replacement and remove it a release later.
- **Write down what changed.** One line per change, so code and Figma stay in step.

---

## Checklist

- [ ] Searched the code for the brand colour's name and hex
- [ ] Listed every style and raw value, and merged near-duplicates
- [ ] Primitives collection, hidden from publishing, scope set to nothing
- [ ] Semantic collection with Light and Dark modes, every token an alias
- [ ] Component tokens only where a component differs
- [ ] Every component bound: no raw hex, no plain numbers
- [ ] Modes tested on real screens
- [ ] Code syntax set, variables exported, CSS built from them
- [ ] One file in code using the tokens

## Prompt

Paste your table from step 1 into an AI tool with this:

```text
Here is every colour, spacing and radius value my design library uses, with where
each one is used. Group values that are nearly the same. Propose a primitives
collection (named by what each value is) and a semantic collection (named by the
job, with Light and Dark values that point at primitives). Flag any value that
doesn't fit and ask me about it instead of guessing. Give me a table first, then
the same tokens as W3C Design Tokens JSON. Don't invent values that aren't in my list.
```

The last line matters. You want your library, organised, not a new palette.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
