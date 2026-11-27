# The ugly data test

AI demos run on perfect data. Your product doesn't. Before you trust a screen an agent made, feed it this list and see what breaks. Use it on your own design system too: every case here should already have a component or a rule.

Paste the prompt at the bottom into your tool along with the screen or the brief.

## Text
- [ ] A 40-character name: "Maximiliana Konstantinopoulou-Abernathy"
- [ ] A one-letter name: "J"
- [ ] An email with no break points: averyveryveryverylongemailaddress@subdomain.example.co.uk
- [ ] Another language, and one that reads right to left
- [ ] Text at 200% zoom or the largest system text size

## Numbers
- [ ] Zero, one and 10,000 items (does "1 items" show up?)
- [ ] A price with a long currency: 1,234,567.89
- [ ] A negative balance

## Lists and data
- [ ] An empty list on first use
- [ ] An empty list because a search found nothing
- [ ] One item, then hundreds of items
- [ ] A missing photo, a missing field, a missing date

## Things going wrong
- [ ] The request takes 10 seconds (what shows while it loads?)
- [ ] The request fails
- [ ] The connection drops halfway through
- [ ] A card is declined
- [ ] The user doesn't have permission
- [ ] The session expired

## Doing it twice
- [ ] Tapping submit twice
- [ ] Going back after submitting
- [ ] Two people editing the same thing

---

## Prompt

```text
Take this screen and show me how it handles real data. Make a version for each case:
an empty list on first use, a search with no results, a 40-character name,
10,000 items, a request that is still loading, a request that failed,
and a user without permission. Use components from our design system for
every state. If a state has no component, tell me instead of inventing one.
```

The last line matters most. Every gap the agent reports is a component or a rule your system is missing.

From Kushal FM: design that machines can read. [@kushal.fm](https://www.instagram.com/kushal.fm/)
