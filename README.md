# humanize-website

A [Claude Code](https://claude.com/claude-code) skill that audits or builds websites so they don't read as AI-generated "slop".

It covers copy (em dashes, buzzwords, "it's not just X, it's Y"), typography (Inter by default), color (AI purple, gradients), layout (centered hero, three icon cards), icons, imagery, motion, fake social proof and code-level tells. Each item has a concrete fix.

The core idea: one default is fine, but a stack of unchosen defaults is slop. Every element should trace back to a brand-specific decision or real evidence, and every fix should move the page toward the business's own character (its signage, menu, product, place) rather than just away from a list. Checklist items are tagged by site type (SaaS, local business, portfolio, editorial), so a cafe is not judged like a B2B product page.

## Install

Clone it straight into your personal skills folder (available in every project):

```bash
git clone https://github.com/suoknuua/humanize-website.git ~/.claude/skills/humanize-website
```

Or into a single project, to share it with everyone working on that repo:

```bash
git clone https://github.com/suoknuua/humanize-website.git .claude/skills/humanize-website
```

Restart Claude Code. The skill loads automatically when you ask Claude to review or build a site so it looks more human, or call it directly with `/humanize-website`.

To update later: `git -C ~/.claude/skills/humanize-website pull`

## Usage

- **Audit:** "Audit this landing page with humanize-website" → Claude first identifies the site type, the decisions you already made (reference images, brand assets) and where the page's character should come from. It then reports findings ranked by severity with proposed fixes. It applies only zero-risk fixes (em dashes, placeholders, filler words, eyebrow labels) on its own and waits for you to pick the rest.
- **Build:** "Build a landing page for X, use humanize-website" → Claude asks for (or writes) a short brand brief first, then builds against the checklist.

## What's inside

| File | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | The checklist Claude follows: build mode, audit mode, useful greps, final human check. |
| [`references/research-report.md`](references/research-report.md) | The research behind every item: data from studies of thousands of sites, community consensus, disagreements and sources. Claude reads it only when it needs the evidence or an example. |

## License

[MIT](LICENSE)
