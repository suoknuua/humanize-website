# What Makes a Website Look Like "AI Slop": Indicators, Evidence and Fixes (Late-2026 Field Guide)

A website reads as AI slop when you can see that nobody made any decisions. No single element gives it away. What does is a stack of unchosen defaults: Inter type, an indigo or purple gradient, a centered hero with a pill badge, three icon cards using Lucide icons, fade-up animations, a fake "Trusted by 10,000+" strip, and copy full of em dashes, "it's not just X, it's Y" lines and words like "seamless" and "elevate." The fix is not to ban a list of things. It is to replace every default with a specific choice tied to your brand, your product and real evidence.

## TL;DR

- **The strongest tells come in clusters and have been measured.** Adrian Krebs scored 1,590 Show HN landing pages against 16 deterministic patterns: 22% triggered four or more and 32% triggered two or three. Jenny Ouyang (Build to Launch) audited 120 AI-built pages and found 57 of them showing six or more signs. Both conclude the same thing: one sign means little, the stack gives a site away.
- **The loudest copy tells are the em dash, "it's not just X, it's Y," reflexive groups of three and buzzwords (delve, seamless, unlock, elevate, leverage).** The loudest visual tells are untouched shadcn/Tailwind defaults, AI purple and gradients, Inter, Lucide icon cards, the centered hero with a badge, emoji icons and fabricated social proof.
- **The defaults keep moving.** Purple is fading. The new defaults are cream with terracotta, a serif display face like Instrument Serif, all-caps mono labels and one italic accent word, so a fixed blocklist goes stale quickly. A durable skill should ask "did a human choose this, for a reason specific to this brand?" for every element. It should require real content (named customers, real product screenshots, real numbers), and it should treat any banned pattern as acceptable only when it was clearly chosen on purpose.

## Key Findings

**1. There is now quantitative data, not just vibes.**
- **Krebs (Show HN, April 2026):** Krebs loaded 1,590 Show HN pages in Playwright and ran deterministic CSS/DOM checks, with no LLM judging screenshots. He estimates 5 to 10% false positives. Results: High (4+ patterns) 22%, Medium (2 to 3) 32%, Low (0 to 1) 46%. His own verdict: "Is this bad? Not really, just uninspired... before the AI era, everything looked like Bootstrap." He open-sourced the scanner as design-slop-cop.
- **Build to Launch (Jenny Ouyang, Oct 2026):** across 120 pages built with Lovable, Bolt, Replit, Base44, Claude Code and Cursor, the most frequent signs were:
  - icon-topped feature cards in a grid of 3 or 4 (63% of landing pages)
  - Lucide as the only icon set (63%)
  - default shadcn colors with only the main button changed (61%)
  - Inter or no font chosen (60%)
  - one headline word in the accent color (52%)
  - centered headline (51%)
  - pill badge above the headline (51%)
  - every section fading up on scroll (51%)
  - lightning, sparkle or brain "AI" icons (47%)
  - small uppercase tracked labels (42%)

  Only 20 of the 120 showed two or fewer signs.
- **Landing Page Gods (DEV, 2026):** graded 72 AI-built sites against 20 SaaS sites.
  - 61 of the 72 AI-built sites used a stock icon set, almost all Lucide, compared with 1 of 20 SaaS sites.
  - The biggest score gaps were Visuals (4.7 vs 8.6), Icons (4.1 vs 8.2), EEAT/trust (3.4 vs 7.8) and Type (4.2 vs 7.7).
  - The smallest gap was Consistency (6.3 vs 8.2), because component kits make everything uniform.
- **Reddit-mined study (JCarterJohnson/vibecoded-design-tells, 519 GitHub stars):** scanned 3,214,533 posts across 47 subreddits and harvested 3,033 comments from 125 threads such as "why do AI sites all look the same" and "dead giveaways for AI slop websites."
  - The top umbrella complaints are "it all looks the same / cookie-cutter" (6.1% of comments, negative 91% of the time) and "screams AI / soulless / slop" (6.4%).
  - The top concrete tells are the default shadcn/Tailwind look (2.5%), AI purple/violet/indigo (2.3%), gradients everywhere including gradient text (2.0%), too many animations (1.1%), rounded corners and pills on everything (0.8%), unprompted dark mode with neon glow (0.7%), emoji as icons (0.5%), generic sans fonts (0.4%) and the centered hero with three cards (0.4% of comments, 1.6% of posts).
  - Mesh, blob and aurora backgrounds were rejected as a keyword artifact. Bento grids (0.1%) and glassmorphism (0.2%) ranked near the bottom.
  - The author's caveat: "trust the relative ordering more than the exact percentages."

**2. The cause is well understood: "distributional convergence."**
- Anthropic's own frontend guidance tells Claude: "You tend to converge toward generic, 'on distribution' outputs. In frontend design, this creates what users call the 'AI slop' aesthetic." It lists Inter, Roboto, Arial and system fonts as overused. Anthropic shipped an official frontend-design skill for Claude Code on November 12, 2025.
- On August 7, 2025, Tailwind creator Adam Wathan posted: "I'd like to formally apologize for making every button in Tailwind UI `bg-indigo-500` five years ago, leading to every AI generated UI on earth also being indigo." Several writers note that this causal story is plausible but has never been measured directly.
- v0's documentation says it is "specifically trained on the default implementations of the shadcn/ui components," and Lucide is shadcn's default icon library. Dixi reports shadcn/ui on 123,921 sites in October 2026, up 192% in a year.
- An arXiv study by Léonard Boussioux, Ziyi Zhao and Kanghyun Cho ("One Tool, One Taste?", August 2026) found that 73 graduate students building Lovable sites for real businesses, under a graded assignment that rewarded original design, produced "roughly a dozen distinct designs" (compared using DINOv3 image embeddings). This held even with explicit instructions to avoid generic AI aesthetics, which shows that prompt bans alone are weak; the authors call this "authored ignorance."

