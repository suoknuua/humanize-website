---
name: humanize-website
description: Audit or build a website so it does not read as AI-generated "slop". Use when reviewing or building landing pages, site copy, or frontend code, or when asked to make a site look or read more human (em dashes, buzzwords, eyebrow labels, Inter, purple gradients, centered hero, identical stock-icon cards, fake social proof).
---

# Humanize website

Purpose: audit or build a website so it does not read as AI-generated ("AI slop").

Principle: one default is fine; a STACK of unchosen defaults is slop. Every element should be
traceable to a brand-specific decision or to real evidence. The checklist below serves this
principle, it does not replace it. Do not design by dodging a list: removing each flagged
pattern and swapping in the nearest "safe" alternative converges on a blander default (banning
Inter and purple just produces Instrument Serif on cream). Every fix must move the page TOWARD a
named source of character, and must be better than what it replaces. If it is not, leave the
original alone.

For the evidence, examples and before/after rewrites behind each item, read
`references/research-report.md` (section numbers match the categories below).

## Step 0: context (both modes, before anything else)
1. **Site type.** Pick one: `SaaS` (product/app/B2B), `Local` (cafe, shop, salon, trades,
   clinic), `Portfolio` (person, studio, freelancer), `Editorial` (blog, publication, docs).
   Checklist items tagged with a type apply only to that type. Untagged items apply to all.
2. **Chosen decisions.** List what the user already chose: reference or inspiration images and
   links, existing brand assets (logo, signage, menu, packaging, colors), anything they
   explicitly approved earlier. Everything on this list scores 0 and is not touched, even if it
   matches a checklist pattern. (Only exception: eyebrows, see Typography.)
3. **Source of character.** Name where the page's identity should come from, using the real
   world of the business: signage, logo, menu, interior, packaging, product, photos, the
   owner's way of talking, the neighbourhood. Example: "Heading face taken from the lettering
   on the cafe's door." If you cannot name one, ask the user for photos of these things before
   making visual changes. Every visual fix must point to this source.

## Fix order (highest leverage first)
1. Fake proof and placeholders
2. Copy specificity
3. Typography
4. Color tokens
5. Layout
6. Motion

## Mode A: BUILD (before writing code)
1. Do Step 0. Then require a brief: audience, one-line positioning, named aesthetic reference
   (specific brand, publication, place or era, never "modern/clean"), display + body fonts with
   reason, hex tokens named by function, radius + spacing scale, light/dark with reason, list of
   REAL proof assets.
2. If there is no brief: pick a named direction rooted in the source of character and record
   site type, source of character and every choice + reason in a DESIGN.md before coding.
3. Never invent customers, logos, metrics, testimonials, reviews, or team members. If real
   material is missing, leave the section out and tell the user what is needed.

## Mode B: AUDIT (report first, then fix what the user picks)
1. Do Step 0 and write the results at the top of the report.
2. Scan with the checklist and greps below. Skip items on the chosen-decisions list and items
   tagged for another site type.
3. **Report, do not restructure yet.** Rank findings by how much a visitor would actually
   notice. For each: severity, location, why it reads as an unchosen default, proposed fix,
   what real material the fix needs, and risk (could it make the page more generic?).
   - **High:** placeholder text and proof (lorem, Acme, pravatar), claims you invented. Never the owner's own claims.
   - **Medium:** copy specificity, banned words and patterns, eyebrows.
   - **Low:** visual defaults (type, color, layout, icons, motion) not on the chosen list.
   There is no target score. A page with a few low findings the user likes is fine.
4. **Apply without asking only zero-risk items:** em dashes, placeholder text, banned filler
   words, and eyebrows above headings. Say in the report that you applied them.
5. **Everything else waits for a yes:** layout, typography, color, imagery, section
   deletions, and any change to a claim. The user picks which fixes to apply.
6. **Replacement test** (every layout and visual fix): replace a flagged pattern only if real
   material exists for something better (photos, screenshots, real content, a real brand
   asset). If not, keep the pattern, make it more specific where you can, and tell the user
   what material would allow a better version.
7. Run the final gate, including the before/after comparison.

