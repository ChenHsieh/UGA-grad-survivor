# UGA Grad Survivor — Version Log

---

## v0.1 — The Naive Version
`24b508a` · 2026-03-18

Single `index.html`, everything inline. 4 stats (Mind, Body, Wallet, Bonds). 5 archetypes: Overachiever, Imposter, Coaster, True Believer, Organizer. 139 cards across 3 phase pools. 6 endings including Left for Industry and ABD. Random play wins ~10%.

---

## v0.2 — The Big Expansion
`ec91e39` · 2026-03-19 · *co-authored with Claude Opus 4.6*

Added **Research** as a 5th stat and a hidden **Network** score. Introduced **PI selection** after the semester 1 rotation — 6 PI types (Micromanager, Ghost, Mentor, New PI, Exploiter, Dynasty), each with persistent perks. Replaced the original 4 archetypes with a new cast of 8 (5 default + 3 unlockable via specific endings). Reworked all 6 milestones: quals now has a 3-attempt retry system, committees gate on research thresholds, and the defense requires Research ≥ 30. Endings simplified to 6 clean stat-death mappings — ABD and Left for Industry removed. Added 87 new cards across 3 external JS files (archetype/PI exclusives, phase 2 drama, Athens life). Added passive drains for low research and low bonds. 226 cards total.

---

## v0.3 — Architecture Refactor
`3adfc26` · 2026-03-19

No gameplay changes. Split the 1,200-line monolith into:
`css/style.css` · `js/engine.js` · `js/ui.js` · `js/controls.js` · `js/data/` (archetypes, pi-data, 8 card files). `index.html` reduced to a 50-line shell.

---

## v0.4 — Balance Patch
`f108640`, `a213b82` · 2026-03-20 · *co-authored with Claude Sonnet 4.6*

Driven by a 96,000-run simulation: overall defense rate was 59.3% (too easy), Overachiever+Mentor reached 99.4%, and the Broke ending was mechanically impossible.

**Bug fix:** removed a wallet floor (`wallet = max(wallet, 5)`) that ran before the broke ending check, making Broke unreachable. Added a post-drain ending check.

**New passive drains:** Wallet −1 per semester (cost of living); Bonds −1 per card from semester 6 (PhD isolation).

**Archetype nerfs:** Overachiever rescues mind only (was any non-research stat); Global Student bonds protection 50%→25% and visa drain starts semester 6 (was 8); Fun Haver research penalty softened to 25% reduction with min-1 guard; Gym Bro body floor 25→15.

**PI nerf:** Mentor advisor buffer +3→+1.

**Result:** Overall defense rate 59.3%→54.0%; Overachiever+Mentor 99.4%→82.0%; Broke is now a real ending (3.9% of deaths).

*Known gaps:* Broke and mastered_out still under-represented; gym_bro defense rate at 32% (below 40% target); burnt_out still dominates deaths at 57%.

---

## v0.5 — Narrative Polish
2026-03-20 · *co-authored with Claude Sonnet 4.6*

**Card timing fixes:** Added `minSem` to 8 cards whose flavor text referenced events that couldn't have happened yet — dissertation writing, published papers, committee, quals — preventing them from surfacing in semester 1 or 2.

**Rotation transition screen:** Added a dedicated `rotation_complete` transition between the end of semester 1 and the PI selection screen, giving the lab-choice decision the narrative weight it deserves.

**Ending screen polish:** All 6 share texts now include archetype, PI, semester, and card count in a consistent format. Removed wrong stipend figure from the Broke share text. Rewrote `mastered_out` and `burnt_out` body copy to be observational rather than editorializing.

**Sentence-level prose:** Fixed 9 cards with choppy all-short-sentence body text by combining clauses — preserving the dry deadpan voice without the staccato rhythm.

**Semester 5 transition:** Fixed flavor text that said "the dissertation is real" at a point when no one is writing a dissertation yet.

---

## v0.6 — Themes & Network Endings
2026-03-20 · *co-authored with Claude Sonnet 4.6*