**3. On the writing side, the data agrees with the folk wisdom.**
- Pangram's "9 Signs of AI Writing, Backed by Data" (updated Nov 2026) counts occurrences per 10,000 words, AI vs human:
  - em dashes: 17 vs 2 (10x)
  - AI words and phrases: 30 vs 3 (12x), with "delve into" alone at 45x
  - Markdown in plain-text contexts: 90 vs 8 (12x); bullet lists: 28 vs 3 (9x)
  - triads: 19 vs 5 (4x)
  - "not just X but Y": 3 vs 1 (3x)
  - emoji: 0.2 vs 0.1 (2x)

  Pangram itself cautions: "No single tell of AI writing is a giveaway."
- E. M. Freeburg's arXiv paper "The Last Fingerprint: How Markdown Training Shapes LLM Prose" (March 2026), which tested 12 models from 5 providers against 8 published human essays, found GPT-4.1 using 10.62 em dashes per 1,000 words against a human mean of 3.23 (human range 0.33 to 17.12), and still 9.10 when told to suppress markdown.
- Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup, about 15,000 words) catalogs the rule of three, negative parallelism, promotional tone, title-case headings, heavy boldface and vague attribution. It also says bluntly that "LLMs have serious problems keeping a neutral tone."

**4. The patterns move.** Purple is already fading in the measured data:
- 5 of 52 main buttons in the Landing Page Gods sample were indigo or violet.
- In Build to Launch's sample, 12 of 91 buttons (13%) were purple, while orange, coral and red made up 23%.
- An AgentSkillsHub test of 22 Claude-built pages found none with the "old AI look." The new default was "teal on cream with a serif headline."

Anthropic's skill now explicitly names the second-order defaults: cream with a terracotta accent (Claude's own interface color), near-black with one acid-green signal, broadsheet hairlines, and tracked all-caps eyebrows.

## How to read the indicator tables

Consensus strength is a rough judgment from how often an indicator appears across the data studies, practitioner guides and community threads reviewed:
- **Very high:** appears in almost every source and in the measured data.
- **High:** widely cited.
- **Medium:** often cited, but contested or newer.
- **Low/contested:** mentioned, but disputed or weak in the data.

---

## 1. Copy and writing

**1.1 Em dashes everywhere** (Consensus: very high, and also the most contested)
- **Looks like:** "We craft bespoke experiences — seamlessly, effortlessly — for forward-thinking brands." Dashes doing the job of commas, colons and periods, often several to a paragraph.
- **Why it reads as AI:**
  - Pangram counts 17 em dashes per 10,000 words in AI text vs 2 in human text (10x).
  - In the Reddit writing study (89,239 posts, 7,984 on-topic), the em dash is "the single most-cited tell" and was "essentially absent from the on-topic posts before 2024."
  - Wikipedia says LLMs use them more than non-professional human writers in the same genre.
  - Most guides agree the tell is density, not presence. SlopDetector only starts scoring above 20 per 1,000 words.
- **Fix:**
  - On marketing pages, default to zero em dashes, because visitors skim and do not give you the benefit of the doubt.
  - Replace each one with a period (split the sentence), a comma, a colon or parentheses.
  - If the brand voice really uses dashes, allow at most one per page, used for a real interruption.
  - Before: "Fast setup — no code required." After: "Setup takes about ten minutes. No code."

**1.2 Buzzword vocabulary** (Consensus: very high)
- **Looks like:** delve, elevate, seamless, unlock, leverage, empower, robust, cutting-edge, game-changer, next-level, supercharge, revolutionize, tapestry, testament, landscape, journey, navigate, harness, pivotal, comprehensive.
- **Why:** copy skills, copywriting guides and the Wikipedia list all flag these as words "nobody says out loud" that "signal intent to impress, not intent to inform." Pangram counts AI words and phrases at 30 vs 3 per 10,000 words (12x). Joe Procopio (Inc., Nov 2026) adds a newer wave: "actually," "real," "worth," "quietly," "named."
- **Fix:**
  - Keep a banned-word list, and replace each hit with what literally happens.
  - Before: "Unlock seamless collaboration to elevate your team's workflow." After: "Comments, files and approvals live on the same invoice, so nobody chases email threads."
  - Note: the Reddit writing study found that generic words like "comprehensive" or "crucial" trip keyword scanners but are rarely what readers actually cite. Prioritize specificity over word-swapping.

**1.3 Negative parallelism: "It's not just X, it's Y"** (Consensus: very high)
- **Looks like:** "It's not just a tool. It's a movement." Also the variants "This isn't about X, it's about Y," "X is this, Y is that," and Wikipedia editors' newer "No X. No Y. Just Z."
- **Why:** it sounds like insight while adding no information. Pangram counts it at 3 vs 1 per 10,000 words (3x). Wikipedia, Procopio and almost every guide list it. A stack of two or three per page is a strong tell.
- **Fix:** state the positive claim directly with a fact. "It's not just a CRM, it's your growth engine" becomes "Tracks every deal, and emails you when one goes quiet for 7 days."