### Copy (report §1)
- [ ] Em dashes: target 0 on marketing pages (max 1/page if it is genuinely the brand voice). Replace with period, comma, colon or parentheses.
- [ ] Banned words unless literally accurate: delve, elevate, seamless, unlock, leverage, empower, robust, cutting-edge, game-changer, next-level, supercharge, revolutionize, tapestry, testament, landscape, journey, navigate, harness, pivotal, comprehensive, "in today's fast-paced world". Replace with what literally happens.
- [ ] No "it's not just X, it's Y" / "not only X but Y" / "No X. No Y. Just Z." Rewrite as a direct, factual claim.
- [ ] No reflexive triads. Lists use the true count; vary item length.
- [ ] Headline passes the competitor test: could a rival paste it unchanged? If yes, rewrite with the business + audience + concrete detail.
- [ ] No world-describing openers; no recap closers. End sections with a next step.
- [ ] Vary sentence and paragraph length; include at least one opinion and one specific story or example. No fake typos.
- [ ] No hedges ("may help", "it's important to note"); replace with specifics or delete.
- [ ] No emoji bullets or emoji-led headings (unless the brand is emoji-native).
- [ ] No Title Case On Every Heading. Uppercase or small caps are fine when they are a deliberate typographic style. Bold only one key phrase per section.
- [ ] CTAs name the action/outcome (not "Get Started" / "Learn More" everywhere). One primary CTA in the hero.
- [ ] `SaaS` FAQ comes from real customer questions and includes at least one honest limitation. (Other types: no FAQ needed unless customers really ask.)

### Typography (report §2)
- [ ] **Eyebrows: remove or change them. Applies to every site type, even if a reference has them.** An eyebrow is a small label (usually tracked uppercase or mono) sitting above a heading: "FEATURES", "OUR STORY", "WHY US", "— 02 —". Fix: delete it; or merge its meaning into the heading; or turn it into something that carries real information only this business could write ("Open from 7 am, Kalevankatu 12", "Roasted on Tuesdays"). Never restate the section name. This does NOT ban tracked uppercase for nav, buttons, small labels, prices, or uppercase display headings chosen as a style.
- [ ] Not Inter/Roboto/Arial/system-ui by default. Display face with character + readable body face, with a reason tied to the source of character (signage, logo, menu, era).
- [ ] Space Grotesk / Instrument Serif / Geist / Fraunces only with a stated reason; no single serif-italic accent word in a sans hero.
- [ ] Tighten large-heading tracking (~-0.02em), loosen small caps (~0.05em), `text-wrap: balance` on h1-h3, use weight/size extremes. Fonts actually load.

### Color (report §3)
- [ ] No indigo/violet/purple accent unless it is the real brand color.
- [ ] No gradient backgrounds or gradient headline text by default; solid surfaces, optional subtle texture.
- [ ] Light/dark chosen for a reason; no unprompted neon glows/orbs; body text meets WCAG AA (4.5:1).
- [ ] `SaaS` shadcn/Tailwind theme tokens changed (color, radius, border, shadow, spacing), not just the button color.
- [ ] Not the "tasteful" fallback (cream + terracotta/sage + serif; near-black + acid green; teal on cream) unless explained by the brand's world. Colors sampled from the real place or product beat any palette.
- [ ] Tokens named by function (primary-action, warning, ink), not gradient-start/gradient-end. Few accents, used sparingly.

### Layout (report §4): every item here is subject to the replacement test
Layout changes are the riskiest fixes. A copy or icon problem is never a reason to change the layout. Do not swap one template for another.

- [ ] Hero is not the centered stack (pill badge + H1 with colored word + gray subhead + two buttons). Prefer a real visual (product, place, work) and one primary CTA.
- [ ] **Grids are fine.** A row or grid of 3-4 items is a normal, readable layout; do not restructure it. Fix the contents instead: specific titles, real details, no identical stock icon on every card (use real photos or screenshots if they exist), and card sizes that differ only when the content really differs in importance.
- [ ] Never turn a grid into a split with the heading alone in one column and a list in the other. It strands the heading, wastes space, and is its own template.
- [ ] `SaaS` When real screenshots exist for each feature, showing them can beat describing them. Propose it; do not apply without a yes.
- [ ] Section order follows the visitor's real questions (for `Local`: what, where, when, price, how to get there). Delete sections without real material only after asking.
- [ ] Spacing/radius vary intentionally (>= 3 section-padding values, at least one full-bleed section, clear primary element).
- [ ] No decorative 01/02/03 on non-sequences. `SaaS` No stat banner with template numbers the owner did not provide.
- [ ] `SaaS` App UIs use progressive disclosure, not every control visible at once.

### Components / icons (report §5)
- [ ] Not Lucide/Heroicons on every card by default; fewer icons, customized or a custom set.
- [ ] No emoji as UI icons; no sparkle/lightning/brain icons for AI features; label AI features by what they do.
- [ ] No colored left/top border stripes on cards unless they encode state.
- [ ] No reflexive glassmorphism/backdrop-blur; one deliberate corner language, not pills everywhere.
- [ ] No fake window dots/terminal chrome or auto-gradient OG images.