**Theme system:** Added 4 selectable visual themes (Institutional Cold, Terminal/Hacker, Lo-fi Zine, Pixel Retro) plus the original as "Classic." Themes are switchable from the `?` help overlay and persist across sessions via `localStorage`. All colors and fonts are driven by CSS custom properties (`--bg`, `--font-serif`, etc.); switching themes is a single `data-theme` attribute swap on `<html>`.

**Network-flavored endings:** Extended the existing network mechanic (previously only affecting the Defended ending) to Mastered Out and Broke. Each now has a high-network (>30) and low-network (≤30) body text variant. Mastered Out: high network = a conference contact becomes a hiring manager; low = resume, scratch. Broke: high network = a poster session contact surfaces a contract role; low = the original vending machine scene with "There's no one to call." added.

**Network replayability hint:** Low-network Mastered Out and Broke endings now show a dashed-border callout below the ending body, telling the player that networking choices unlock a different version of the outcome.

---

## v0.7 — Hidden Stats & Card Cleanup
2026-03-20 · *co-authored with Claude Sonnet 4.6*

**Research hidden during play (Option B):** Research removed from the stat bar and card fx hints. Players no longer see a running total — they manage the four life stats (mind/body/wallet/bonds) and find out their research standing only when it matters.

**Research revealed at milestones:** A colored banner (green = above threshold, red = below) appears above the card at quals (sem 4), both committee meetings (sem 6, 8), and defense (sem 10), showing current value and the required threshold. Biologist archetype threshold at quals correctly shown as 30.

**Network flavor hints mid-game:** Two narrative-only checkpoints added — no number shown, just tone. Committee meeting (sem 6) signals whether you've built outside connections. Defense scheduling (sem 9) signals whether the job search has already started informally or not. Three tiers each, driven by `gameState.network`.

**Defended ending — 3-tier network:** Expanded from 2 to 3 network tiers: industry reached out before you updated LinkedIn (>50) / a few warm leads, enough to start (25–50) / the degree is real but the network isn't there yet (<25).

**Stats bar fixed:** Grid corrected from 5 columns to 4 after research was removed.

**Card stat cleanup:** Fixed 10 duplicate key bugs (JS silently drops duplicate object keys — `network:+5, network:+5` was being read as `+5` not `+10`). Trimmed ~25 cards from 4–5 visible stat keys to 2–3, removing weakly-justified research/bonds deltas that didn't match the card narrative.

---

## v0.8 — Balance Patch (Round 2)
2026-03-20 · *co-authored with Claude Sonnet 4.6*

Driven by a 96,000-run simulation with corrected v0.7 mechanics: overall defense rate was 13.6% (too hard), gym_bro at 3.2%, and 6/8 archetypes below the 20% floor.

**Passive drain rebalance:** Bonds isolation drain moved from per-card to per-semester-advance (−1 per semester from sem 6, not per card played — the v0.4 add was 3× too aggressive). Global student visa drain: −3/card from sem 6 → −2/card from sem 7. Low-wallet mind drain: −3 → −2. Low-bonds mind drain: −2 → −1. Research→mind threshold raised from <20 to <15.

**Archetype multiplier fixes:** fun_haver mind loss penalty removed (was 1.3×). vibe_coder social losses: 1.5× → 1.3×. neurodivergent mind multiplier: 1.5× → 1.3×. gym_bro wallet/mind losses: 1.3× → 1.15×. double_agent random drain: −2 → −1 per card.

**Starting stat adjustments:** gym_bro (wallet 35→52, mind 40→52), vibe_coder (body 40→47, mind 55→60), fun_haver (mind 40→50, body 55→58), double_agent (mind 50→55, bonds 50→55, wallet 55→58), neurodivergent (mind 55→65).

**Description fixes:** gym_bro body floor corrected to 15 (was stale at 25), global_student visa timing updated to semesters 7–10, double_agent drain updated to −1, fun_haver mind loss penalty removed from description, gym_bro loss multiplier updated to 1.15x.