**1.4 Reflexive groups of three** (Consensus: high)
- **Looks like:** "Fast, simple, and secure." "Built for X. Designed for Y. Trusted by Z." Three bullets, three cards and three adjectives, every time.
- **Why:** Wikipedia: "LLMs overuse the 'rule of three'... to make superficial analyses appear more comprehensive." Pangram counts triads at 19 vs 5 per 10,000 words (4x).
- **Fix:** use the number of items the truth requires. Cut to two, or go to four or five with uneven lengths. Put proof in place of adjectives: "Fast (pages load in under 1 second on 4G)."

**1.5 Headlines that could belong to anyone** (Consensus: very high)
- **Looks like:** "Build the future of work." "Your all-in-one platform." "Scale without limits." "Transform your workflow with AI-powered insights."
- **Why:** Kosta Canatselis (Mania Design) calls these averaged headlines. A recurring test from 7DaysToLaunch is whether a competitor could put their logo on your homepage unchanged.
- **Fix:**
  - Say exactly what the product does, for whom, with a concrete detail. Canatselis cites Stripe ("Financial infrastructure for the internet") and Linear ("Plan and build products").
  - Code-Wave's example rewrite: "Elevate your business with cutting-edge digital solutions" becomes "Plumbing repairs in Centurion, usually within 48 hours."
  - Then apply Canatselis's test: "would our founder actually say this out loud?"

**1.6 Grand openers and summary closers** (Consensus: high)
- **Looks like:** "In today's fast-paced world...", "In the ever-evolving landscape of...", sections that end by restating themselves, and an "In conclusion" wrap-up.
- **Why:** listed by Wikipedia, the Reddit writing study and copywriting guides alike. Wizardly flags any "opening sentence that describes the world rather than the reader."
- **Fix:** open with the reader's problem or the product's action. End sections with the next step (a link or a CTA), never a recap.

**1.7 Uniform rhythm and polished-but-empty tone** (Consensus: high)
- **Looks like:** every paragraph three or four sentences, every sentence similar in length, nothing funny or opinionated, everything "crucial" or "significant."
- **Why:** in the Reddit writing study, uniform sentence rhythm was "cited second-most of all, more than any word," and sycophancy or a yes-man tone was fourth. Alexandra Foote describes it as output that "comes out the same size, like pasta from a machine."
- **Fix:**
  - Vary sentence length deliberately: one-line punches next to longer explanations.
  - Add one opinion, one specific anecdote or customer story, and one thing you do not do.
  - Do not over-correct with fake typos. The study found readers flag deliberately inserted typos as a tell too.

**1.8 Hedging and significance inflation** (Consensus: medium)
- **Looks like:** "may help," "can potentially," "it's important to note," plus "plays a pivotal role" and "stands as a testament to."
- **Why:** Wikipedia lists undue emphasis on significance and editorializing. Several guides note that models hedge to avoid being wrong.
- **Fix:** commit to claims you can back up and delete the ones you can't. "May help reduce churn" becomes "Customers who turned on reminders churned 18% less last quarter," using only real numbers.

**1.9 Emoji bullets and emoji-led headings** (Consensus: high)
- **Looks like:** 🚀 Growth ✨ Quality 💡 Innovation, or ✅/❌ lists.
- **Why:** named in the no-code.supply checklist, Code-Wave's table, LinkedIn-focused guides and the Reddit UI study (emoji as icons, 0.5%). Pangram counts emoji at only 0.2 vs 0.1 per 10,000 words (2x), a weaker signal than its em dash figure.
- **Fix:** use plain bullets or a consistent SVG icon set drawn for the brand. Keep emoji only where the brand is native to them (consumer or social products), and never as structure.

**1.10 Title Case Headings Everywhere and heavy boldface** (Consensus: medium)
- **Looks like:** "Why Choose Our Platform For Your Business," with bold-label bullets ("**Speed:** ...") throughout.
- **Why:** listed in Wikipedia's guide. ChatGPT's default headline casing is widely noted on LinkedIn. Some people push back that title case is a normal US style.
- **Fix:** use sentence case for headings unless the brand style guide says otherwise. Use bold only for the one thing per section a skimmer must see.

**1.11 Generic CTAs and filler FAQ** (Consensus: medium)
- **Looks like:** "Get Started" and "Learn More" on every page. An FAQ of questions nobody asks ("Is it easy to use?" "Yes! Our intuitive platform...").
- **Why:** Code-Wave and Sinton flag vague CTAs. The rhetorical "question no one asked? The answer." pattern is on Procopio's list.
- **Fix:**
  - Make CTAs name the action and the outcome: "Request a quote," "WhatsApp us," "Start a 14-day trial, no card."
  - Build the FAQ only from real support tickets, sales calls or objections, and include at least one unflattering answer, such as what the product does not do or what it costs.

---

## 2. Typography

