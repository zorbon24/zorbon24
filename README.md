**Carstairs Zane Orbon** 

AI-native builder who ships production software by directing agentic systems to a high standard. I own the architecture, data models, and economics. Nine products this year across commerce, marketplaces, productivity, and simulation — most live and clickable below. Output over credentials. 

Founder, Moose Industries LLC · Weston, MA · x.com/foilforge · zaneorbon@gmail.com 

**Live** 

| Prosody · Cadence Poetry & songwriting  Complete poetry workbench in one HTML file — no build step, no dependencies, no  workbenches  server, zero network requests (verified headless). Double-click a word for  Live · $24  replacements matching exact syllables, stress, and rhyme form. Ships 55,937 words  of CMU phoneme and stress data; out-of-dictionary words derived through five  ordered mechanisms. Slant rhyme uses a phonological feature distance matrix. Live  validation for 30+ verse forms. Required an audit harness (131 assertions, 11 suites)  instead of trusting green tests — it surfaced a silent bug where one vowel-less  dictionary entry shifted every word past line 36,450 in the packed index. Fixed at the  build layer with an invariant assertion. |
| ----- |
| **Bored Room** AI Workforce & Hiring  Hire AI workers on salary: assign goals at night, review finished work in the morning.  Platform  Specialist “Heads” persist across Shifts; every action is written to a Ledger with its  Live  reasoning — making accountability a first-class feature for autonomous agents in  production. |
| **Whippet** Cross-marketplace  Estimates true value of collectibles and surfaces only listings below it with margin  deal-hunting  math done. Daily cron builds price time series. Valuation policy: three-tier ladder  Live  (confirmed sold comps → own delisted history @0.75 confidence → active asks  @25th percentile @0.50) behind dual floors (dollar profit \+ margin). Ambiguity  resolves conservatively. Navigated eBay Marketplace Insights API approval  end-to-end (compliant deletion webhook \+ non-redistribution policy). Stack: Next.js  16 · React 19 · Supabase · Tailwind v4 · Vercel cron · eBay \+ BrickLink APIs · Stripe. |
| **Culvita** Crowdfunding for teen  Rewards-based crowdfunding for an age bracket existing platforms structurally  entrepreneurs  exclude. Guardian-supervised sign-up and milestone-gated fund release — the two  Live  mechanisms that make it viable where Kickstarter cannot. |
| **Tip Off** Rewards for consistent  Three-sided model: servers earn more, diners earn restaurant credit. Rewards  tippers  accrue on tipping consistency rather than per-transaction thresholds. Score stays  Demo live  private from restaurants and servers by design — preventing a social-credit system. |
| **Stomping Grounds** Virtual leagues for  “TeamSnap for everything that isn’t a sport” — virtual teams, leagues, and rankings  non-sport extracurriculars  for homeschool co-ops and remote schools. Nine-view prototype live with Stripe:  Prototype deployed  standings, national poll, playoff bracket, live match center. Pitched at Founder  University (Calacanis / LAUNCH). Debate league pilot targeted Sept 2026\. |

**Prosody, in detail** 

The one worth opening. A poetry workbench that runs entirely in a single HTML file — double-click a word and it offers replacements that fit that exact slot: same syllable count, same stress pattern, rhyming with whatever the form demands. 

• 55,937 words of CMU phoneme and stress data, embedded. 

• Words outside the dictionary are **derived, not guessed** — five ordered mechanisms (inflection with correct voicing, consonant doubling, elision, prefixes, compounds). loveliness resolves to three beats through lovely; untrimm'd resolves through un \+ trimmed so it rhymes with dimm'd, which the sonnet requires. 

• Slant rhyme uses a **phonological feature distance matrix** — place, manner, voicing — not string matching. moon returns room, whom, tomb, bloom, doom rather than everything ending in a nasal.  
• Concreteness is derived by walking WordNet's noun ontology, not looked up in a table. 

• Live structural validation for 30+ verse forms. Dylan Thomas's villanelle passes with zero complaints; change one refrain word and it names the line. 

• 131 assertions, 11 suites, 0 failures, 0 network requests. \~10 ms to analyze a 200-line poem. 

**The bug with no symptom** 

dict.txt carried one entry — ths, an abbreviation that had made it into CMUdict — with two consonants and no vowel. No vowel means no syllable, so the app refused it at load. 

But the thesaurus, the parts of speech, and 145,000 bigrams all refer to a word by its **position** in that file. The list was now one shorter. Every word after line 36,450 was off by one, so related("floor") returned the word filed next to floorboard. 

No visible symptom. Every test passing. It only touched less common words. 

I'd insisted on an audit harness rather than trusting green tests, which is the only reason it surfaced. The fix belongs in the build, not the app: the vocabulary is filtered to scannable words at the point where the numbering is decided, the build asserts the invariant, and a test asserts that the number of lines read equals the number of words that survive. 

**Whippet, in detail** 

The design stance: a **false positive costs real money, a false negative costs nothing but opportunity**. So every ambiguity resolves conservatively. 

| Valuation source  | Requires  | Fair value  | Max confidence |
| :---- | :---- | :---- | :---- |
| Confirmed sold comps  | ≥3 sales  | median  | — |
| Our own delisted history  | ≥3 closures  | median of last prices  | 0.75 |
| Active asking prices  | —  | 25th percentile  | 0.50 |

Adding cheap comps pulls a group's fair value down, making the gates harder to clear. A lone item with no comparables values at roughly its own price and gates out by construction. 

Scoring runs hard gates first — a dollar-profit floor **and** a margin floor, together — then weights margin, confidence, liquidity, and condition risk. One pure core sits behind the UI, the JSON/CSV API, and the CLI, so the three can never disagree. 

Navigated eBay Marketplace Insights API approval end-to-end, including a compliant account-deletion webhook. 

**Also** 

**FoilForge** — TCG-themed MMO economy simulator. RPG/MMO built around a player-driven card economy — merging, crafting, and a market where value emerges from player behavior. Combat resolves through calculus: damage from derivatives and integrals over weapon, physics, and armor curves rather than flat stat arithmetic, so impulse, falloff, and material response emerge from the model. MVP near complete. 

**GodSim** — Autonomous World Simulation. A world that runs without a player: tribes, professions, wars, tech tree, economy, culture, and navies simulate independently. Zero imported assets — every mesh generated in code (Unity URP). Built via MCP bridge driving the Unity Editor for automated edits, compiles, and live verification. Standard: a change isn’t done until observed working in the running world. In development. 

**Reseller OS** — Seller Operations Software for Live-Commerce Resellers. Validated core pain points (cross-platform listing/photography, inventory, sourcing) through direct interviews in my own seller network. Willingness-to-pay confirmed at $25–50/month. Full spec and 12-phase build sequence authored. Specified. 

**Research & hardware**  
**CG-N** — Polymeric Nitrogen Synthesis · Provisional Patent · Independent research. Developed an industrial process for synthesizing polymeric nitrogen (high-energy-density material with rocket-propellant applications) and hold a provisional patent. Supporting cost model built to defensible financials; shelved for lack of funding, not technical viability. 

**Van de Graaff generator** — built from minimal materials, reaching \~38 kV, arcing across an air gap into a hand-built capacitor bank. 

**High-power potato cannon** — measured launches beyond 100 meters. 

Homeschooled — project-based independent study. Former student, Phillips Academy Andover · SSAT 99.9th percentile. Previously operated a live-commerce collectibles resale business on Whatnot and eBay — the source of domain expertise and transaction data behind Whippet and Reseller OS.
