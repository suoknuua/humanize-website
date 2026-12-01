---
name: humanize-website
description: Audit or build a website so it does not read as AI-generated "slop". Use when reviewing or building landing pages, site copy, or frontend code, or when asked to make a site look or read more human (em dashes, buzzwords, Inter, purple gradients, centered hero, icon-card grids, fake social proof).
---

# Humanize website

Purpose: audit or build a website so it does not read as AI-generated ("AI slop").

Principle: one default is fine; a STACK of unchosen defaults is slop. Every element must be
traceable to a stated, brand-specific decision or to real evidence. Any pattern below is
allowed ONLY if the brief explicitly chose it and says why. Do not design by dodging a list:
banning Inter and purple just produces the next default (Instrument Serif on cream).

For the evidence, examples and before/after rewrites behind each item, read
`references/research-report.md` (section numbers match the categories below).

## Fix order (highest leverage first)
1. Fake proof (metrics, logos, testimonials, placeholders)
2. Copy specificity
3. Typography
4. Color tokens
5. Layout
6. Motion

## Mode A: BUILD (before writing code)
1. Require a brief: audience, one-line positioning, named aesthetic reference (specific brand,
   publication or era, never "modern/clean"), display + body fonts with reason, hex tokens named
   by function, radius + spacing scale, light/dark with reason, list of REAL proof assets.
2. If there is no brief: pick a named direction (editorial, utilitarian-dense, brutalist,
   warm-consumer, technical) and record every choice + reason in a DESIGN.md before coding.
3. Never invent customers, logos, metrics, testimonials, reviews, or team members. If real
   material is missing, leave the section out and tell the user what is needed.

## Mode B: AUDIT
Score each item: 0 = absent or deliberately chosen, 1 = unchosen default present.
Target total <= 1. Report the score, each hit with its location, and the concrete fix.

### Copy (report §1)
- [ ] Em dashes: target 0 on marketing pages (max 1/page if it is genuinely the brand voice). Replace with period, comma, colon or parentheses.
- [ ] Banned words unless literally accurate: delve, elevate, seamless, unlock, leverage, empower, robust, cutting-edge, game-changer, next-level, supercharge, revolutionize, tapestry, testament, landscape, journey, navigate, harness, pivotal, comprehensive, "in today's fast-paced world". Replace with what literally happens.
- [ ] No "it's not just X, it's Y" / "not only X but Y" / "No X. No Y. Just Z." Rewrite as a direct, factual claim.
- [ ] No reflexive triads. Lists use the true count; vary item length.
- [ ] Headline passes the competitor test: could a rival paste it unchanged? If yes, rewrite with product + audience + concrete detail.
- [ ] No world-describing openers; no recap closers. End sections with a next step.
- [ ] Vary sentence and paragraph length; include at least one opinion and one specific story or example. No fake typos.
- [ ] No hedges ("may help", "it's important to note"); replace with sourced specifics or delete.
- [ ] No emoji bullets or emoji-led headings (unless the brand is emoji-native).
- [ ] Sentence-case headings; bold only one key phrase per section.
- [ ] CTAs name the action/outcome (not "Get Started" / "Learn More" everywhere).
- [ ] FAQ comes from real customer questions and includes at least one honest limitation.

### Typography (report §2)
- [ ] Not Inter/Roboto/Arial/system-ui by default. Display face with character + readable body face, with stated reason.
- [ ] Space Grotesk / Instrument Serif / Geist / Fraunces only with a stated reason; no single serif-italic accent word in a sans hero.
- [ ] Remove tracked all-caps/mono eyebrows above every H2; keep only if they carry information.
- [ ] Tighten large-heading tracking (~-0.02em), loosen small caps (~0.05em), `text-wrap: balance` on h1-h3, use weight/size extremes. Fonts actually load.

