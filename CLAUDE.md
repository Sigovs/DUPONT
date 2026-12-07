# duPont REGISTRY Select — presentation prototype

Brief: [BRIEF.md](BRIEF.md). Deadline 2026-10-09. Primary viewport 1920×1080.

Design system: design_dna at `C:\____WORK\_____GDBURO SIGOFF\design_dna` (TASTE.md → skills →
.claude/rules/design-dna.md → dialect; `scroll-site` entry for the cinematic build). design_dna is authoritative.
Agent order: brand-extractor → art-director (approval gate) → designer → motion-designer → design-critic → project-recorder.
External skills: **authorized 2026-10-08** as supporting specialists (see BRIEF.md update) — never override design_dna.

## Layout
- `research/` — brand extraction, provenance, reference screens (no design decisions)
- `direction/` — Art Direction package (art-director only)
- `assets/source/` — original client photography (dupontregistry.com, client-authorised, private prototype only)
- `data/` — local structured inventory with provenance
- `site/` — the prototype (designer / motion-designer)

## Feedback log
- **ABOUT REPLACED (Alex, 2026-12-07):** handoff `buildout/site/about.html` = West Coast Exotic Cars' about page (westcoastexoticcars.com/about) word for word in the Select design (hero Eric, intro, We Buy/Sell/Consign + quote, Our Team 18, Reviews + Instagram = Home components via home.css/home.js). The old About (dupontregistry.com/about clone) is kept, hidden (linked from nowhere), as `about_v2.html` — never delete it. Body `about_us()` in bodies.py; old body `about()` writes about_v2.html. Approved layout (Alex, 2026-12-07 "eto uzhe chtoto, ne ploho"): hero = standard sub-page size, type bottom left, crop keeps Eric's head (never cut people, never push the type below the fold); Eric's block, We Buy (team photo across the column, heading | line under it) and Our Team all in ONE inner column (1200); team = 4 columns of WHOLE 4:5 portraits at staggered heights riding up on scroll (`data-drift`), Eric's photo rides up too (`data-drift-f`); hover lifts the whole card, dims the rest. Rejected on the way: roster list, square crops, 6-across small grid, horizontal rail.
- **SUB PAGES GO STRAIGHT INTO THE BUILD OUT (Alex, 2026-11-25):** V6 stays exactly as approved, 3 pages only; no V7. New pages copied
  from dupontregistry.com (client's texts + structure, V6 design) are built in `buildout/site/` one by one as Alex names them. Bodies in
  `buildout/_tools/bodies.py` → `python3 buildout/_tools/build_pages.py` (shell = inventory.html); styles `pages.css`, code `pages.js`.
  `_tools/` is internal: never in the zip. Built: Sell (`sell.html`, `sell-form.html`),
  Insurance (`insurance.html`, `insurance-quote.html`), Finance (`finance.html`). **Header and footer are ALWAYS ours**, only the middle of a page is
  copied. Source = dupontregistry.com ONLY; what isn't there, tell Alex (Service and Paint Protection aren't). Four Services pages: Insurance, Service,
  Paint Protection (its own page), Finance. **EVERYTHING EXACTLY AS ON duPont (Alex, 2026-11-25: "VSE KAK U DUPONT NADO")**: texts verbatim incl. their mistakes, same
  blocks, Read More hidden, their Most Popular Cars, their make/model lists (`data/models.json`); only header/footer and the Select design are ours.
  Form steps after the first are the dev team's. Paint Protection (`paint-protection.html`) = text of podiumprotectionfilm.com (West Coast's PPF site),
  photos = our 765LT listing. Drawer groups open softly by height (site.js `sub`). About (`about.html`) from dupontregistry.com/about,
  footer About → about.html. Contact (`contact.html`) cloned too. **Final package: `duPont-REGISTRY-Select_handoff_2026-11-25_final.zip`** (16 pages;
  `buildout/PAGES.md` lists cloned vs added — ours: Paint Protection + Service, both in the client's Figma nav, text from West Coast).
  On git: `buildout/` (live /DUPONT/buildout/site/) + release `handoff-2026-11-25` (the zip). **Everything new goes into the handoff
  only; V6 stays exactly as approved (Alex, 2026-11-25: "vse tolko v handoff kladi, v6 ostavj kak bil").** Content copied from dupontregistry.com is CORRECT: no questions about rights, video
  or claims; report only what differs from their page. **Scope = the SIDE MENU only**
  (Alex, 2026-11-25): footer-only pages (About, Contact, Privacy, Terms) are not built. Events = a plain link to
  https://dupontregistrygroup.com/events (no page); News = a plain link to https://news.dupontregistry.com/ (no page). Auctions section is not carried over; articles about them may stay. **Services dropdown = as on
  dupontregistry.com: Insure, Protect (/protect = exotic car warranty), Ship (/ship = car transport)**; Finance & Lease = its own menu item. Protect
  (`protect.html`, `protect-quote.html`) and Ship (`ship.html`, `ship-quote.html`) built 2026-11-25. Locations = links to Inventory filtered by showroom,
  NO separate location pages. Kirsten: "We bring over their live pages to the dev site" (pages are carried over, not redirects; who does it and in which
  design is still unanswered). HANDOFF.md + zip are rebuilt after Alex approves.
- **V6 APPROVED FOR BUILD-OUT (Alex, 2026-11-25): https://sigovs.github.io/DUPONT/site_v6/** — commit 0435285, tag
  `approved-buildout-2026-11-25` (Home + SRP + VDP, dark + light). This is now the baseline: never change it silently;
  the production build reproduces it, new work goes on top only when Alex asks.
- **V6 = the client's own Figma (Alex, 2026-11-24) — `site_v6/`, published at /site_v6/.** Home + SRP + VDP, dark + light, built
  1:1 from the client's file "dR Select Footer and Header" (Alex's copy: i6UQS7PyeKbFp6w3Xo6IEV, page "from client"; use the copy —
  the client's file has a View-seat MCP limit). Pages are GENERATED by `site_v6/_build/build.py` (header/footer partials +
  `mains.py` for SRP/VDP); shared `css/v6.css`, `home.css`, `sub6.css`, `js/card.js`, `home.js`. Accent = blue (#93CEFF dark /
  #194A71 light) in ONE place: `--acc` in v6.css. Layout runs to 1872 + 24 gutters (not a 1440 column); type and buttons per the
  guidelines. Instagram: all columns one speed, tied to scroll, passing UNDER the reviews' edge (hard edge, no top fade). VDP right
  column sticky until Estimate a payment. Deliberate differences: "Six of 13", 2006 Ford GT, Mileage, Naples/Miami hours not
  published, "Sample reviews" line. NO internal notes (names, dates) in anything that ships from site_v6. V4 and V5 untouched.
- **CLIENT-APPROVED (Alex, 2026-10-28): https://sigovs.github.io/DUPONT/site_v4/ was approved by the client** — commit
  5fff6bf, tag `client-approved-2026-10-28` (home + SRP + VDP as live that day; contact sheet: site_v4/_qa/approved/contact.png, local only).
  This is now the baseline: never change it silently; new work goes on top only when Alex asks, one note = one fix.
- **HEADER NEVER DISAPPEARS (Alex, 2026-10-21: "fix it once and for all!!!"):** on every page (home, SRP, VDP) and every
  version, the header stays on screen in every scroll direction — no retract, no hide-on-scroll. `inFlow()` returns false;
  `.hdr.is-away` has no transform. Don't reintroduce auto-hide.
- **V4 VDP/SRP decisions (Alex, 2026-10-22 → 10-28) — keep:** each fact once (panel ↔ Specs never repeat); no
  "as listed on duPont REGISTRY, {date}" lines; figures only from listing text (never invent; no "options listed" count).
  **VDP panel = car · price (+ quiet breakdown "$X + $85 doc fee" only where the showroom lists it, ⓘ details) ·
  Inquire + Call · facts (Mileage first … VIN, Stock #, History = CARFAX logo).** Nothing else in the panel ("a pile"):
  viewing → showroom block, trade-in → Finance card ("Trade in your car", not "Value my trade"), payment → section bar.
  Inquire = right drawer with intents (availability/viewing/trade-in/finance/video) + preferred contact. Top pills:
  Save · Share · **Send to phone** (to yourself; Copy link on phones). Below the fold: Walkaround video section (only
  when a listing has a video; sample = corner tag), Specs card, Finance estimate card (visitor's own APR), Buying from
  Select card under it, sticky section bar. **SRP filters = one white card** (Year · Make · Model · Price slider ·
  Refine/More filters inside the same card · keyword), no vertical dividers, own listboxes with a check mark, pop-ups
  elevated (hairline + soft shadow), one pop-up at a time; showrooms left + Sort by right below; removable filter pills.
  Hover on cards: soft (3px lift, 520ms, colour 450ms). No underline hovers on filter cells.
- **V4 SRP + VDP (Alex, 2026-10-21) — `site_v4/inventory.html` + `site_v4/car.html?id=…`, generated by
  `site_v4/_build/sub_pages.py` (shell = index.html's head/header/menu/footer) + `assets/js/sub.js` + `assets/css/sub.css`.**
  SRP = 13 cars only (Alex), read off dupontregistry.com in Alex's own Chrome 2026-10-21 → `data/srp13.json`
  (sold 2018 GT2 RS dropped). ONE flagship VDP: 2021 McLaren 765LT (635078), full 93-photo gallery + overview/options
  → `data/vdp/635078.json`; every car opens the same template (3 photos). Tile cover = listing photo 1 (photo 0 has
  the dealer's backdrop plate); hover = hard-edged wipe to photo 2. Spec values exactly as listed (no guessed
  transmissions). Client preview = 3 linked pages; HOME_ONLY guard now lets index/inventory/car through, blocks the rest.
- **V4 working copy (client notes, 2026-10-21) — `site_v4/` = copy of site_v3/ (what the client saw).** Client: remove the
  three-locations section (merged into the "Visit a showroom" block at the foot — each card opens on its showroom photo,
  the 04 about line under the block title; every Locations/Contact/"Talk to a specialist" route lands there); Services
  off the home page (nav items stay, do nothing). Alex: Sell = pin stop, then its type lifts away FIRST, then the page
  moves on. Next: SRP + VDP. site_v3/ and the delivered site_v1/v4/ stay untouched.
- **Button tracking (Alex, 2026-10-12: "idiotic spaced letters… looks disgusting"):** buttons and button-links use
  .02em letter-spacing, never wide tracking (.12–.16em). One setting site-wide.
- **Client preview = INDEX only (2026-10-12):** links to SRP, VDP and external pages are blocked (V4.HOME_ONLY guard);
  in-page anchors still scroll. Preview link: https://sigovs.github.io/DUPONT/site_v3/
- **CTAs (Alex, 2026-10-12):** the fix was ONLY Services' three repeated "ASK A SHOWROOM" pills → one section button.
  Pills elsewhere (rail "View this car", Instagram, footer) STAY as delivered. Don't generalise one note into a site-wide
  restyle; don't change grounds/colours that weren't asked about (rail keeps the olive studio ground).
- **V3 from manager notes (2026-10-12) — `site_v3/` (copy of delivered V4; build scripts repointed to site_v3/).**
  Too much scrolling / sections feel separate → one continuous page, few or no pins; inventory = real vehicle TILES
  (listing photos, not cut-outs) placed directly under the hero. Plan: site_v3/PLAN-V3.md. Review/prep only until Alex
  approves; client link site_v1/v4/ stays untouched.
- **DELIVERED (Alex, 2026-10-09): https://sigovs.github.io/DUPONT/site_v1/v4/ is the final version sent to the client**
  (commit 382f1b2, home only). It is the baseline — don't change it silently; new work goes on top, after Alex asks.
- **AUTONOMOUS PRODUCTION MODE (2026-10-09):** finish V4 to client-presentation standard without routine approvals:
  implement → render → inspect → critique → improve → retest. Hero intro (staggered, ≤~2s, never blocks), varied text
  and image motion chosen by composition, designed entrances AND exits, one Lenis+ScrollTrigger controller, full motion
  test matrix (fast/slow/reverse/interrupt/resize/anchors/touch/reduced). Independent design-critic before calling it done.
- **Images reveal on scroll (Alex, 2026-10-09):** all photos slide in / open with scroll-tied, staggered, hard-edged
  reveals (clip/inset, directional slides) so each section assembles itself, then holds. No blur, no default fades, no zooms.
- **Tools (Alex, 2026-10-09): "take whatever you need and make it beautiful".** Use the installed external skills
  (frontend-design, impeccable, taste-skill, ui-ux-pro-max, emil-*, gsap-skills, scrollcraft) + Open Design craft guides
  (local: AppData\Local\Programs\Open Design\resources\open-design\craft — animation-discipline, typography-hierarchy-
  editorial, anti-ai-slop) for V4 polish. **genjutsu:cast** (motion/micro-interactions/wow) requested by Alex for the
  motion pass. Design-critic uses the mg-styles-15 jury rubric (scores 1–10, ≥1 wow fix, AI-template = critical). Still: no paid services, design_dna and Alex's rules win, no brand-imitation presets.
- **Jarvis memory (2026-10-09):** repo https://github.com/Sigovs/DUPONT (PUBLIC — Alex's choice; media ignored).
  Jarvis reads PROJECT.md, BRIEF.md, CLAUDE.md, docs/*.md, research/*.md from git HEAD. Keep PROJECT.md,
  docs/DECISIONS.md and docs/LESSONS.md current (≤6000 chars each) and commit + push after each major decision.
  **Repo carries ONLY the current version (V4) + memory docs/brief/data** — older versions stay local (.gitignore).
- **US map: ONCE per page (Alex, 2026-10-09)** — V4 used it ~4 times. Only in About + Locations; no map crops in footer
  cards, no map silhouettes as decoration/backgrounds elsewhere.
- **Home inventory reference authorised by Alex (2026-10-09):** the "Available Now." section of his build
  https://sigovs.github.io/robb-francis-v2/v3.html — pinned scene, horizontal scroll-driven card rail, focused card
  larger/lit, neighbours dimmed. Behaviour + layout only; no content/assets/data from that project.
- **INSPIRATION/ (Alex, 2026-10-09):** use it for LAYOUT, COMPOSITION, visual rhythm and pacing of sections — not for
  its pictures (AI-generated, never used/imitated as photos).
- **V4 BUILD AUTHORISED (2026-10-09): stop iterating storyboards — build the complete functional prototype in
  site_v1/v4/.** Storyboard = working foundation, not locked. All sections, fullscreen scroll-driven scenes, GSAP
  ScrollTrigger, directional type, seamless transitions. Car assets independently replaceable; don't improve temp masks
  or resolution (Alex supplies finals). Don't ask approval per frame/section — decide and keep building. Deliver working
  browser prototype + functional nav + full-page scroll recording.
- **V4 refinement (2026-10-09):** F1 promising, NOT final. Three front-facing cars: Ferrari + red Ford GT (centre,
  slightly forward) + **Porsche (replaces 458 Speciale)**; depth via overlap, unequal sizes, cars higher and more
  present, less dead space between type and cars, type + cars = ONE composition. Headline "THE REGISTRY. SELECTED."
  competes with the cars — refine hierarchy. Ivory hero = approved working colour direction. Choreography: pinned; all
  three advance, scale/relationships evolve, side cars leave the viewport, centre car approaches and exits, Collection
  revealed; text slides directionally. **F3/F4/F5 rejected — rethink**: no floating squares/cards/miniature photos, no
  empty transitional screens; Collection = large integrated photography, asymmetry, cinematic crops, not white plates on
  graphite cards. Temporary cut-outs only — Alex will supply final cut-outs; each car an independently replaceable layer.
  Deliverable: F1–F5 1920×1080 + contact sheet; no animation, no rest-of-site until he reviews.
- **TEST FINAL static frames reviewed (Alex, 2026-10-09):** almost all REJECTED as garbage — hero S1–S4, the six-car
  white-cyc Registry stage, bench, Locations, Voice, Journal. Kept FOR NOW (not approved): 08 "Visit a Select showroom"
  (3/10, unfinished), 05 "Beyond the drive" (1/10 — must become a STICKY IMAGE with the column scrolling past), 04 Sell
  (parked). Lesson: never resume from an on-disk storyboard without reconciling it with the latest feedback. Next: HERO ONLY.
- **TEST FINAL hero direction (Alex, 2026-10-09):** TEST FINAL is its own version — never build it from V4. Alex likes how
  his own Prestige, Vegas, Czinger and Pagani builds were done (dark, full-bleed, cinematic, editorial type over the photo,
  chapter index) — the ivory cut-out trio "has nothing in common" with them (moved to `_rejected/hero-trio-ivory/`).
  Hero photography = dark close-ups (his choice). `INSPIRATION/` (AI boards) = LAYOUT, COMPOSITION and VISUAL MOOD only,
  never the pictures. Inventory scene later: https://sigovs.github.io/robb-francis-v2/v3.html "turned out well".
  Chapter transitions = Czinger-style ANGLED slide-in/slide-out (slanted clip-path, scrubbed), not vertical rises.
  Chapter TEXT stays in ONE constant slot on every chapter — never jumps between positions; photos are re-framed to it.
  Text enters as a staircase slide-in from the side. "Boring" = Prestige clone without an idea. Alex chose hero concept
  "Every detail, one registry": dark macro of a listed car → red slanted blade (the logo's "|") → the same listing's
  whole car in a slanted panel + plate. Motion variant C chosen: the macro shrinks and flies to its real spot on the car,
  then the blade cuts to the full photo. 458 front-3/4 in a slanted half-panel = 1/10 (looks like a listing card).
- **TEST FINAL autonomous production (Alex, 2026-10-09):** full site in `_____TEST FINAL/site/` (module shell:
  `site/BUILD-BRIEF.md`, one Lenis+ScrollTrigger core, sections in `site/sections/NN-*`, `_build/gen.py`). Alex's brief:
  temporary car cut-outs allowed (final cut-outs supplied later), NO hard white studio rectangles → whole cars are
  cut-outs on the dark ground; details stay low-key photos. Bodoni Moda display pinned to opsz 18 (auto opsz splits
  letters at display size). Critic rounds 4 → 5 → 6 → 6.5 → 7/10 (r5, live). Published by Alex's decision (public,
  2026-10-09): https://sigovs.github.io/DUPONT/_____TEST%20FINAL/site/index.html — .gitignore opens only
  `_____TEST FINAL/site/` + its media. Asset paths must be relative ({P}), never root-absolute (Pages sub-path).
  No script may move the scroll position (no snap/idle-commit): text entrances are time-based past a threshold.
  Remaining limits are assets: final cut-outs, showroom photography, verified reviews, service imagery.
- **Judge the SEQUENCE, never the single frame (Alex, 2026-10-09):** every scene shares one grid, rhythm and visual row —
  same margins/text slot/floor line/focal line/blade angle; images chosen and cropped for how they sit next to their
  neighbours. Always review a left-to-right filmstrip of all holds + transitions, not isolated screenshots.
- **V4 (2026-10-09) — `site_v1/v4/`, completely separate; V1/V2/Head-On/Step Back untouched.** Forge interaction principles.
  HERO: exactly THREE front-facing exotic cars TOGETHER in one composition; on scroll they move toward the viewer, grow
  and exit the frame, revealing the next fullscreen scene. No slideshow/image swap/symmetrical wipe. Whole homepage:
  fullscreen scroll-driven sections, pinned scenes, images moving independently, large photo panels travelling
  vertically, directional text, choreographed transitions, distinct compositions. Sections: Hero, Collection, About +
  Locations (SoCal/Naples/Miami), Sell Your Car, Services (Insurance/Service/PPF), Reviews, Instagram, Locations footer.
  Colours #AC1D28 / #303137 + charcoal, metallic silver, soft ivory; no flat pure black. **Storyboard (hero + transition
  into next section) first, inside site_v1/v4/; no code/GSAP until Alex approves.**
- **STEP BACK STORYBOARD REJECTED ENTIRELY (2026-10-09):** "rearranged inventory photographs, not a premium automotive
  digital experience" — the repeated mistake is elaborate transitions on visually ordinary layouts. No coding, animation
  planning or detailed technical QA. Visual design first. Root cause found: Forge rests on commissioned low-key
  photography; our downloaded dR photos are 124/146 bright white-cyc (direction/forge-analysis/ANALYSIS.md).
- **Head-On hero REJECTED (2026-10-08):** repeated centred frontal cars plus a symmetrical centreline-seam wipe slideshow.
  New direction is Forge-level choreography (principles, not artefact): `direction/hero-storyboard/STORYBOARD.md` ("Step back",
  C1 macro → C2 Ford GT peak → C3 daylight → C4 ledger → Collection). Brand: Deep Red #AC1D28 + Graphite #303137, no #000.
- **HEAD-ON REJECTED (2026-10-09) — preserved in prototype/hero-forge/, not developed further.** No repetitive centred
  frontal cars, no symmetrical wipe slideshow. New hero: fullscreen 100vh chapters where ENTIRE COMPOSITIONS transform
  (cars move/overlap/enter/leave; typography participates; mixed scales/angles/crops/details/negative space; every
  stage a genuinely different composition), natural transition into a fullscreen Collection section. Forge = primary
  reference (live site + vault recordings) — storytelling approach, never branding/layout.
  **Colours mandatory: Deep Red #AC1D28, Graphite #303137**; support: charcoal, warm near-black, metallic silver, soft
  ivory. **No pure #000000 backgrounds.** Storyboard of 3–4 desktop compositions (1920×1080) + how each transforms
  into the next BEFORE any code; AD → designer → motion only after Alex approves. No GSAP/prototype before approval.
- **TEST FINAL rebuild (Alex, 2026-10-08):** new separate implementation in `_____TEST FINAL/` (BRIEF-REBUILD.md: 8
  full-screen scenes, red #AC1D28 + graphite #303137). Take the **construction logic of Czinger Miami + Prestige**
  (structure only — see `_____TEST FINAL/STRUCTURE-REFS.md`; authorised cross-project use, no assets/copy/devices).
  Same agents/workflow. No fal.ai. New images allowed from dupontregistry.com + facebook.com/dupontregistry.
  Phase 1 = AD summary + storyboard + static frames, then STOP for Alex's approval.
- **COLOUR REFERENCE (Alex, 2026-10-08):** westcoastexoticcars.com is now the WORKING COLOUR reference for "current colour
  scheme… keep red… dark concept" (pending client confirmation) — colour ONLY: red accent, dark neutrals, light/dark
  contrast. Its layout, typography and design system are still NOT references (supersedes the earlier blanket ban for colour
  only). Apply to the Forge hero concept; no full redesign for colour; V1/V2 untouched.
- **NEW HERO DIRECTION (2026-10-08) — A/B/C dropped.** Forge Automotive = PRIMARY motion & composition reference
  (chapter-like scroll storytelling, strong static typography, image-led motion, premium pacing, deliberate transitions,
  cinematic first impression) — structure only, never copied. Original Select hero from real dR photos, **frontal car
  images as the main visual language**: one car → another → another, revealed in a controlled sequence; cars monumental
  and curated; type stable and editorial. Brief in view (national brand, unified inventory, three showrooms); red accent.
  No blur, fake light tricks, awkward background extensions, generic carousel, single-Porsche scene. Must clearly
  outperform V1/V2. Deliverable: 2–3 key frames at 1920×1080 first; if strong, implement the scroll animation.
  Frontal shots must read at large scale, have strong symmetry, look expensive, and differ in character — three cars,
  three roles (e.g. aggressive/sculptural · clean/elegant · iconic/exotic) so the hero develops emotionally.
- **New AD phase (2026-10-08):** three distinctly different static HERO concepts at 1920×1080 (real photos, real logo,
  nav, type, CTA) for visual review. No motion implementation, no full site, no V3 until Alex selects. Not the dR
  marketplace hero, not Lights On/918, no generic dealer hero/carousel/random full-screen photo. Locations untouched.
  **Marshall Goldman is NOT a design reference.**
- **CREATIVE RESET (2026-10-08): Alex rejected BOTH V1 and V2** — fundamental issues in concept, layout, composition,
  visual identity and design quality. Both prototypes FROZEN as-is (site/, site/v2/); all research, assets, inventory and
  provenance preserved. No polishing, no V3, no autonomous sprint, no global Design DNA rewrite. Next phase = visual
  art-direction exploration from the original client brief, real visual references and original compositions.
  **No frontend implementation until Alex approves a visual direction.** Wait for his instructions.
- **V1 FROZEN (2026-10-08)** — not approved, not rejected; Gate 5 pending Alex's visual review. V2 (`site/v2/`) finishes
  independently. Then a side-by-side V1 vs V2 comparison (hero, full pages, motion recordings). No automatic merge.
  Final design_dna gates only after Alex selects and the chosen version is finalised. Locations unchanged.
- **Hero direction set by Alex (2026-10-08):** scroll-driven cinematic hero — real cars slide into/out of art-directed
  tableaux (sides, overlap, layering), type slides into editorial positions (sometimes opposite direction) then holds;
  pinned GSAP scrub; full stills (pin-stops); several compositions; seamless handover. NOT a scroll carousel. No blur,
  vignettes, random zooms, cheap fades. Order: art-director shot list + choreography → designer → motion-designer.
- **Two faces only (Alex, 2026-10-09): Gloock (display) + Inter (text).** No third face (Figtree, Boldonse, Bodoni,
  Manrope all removed). Self-hosted in site_v1/v4/assets/fonts.
- **Type roles (Alex, 2026-10-09): one role = one setting, site-wide (system, not per-section).** kicker = Inter 400
  14 sentence case (e.g. "The Collection"); sub-line = Inter 600 13 CAPS +.01em (e.g. "Five of 48 · prices and miles…",
  "Every car here was picked by a person."). Defined in the TYPE ROLES block of v4.css; new sections reuse them.
- **Chapter line (Alex, 2026-10-09): type never crowds the header.** On the 1920×1080 stage a section's first line of
  type (kicker / eyebrow baseline) sits at stage y ≥ 196 (`--chapter-line` in v4.css); the header band ends ~110, so
  there is always ≥ 85 stage px of clear air under it. Applies to every section and every new mockup we build.
  Mirror rule at the bottom: the lowest element of a section (button, card link) keeps ≥ 80 stage px above the
  screen's bottom edge (`--floor-air`), checked at short viewports too (e.g. 1740×944).
- **Pin-stop (Alex, 2026-10-08): use pin stops — every text must be readable.** In any pinned/scrubbed sequence the text
  holds completely still (pinned, fully opaque, no motion) for a real dwell long enough to read it before anything moves on.
  No text that is only legible mid-transition; no text passing by while the scroll keeps travelling.
- **Hero REJECTED (2026-10-08):** the SVJ dark-studio hero (dR's own marketing frame) reads as a reproduction of
  dR's marketplace hero. New hero concept required — 2–3 structurally different concepts, Alex chooses before build.
  Not "a different photograph in the same template". 918 peak and Locations stay unchanged.
- **REJECTED (2026-10-08): blurred/feathered photo edges, dark vignettes, artificial shadows at image boundaries, dark
  overlays hiding image integration.** Photos stay clean, sharp, naturally lit. If an effect can't be seamless with the
  photography, simplify the effect — never degrade the image. Design DNA outranks the technical effect. Peak = v1 sharp
  presentation; signature motion revisited later if needed.
- **NO PAID SERVICES (2026-10-08):** no fal.ai or any paid image/video generation, paid API or credit-consuming tool without
  Alex's explicit approval — ask first. Use client photography, local assets, CSS, GSAP, free/local tools. Lights On is a
  frontend technique, never generated video.
- **Project isolation (2026-10-08):** global design knowledge (TASTE, skills, rules, vault judgements, gate lessons) is reusable;
  other clients' research, inventory, photos, concepts, client info and project decisions are NOT — unless Alex authorises.
  Every fact/asset must trace to the duPont REGISTRY ecosystem. Audit: research/ISOLATION-AUDIT.md.
- **Lights On approved as creative direction, NOT as final visual execution (2026-10-08)** — direction/ART-DIRECTION.md
  governs. Build the 918 signature sequence first and show Alex the browser render before the rest of the homepage.
- **Peak provisionally approved (2026-10-08)** — refine at final QA, not now. Build full homepage + map + SRP + responsive,
  then design-critic + anti-patterns, then fix the top issues. Keep moving; ask Alex only for decisions that would change the concept.
- Don't pause for noncritical missing contact details — verified facts or clearly identified placeholders.
- **Red (2026-10-08):** no Select-specific red exists (measured: Live/auction #C10E34 / #E4002B / #7A0822). Alex: open to a
  refresh — red definitely stays, dark concept liked. Art-director may refine the red; derivation stated (color I5).
- **Logo:** the vector "duPont REGISTRY | SELECT" lockup from research/out-of-scope/west-coast/ MAY be used — logo file only.
- **Photography:** real listing photos (studio/daylight, ≤1920px) + the two dark duPont REGISTRY marketing frames
  (assets/source/_dr-cms-marketing-not-inventory/) approved for the hero/cinematic layer; rights origin unknown — private prototype only.
- **West Coast Exotics website is not a reference (2026-10-08)** — don't analyse it or borrow its identity/copy/imagery.
  West Coast stays as a location: three locations — West Coast, Miami, Naples.
- **Reference analysis comes from our design vault** (`design_dna/vault`), not from crawling third-party dealer sites.
  CMC = Chicago Motor Cars (https://www.chicagomotorcars.com/) and Marshall Goldman are cited by the client only as
  footer location-card structure; they enter the vault via vault-curator, then art-director reads them from there.
- Client: keep red as a key accent; dark concept approved; liked the previous iBuy map/locations concept;
  footer location cards may borrow structure from CMC and Marshall Goldman. No "Shop" nav item. No Year filter on SRP.
- Photography: dupontregistry.com is the primary, client-authorised source — private presentation use only.
- **Build stage 1 (2026-10-08, designer):** Alex asked for the 918 "Lights On" peak ALONE first (`site/peak.html`), render and
  stop for review before hero/SRP/map/footer. Shared layer: `site/assets/css/tokens.css`, `base.css`, `js/site.js`.
  I10 type proof run → Encode Sans Expanded kept over Unbounded. Ink over the light re-solves per pixel
  (`mix-blend-mode: difference` on ink) instead of a class swap. Frames registered on the cyc seam (data-reg, source px).
  QA via Playwright (true 1920 CSS viewport) — the Chrome MCP window is zoomed to 1536 CSS px on this machine.
- **Alex, 2026-10-08 (binding, site-wide):** NO blurred / feathered / vignetted / masked photo edges — photos are sharp,
  unaltered rectangles (v2 soft-light peak REJECTED; peak reverted to v1 and frozen). NO paid services or generated imagery.
  PIN STOPS: every pinned text beat holds still ≥40–60vh (peak: 4 stops × 60vh, verified pixel-identical).
  Hero = PLACEHOLDER going back to art-director (isolated: `<section class="hero">` + hero.css + hero-field.css).
- Full build: index.html + inventory.html are GENERATED by `site/_build/gen.py` from shared partials + assets/data/inventory.js
  (itself generated from data/inventory.json). Edit partials there, or hand-edit both pages consistently.
- **Hero "The Floor" built (2026-10-08, designer, awaiting Alex):** HERO-CONCEPTS.md implemented — `<section class="hf">` +
  hero.css + js/hero.js (hero-field.css deleted, SVJ frame off the homepage). Pin 255vh (stops 40vh — Alex's ≥40vh rule beats
  the file's 35), F = y 788 at 1920 (seam registration), overlaps = 6% of the back plate (file's 48px would cut F430 nose /
  ZR1 tail). Hang's opening frame (header + 458 + 765LT) lives in the hero; `.lit--cont` holds the rest. QA: site/_qa/hero/.
- **Hero "Head-On" static structure (2026-10-08, designer → motion-designer next):** `prototype/hero-forge/` (index.html
  GENERATED by `_build/gen.py`; QA `_build/qa.mjs` + `qa_contrast.py`, renders in `_qa/`). The showroom index is fixed top-left
  under the logo (the only band clear of every car top and rail). Chapter type sits in fixed slots, with one set visible per
  stop and none during seams. `[data-whole]` lines appear only when wholly uncovered. Frames ≤16:10 drop the bumper line to
  0.818H. Frames ≤3:2 end the sheets at a hard bottom horizon, with the type on night. All colour lives in
  `assets/css/tokens.css` (measured WCE palette).
- **FIX-DIRECTION pass 1 (2026-10-08, designer, V1 only — site/v2 belongs to another designer):** hang re-hung by seam rows
  (L|S → S|M → M|XS, GT3 out), More-in-SoCal = one line, map panels lead with one plate (sizing only), Services sentence
  section, order Map → Services → Voices → Sell → footer, footer map-crop marks, Voices 1+2 mosaic. Hero off-stage elements are
  visibility:hidden until their entrance (A1 measured them otherwise). Gates: site/.gates/ (G1, G4 pass; G2/G3/hero need humans).
- **V4 motion pass (2026-10-09, motion-designer):** chapters after the Approach ARRIVE AS SHEETS over the held previous
  chapter (which drifts up slower — two planes) — no scroll-away seams, no header grounds except the footer. Headlines =
  whole lines rising in their own mask (+ small drift); horizontal slides through a clip are BANNED (half-cut words, Alex's
  "NG A CAR"). Photos open with hard-edged clip reveals from the side they belong to. Collection type rises in the Ford's
  wake. Hero arrival on load (1.9s, killed by scroll). QA: `_qa/motion-qa.cjs`, `final-shots.cjs`, `record2.cjs` (fake clock).
  Fix round 1: T3 = 170vh with a 30vh text-free F4 stop; Ford power2.inOut per leg; intro cars = clip+translate (never
  opacity on overlapping bodies). Round 2: header VISIBLE through pinned scenes, retracts only in the footer / on the SRP;
  intro = shadows land, cars descend in a top-down clip; GSAP-moved buttons carry no CSS transform transition.
- **V4 build (2026-10-09, designer):** `site_v1/v4/` = working prototype (index + inventory), generated by `site_v1/v4/_build/gen.py`
  (+ `prep_assets.py`). ONE asset map `site_v1/v4/assets/js/v4-assets.js` (car body/shadow anchor + W per frame; scene crops) —
  documented in `site_v1/v4/ASSETS.md`. Pinned stage ≥1280px (1920×1080 stage units, `--u/--sl/--st`); <1280 = authored flow, no pins.
  Order: Approach (hero→Wake→Collection) · Available-now rail (Robb Francis v3 behaviour, structure only) · About+Locations
  (V1 map ported — the ONLY map on the page) · Sell · Services 3-panel band + Finance · Reviews DEMO · Instagram DEMO · Showrooms.
  Temp shadows = plates re-encoded black+alpha (multiply breaks inside transformed groups). Text holds ≥40vh; entrances run in seams.
- **V4 fix round 1 (2026-10-09, designer — layout/visual; motion-designer follows):** map lamps placed on the SIMPLIFIED
  land in gen.py (true lon/lat lands in the sea on the 6 % drawing; shared us-path.json untouched), verified isPointInFill at
  5 widths. Locations headline = "Three showrooms." (once), map clear of it. No red underlines on dark; red = action + accent
  words on ivory only. Rail = no card chrome, floor-line rhythm (focus 720×480, neighbours 0.58, plate ink ≥0.66 ⇒ ≥5.3:1),
  one link per car + one section CTA, pin 400vh. Sell = ivory type left + dark DBS seat close-up right (under the header band).
  Services = Service dominant 2fr + two 1fr, two-line title slots. "To confirm" = dagger + one legend line per section.
- **V4 fix round 2 (2026-10-09, designer):** rail moved onto the IVORY studio floor with temporary non-AI cut-outs
  (storyboard pipeline via _build/rail_cutout.py + rail_assets.py): five SoCal-cyc side profiles — 918, 458 Speciale, 765LT,
  Speedster, GT2 RS (617636). White cars key out with the cyc (Pista, Revuelto dropped); daylight frames stay in inventory.html.
  Gauges = original 1:1 window slid 80 px right (x 80–1140, y 200–1280). Daggers live on description lines, never on display
  type. Any header ground carries a 1px hairline; footer eyebrow clears the header band by ≥ 40 px. Closing bookend
  (#close, before the footer): F430 / Ford GT / 911 Sport Classic from the rear (frame 04 each, _build/rear_cutout.py),
  "See them in person." + one CTA; hooks V4.tl.close, [data-close-car], [data-close-text].