**Result:** Overall defense rate 13.6% → ~23%. 5/8 archetypes in 20–60% range. Spread 45pp → ~16pp. double_agent (~19%), gym_bro (~18%), and neurodivergent (~18%) remain intentionally hard (all unlockable through failure runs).

---

## v0.9 — Broader Audience Pass
2026-03-20 · *co-authored with Claude Sonnet 4.6*

Tuned the game to be accessible to any bioinformatics or computational biology PhD student, not just those at UGA's IOB program — while keeping the UGA flavor intact as local color rather than required context.

**Genericized (the things that actually excluded outsiders):**
- Sapelo2 → "the cluster"; GACRC → "HPC support" across all HPC cards (Cluster Maintenance, HPC Container Workshop, LLM on the Cluster, scratch purge, job queue)
- Exact UGA-specific dollar figures removed from mid-card body text: health insurance premium, tax season breakdown, student crisis TA salary, teaching labor rates, parking pass percentage, TA grade dispute salary, international student stipend comparison, housing crisis stipend reference
- Georgia-Florida week → "rivalry game weekend"; bulldog onesie → "team onesie"
- Building names that need a campus map: Brooks Hall → "the department building", Baxter Street → generic intersection
- Program-specific acronyms: BIOL 1107 → "Intro Biology", ABRF → "a conference", UCWGA petition → "a petition going around"
- "UGA sends a vague email" → "your university sends a vague email"
- Rent hike card de-Athens-ified: "Athens Rent: +35% Since 2020" → "Rent: Up 30% in Four Years", "Athens rents" → "local rents", "2.1% vacancy rate" removed

**UGA flavor kept (names where context carries the meaning):**
- Athens venue names restored: 40 Watt, Jittery Joe's, Five Points, Creature Comforts/Tropicalia, Sips, Normaltown, Ramsey, Sanford, Athens Farmers Market
- "Athens Life" tags preserved throughout
- Stipend letter ($34,738) kept — the number is the joke, and it's close enough to real for any program

**README updated:** "How to Play" and "226 Cards" sections now frame the game as UGA-rooted but universally relatable to any computational biology PhD.

---

## v0.10 — Field Identity & AI Cards
2026-03-20 · *co-authored with Claude Sonnet 4.6*

Added 7 new universal cards covering two under-represented tensions in computational biology PhD life.

**Field identity (2 cards):**
- **Bioinformatics or Computational Biology?** — The lab meeting debate over what the field is actually called. You've been using both terms on your CV. Pick a side or rebrand as "data science for biology."
- **"I Also Do Bioinformatics"** — A wet lab biologist sorted a DEG list in Excel, colored the significant rows red, and now has opinions about why your pipeline is overcomplicated. You spent three weeks on that pipeline.

**AI usage debates (5 cards):**
- **The Hallucinated Citation** — LLM invents a convincing Nature paper. Advisor catches it. One comment: "This paper is not real."
- **The Lab AI Policy Meeting** — Strong opinions, the postdoc admits they've been using it for 18 months, meeting ends with "let's revisit this." No policy established.
- **"In 5 Years, AI Does All of This"** — Visiting professor's closing slide. Half the room is excited. The other half is doing the math on their PhD timeline.
- **"Did You Write This Yourself?"** — You wrote the logic. An LLM wrote the boilerplate. You understood every line. The script works. You wait.
- **The Principled Bug** — The hand-typed purist drops the last sample from every analysis with an off-by-one error. Six months of results silently wrong. Your AI-assisted script has no such bug.

---

## v0.11 — Unlock Hints & Crimson Theme

**Unlock hints on locked cards:** Locked archetypes and advisors now show their specific unlock condition instead of the generic "Unlock by playing." Double Agent shows "Reach semester 7 in any run"; Gym Bro, Neurodivergent, Exploiter, and Dynasty each name the exact ending required.

---

## v0.12 — Crimson Theme & OG Image Refresh
2026-03-20 · *co-authored with Claude Sonnet 4.6*