### Color (report §3)
- [ ] No indigo/violet/purple accent unless it is the real brand color.
- [ ] No gradient backgrounds or gradient headline text by default; solid surfaces, optional subtle texture.
- [ ] Light/dark chosen for a reason; no unprompted neon glows/orbs; body text meets WCAG AA (4.5:1).
- [ ] shadcn/Tailwind theme tokens changed (color, radius, border, shadow, spacing), not just the button color.
- [ ] Not the "tasteful" fallback (cream + terracotta/sage + serif; near-black + acid green; teal on cream) unless explained by the brand's world.
- [ ] Tokens named by function (primary-action, warning, ink), not gradient-start/gradient-end. Few accents, used sparingly.

### Layout (report §4)
- [ ] Hero is not the centered stack (pill badge + H1 with colored word + gray subhead + two buttons). Prefer asymmetric/left-aligned with a real product visual; one primary CTA.
- [ ] No row of 3-4 identical icon-topped cards; show features with screenshots, alternating rows, or blocks sized by importance.
- [ ] Section order follows the visitor's real questions; delete sections without real material.
- [ ] Spacing/radius vary intentionally (>= 3 section-padding values, at least one full-bleed section, clear primary element).
- [ ] No decorative 01/02/03 on non-sequences; no stat banner without sourced numbers.
- [ ] App UIs use progressive disclosure, not every control visible at once.

### Components / icons (report §5)
- [ ] Not Lucide/Heroicons on every card by default; fewer icons, customized or a custom set.
- [ ] No emoji as UI icons; no sparkle/lightning/brain icons for AI features; label AI features by what they do.
- [ ] No colored left/top border stripes on cards unless they encode state.
- [ ] No reflexive glassmorphism/backdrop-blur; one deliberate corner language, not pills everywhere.
- [ ] No fake window dots/terminal chrome or auto-gradient OG images.

### Imagery (report §6)
- [ ] No generic stock or AI people, glossy 3D blobs, or abstract orbs as hero art.
- [ ] Real product screenshots and/or real photos of team, place, work, customers above the fold.
- [ ] Check any AI-assisted image for garbled text, hands, near-miss logos.

### Motion (report §7)
- [ ] Not everything fades up on scroll; content visible on arrival.
- [ ] Hover lift only on clickable elements; no count-up numbers, typewriter headlines, glowing input blobs by default.
- [ ] Motion has a brand character and a purpose (state change, attention); `prefers-reduced-motion` respected.
- [ ] Empty, loading, error and validation states designed and written in human language.

### Trust / content (report §8)
- [ ] Every metric is real, specific, dated/sourced, or removed.
- [ ] Logo bar only with real, permissioned customers; else remove.
- [ ] Testimonials have full name, role, company, real photo, concrete result; else remove the section.
- [ ] Zero placeholders: search for lorem ipsum, John/Jane Doe, Acme, Your Company, 123 Main, 555, pravatar, randomuser, logoipsum, "Built with ❤️", stale year.
- [ ] Named humans, real contact details, dated content, author bylines; pages dense with specifics only this business could write.

### Code / technical (report §9)
- [ ] No raw default palette classes (bg-indigo-500, from-indigo-500 to-purple-500, text-slate-400, gray-950); brand tokens only; grep arbitrary hex values like `bg-[#6366f1]`.
- [ ] No narrating comments, TODOs, console.log, emoji in code comments; sensible file structure.
- [ ] Semantic HTML, accessible names, keyboard focus, AA contrast; works at 320px and odd widths; clean console.
- [ ] No secrets in client bundle; database access rules enabled.
- [ ] If available, run a deterministic scanner (e.g. design-slop-cop / unslop-ui) and fail above 1 pattern.

## Useful greps for an audit
```bash
grep -rn "—" --include=*.{html,tsx,jsx,md,mdx} .                       # em dashes
grep -rniE "delve|elevate|seamless|unlock|leverage|empower|robust|cutting-edge|game-changer|supercharge|revolutioni[sz]e" .
grep -rnE "indigo-|violet-|purple-|bg-clip-text|backdrop-blur|bg-gradient-to" .
grep -rniE "lorem ipsum|john doe|jane doe|acme|your company|123 main|555-|pravatar|randomuser|logoipsum" .
grep -rn "lucide-react" .
```

## Final human gate
Ask: Does this feel like it came from somewhere? Does it have a voice? Would anyone notice if it disappeared?
If any answer is no, find the default that is still making the decision and replace it with a choice.