**2.1 Inter (or no font chosen) for everything** (Consensus: very high)
- **Looks like:** Inter or system-ui in one or two weights, from the hero to the footer.
- **Why:**
  - Inter or no font chosen appeared on 60% of Build to Launch's pages.
  - Krebs lists "Inter used for everything, but especially the centered hero headlines."
  - Anthropic's own guidance says to avoid it.
  - Canatselis: "its presence tells you no one made a choice."
  - Caveat: Inter is an excellent typeface, and in the Reddit study it ranks low (0.4%). It is a supporting tell, not a standalone one.
- **Fix:**
  - "Change the font before you change anything else. It's an hour of work and it's the single highest-leverage move against slop" (Canatselis).
  - Pair one display face with character with one highly readable body face, and apply both consistently. Reference points: Linear's modified typeface, Stripe's bespoke serif with a clean sans, Vercel's commissioned Geist.
  - Approaches that read as chosen: a characterful grotesque or condensed display with a neutral humanist body; a paid or foundry face for headlines; a text serif for long-form body with a sans for UI.
  - Use weight and size extremes (for example a very heavy display at large size against a 15 to 16px body) instead of 400/500/600 sameness.

**2.2 The "tasteful free font" set** (Consensus: medium, rising)
- **Looks like:** Space Grotesk, Instrument Serif, Geist or Fraunces as the "not-Inter" choice. A serif italic used for one accent word in an otherwise sans hero.
- **Why:** Krebs's designer sources flagged "Space Grotesk, Instrument Serif and Geist" and "serif italic for one accent word." The avoid-ai-design and Unslop UI skills call this the 2026 "tasteful default."
- **Fix:** these faces are allowed only as real choices. Ask "why this face for this brand?" If the answer is "it isn't Inter," pick again. Sources outside Google Fonts' top 20 (foundry trials, open-source faces from type collectives) instantly look less default.

**2.3 Tracked all-caps eyebrows and mono captions above every heading** (Consensus: medium-high)
- **Looks like:** "FEATURES," "HOW IT WORKS," "PRICING" in small uppercase with wide letter spacing, often monospace, over every H2.
- **Why:** 42% of Build to Launch's pages. Krebs flags "all-caps headings and section labels," and Anthropic's skill names "tracked all-caps eyebrows."
- **Fix:** delete most eyebrows. A good H2 does not need a label. If you keep one, it should carry information ("Used by 340 clinics in Ontario"), not restate the section name.

**2.4 Untuned type details** (Consensus: low, but a strong craft signal)
- **Looks like:** default letter-spacing on giant headings, ragged multi-line headings, a single weight.
- **Fix:** Sailop recommends tighter tracking on large headings (around `letter-spacing: -0.02em`), looser tracking on small caps (around `0.05em`) and `text-wrap: balance` on h1 to h3. Make sure any declared font actually loads; avoid-ai-design flags "a face declared in CSS but never loaded."

---

## 3. Color

**3.1 AI purple / indigo** (Consensus: very high as a meme, declining in practice)
- **Looks like:** `bg-indigo-500` buttons, "VibeCode Purple" lavender accents, violet focus rings.
- **Why:** the top color tell in the Reddit study (2.3% of comments), named by Krebs, and traced to Wathan's Tailwind UI default. Measured prevalence is now low: 5 of 52 and 12 of 91 main buttons in two samples.
- **Fix:**
  - Derive color from something real: the logo, product photography, the physical product, or the industry's materials.
  - Name tokens by function, not decoration. Canatselis: "If your colours are named gradient-start and gradient-end, that's the tell. Rename them for what they *do*."
  - A practical approach: one neutral family, one brand color, one functional set (success, warning, error), with the accent used sparingly. Rottoways' rule of thumb is no more than three accent colors, about three appearances each.
  - If the brand truly is purple, keep it. A chosen purple passes.

**3.2 Gradients everywhere, especially gradient headline text** (Consensus: very high)
- **Looks like:** purple-to-blue hero washes, `bg-clip-text text-transparent bg-gradient-to-r from-indigo-500 to-purple-500` on one headline word, gradient buttons.
- **Why:** 2.0% of Reddit comments. Slopstrap's parody CSS labels gradient text "The #1 AI Tell!" Krebs lists "gradient everything."
- **Fix:** use a solid background, optionally with a subtle texture (Rottoways suggests noise at about 5% opacity) or a single warm radial accent in one corner. Headlines should use a solid ink color. Emphasize with weight, size or an underline, not a gradient.

**3.3 Permanent dark mode with neon glow and low-contrast gray text** (Consensus: high)
- **Looks like:** near-black (`gray-950`) pages, glowing colored box-shadows, medium-gray `slate-400` body copy, glowing orbs behind the headline.
- **Why:** the Reddit study's #6 tell (0.7%), and Krebs lists both "perma dark mode with medium-grey body text" and "barely passing body-text contrast." Developers Digest notes that generated dark themes "routinely ship body text that fails WCAG AA."
- **Fix:** choose light or dark for a product reason (a developer tool used at night, a cinematic brand), not by default. Body text should meet WCAG AA contrast (4.5:1) at minimum. Remove colored glows unless they signal state, like focus or live.

**3.4 Untouched shadcn palette** (Consensus: very high)
- **Looks like:** slate-gray cards with 1px gray borders, a default radius, with only the primary button color changed.
- **Why:** the #1 concrete tell in the Reddit study (2.5%), on 61% of Build to Launch pages, and called "the top concrete cause" of sameness.
- **Fix:** shadcn is fine, but its defaults are not. Change the theme tokens: type, color, radius, spacing, shadow and border treatment. Dixi notes the same components "can look like your brand" once tokens change.