**New "Crimson" theme:** Added a sixth selectable theme — pure black (`#000`), white, and a single sharp red (`#e00020`). No warm tints. Card background is white, accent and danger color are the same red, positive stat bars render in neutral gray. Available from the `?` theme picker as "Crimson."

**OG image redesign:** Rebuilt `og-preview.html` to match the current game aesthetic. Updated card copy and metadata (8 archetypes, 6 advisors, 226 cards). The new design uses Playfair Display + Space Mono, a vertical column divider, hard edges throughout, and the red/black palette.

---

## v0.13 — Research Matters
2026-10-14 · *co-authored with Claude Opus 5.5*

Research starts low (5 to 20 by character) and the checkpoints rise: exam 20, committees 35 and 50, defense 65. A checkpoint is checked after your answer, and one answer on each exam or committee card adds Research, so a near miss is a decision. A failed exam is retaken the next semester after that semester's cards, instead of three times in a row. Early cards all cost something. Every run opens on the first day. The run in progress survives a reload. Change numbers sit over the right bar and play once. Career contacts show in the result line and on the ending. `?seed=` replays a run. `simulation/bots.mjs` plays the rules with four bots.

## v0.13.1: Plainer screens
2026-10-14 · *co-authored with Claude Opus 5.5*

A first visit opens on the first card; the title screen is now for returning players (Continue or New run). The Master's ending names the real defense line (65) instead of the old 30. Locked characters say when they open. Between-semester and ending screens use ruled rows instead of boxed tiles, a low bar gets a plain red outline instead of a glow, and the gold accent stays on Research and the main button. The tab icon is a drawn cap instead of an emoji.

## vNext — Secret Diary Cards *(planned)*

A hidden card layer: personal journal entries that surface based on accumulated run history, offering narrative reflection and small stat effects.

---

## v0.12 — Badges, a narrator and a shorter run

Every run, win or loss, now ends on one of 20 hand-written badges, built from the bar you protected and the bar you let go. A reveal screen comes first, then the ending. "Save image" draws the badge as a 1080 x 1350 picture with no card text and no names; the share line is one sentence, and each badge has a link (`/r/<badge>/`) that previews as that badge.

A fifth-year in your lab narrates: a promise on the first screen, one line at each semester change, one at the reveal. Cards name who is talking instead of a category. "Begin" deals a character and an advisor face-up for two seconds; "Choose who to play instead" keeps the full list. Card text is capped at 25 words with every number kept, and non-checkpoint semester changes are a 1.2 second strip you can tap away. The game's own name sits top-left on every screen and opens the title menu. The title screen has a Transcript shelf (badges, endings, characters, advisors). At 320 px the bars show icons and numbers. Old saves load unchanged and start with no badges.

---

## v0.13 — Start screen, advisor and timeline fixes
2026-10-20

The screen after Begin no longer disappears after two seconds: it shows your character (what it changes, the starting bars) and says the advisor is chosen after semester 1, with a Start button. The advisor list lost its unexplained "dealt" tag; you pick the advisor yourself. Cards no longer say things the game cannot make true: "3 years left" in semester 1, "18 months of work" in semester 3, "It is March" in fall, a qualifying exam "10 weeks away" a year ahead, and no card mentions your advisor or committee before semester 2. Callback cards wait a few semesters after the card that set them. The semester strip waits for a tap, and the Start semester button stays on screen on small phones. Old saves load unchanged. `node test/timeline.test.mjs` checks every card against the semester it can appear in; `notes/FLOW.md` describes the real flow.

---

## v0.14: A real extra semester, and Research without a dot
2026-12-25

"Push it back one more semester" now does what it says. You play three cards in semester 10, book the room again, then play three more and defend in semester 11, with the usual cost of a new semester. Push a second time and the run ends; the take-back still works there. Cards that count down to the defense wait until the room is booked.

Leaning toward an answer no longer puts a dot on Research. Most Research changes are gains, so the dot gave the good answer away without reading the card. The change still shows after you answer.