### Imagery (report §6)
- [ ] No generic stock or AI people, glossy 3D blobs, or abstract orbs as hero art.
- [ ] Real visuals above the fold: `SaaS` product screenshots; `Local` the place, the food or goods, the people; `Portfolio` the work. If none exist, ask for them rather than inventing a layout that needs them.
- [ ] Check any AI-assisted image for garbled text, hands, near-miss logos.

### Motion (report §7)
- [ ] Not everything fades up on scroll; content visible on arrival.
- [ ] Hover lift only on clickable elements; no count-up numbers, typewriter headlines, glowing input blobs by default.
- [ ] Motion has a brand character and a purpose (state change, attention); `prefers-reduced-motion` respected.
- [ ] Empty, loading, error and validation states designed and written in human language.

### Trust / content (report §8)
You are checking whether the page looks AI-made, not fact-checking the owner. Who made the claim decides how to treat it:
- **Already on the site, or said by the user:** this is the owner's claim and it is trusted. The owner knows their own business: "5 minutes from the metro", "7+ years in software development", "founded in 2014", "we bake everything in-house", opening hours, prices, clients they have worked with. These are never findings. Do not write "unverified", "no evidence", "needs a source" or "add proof", do not ask the user how they could prove it, and do not remove or soften it.
- **Written by you (the agent):** never invent metrics, customers, reviews or facts. If you inferred something, mark it as an assumption and ask the user once.
- The only trust findings on owner content are placeholders and obvious template leftovers (see below). If a claim is generic, that is at most a low copy note ("could be more specific"), never a doubt about whether it is true.
- **Never delete a plausible claim silently or on your own.** If something looks off, ask.

- [ ] Zero placeholders: search for lorem ipsum, John/Jane Doe, Acme, Your Company, 123 Main, 555, pravatar, randomuser, logoipsum, "Built with ❤️", stale year. These are removed or replaced with real content.
- [ ] `SaaS` Template-style metric banners ("Trusted by 10,000+ teams", "99.9% uptime") that look like boilerplate rather than the owner's real numbers: ask the user whether they are real; if yes, keep them and add context only if the user has it. Logo bar only with real customers.
- [ ] Testimonials are real. `SaaS`: full name, role, company, photo if possible, concrete result. `Local`/`Portfolio`: real review text with first name, source (e.g. Google) and date is credible. Three equal cards read as a template: prefer one featured quote plus smaller ones.
- [ ] Named humans, real contact details, opening hours/address where relevant, dated content, pages dense with specifics only this business could write.

### Code / technical (report §9)
- [ ] No raw default palette classes (bg-indigo-500, from-indigo-500 to-purple-500, text-slate-400, gray-950); brand tokens only; grep arbitrary hex values like `bg-[#6366f1]`.
- [ ] No narrating comments, TODOs, console.log, emoji in code comments; sensible file structure.
- [ ] Semantic HTML, accessible names, keyboard focus, AA contrast; works at 320px and odd widths; clean console.
- [ ] No secrets in client bundle; database access rules enabled.
- [ ] If available, run a deterministic scanner (e.g. design-slop-cop / unslop-ui) as input to the report, not as a target.

## Useful greps for an audit
```bash
grep -rn "—" --include=*.{html,tsx,jsx,md,mdx} .                       # em dashes
grep -rniE "delve|elevate|seamless|unlock|leverage|empower|robust|cutting-edge|game-changer|supercharge|revolutioni[sz]e" .
grep -rniE "eyebrow|kicker|overline|pretitle|subtitle-top" .            # eyebrow classes
grep -rnE "uppercase.*tracking-|tracking-.*uppercase|text-transform: *uppercase" .   # then check which sit above headings
grep -rnE "indigo-|violet-|purple-|bg-clip-text|backdrop-blur|bg-gradient-to" .
grep -rniE "lorem ipsum|john doe|jane doe|acme|your company|123 main|555-|pravatar|randomuser|logoipsum" .
grep -rn "lucide-react" .
```

## Final gate
1. **Before/after:** is the result more distinctive than what you started with? Compare side by
   side (render screenshots of both if you can). If a change made the page more generic, revert
   it, even if it cleared a checklist item.
2. Did every visual change move toward the named source of character?
3. Does this feel like it came from somewhere? Does it have a voice? Would anyone notice if it
   disappeared? If any answer is no, find the default that is still making the decision and
   replace it with a choice, using real material from the business.