**3.5 The second-order "tasteful" palettes** (Consensus: medium, emerging)
- **Looks like:** cream (`#faf8f5`, `stone-50`) with a terracotta or sage accent and a serif headline. Near-black with one acid-green signal. Teal on cream.
- **Why:** Anthropic's skill, the avoid-ai-design and Unslop UI skills, and AgentSkillsHub's 22-page test all identify this as where models land after you ban purple.
- **Fix:** run the same test as for purple: can you explain the palette from the brand's own world? A cohort-analytics product in the avoid-ai-design demo used only the table's diverging ochre-to-blue ramp as its palette. That is the kind of grounding to aim for.

---

## 4. Layout and composition

**4.1 Centered hero + pill badge + headline + subhead + two buttons** (Consensus: very high)
- **Looks like:** "✨ Now with AI" pill, a big centered H1 with one colored word, a gray subhead, "Get started" and "Learn more" buttons, and often a row of check marks.
- **Why:** centered headlines appeared on 51% of Build to Launch pages, pill badges on 51% and accent words on 52%. Krebs flags "badge right above the hero H1."
- **Fix:**
  - Use a left-aligned or asymmetric hero (for example headline in columns 1 to 7 of a 12-column grid, with a real product screenshot in columns 7 to 12 bleeding off the edge).
  - Or lead with the product itself: the editor, the dashboard, the dish, the building.
  - Drop the pill unless it links to something real and current. One primary CTA is usually stronger than two equal ones.

**4.2 Three (or four) identical icon-topped feature cards** (Consensus: very high)
- **Looks like:** `md:grid-cols-3`, `rounded-2xl`, a soft border, an icon on top, a bold title, two lines of text.
- **Why:** 63% of landing pages (Build to Launch), on Krebs's list, and the most-memed layout in nearly every guide.
- **Fix:** show features instead of describing them. Use alternating rows with a real screenshot or GIF per feature, one large feature with smaller supporting ones, or a comparison table against the old way. Vary card sizes by importance, which Canatselis calls breaking "the uniformity on purpose."
- **Note:** the grid itself is not the tell. Keep the grid and fix the contents unless real screenshots exist. Do not replace it with a heading-left / list-right split.

**4.3 Stock section order** (Consensus: high)
- **Looks like:** hero, logo strip, features, stats, how it works (1/2/3), testimonials, pricing (three tiers, middle highlighted), FAQ, CTA band, four-column footer.
- **Why:** Alan West (DEV) says it is "the layout used in every shadcn/ui example, every Tailwind UI screenshot, every Vercel template."
- **Fix:** order sections by the visitor's actual questions for this product, and cut sections you cannot fill with real material. no-code.supply: "No testimonials yet? Delete the section. Don't fake it."

**4.4 Uniform spacing, radius and section rhythm** (Consensus: high)
- **Looks like:** every section the same padding, every card the same 16px radius and 24px padding, every block the same height.
- **Why:** Canatselis: "Nothing leads your eye because everything is shouting at the same volume." Consistency was the one category where AI-built sites scored close to professional ones, which shows that sameness is the issue, not sloppiness.
- **Fix:** use at least three different section-padding values, break one section out to full bleed, and let the primary element be bigger, closer and heavier. Use tight radii (or none) where the brand is precise, and bigger ones only where it is soft.

