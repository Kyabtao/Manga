# THREADBORN — सुत्रजात

A full-colour **webtoon manga**, written chapter by chapter, page by page, with images — designed
from the first page to become a **trading card game** once the cast passes 500 chapters.

> This is a **from-scratch rewrite.** The earlier AI-generated site (analysed in
> [`ringbound-era-analysis.md`](ringbound-era-analysis.md)) was scrapped: its 120 "chapters" were one
> five-scene template with names swapped in. This repo builds the story properly.

**Format:** webtoon, vertical scroll, full colour · **Languages:** English; Hindi (Devanagari) through Ch. 012 p003 — **English-only from Ch. 012 p004 by user instruction** (AUDIT R13.22; bilingual catalog retained as shipped)

---

# 📍 CURRENT POSITION — READ THIS FIRST

> **If you are a new chat / new session, start here.** This block is the single source of truth for
> where the project stands and what to do next. **Update it every time you finish a page.**

| Field | Value |
|---|---|
| **Series** | THREADBORN (सुत्रजात) |
| **Branch** | `arena/f16af23b-manga` (the only branch we work on — each Arena session gets a fresh one; keep this field current) |
| **Chapter in progress** | **Ch. 015 — *The Spring Term* — Pages 001-007 DONE** (EN + cast + world + art, READ-verified) · Pages 008-010 not started · Ch. 001-014 COMPLETE (140 pages)
| **Pages completed** | **139 pages total in canon** — Ch. 001-013 complete (130) + Ch. 014 pp. 001-009. Ch. 014 so far: the year-knot read, the keeper's line on the school's books, the thin delivery re-tagged, thirty-nine unbroken seasons, the tag's reading — **a hold mark, tied from inside by a hand that is not theirs: the thin week was a shield** — the shape of the silence entered with the window kept open on purpose and a faceless hand maintaining its hold in public: **let him** — the winter's first open lesson in machine grammar, the Office's courtesy form answered by symmetry, a dusk with nobody at the board: **note the absence** — the Office's hours posted overnight with one night shift uncounted, the till opened as the school's purse, a fold tested in public: **still folded** — a night watch kept for an hour the basin may not enter, one knot left at the sill, one answered at dawn: **answer in kind** — a demand sent up the stair that came back a disavowal, turned into a blind protection: **whoever keeps it** — the hour's keeper admitted through the door at last, **the chapter's ONE chain-stop spent on the threshold**, one folded sheet left on the counter: **read it at dawn** — at dawn the sheet read aloud, the shortage proved a redistribution, the paper returned up the stair already read, and the year closed whole: **give it back read** — then spring: the thaw, the till's fuel column closed, the school's term posted in the open air, the purse read aloud in the street against the first accusation, a sealed charter at dusk offering to own the school: **choose the owner** — then the charter read in full, answered by a school that split it (the grammar accepted, the count refused), a first schedule that needs a name the school does not have: **write the name** — then the charter withdrawn to a licence with the money taken out, the school teaching the term in the street for nothing, a border-fine clause that forbids the count: **teach it anyway** — then the licence declined in four knots and nailed back up, the Office licensing teachers one leaf at a time, one of the school's own women taking it while the register counts her anyway: **count her too** — then the Office's first coin paid into the basin with no debt against it, eleven children's names written into an Office roll, the register keeping its own copy: **enter the eleven** — then the coin with nowhere to go spent on the two children the Office will not name, the quarter paying a wage from a cracked bowl, an audit notice nailed at dawn: **pay for the two** — then the count on the step, the two written down as taught unlawfully, the seal bought out with two children's presence, and the register reading the school's own crime aloud: **record the two** · all agent-read; human art queue retains authority
| **NEXT page to build** | **Ch. 015 Page 008** — the withdrawal and the offer: the seal goes on the day named, the unsealed term begins and the column balances with no Office line — and at dusk a second licence arrives, addressed to the school this time, with money on it. English-only. Chain-stop ONE, unspent.
| **NEXT art to fix** | **Human art queue (§R12.4) — the verifying authority; agent reads feed it, they do not close it.** Fresh-from-canon, in order: (1) **Ch. 013 pp. 001–010** — all 10 agent-read CORRECT with recorded soft flags (AUDIT §R13.30–§R13.40); flagged residuals: Ira cheek shading in p008 P3–P4, pseudo-script squiggles throughout (illegible class), p003 assembled from verified parts (ratio 2.59, off-house); (2) **the R13.31 fix wave** — 9 re-rendered pages verified, residuals logged in §R13.31 (p010 ear-drift, p005 crowd-Kessa, 848×1264 off-house class); (3) older soft flags on ch012 p007 (8.7% flat-band advisory). Ranking tool: `python3 tools/art_screen.py --rank`. **Every new page gets its image built and screened as part of the page — never left for later.** |
| **Open PR** | **[Kyabtao/Manga#8](https://github.com/Kyabtao/Manga/pull/8)** (this branch — Ch. 015 pp. 001–002). PR #1–#7 merged into `main`; #8 open from this branch. |
| **Character art** | **All 10 model sheets are 8-panel** — `series-bible/05-character-art-spec.md` (front · side · back · face · detail · hands · kit · action), each with an art page on the site. **Page-art rebuild:** Ch. 001 001–010 and Ch. 002 001–006 are the earlier runs' work. **All 147 pages have been agent-read with verdicts on record (AUDIT.md §R13.29–§R15.7); recorded defects were re-rendered/re-edited and re-verified in the R13.31 fix wave and the per-page gates since. The human art queue (§R12.4) remains the verifying authority and stays open — agent reads feed it, they do not close it.** **No page may be called verified except by a reader who can see it, named in the record** — `style-guide.md` now says so, and `tools/art_screen.py` does the mechanical half (shape · weight · dead bands · palette ranking; panel count advisory only). |

### Next-page brief (Chapter 015 · Page 008)

**Page 007 is written.** Read it before starting. It ended with a brass earring dropping into the wage
bowl, the assessor's grey sleeve leaving the frame, and the school's own crime written twice in the
Office's own words on the same page as its own register. *"Record the two."*

Page 008 pays the price and receives the second offer, and it has three jobs.

1. **The seal is withdrawn on the day named, courteously.** The assessor comes back — same board, same
   errand-boy, no cart — with a withdrawal slip and the term's final wage, and she says the thing plainly:
   the class is unsealed from this hour, the nine are unsealed with it, and the wage stops here. She is
   sorry, and she does not apologise, and she asks after a child's slate on the way out. Do not let anyone
   in the street be cruel to her; the quarter understands exactly what she is.
2. **The unsealed term begins the same afternoon and the column balances with no Office line in it.**
   All eleven taught by the four unsealed women and the licensed woman teaching unsealed beside them, the
   bowl paying her, and Kessa ruling the first column since the terms with no Office figure anywhere in
   it — and the column *balances*. This is the chapter's quiet triumph and it must be played as arithmetic
   and labour, not as a victory speech: benches, slates, chalk, a woman teaching without a seal, three
   feet away from where she taught with one.
3. **At dusk the second licence arrives — addressed to the school.** After the refusal, the audit and the
   withdrawal, the Office changes its instrument: a licence for *the school*, not the women, with money
   attached this time — benches, slates, chalk, oil, a wage for a teacher — and the same border-fine
   condition in the same dry knots under the same seal: no count in any other grammar. It is a better
   offer than the first one and it is the same purchase. Nandi reads it twice at the window and says the
   page's last line: *They have learned the shape of us. That is the frightening part.* Do not resolve.
   Smallest caption: *Licence the school.*

Carry in: **chain-stop ONE, unspent**; mother off-panel, thread quiet; Loom absent; three entered hands
unnamed; the grey clerk never named, never faced, not on the page; the snow-heavy figure absent and the
sill's knots untouched; Rekhak's paper folded, unopened; the school's blank name-space still visible
whenever the book is; the oil-cord at THREE knots; the bowl on the table with brass in it; the school's
column carrying; the assessor now a recurring courtesy. Tone: the price paid in full, one honest column,
and a machine that improves its offer instead of repeating its mistake. Imperative ladder run: *Licence
the school.* English-only (R13.22).

### Chapter 012 — COMPLETE

### Chapter 011 — CLOSED

*The Fourth Step* is complete on every track: 10 pages (EN + Hindi), 10 cast files with full card
lines on every entry, world files grown in step (+45 glossary terms, +9 locations), 10 images built
and screened with their pages (all **UNREAD** — human queue), and `chapter-summary.md`. The chapter's
ONE chain-stop was **spent** on Page 010: the Loom's last knot, pledged unnamed in the Freedom Year,
tied into the count-cord — *"Count not taken."* See AUDIT §R13.8–§R13.16 and the chapter close-out for
the full record.

**Chapter 012 — *The Whole Roll* — is complete** (12 pages); its close-out lives in
`chapter-012/chapter-summary.md` and AUDIT §R13.17–§R13.31. The live brief is the Chapter 015 Page 008 section
above. Beyond the current page, the standing queue is the human art queue (§R12.4), then the twelve
over-ratio pages (the last agent-watchable item, warnings only).

### Superseded brief (Chapter 011 · Page 010 — the finale) — kept for reference

The brief page 010 was built from: **the spending decision** (the chapter's ONE chain-stop — drawer
open, object shown, named, spent or refused); **the roll-call at morning** (the twenty-two cannot
answer names; the Office's answer is roll-call by thread); and **the close** — smallest possible
image. **Built as Page 010; the chapter closed; see §R13.16 and `chapters/chapter-011/chapter-summary.md`.**

### Format decisions (user-confirmed — do not relitigate)
- Fresh world (NOT the old Aetherra) · webtoon full colour · vertical strip · English + Hindi through Ch. 012 p003; **English-only from Ch. 012 p004 by user instruction** (AUDIT R13.22).

---

# 🔁 HOW TO RESUME IN A NEW CHAT (step by step)

1. Read this README (especially **CURRENT POSITION**).
2. Read the canon: `series-bible/00-overview.md`, `02-power-system.md`, `style-guide.md`.
3. Read the previous page's script + its `characters/` and `other/` notes so continuity holds
   (e.g. `chapters/chapter-001/story/page-002.md`).
4. Build the **next page** using the Workflow below.
5. **Update CURRENT POSITION** above (pages completed + next-page brief).
6. Commit to the session branch named in CURRENT POSITION, push, and open/refresh the PR (see Git rules).

### Git rules
- Work only on the branch named in **CURRENT POSITION** (each Arena session gets a fresh
  `arena/…-manga` branch; update the field when it changes). Commit, then
  `git push origin <that branch>`.
- One PR per branch. A merged PR does not follow a new branch: when the session branch changes, open a
  new PR from it ([PR #6](https://github.com/Kyabtao/Manga/pull/6) is open from this branch; PR #1–#5
  are merged). After
  pushing, the open PR updates automatically — do **not** open a second PR from the same branch.
- If the local clone looks fresh (HEAD at "Initial commit", files untracked), that is expected in a
  new sandbox: `git add -A && git commit && git push` and the PR will pick everything up.

---

# 📖 STORY SO FAR (one line per page)

- **Page 001** — At the Unspooling, humankin thread-mender **Ira Sutar** draws **no thread**; the hook
  reveals an old surgical **stitch** sewn across her empty palm.
- **Page 002** — Kessa the Kshudra debt-appraiser reads Ira's palm: **zero debt**. Thesis lands:
  *"You're the only dry thing in the flood. That is not a defect. That is a price."* Hook: *"Who sewed you?"*
- **Page 003** — Kessa explains what a stitch *is* (a door nailed shut before it could open — Ira's
  thread was **hidden**, not missing) but never *who* sewed it. Then the market goes cold: **Rekhak
  Vahni**, Ash Council Debt-Reckoner, descends the Council Stair hunting "a hole" in the ledger — the
  girl the Court recorded but the Council never registered. Hook: he asks for **Ira Sutar** by name.
- **Page 004** — Ira's first words to an official are a negotiation. Rekhak's two-column invitation:
  climb at the third bell, or be **struck from the ledger** entirely. Kessa forbids the climb and sells
  her ash-ink in the same breath — *borrowed lines* so the debtless girl can pass as a debtor. On the
  stair Ira asks the one question Sight cannot read — *"What do you owe, Reckoner?"* — and his
  counting-chain stops: *"The one ledger I am not permitted to open. My own."*
- **Page 005** — The third-bell climb: first panel in the series with **no ash**. In the Reckoning
  Office waits **Patra**, a Preta broker for an unnamed principal — shadow falling toward the light,
  face and name that don't hold. The offer: three blank lines (Name. Kind. Thread.) — *existence as
  payment* — for one hour of Ira's palm under commissioned Sight. Hook: *"He doesn't want the door
  opened. He wants to be certain it stays closed."* Rekhak: silent, chain running, neck-line past the
  jaw overnight.
- **Page 006** — Ira negotiates like a mender (*nothing gets sewn till I've seen the tear*): three terms
  — Kessa as witness, the basin as ground, one true question. Patra accepts too easily and answers the
  question with a material: *thread that has never been pulled* — then the drip: *whoever sewed you was
  **lending**.* Rekhak spends his first word in two pages — *"Don't."* — chain still running. Patra's
  first real smile: *"Oh good. He's invested."*
- **Page 007** — The deal comes home: Kessa appraises it and names it — *not a mending, a **sealing***
  (canon vocabulary from this page on) — with a half-second eyeline to her lockbox at the word
  *unpulled*. She ties sixty hour-knots round Ira's wrist (*"my knots don't ask permission to end"*) and
  names her price: one true thing about Ira's mother. The girl who owed nothing sleeps owing her first
  debt.
- **Page 008** — The hour: Rekhak **kneels** (the Council does not kneel) and spends the commissioned
  Sight on Ira's palm. What he sees is not a door but a **fold** — her thread folded inward, pressed,
  bundled, *sleeping*, sewn round with shadowless thread. Then the silent second: the Loom's hum stops
  citywide, the Spindle flickers for the first time in four centuries, every threaded soul looks up.
  Hook: *"It moved. Fifteen years it never moved."* Knot count: sixty; the hour not over.
- **Page 009** — Payment and refusal: the form comes back **written** — Name *Ira Sutar*, Kind **Manav**,
  Thread *none* — because the Council's seal cannot hold a Kind it refuses to register. Ira: *"Write it
  true or don't write it."* Patra re-reads the deal: the principal bought an hour, not a signature.
  Rekhak falsifies the audit aloud (*"Nothing more"*) with the chain stopping — his first lie, Ira's
  first shield. Hook: Kessa counts the cut hour-rope: sixty went in, **sixty-one** sit in her palm.
- **Page 010 — FINALE** — On her roof under the turning Loom, Ira re-reads her hand (*not empty —
  packed*), folds her fist over the stitch and vows one word into her knuckles: **"Sleep."** The Page 001
  captions return and are answered: *"That was the first lie anyone told about her."* Late at the Knot &
  Nail, Kessa opens the lockbox: forty years of shadowless cut-end, never asked what it was cut from —
  and its end-knot is the same uncanny whorl as the sixty-first. The hum ends one note lower.
  **END OF CHAPTER ONE.**

**CHAPTER 002 — THE MINUTE THAT OWES (वह मिनट जो ऋणी है)**

- **Ch. 002 · Page 001** — The morning after, three rooms at once: basin gossip turns the silent second
  into a story (*"four hundred of us blinked together"* — the rumour register, kept separate from the
  truth register); up-terrace, every clerk re-stamps last night's records twice, two seals on one page,
  because Council fear *files*. At the Knot & Nail, Ira pays the mother-debt's first instalment
  **early and unasked**: four off-key notes, never words — and Kessa, who keeps no ink, stores them in
  the only ledger she trusts (thumb-rub on the tally-thread) and shuts the stall before noon for the
  first time in four Unspoolings. Hook, up-terrace: Lekh delivers a call-slip to Rekhak's bare desk —
  the hour's audit summoned for re-review — sealed in **crimson wax**: *the Council's wax is grey; this
  slip was not sealed by the Council.* Chain still running at the seal; Chapter 2's one-stop budget
  untouched.
- **Ch. 002 · Page 002** — The dock worker from the alley mend is named **Bhan**, and his left-forearm
  tear re-tears identically with "nothing touched it" — patience, not anger, as the menace register.
  Ira mends him at the shut Knot & Nail doorstep (the mend follows the shutters); mid-mend the fold in
  her palm **lends through the needle unasked** — her first power bleed, and it feels like kindness, so
  she doesn't stop it. No debt, no debt-mark; the only evidence is a faint **whorl-grain** in the
  finished seam (no owner on panel). Kessa performs entirely as architecture: a finger-width shutter
  slit opens at head height, then is closed. Hook: Bhan, rolling his sleeve — *"It doesn't itch
  anymore."* Fray-adjacent marks always itch. Up-terrace, Rekhak walks to the re-review while Lekh
  files the chair-empty minute like a record; the chain-stop budget stays unspent.
- **Ch. 002 · Page 003** — The rumour grows paperwork: the pot-row **blink census** (ink, charcoal, one
  fingernail scratch, three Kshudra knots) is nailed to the list-post — witnesses only, never the event.
  First Council fear enters the market: a **Grey Clerk** descends the Council Stair (daylight warning:
  the pot's steam bends toward the stair) and buys the list with **new-struck Office coin** — minted
  overnight; fear spending faster than procedure. Guthli: *"It's not ours anymore."* Hook, mid-stair: at
  the list's foot, in no market hand, one name added then crossed out in **crimson, dry before the coin
  was counted** — Ira Sutar, the threadless girl who could not have blinked. The principal's paperwork
  counted her among the witnesses, then corrected itself; procedure re-rolls and quickens its step.
- **Ch. 002 · Page 004** — Inside the filing end (first Office interior): the census arrives as a
  **count** ("Names are a count. The category wins."), and Lekh finds the crimson cross-out with **no
  initial** — Rule 9 says an uninitialled cross-out was never made, so the name under it is still on the
  list. His choice: grey file-chit or black flag-chit (flag = audit of the audit). He files broken and
  keeps an off-book **cuff-chit** — the first seed of the basin's trusted up-terrace face. Basin: the
  pot-row's *owned* quiet (a sold rumour nobody dares repeat), Bhan's double shift on the itch-less
  mark, and — pattern broken — the Knot & Nail slit does **not** open at all on day four. Hook: by
  morning the cross-out has initialled itself, crimson and dry, in no clerk's hand. The last three words
  of the page: *He stands up.*
- **Ch. 002 · Page 005** — First single-room page in the series: the **re-review chamber door** (plain,
  unmarked, opens inward, never closed this chapter) is drawn at last. Three nameless auditors read
  Rekhak's falsified audit back to him **by its initials** — every line his hand, his initial, including
  the lie. New canon, harmonised with Ch. 001: a momentary chain-stop is a costless tell; a **held-stop
  oath** (chain stood still first sworn word to last) opens the owner's ledger — a false word under it is
  not a tell but a *deposit*. Demanded at tomorrow's first bell; his one line, first words since Ch. 001:
  *"It always runs."* Hook: the chamber's docket-slate shows the re-review **scheduled one day before his
  audit was filed** — the principal did not react to the lie, the principal *pre-filed* it. Tomorrow's
  first bell has two owners; only one of them is procedure.
- **Ch. 002 · Page 006** — The oath page: Chapter 2's one chain-stop, **spent** on three sentences
  smaller than the truth and entirely true — *"The palm held a fold, not a door. I saw the fold. In the
  palm, I saw nothing else."* The limiting clause does the lying; the chain stays cleanly stopped (no
  deposit), and the auditors' millimetre-flinch is at the size of the truth left over. One-panel basin
  cutaway at the bell: Ira feels nothing, but the Spindle's light doing *nothing* is, after the night it
  flickered, an event. Hook: releasing the oath, the chain starts again and **one link does not** — the
  dark oath-link, readable forever by the basin's one chain-reader; the smallest bill in the building,
  and the only one addressed to a girl who was not in the room. Art canon added: the chamber slate bore
  a dry crimson initial from before the bell — the pre-touch reaches inside the chamber record.

**CHAPTER 003 — THE HAND THAT OPENs (वह हाथ जो खोलता है)**

- **Ch. 003 · Page 001** — Morning of the letter: Kessa opens the lockbox in daylight, the shadowless cut-end on the counter. The reversal: the cutter taught Ira's stitch. The folded letter is a posting order transferring the blink census to the Knot & Nail. Kessa was not asked.
- **Ch. 003 · Pages 002–010** — Rekhak files the census transfer (Kessa refuses to sign). Ira investigates Bhan's nightly openings (ash-grey thread, same gauge). The supply line: one person, forty years. The four notes match *wrongly* through Rekhak's chain. Ira reads the oath-link; Rekhak confesses: "I saw what you are. I lied to protect it." Chain-stop spent. The lockbox grows to seven objects. The stitch moves. Fifth thread at the Council Stair foot. **END OF CHAPTER THREE.**

**CHAPTER 004 — THE WEIGHT OF THREAD (धागे का बोझ)**

- **Ch. 004 · Pages 001–010** — The cutter demonstrates: Ira's stitch reproduced on Bhan's arm. The cutter finishes the lesson, seals the arm permanently, leaves a child's first knot as payment. The stitch opens loop by loop — the old thread unwinds cleanly. The Sutra-mark is visible for the first time: projection type, dormant, braided (two strands: Ira's and the sewer's). The braid leaks into Ira's mending thread. The mark flickers. Seven objects in the lockbox. **END OF CHAPTER FOUR.**

**CHAPTER 005 — THE FIRST PULL (पहला खिंचाव)**

- **Ch. 005 · Pages 001–010** — The Spindle brightens for the second time. Ira's mark opens: braided thread emerges — ash-grey and shadowless, given not borrowed. The blank strand has no Sector, no Kind, no debt. Rekhak Sight-reads the mark ("Older than the current Loom-turn"). Ira mends debtlessly with the braided thread. The Office files the first grey-ink record of her thread. An Inspector recognizes: "Like the Mendery records." The posting order references a Mendery file. Kessa gives Ira a key to the Mendery's back door — her mother's key. Ira enters the archive: hundreds of files. Her mother's file carries crimson: "Sewn shut." And a second line, added later: "The braid will open. The thread will pull. The girl will come." The principal predicted her. **END OF CHAPTER FIVE.**

**CHAPTER 006 — THE MOTHER'S FILE (माँ की फ़ाइल)**

- **Ch. 006 · Pages 001–005** — Ira returns to the Mendery archive with her mother's key. Her mother's file: **Manavkin, braided, projection type, zero debt, bound twenty years, never released** — reason given: *unlicensed*. The back wall holds Kshudra files older than the Council's own records. Ira finds the charter of **The School of the Braided Thread**, founded by **Sutar (M.)** — her mother. Rule three: *the teacher's strand is sewn into the student before the student's first speech.* **Nandi**, the archive's old Kshudra keeper, closes the chapter's first half with the three-part revelation: **the sewer is her mother. The cutter is her mother. The supply line is her mother.** She bound herself, voluntarily, in a binding chair, for twenty years. She left three days ago, to find the principal.
- **Ch. 006 · Pages 006–010** — Ira returns to the basin and works: she pawns the charter to Kessa (lockbox to **eight objects**), mends Bhan at the stall counter with the braid showing whorl-grain in the seam, and hears the four notes **correctly** through the thread's memory for the first time — through the strand, not through the air. The Inspector returns with an **audit warrant**; the standoff at the counter is settled coin-on-seal, and he leaves — but not before reading the charter: *"Files were supposed to be destroyed."* That night a letter lies at the foot of the Council Stair: folded once, **grey wax on one flap, crimson on the other, touching.** Ira carries it to the stall and sets it beside the closed lockbox. Kessa's loupe goes down. **The letter is not opened.** **END OF CHAPTER SIX.**

**CHAPTER 007 — THE CRIMSON LINE (क़िरमिज़ी पंक्ति)**

- **Ch. 007 · Pages 001–005** — The night of not opening it. Ira lies under the Loom with the letter on the stitch, and the strand climbs past the grey to the crimson. Dawn: two hands on one fold — Ira takes grey, Kessa takes crimson. The grey **snaps** clean; the crimson **lifts**, soft and cloudy, **already broken and pressed back down.** The letter's body: a **Letter of Provisional Licence** naming *Ira Sutar, of the School of the Braided Thread*, four clauses — one stall, one basin, one name; threads at each second bell; the mark on the Council kind-roll; and **clause four: produce its founder before the seal.** Rekhak reads the register it came from and tells them the worst of it: the **third register** is a crimson-bound private hand's book; entries in it **license nothing — they inventory.** Sign and a writ goes after her mother. Stay silent and in one Unspooling the school reverts to him. Kessa notices the fold is too stiff. Pressed flat, the crease holds eleven words drawn in **sealing wax** where only a mender would look: *"The founder will not appear. Do not sign. — a hand of the school."* Somebody broke the principal's seal, dug a bead out of it with a thumbnail, wrote in the fold, and left the letter for Ira on a morning she'd be alone.
- **Ch. 007 · Pages 006–010** — Laid across the stitch, the strand settles into the writing and the braid opens: **crimson under the grey**, invisible in daylight for fifteen years. Four notes, correct — and then two dry stitches of **live** needlework. Kessa reads the sound — doubled folds, heavy needle, slow turn — that is **binding**, and the only hand-binder in the basin is the Mendery. Ira returns to a disbound archive: every quire opened, every spine unthreaded, forty years of her mother's thread in a pile on the floor. **Every file in the Mendery was held shut by Sutar, M.** On the back wall, one file's width of clean dust: the **Roll of Hands** is gone — the school's pupil register, forty years deep, kind and year and **no names** (a name is a handle and a handle can be read off a page). Nandi says why: *"Her freedom was the rent on that shelf."* And she delivers what she was left to hold: *"Tell her I did not write her name in the roll. Tell her I sewed her instead."* / *"Tell her not to sign anything that asks her to exist."* Ira answers in the fold — a second bead of wax, three lines in the same crease (*"The founder's hand has not signed. The stall is open."*), the fold closed so both messages vanish, then sewn shut with the blank strand and a **child's first knot.** Three seals on one letter: grey, crimson, braid. Kessa takes the only copy that cannot be audited — into her tally-thread. The letter goes down the supply chute. And on the step, Ira **closes her own stitch**, so the channel cannot be followed. **END OF CHAPTER SEVEN.**

**CHAPTER 008 — THE FIRST PUPIL (पहला शिष्य)**

- **Ch. 008 · Pages 001–005** — The Office comes down: two clerks, a slate, a lamp, and the Inspector with his hands behind his back. They find the archive taken apart, which makes the **room** evidence rather than the records. Ira saves it by declaring the Mendery **third-register property** — the principal's, not the Council's — which works, and which hands the Inspector a standing reason to return every second bell. They take **Nandi** instead, and she walks out on her own feet with one instruction: *the shelf — the empty one. Look at what's still standing next to it.* Beside the gap is the **Book of the Hand**: the school's method book, forty years of knot diagrams drawn for pupils who could not read, ending in one page per pupil — a **first knot stitched down, no names.** The mother took the names and left the knots, because a knot cannot be looked up. The last page is less than a year old.
- **Ch. 008 · Pages 006–010** — The school walks in the door. **Jadi** — Kshudra, seventy-odd, **first pupil of the School of the Braided Thread** — holds up a palm whose root seam has opened and calls Ira *the teacher.* She has come to have the thread **pulled out.** Her account rebuilds the missing twenty years: after the binding, the school ran as a **hatch** cut low in the Mendery's back door, one forearm at a time, in the dark, two taps to end. Jadi kept the roster in her head; the Roll held kind, year and knot and never a name. And for nine months the Office has been **dating** pupils — a chain across the palm, a number on a slate, no arrest, no violence, and four days later the hand stops knowing what a needle is for. Forty-one measured; six unable to mend. The Roll was **copied years ago.** Ira refuses to cut, and finds the answer on the school's first page: **rule three enrolls, rules one and two finish** — a single thread is a single date, a braid carries two years and a reader gets neither. *The school doesn't teach mending. The school makes people the Office cannot count.* Her mother was taken two months after enrolling Jadi — the root was never finished. Ira opens her own closed stitch and works at the hatch, laying a second strand into Jadi's palm, and **amends rule three: the teacher's strand goes in first, and then the teacher tells you what she did.** Up-terrace, a compliance chain reads a braid for the first time and returns both years at once. A clerk writes one word on a slate and underlines it twice: **unreadable.** **END OF CHAPTER EIGHT.**

**CHAPTER 009 — THE READING (पाठ)**

- **Ch. 009 · Pages 001–003** — By morning the Office has a procedure, and it has not sent anyone: it *posted.* **Provisional Ordinance forty-one, Unreadable Hands** — a hand that returns no year may not be entered in any ledger, licence, wage-book, charter or roll (clause one: forty years of the school's work, handed over as a punishment); every such hand must be **declared** by its owner *or by any person who knows it* within three days (clause two: the count did not vanish, it moved — the Office now counts the *absence* of a date, and a neighbour's form costs nothing); and no licensed practitioner may mend or instruct a declared hand (clause three: the second school is illegal the day it opens). Because the Mendery answered for itself as **third-register property** in Chapter 008, the new **Register of Unreadable Hands** is kept *there* — place of keeping, slot four, a desk in Ira's own cellar — and Ira is its keeper: the new teacher made the unpaid custodian of the instrument that indexes her own people. The commencement clause is the hook: the ordinance takes effect **from the third bell of the previous night**, which is hours *before* Ira braided Jadi's palm — a law written to be earlier than the thing it governs. The register arrives triple-sealed with **forty-one ruled lines** and a first entry already standing: no name, no kind, no year — a drawn palm with a **closed** seam, dated eleven days ago, the day Ira's provisional entry was written. **Jadi** — who cannot read a word of it — reads the drawing at a glance, because the school taught hands in drawings and the Office drew a hand. **Kessa** holds up the **tally-thread**: *he can have the books, I keep the reading.* And a summons with a chain-impression brings **Rekhak** to the counter as the basin's only chain-reader: at first bell he must swear, on a **held stop**, the Office's drafted sentence — *a braided hand returns no year, and no hand in this basin can be made to return two* — every word of which is false, and every word of which will be entered in the one ledger he has never been allowed to read. His reason is not nobility: he is buying the forty-one a **record**, and he is keeping himself necessary.
- **Ch. 009 · Pages 004–006** — The **certification sheet** arrives: reader sworn, keeper present, both boxes marked, and a note that turns the keeping into a leash — *where the keeper declines, the entry lapses and the property reverts.* Entry one of the register stands **RESERVED to the Office**, dated eleven days ago and drawn as the same closed-seam palm: forty-one ruled lines, one seat at the top, left empty for the woman the Office has never been able to find. The Inspector confirms there is a **reader-second in training** (three months), which removes Rekhak's indispensability and tells the reader exactly why he swears *now*; and Kessa finds the trap before anyone else — **"You don't need the sentence. You need the *deposit*."** The Inspector agrees without shame: from tomorrow every reading the basin's reader ever entered answers to one false page, so the Office is not hunting forty-one people, it is **buying the man who could have proved them wrong.** Ira takes the keeping anyway and prices it: the reader-second's name on the record, and the keeper's written objection to the form of words — *"Put that on the record."*
- **Ch. 009 · Page 005** — Lesson two at the counter: the **amended rule three** in practice (**"You told me."**), and Jadi's counter-instruction — *no mark under my line.* Kessa knots the objection onto the tally-thread a second time (*"Stock, not sentiment."*). That night Rekhak holds out his chain and asks to be read: Ira reads his Chapter 002 oath off the dark link (**"The palm held a fold, not a door…"**) and learns what a held stop actually is — *a stop that lasts a breath tells on me; a stop that lasts a sentence opens my ledger.* Tomorrow the deposit opens the ledger the Office has never been allowed to read, and **line one is the falsified audit: *Nothing more.*** Rekhak hands her the whole inventory of her stall one night before she finds out what it costs.
- **Ch. 009 · Page 006** — First bell, the cellar, and **the chain-stop is spent.** Jadi is deliberately not called (her stool moved out of the way with a foot). The clerk reads the procedure; Rekhak closes the chain; the sentence is sworn — *a braided hand returns no year, and no hand in this basin can be made to return two* — with the links motionless from the first word to the last, and the drawn hand on line one going a half-shade **darker** as the oath holds. Then the **deposit**: his own ledger opens at its fore-edge and writes, in his own hand, the true version of the false sentence — ***A hand in this basin has been made to return two. I read it.*** The release is one finger at a time; the boxes are marked; *"It's a register."* And the Inspector's next line item is the chapter's cliff: the instrument read a hand last night, so under clause two the register stands with one line to fill and **the keeper must identify the hand within three days** — *"Write the name, keeper. Or write unknown."*
- **Ch. 009 · Page 007** — The blank at the head of the identification form, and Kessa's case for writing a name (*"a name on a page is a handle"*) against Rekhak's case for refusing (*"refuse and you've given them the **desk**"*). **Jadi comes down the cellar steps** — into the room she swore she would never enter — because rule three obliges the teacher to say what she did. Ira's answer is the school's own notation: **kind, school-year, and Jadi's first knot**, entered in the register with **no name in the box.** *"It says entered. It does not say named."* The clerk certifies it as a lawful entry; the Inspector, arriving early, calls it what it is — *"What the keeper has entered is a **translation.**"*
- **Ch. 009 · Page 008** — By the second bell there is a **queue**: basin people, hands up, come to be entered in their own language (*"I heard you write it as a knot"*). Ira writes thirty-one hands into the Office's instrument while Kessa writes ordinary names in the stall's own books — and the horror is that nobody is being betrayed; being counted *by one of us* is the first dignity anyone has offered them in forty years. Nandi will be **heard in two days**; and the young clerk carries a **requisition for the Book of the Hand**, signed by a **private hand** — the principal's first signature on a document that leaves his building.
- **Ch. 009 · Page 009** — The school's answer is to give the record back. Ira **lifts the knots out of the Book** (the Chapter 004 method, no tearing) and returns each pupil's enrolment to its owner — and under every knot the mother had written what that pupil was *good at*, one line, forty years, for pupils who never saw it (*"ties two threads at once, will teach"* is Jadi's). The last knot stays in the book: under it, the mother's note — *If you are reading this, I am out of days… Do not enrol me. — S.M.* The cut Book goes up the stair at first bell with a keeper's attestation that **the seats are with their owners**, and Ira stitches one **unnamed knot** into the register's last line.
- **Ch. 009 · Page 010** — The finale. The Inspector accepts the delivery — *lawful* — and the Office's answer is a **department**: a high desk, a clerk copying the register's lines into a bigger book, knots re-drawn by somebody who has never held a needle. On the reserved first line, in the principal's own crimson: ***PRODUCE THE HAND. REWARD RESERVED.*** Nandi's hearing slip arrives (two days, room nine, *witness to be asked*), and Jadi — wearing her knot sewn into her cuff — says the thing the chapter was for: *"I've been uncountable for forty-four years and nobody ever once asked me a question. I'd like to see the room."* **END OF CHAPTER NINE.**

**CHAPTER 010 — ROOM NINE (कमरा नौ)**

- **Ch. 010 · Pages 001–003** — The school walks up the Council Stair: **Jadi** with her knot sewn into her cuff and Ira carrying the attestation. The Reckoning Office's vestibule runs on **chits, not names** (*"we don't use names in the vestibule"*), and the chit's small print puts the fee for an audit on the party audited. Inside, the **bounty board** stands beside the slate, and the bounty is already working without a single officer: claim four is a chandler from the fourth terrace with his own mother's palm cut open on the counter — no strand, claim declined, and **two coppers entered against him** because the audit is charged to the audited. Ira offers a slip of stall paper and is refused in law: an entered person cannot be taken as a customer, an unreadable hand cannot be entered in a wage-book. Jadi counts the chits and tells her teacher the only lesson that room has to teach (*"in here you're a number that hasn't been called"*). Then the announcement: **all claims are entered on the register at the place of keeping** — the Mendery, with the keeper present. *They have made me the bounty's clerk.* And on the afternoon schedule for room nine: **Nandi, witness to be asked.** In room nine itself the production is pure furniture — a portable chain on a stand, light on the subject, dark at the reader's back — and the reader is **Nima**, Kshudra, of the ninth terrace, **enrolled at the hatch at nine years old**, and the first thing she reads is Jadi's braid: *"it returns, it just doesn't return a clean year."* The finding is **unreadable**; the grey receipt takes from Jadi the right to hold, own, license, employ, wage, tenancy or claim, and Jadi refuses to mark it — *"no mark under my line."* She rolls her cuff over her knot, warns Nima to hide her own sleeve, and walks out. Then the slate: the clerk wipes the day clean except one line, and it reads **SUBJECT — M. SUTAR — RESERVED — NO ENTRY** — a dead woman's name in chalk, left for the keeper to find.
- **Ch. 010 · Pages 004–006** — Room nine at fourth bell, re-set for a **witness**: the register brought up in its case by the keeper, and a tray of **twelve cards** — knots copied by a hand that has never held a needle. **Nandi** is brought in uncharged, unbruised, brushed and *comfortable*, and the page's horror is that comfort is a thing the Office buys in bulk. The clerk reads the schedule and it includes a box she has never once been given before: *the witness may dispute the entry.* Then the register's **last line** — the unnamed knot Ira left as a message — is a **hole in the page**: lifted, four clean sides, no tear, exactly the way a mender brings up a stitch. *She read the message. She came down.* Nandi identifies card by card in eleven seconds each (kind, year, hand, trade), catches a **copyist's reversed crossing** (Ira's one lawful move: *keeper disputes entry five*), and catches the copyist copying a **knot onto a fee** — the translation room has been inventing entries. Then the eleventh card, and Nandi says the thing nobody was ready for: *"That one's mine. Kshudra. Year one."* She takes the pen and marks the sheet (Jadi refused, nine floors apart, the same day — the chapter's moral centre is that both acts are the same act). By her own truthful mouth she is entered **unreadable** and loses the right to be paid for the only thing she can do; the Inspector's answer is the chapter's offer: **rooms eleven, a desk, a lamp, a shelf, a girl to train.** Her condition, written in gladly: *every entry I read, I read with the keeper present, and the keeper reads it out loud with me.* In the corridor, on a bench, the archivist gives the Office's new reader her own page — **Nima, Kshudra, year twenty-one, *ties two threads at once, counts to forty without a slate, will teach*** — and the school's records change hands the only way they ever have: they are *taught.* Ira carries home the register and the day's **fourteen claims**, each to be entered at her own counter in her own handwriting, and meets Jadi waiting on the fourth terrace, who counts the papers at a look: *fourteen.*

- **Ch. 010 · Pages 007–008** — The bounty arrives at the counter as *commerce*: fourteen claims at first bell, twenty-six by the second, and the keeper's office makes her the basin's palm-inspector. She reads a kettle-burn, then a woman's palm carrying **seven healed cuts** from a night search (*"the Office pays for colours, so they looked"*), and refuses to write the neighbours down. Then a man produces his **sister's** braided hand — school's second year — and she offers it calmly for her brother's rent (*"I'd have taken the coin, and I'd have hated myself in a week"*). Ira's counter is lawful and small: she moves an unfair fee to the Office by dispute, and enters the hand **at its owner's own word**, which voids the reward — *the keeper cannot stop the office paying for hands, but she can enter them first.* Kessa prices it honestly (twenty-six today, sixty tomorrow, and every entry takes a wage off someone protected). Hook: a claimant files at the desk **with a thumbprint instead of a name** and promises to produce the founder tomorrow at fourth bell. Shutters down at midday: **Jadi proposes the school's old answer** — *finish us, declare nobody* — and Ira refuses it in the school's own amended words (*the teacher tells you what she did; and then they decide, every one for themselves*), inventing the second school as an open practice. **Nima** arrives in Office grey and bargains for her own wage (*don't write me*), offering the one thing she has: to refuse out loud, in the room, on the day she is told to read the founder. Closing hook: a second crimson sheet on the board — *the producing party shall be entered as the party of record* — which means the man selling the mother inherits everything she has, including the hatch, the chute and Ira.

- **Ch. 010 · Pages 009–010** — The second school holds its **first public lesson** in the hatch alley at dawn: five people, one hand-lamp, the neighbours watching, and the amended rule three spoken out loud before a needle moves. A young rope-splicer **hears the price and walks away** — the school's first refusal, and the proof that consent is real. Three hands are braided before the bell, with an Office clerk at the alley mouth taking notes because his instructions say *if the practitioner tells the subject beforehand, the practice is not concealment* — written a week before Ira did it. **Jadi**, who cannot read, spends the last hour teaching three Kshudra women to count their own knots. Fourth bell: room nine is set for a production with a **cushion on the subject's chair**, and the claimant produces an **old woman with a crimson strand sewn under her skin two nights ago** — a forgery, copied from what somebody saw in a queue. **Nandi** reads it as *not the founder*; the schedule's condition makes **Ira read the same words aloud, at the same time, on the record** — *not my mother* — and the chapter's honesty is the one second of relief she admits to afterwards. Ira disputes it over the forgery but rules on the *injury*, and a clerk ticks **subject harmed** for the first time in that room. Then the man whose claim has failed sells the only thing he has left: **the door** — the hatch, the chute, the nights, and the hands of half the ninth terrace, his own enrolment among them. The Office accepts, enters him as **party of record** for the hatch alley, and posts a **grey lamp on a pole** where the school's lantern hung. On the Mendery's step at dusk: the knot the mother lifted out of the register, returned — with a **second knot** beside it, tied by a hand that has never crossed two strands in the dark. A new enrolment, made this week, not by Ira, and not in the dark. **END OF CHAPTER TEN.**


# 🗂️ STRUCTURE

```
series-bible/            The canon. Read before writing anything.
  00-overview.md         Pitch, why it scales, why it becomes a card game
  01-the-nine-kinds.md   Races (human → demon, elf → goblin, humankin…), each with an art direction
  02-power-system.md     The Sutra, Debt, Fraying, Mending — the rules, and the rules that are banned
  03-the-nine-sectors.md Regions, each with a different law of pulling
  04-card-game-notes.md  The TCG design, carried forward from Chapter 1
  style-guide.md         Art direction + reusable image-prompt block
  05-character-art-spec.md  THE model-sheet standard — 8 panels, every character

chapters/
  chapter-001/            COMPLETE — 10 pages (see chapter-summary.md)
    chapter-summary.md   close-out: synopsis, canon rules, open threads, bulk-cast ledger
    story/     page-001..010 .md / .hi.md          (scripts EN + Hindi)
    characters/ ira-sutar.md, kessa.md, rekhak-vahni.md, patra.md,
                cast-page-001..010.md, *-ref.png
    other/     locations.md, glossary.md
    images/    page-001..010.png
  chapter-002 .. chapter-010/  COMPLETE — same layout, 10 pages each (EN + Hindi + art)
  chapter-011/            IN PROGRESS — page 001 complete (EN + HI + cast + world + art); 002–010 to go

website/                  generated reading site (committed) — build.py + assets/ are the sources
tools/
  audit.py                the reproducible audit gate — every number in AUDIT.md comes from here
  art_screen.py           mechanical page-art screen (shape/weight/palette) + ranked review queue
                          NOTE: it cannot check beats or canon markers — those need human eyes
index.html                root redirect into website/
```

Every chapter follows the same `story/ characters/ other/ images/` layout.

### Structure conventions (audit-approved — keep these)

- **One folder per chapter**, always the four subfolders above, created before the chapter starts —
  see `chapters/chapter-002/`. **Do not add `.gitkeep` files.** They were removed as junk in run 5 and
  `tools/audit.py` fails the run if any reappear; note that the Next-page brief below still mentions
  them and that instruction is stale.
- **Character sheets live in the chapter of first appearance, forever.** Later chapters' `cast-` files
  link back to the original sheet instead of copying it. Refs sit beside their sheet as `<sheet>-ref.png`
  — **every named recurring character has one**, to the panel order in `series-bible/05-character-art-spec.md`
  (front · side · back · face · detail · hands · kit · action). A sheet without a ref is an unfinished
  character; the site turns each ref into a click-to-zoom art page.
- **`cast-page-NNN.md`** = everyone on that page + object card-lines. **`<name>.md`** = full sheet.
- **`chapter-summary.md` sits at the chapter root** (not in `other/`): the close-out document with
  synopsis, canon rules established, open threads and the bulk-cast ledger.
- **`other/` is chapter-scoped** (locations, glossary). The website merges them into living documents;
  the chapter files remain the canon of record.
- **Naming:** `page-NNN.md`, `page-NNN.hi.md`, `page-NNN.png`, `cast-page-NNN.md` — zero-padded, never
  renamed. Hindi mirrors carry the `.hi` infix.
- **Series-level docs live in `series-bible/`** (numbered 00–04 + `style-guide.md`); legacy reference
  docs stay at the root (`ringbound-era-analysis.md`).

# 🌐 WEBSITE — read it in a browser

A clean static reading site with page-wise navigation (EN + हिन्दी toggle, per-page cast links, chapter
covers, merged glossary/locations, character sheets with refs) is generated from this markdown canon:

```
python3 website/build.py          # dependency-free, stdlib only; regenerates website/*.html
python3 -m http.server 8000       # serve the REPO ROOT, then open /website/ (root index.html redirects)
```

- Generated HTML **is committed** (so anyone can read without building); `website/build.py`,
  `website/assets/site.css` and `website/assets/site.js` are the only hand-maintained files in `website/`.
- Reader pages keep the **page art visible while reading**: on wide screens the art sits in a sticky
  column beside the script; on narrow screens a floating **🖼 Art** button opens a full-screen overlay
  (Esc or tap to close; without JS it degrades to opening the art in a new tab).
- Pages link to the **original** images under `chapters/…` by relative path — one copy of every asset.
- **Character art pages:** every `*-ref.png` gets `website/characters/<name>-art.html` — a click-to-zoom
  model-sheet plate with the sheet's panel list, a **Drawing brief** reprinted from the character sheet,
  and prev/next navigation round the cast. The sheet page shows a **Model sheet** card that opens it, the
  cast index links every thumbnail straight to it, and `Art: [<name>-ref.png]` lines in `cast-` files
  resolve to the art page too. The zoom viewer (wheel / +− / double-click / pinch, Esc to close) lives in
  `website/assets/site.js`.
- Whole repo assets only: no crops or derived images are committed — the art pages show the full sheet.
- Re-run the build after finishing any page; commit the refreshed HTML with the page commit.

# 🛠️ WORKFLOW (how each page is made)

1. **Script** — write `story/page-NNN.md` in English.
2. **Translate** — mirror it in `story/page-NNN.hi.md`.
3. **Cast** — log every character in `characters/`, with a card-game line.
4. **World** — log places & terms in `other/`.
5. **Art** — render `images/page-NNN.png` from `style-guide.md`'s prompt block. Any new named
   character needs their **model sheet** (`<name>-ref.png`, 8 panels per
   `05-character-art-spec.md`) in the same commit as their `<name>.md`.
6. **Track** — update this README's CURRENT POSITION; commit; push; refresh PR.
7. **Gate** — run `python3 tools/audit.py` before calling any chapter or batch done. It checks
   structure, junk, image canvas/duplicates/weight, the Hindi floor, script section and EN/HI
   parity, the continuity guard-rails, cast card-lines, site reproducibility and links, and the
   README's branch field. Exit 0 = clean, 1 = hard failure, 2 = warnings only. For art, run
   `python3 tools/art_screen.py` — it checks shape, weight, dead bands and palette mechanically and
   ranks candidates for review. **Neither script can check beats or canon markers.** Those need a
   reader who can see the image; name that reader in `AUDIT.md` or the page is not verified.
