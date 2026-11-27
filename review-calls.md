# Review calls

The calls you make in every design review, written where your AI tool can read them. An agent only designs like you when your taste is written down. This file is where it goes.

## How to fill it

1. After your next design review, write down every call you made. "Move that to the left." "This needs an empty state." "Too many buttons."
2. Turn each one into a rule with a reason. The reason matters: it lets the agent apply the call to screens you haven't seen yet.
3. Keep the ones you make again and again. A call you made once is a comment. A call you make every week is a rule.
4. Save the file where your tool reads it every time (Claude project instructions or `CLAUDE.md`, Cursor rules, your Figma Make or v0 guidelines).

Add to it after every review. In a month it will know most of what you'd say.

---

```markdown
# Review calls: <your product>

Apply these before showing me any screen. If a screen breaks one, fix it or tell me why.

## Hierarchy
- One primary action per screen. Everything else is secondary or a link.
  Why: two primary buttons means nobody knows what to do next.
- <your call>
  Why: <reason>

## Content
- Every error says what happened and what to do next.
  Why: "Something went wrong" leaves the user stuck.
- Buttons say what they do ("Save changes", not "OK").
  Why: <reason>
- <your call>

## States
- Every list has an empty state, a loading state and an error state.
  Why: real data is empty, slow or broken more often than the demo.
- <your call>

## Layout
- <your call, for example: forms are one column>
  Why: <reason>

## Things I always send back
- <the call you make in every single review>
- <the one that makes you sigh>
```

---

## Examples of calls worth writing down

- Destructive actions are never the primary button.
- Never ask for information we already have.
- Long names truncate with an ellipsis and show in full on hover.
- Numbers line up on the right in tables.
- Don't put a modal on top of a modal.

Swap these for your own. The file only works when it sounds like you in a crit.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