**4.5 Stat banner rows and numbered 01/02/03 steps** (Consensus: medium)
- **Looks like:** "10x faster · 99.9% uptime · 500+ integrations" and decorative "01 / 02 / 03" on content that is not a sequence.
- **Why:** both are on Krebs's 16-pattern list. Anthropic's skill flags 01/02/03 markers "on content that is not a sequence."
- **Fix:** show a number only if it is real (the owner's own figure counts) and meaningful, and add context ("median setup time across 1,204 accounts in 2026"). Number only true sequences.

**4.6 Everything visible at once** (Consensus: low in the data, strong among UX practitioners)
- **Looks like:** dashboards with the entry form, data table and export panel all on screen.
- **Why:** Canatselis: AI "thinks well the user will have to do all of this at some point so lets give them the option to do all of it at all times."
- **Fix:** use progressive disclosure based on user journeys, and show controls at the step where they are needed.

---

## 5. Components and icons

**5.1 Lucide (or Heroicons) everywhere** (Consensus: very high, measured)
- **Looks like:** the same stroke icons (Zap, Shield, BarChart, Sparkles) at the same size inside tinted rounded squares.
- **Why:** 61 of 72 AI-built sites vs 1 of 20 SaaS sites (Landing Page Gods), and 63% of pages (Build to Launch).
- **Fix:**
  - Fewer icons. Often none, and a screenshot or real photo instead.
  - If icons are needed, use a less common set, customize stroke weight and corners to match the type, or commission a small custom set.
  - Never put an icon on every card by default.

**5.2 Emoji as icons; sparkle/lightning/brain "AI" icons** (Consensus: high)
- **Looks like:** ⚡ speed, 🔒 security, 📈 insights; ✨ on every AI feature; emoji in sidebars and nav.
- **Why:** "AI" icons appeared on 47% of Build to Launch pages. Emoji icons are the #7 Reddit tell, and Krebs lists "sidebar or nav with emoji icons."
- **Fix:** label AI features by what they do ("Draft reply," "Summarize call") with no sparkle. Use a consistent SVG set for UI.

**5.3 Colored left or top border on cards** (Consensus: medium-high among designers)
- **Looks like:** a 3 to 4px accent stripe down the left or across the top of a callout or card, often with a curve.
- **Why:** a designer quoted by Krebs: "colored left borders are almost as reliable a sign of AI-generated design as em-dashes for text." Canatselis: "That damn left-edge coloured line + curve on a panel!"
- **Fix:** distinguish callouts with background tone, an icon tied to meaning, or typography. Use a border only when it encodes state (an error, the selected item).

**5.4 Glassmorphism and pill-everything** (Consensus: medium, contested)
- **Looks like:** `backdrop-blur` on `bg-white/10` navbars and cards; pill buttons, pill badges and pill inputs.
- **Why:** Krebs flags glassmorphism as a core CSS pattern, and the Reddit study ranks rounded corners and pills #5 (0.8%). But glassmorphism itself scored only 0.2% of Reddit comments, so it is more meme than measured complaint.
- **Fix:** pick one corner language for the brand (sharp, slightly rounded or soft) and apply it with intent. Remove blur unless content scrolls under it.

**5.5 Fake chrome** (Consensus: low-medium)
- **Looks like:** macOS traffic-light window dots on fake code or app mockups, terminal frames around non-terminal content, auto-generated OG images (gradient plus site name).
- **Fix:** use real screenshots at real resolution, or design an honest illustrative frame for the brand.

---

## 6. Imagery

**6.1 Generic stock or AI-generated imagery** (Consensus: high)
- **Looks like:** glossy 3D blobs, abstract iridescent shapes, airbrushed "diverse team at laptop" people, AI headshots, illustrations that match nothing.
- **Why:**
  - Landing Page Gods scored Visuals at 4.7 for AI-built sites vs 8.6 for SaaS, and every SaaS site scored 7+ "mostly with real product UI."
  - K-Designs flags "smooth gradients, 3D blobs, and over-polished 'stock' people," plus garbled text, odd hands and teeth, and details that change between images.
  - Code-Wave flags logos "that almost spell the business name."
- **Fix:**
  - Real product screenshots (cropped, annotated, in context), real photos of the team, location, work or customers, and process shots.
  - If you must use illustration, commission a single style.
  - A useful rule from no-code.supply: "your words, your photos, one thing that's only yours."

**6.2 No product shown at all** (Consensus: high)
- **Looks like:** a hero with an abstract orb instead of the product.
- **Fix:** put the real interface or the real physical result above the fold. Visitors trust what they can see working.

---

## 7. Interaction and animation

**7.1 The default motion kit** (Consensus: high)
- **Looks like:** these six motion habits from Build to Launch:
  - every section and card fading up on scroll (51% of pages), so grids are empty on arrival
  - every card lifting on hover whether or not it is clickable
  - numbers counting up from 0
  - headlines typing themselves out
  - a glowing blob behind the input
  - slow slide-in page transitions
- **Why:** "Too many animations" is the Reddit study's #4 tell (1.1%). Build to Launch notes that on a slow phone "the text you came for arrives last."
- **Fix:** start with micro-interactions on primary buttons and form inputs. Add scroll animation only where it explains something. Hover effects only on clickable elements. Respect `prefers-reduced-motion`. Canatselis: "Delete anything that moves purely for decoration."

**7.2 Motion that is absent or identical** (Consensus: medium)
- **Looks like:** either nothing moves, or everything shares one 300ms ease-out fade.
- **Fix:** give motion a character that matches the brand. Canatselis contrasts Stripe's "precise and mathematical" motion with Duolingo's "bouncy" motion, and says motion should communicate a state change, direct attention, or carry personality.

**7.3 Missing states** (Consensus: medium among practitioners, invisible in screenshots)
- **Looks like:** perfect demo data; no empty state, loading state, error state or validation message.
- **Why:** Canatselis calls this the one he cares about most: "AI nails the happy path every time."
- **Fix:** design and write empty, loading, error and invalid-input states in human language, each telling the user what to do next.

---

## 8. Content and trust signals

**8.1 Unsourced metrics** (Consensus: very high)
- **Looks like:** "Trusted by 10,000+ happy customers," "Join 2,400+ forward-thinking teams" on a week-old domain.
- **Why:** a Hacker News commenter: "those fake metrics, 'Trusted by 10,000+ professionals', no bro my SimilarWeb extension shows 0 traffic on your site for the past 3 months." Landing Page Gods' EEAT gap was 3.4 vs 7.8.
- **Fix:** use real, specific, dated numbers ("312 bakeries have used it since March 2025") or none. Small honest numbers beat big fake ones.
- **Note:** this is about template numbers an AI filled in, not about the owner's own facts. A statement the owner wrote about their business ("7+ years of experience", "close to the metro") is not checked or questioned.

**8.2 Fake logo bar** (Consensus: high)
- **Looks like:** a grayscale "Trusted by teams at" marquee, sometimes with placeholder SVGs (Sailop found files named `logoipsum-241.svg`), duplicated for an infinite scroll.
- **Fix:** show logos only from real, permissioned customers. Otherwise replace the strip with one named, attributable quote or a short case study.

**8.3 Fabricated or anonymous testimonials** (Consensus: high)
- **Looks like:** "Sarah M., Marketing Manager" with a pravatar/randomuser headshot, five stars, and no company, date or project.
- **Why:** flagged by Code-Wave, Maxiality, no-code.supply and Publishd. Wikipedia's vibe-coding article cites a case where AI-generated code "fabricated fake reviews for an e-commerce site."
- **Fix:** full name, role, company, real photo, a link where possible, and a concrete before-and-after result. If you have none yet, delete the section.

**8.4 Placeholder leftovers** (Consensus: high, but a sign of no review more than of AI)
- **Looks like:** lorem ipsum, "Your Company," "John Doe," "123 Main Street," 555 phone numbers, a wrong footer year, "Built with ❤️," dead footer links.
- **Fix:** search the built site for these strings before every launch. Make every footer link real or remove it.

**8.5 No humans, no specifics, thin content** (Consensus: high)
- **Looks like:** no founder names, address or team. A blog where every article went up the same day at the same length with no author. Feature pages with 100 words.
- **Why:** Publishd notes a Linear feature page has 600+ words, while AI defaults are far thinner.
- **Fix:** name the people. Add an about page with a real story, dated changelog entries, real support contacts and author bylines. Write the dense, specific page only you could write.

---

## 9. Code and technical tells (visible in DevTools or the source)

**9.1 Untouched utility-class fingerprints** (Consensus: high among developers)
- **Looks like:** `bg-indigo-500`, `from-indigo-500 to-purple-500`, `rounded-2xl` everywhere, `md:grid-cols-3`, `backdrop-blur`, `bg-white/10`, `text-slate-400`, `gray-950` backgrounds.
- **Fix:**
  - Define brand tokens (`bg-brand`, `text-ink`) and remove raw palette classes. DEV author Alan West notes that in Tailwind v4 custom themes, unknown default classes fail silently, so grep for arbitrary values like `bg-[#6366f1]` too.
  - Run a deterministic scanner in CI: Krebs's design-slop-cop, the unslop-ui scanner, avoid-ai-design or vibe-check.

**9.2 Narrating comments and debug residue** (Consensus: medium)
- **Looks like:** `<!-- Hero section starts here -->`, "You can replace this with your logo," "TODO: connect form later," `console.log` in production, emoji in comments, one giant HTML file with inline CSS.
- **Why:** VibeYourWebsite: "Models write comments for the human they are talking to, not for the next developer."
- **Fix:** strip tutorial-style comments, debug logs and TODOs, and split code into sensible files.

**9.3 Accessibility, mobile and security gaps** (Consensus: medium-high, consequential)
- **Looks like:** div-soup components without semantics, failing contrast, layouts that overflow at odd widths, console errors, exposed keys, open database rules.
- **Why:**
  - Smashing Magazine's newsletter ran the headline "AI-Generated UIs Are Inaccessible," noting generated components look right but lack "the semantic information needed by assistive technologies."
  - Wikipedia reports that 170 of 1,645 Lovable-created apps had an issue exposing personal data.
- **Fix:** use semantic HTML and ARIA only where needed, test at 320px and odd widths, keep a clean console, keep secrets out of the client bundle, and enable row-level security.

---

## Disagreements and caveats

- **The em dash defenders have a point.**
  - Optimizely's writer: "The em dash isn't evidence of anything except a writer who wanted a sentence to breathe."
  - The Globe and Mail reports writers on LinkedIn "reclaiming the em dash."
  - McSweeney's ran "The Em Dash Responds to the AI Allegations."
  - Caine Prize winner Simbarashe Kundizeza, cleared of AI-writing claims, specifically challenged suspicion of em dashes and the "not X, but Y" construction.
  - A professional writer on Wikipedia's talk page notes that the rule of three, em dashes and negative parallelism all come from professional style.
  - The working consensus: density and clustering matter, not single uses. For a site that wants to look human to skeptical visitors, removing them is still the pragmatic choice.
- **Many "tells" are just good conventions.**
  - no-code.supply: "most of it is good stuff. Instrument Serif is a lovely free typeface. Mono captions, two-column heroes and numbers are just normal design."
  - Krebs: slop pages are "not bad, just uninspired."
  - Build to Launch cites research that people prefer pages that look typical for their category, and notes that "nobody has yet tested 'this website looks AI-made' directly." The penalty evidence (readers rated identical stories 6.2% lower across 16 experiments with 27,491 people when told AI was involved) comes from stories and art, not websites.
  - On HN, the response was "Mixed and polarized," with one commenter noting templates made sites look alike long before AI.
- **Memes vs measured complaints.** The Reddit data rejected aurora and blob backgrounds as an artifact and put bento grids (0.1%) and glassmorphism (0.2%) at the bottom. Weight your fixes toward shadcn defaults, purple, gradients, motion and fake proof.
- **Blocklists breed new defaults.** Ban Inter and purple and you get Instrument Serif and cream. Ban "delve" and another word replaces it. no-code.supply: "If you design by dodging a list, the list is still making the decisions." Hence the rule: a pattern is acceptable when it was chosen for a stated reason.
- **Source quality note.** Many of the guides reviewed are published by agencies, tool vendors or "humanizer" products with an interest in the problem looking urgent. The quantitative claims here rely mainly on studies that published their method:
  - Krebs (open code)
  - the Reddit-mined repo (open data)
  - Build to Launch (method described)
  - Landing Page Gods (rubric published)
  - Pangram (detector-vendor data, treat as directional)

## Recommendations

1. **Fix in order of leverage.** Fake proof first, because it is the biggest trust cost. Then copy specificity, typography, color tokens, layout, and motion last.
2. **Write a one-page brand brief before generating anything.** It should cover audience, one-sentence positioning, a named aesthetic reference (a specific brand, magazine or era, not "modern"), exact fonts, hex tokens, radius and spacing scale, and an avoid list paired with an "instead." Feed it to the coding agent as a DESIGN.md or CLAUDE.md file.
3. **Install Anthropic's frontend-design skill and add a deterministic audit.** Run a scanner such as Krebs's design-slop-cop or the unslop-ui scanner in CI. Aim for zero or one pattern, which is Krebs's "Low" tier.
4. **Keep a human review pause.** Canatselis's three questions: "Does this feel like it came from somewhere? Does it have a voice? Would I notice if it disappeared?"

---

## Sources

- https://www.adriankrebs.ch/blog/design-slop/
- https://buildtolaunch.substack.com/p/fix-ai-slop-website-design
- https://dev.to/landingpagegods/why-do-ai-generated-websites-all-look-the-same-we-graded-72-2026-300c
- https://github.com/JCarterJohnson/vibecoded-design-tells
- https://github.com/JCarterJohnson/vibecoded-design-tells/tree/main/unslop-ai-text
- https://github.com/iamneilroberts/claude-skills/blob/main/skills/unslop-ui/SKILL.md
- https://github.com/funboy322/avoid-ai-design
- https://github.com/Fayberr/vibe-check
- https://claude.com/resources/articles/improving-frontend-design-through-skills
- https://www.aidesigner.ai/blog/claude-code-frontend-design
- https://x.com/pirrer/status/1953762269919343025
- https://www.developersdigest.tech/blog/ai-design-slop-and-how-to-spot-it
- https://dev.to/f9xrteam/ai-loves-purple-most-and-least-used-ai-colors-4g22
- https://dev.to/alanwest/how-to-make-your-website-not-look-ai-generated-9-tells-from-slopstraps-css-3a73
- https://dev.to/alanwest/how-to-fix-the-ai-generated-look-in-your-frontend-1ahh
- https://www.dixi.agency/blog/why-ai-websites-look-the-same
- https://humanizeai.com/blog/wikipedias-signs-of-ai-writing-list-plus-a-prompt-you-can-turn-into-a-skill/
- https://scriptgrain.com/blog/wikipedia-signs-of-ai-writing
- https://en.wikipedia.org/wiki/Wikipedia_talk:Signs_of_AI_writing/Archive_5
- https://en.wikipedia.org/wiki/Vibe_coding
- https://agentskillshub.top/best/ai-design/
- https://code-wave.co.za/blog/how-to-spot-ai-generated-websites
- https://slopdetector.org/blog/signs-of-ai-writing
- https://dev.to/alichherawalla/why-your-landing-page-reads-like-chatgpt-wrote-it-and-how-to-fix-it-d
- https://wizardly.co/ai-prompts-website-copy/
- https://www.inc.com/joe-procopio/everyone-sees-the-ai-slop-on-your-website/91439980
- https://dev.to/laurilllll/is-your-website-ai-slop-how-to-tell-and-how-to-fix-it-1fn5
- https://www.mania.design/blog/spot-the-slop-a-ui-designers-guide-to-fixing-ai-defaults/
- https://vibeaudits.com/blog/how-to-tell-if-an-app-is-vibe-coded
- https://www.7daystolaunch.studio/vibe-coding/ai-slop
- https://www.sinton.agency/blog/how-to-spot-a-vibe-coded-website
- https://www.claudecodehq.com/playbooks/unslop-ui
- https://www.sailop.com/blog/ai-slop-encyclopedia
- https://sailop.com/blog/detect-ai-generated-site-30-seconds-21-signs-2026
- https://sailop.com/blog/logo-cloud-trusted-by-marquee-ai-slop-2026
- https://rottoways.com/blog/fix-ai-slop-website
- https://agent-design.com/blog/stop-ai-ui-looking-templated
- https://dev.to/polydraft/every-vibe-coded-site-looks-the-same-i-wrote-a-linter-for-the-default-look-2g0p
- https://no-code.supply/blog/is-your-website-ai-slop/
- https://www.k-designs.net/what-is-ai-slop-and-why-it-hurts-your-brand/
- https://news.ycombinator.com/item?id=49024805
- https://publishd.app/blog/make-ai-built-site-not-look-ai
- https://vibeyourwebsite.com/how-to-spot-a-vibe-coded-website/
- https://maxiality.com/how-to-spot-an-ai-generated-website/
- https://www.smashingmagazine.com/the-smashing-newsletter/smashing-newsletter-issue-564/
- https://www.optimizely.com/field-notes/articles/in-defense-of-the-em-dash-and-everything-else-on-this-ai-tell-trial
- https://www.theglobeandmail.com/life/article-em-dash-artificial-intelligence-punctuation-authorship/
- https://www.mcsweeneys.net/articles/the-em-dash-responds-to-the-ai-allegations
- https://www.mindstudio.ai/blog/claude-design-avoid-ai-slop-design-system
- https://ui-ux-pro-max-skill.com/blog/avoiding-ai-slop/
