# Root RPG - Bertram's Cove Project

AI assistants: read this file first and update it whenever decisions or deliverables change.

## Goal
First-time GM running Root: The Roleplaying Game (Magpie Games) for 6 friends who are new to RPGs. The adventure is based on the free module *Bertram's Cove* (note: "Cove", not "Grove").

## Constraints
- Session 1 was 2-3 hours and is played. **Session 2 is about 2 hours with all six players.**
- Keep it simple, exciting, and beginner friendly.
- GM owns the Root core rulebook but wants quick cheat sheets so they can avoid looking things up.
- Prefer Markdown (.md) output.

- Keep GM spoilers out of `players/` and `teasers/`.
- Mark anything we invented as **(added)** so it isn't confused with module content.

## Party (6 players; core playbooks, NOT the quickstart pregens)
| Player | Playbook | Suggested +1 stat | Sheet |
|---|---|---|---|
| Marline | Adventurer | Cunning | `players/marline-adventurer.md` |
| Michelle | Harrier | Luck | `players/michelle-harrier.md` |
| Ben | Ranger | Finesse | `players/ben-ranger.md` |
| Noah | Tinker | Finesse | `players/noah-tinker.md` |
| Katie | Arbiter | Cunning | `players/katie-arbiter.md` |
| Nick | Thief | Cunning | `players/nick-thief.md` |

Quick builds are suggestions; players may change anything. Starting gear Value budgets: Adventurer 9, Arbiter 10, Harrier 9, Ranger 9, Thief 6, Tinker 8.

## Source files (in `assets/pdfs/`)
| File | What it is | Used for |
|---|---|---|
| `RootRPG-BertramsCove.pdf` | Free RPG Day quickstart: basic/weapon/reputation moves, harm, the Cove clearing, 6 pregens | Adventure, NPCs, places, special rules |
| `RootReferenceSheet.pdf` | One-page reference | Cross-checking moves, connections, travel |
| `Root-Playbooks-PrintFriendly-20220228.pdf`, `Root-PlayMaterials-20220228.pdf` | Core playbooks, moves, character creation, GM reference, equipment, travel, reputation | Player sheets, rules reference |
| `Root-Pad-Clearings.pdf`, `Root-Pad-Woodland.pdf` | Blank record sheets | Optional campaign tracking |
| `QuickstartRootRPG.pdf` | **Older Kickstarter-era quickstart (2018/19). Rules marked "not final": uses "decay" instead of depletion/wear, different burden rules, no Adventurer or Harrier.** | **Not used for rules.** Its Woodland map generator, clearing encounter tables and initial-situation generator are handy for later sessions |

Notes: text was extracted with pypdf and pre-marked playbook choices were read from rendered page images. Some NPC harm tracks were counted from printed boxes (see `gm/03-npcs-and-places.md`). The full core rulebook is not in `assets/pdfs/`; check the book for anything beyond the playbook pack and quickstart.

## Adventure at a glance (spoilers)
Working title (ours): **"The Night the Cove Nearly Burned"**.
- Setting: Bertram's Cove on the Grand Lake, occupied by the **Marquisate**; **Woodland Alliance** rebels raid under the legend **Captain Sparrowhawk**.
- Secrets: Sparrowhawk is a costume worn by fisherman **Kell Sweetgrass**. The real Alliance leader is town treasurer **Saffron Goodacre**, who plans to **bomb the hospital** (sick sailors, the Cuttlefish Cough) and ambush responders. The only volunteer is reckless young **Aiden Birch**, who may blow himself up by accident.
- Session spine (ours): dawn arrival -> burning supply ship -> free investigation (docks/Daisy, fort, town/rebels) -> dusk roundup -> night climax at the hospital cart -> aftermath and cliffhanger.
- Tools (ours): 4-box **clock** (Dusk, Nightfall, Midnight, Boom), a **three clue rule**, and added NPC **Tilda Fenn** (nervous rebel who can leak the plot).
- Side threads saved for later (from the module): **To Catch a Spy** (Michel Lambert), **Treasure in the Depths** (Wavebreaker gold, Daisy's dive rig), **Love and Rebellion** (Kell and Declan).

## Deliverables and status
| # | Deliverable | Location | Status |
|---|---|---|---|
| 1 | GM cheat sheets | `gm/01-gm-quick-start.md`, `gm/02-rules-reference.md`, `gm/03-npcs-and-places.md` | Draft done |
| 2 | Player cheat sheets | `players/00-how-to-play.md`, `players/01-woodland-and-the-cove.md`, six character sheets | Draft done |
| 3 | Adventure help (start, pacing, what may happen) | `gm/00-session-1-hook-and-opening.md` (hook, opening, prize, next-session leads), `gm/04-adventure-guide.md`, `gm/05-character-hooks.md`, `gm/06-gm-at-the-table-card.md` (one-page printable card), `gm/07-map-key.md` (town map key, player and GM parts) | Draft done |
| 4 | Group chat teasers | `teasers/teasers.md` | Draft done |
| 5 | This summary file | `README.md` | Active |
| 6 | Session 2 GM plan (the Wavebreaker hunt) | `gm/08-session-2-plan.md` | Draft done; trimmed to a 2-hour game |
| 7 | Session 2 one-page GM card | `gm/09-session-2-gm-card.md` | Draft done |
| 8 | Grand Lake maps and key | `assets/images/GrandLakeMap-players.png` / `.svg` (player), `GrandLakeMap-GM.png` / `.svg` (GM), `gm/10-lake-map-key.md` | Draft done |
| 9 | Session 2 player briefing | `players/02-the-lake-and-the-ship.md` | Draft done |
| 10 | Session 2 teasers | `teasers/teasers-session-2.md` | Draft done |
| 11 | Player sheets updated for session 1 results | `players/*.md` ("After Session 1" block) | Done: generic weapons and +1 Marquisate reputation |

## Decisions made
- Use the playbooks the players chose; adapt the quickstart's pregen bonds into optional "ties" per player.
- Players arrive on the *Twice Sunk* (from the module).
- Burning-ship opener, three leads, and the cart showdown are our structure, not the module's.
- Teasers avoid the bomb, hospital, spy, Saffron and Kell secrets.
- **Session 2 crisis (ours, added):** the Wavebreaker carries the **payroll chest and a hidden armoury** (12 crates). If the **Alliance lifts the cargo first, war starts and the Cove's people are at risk** (the module's frontal-assault outcome). Failure is a story: session 3 opens with boats massing. Ways to win include sabotage and talking Nan Wickett down.
- **Session 2 spine (ours):** borrow a Marquisate sloop, choose which of **three lake search areas** to check first (no wrong choice), run a **4-box clock** (the lake gets crowded), dive for the **Wavebreaker** at the **east lip of the Black Hollow**, then choose who gets the chest.
- **The ship** is working-named ***La Généreuse*** until the table picks a name. It has a simple **4-box Hull track** and a Marquisate crew member, **Bosun Tamsin Pike (added)**.
- **The chest** is **30-Value (added)**; the **20% bounty** is **6-Value** from whoever receives it. **Daisy** takes **half** of the party's share (module's 50/50).
- **Rivals (added):** **Nan Wickett** (Alliance, the *Gannet*) and **Lieutenant Verrine** (Marquisate patrol).
- **Documents** in the wreck are one of three options for the GM to choose (see `gm/08-session-2-plan.md`).
- Session 2 is **about 2 hours**: two search stops plus the dive.
- Player characters are still referred to by **playbook name**; in-game names to be added.
- The "prize" is knowledge (Saffron and Sparrowhawk's secrets) plus prestige, a purse (6-Value, added), and favors. The Sparrowhawk bounty is NOT paid for stopping the bomb.

## Open questions and next steps
- **Session 2 setup:** give the in-game character names; choose the ship's name; decide which classified-documents option to use; confirm the working answers in `gm/08-session-2-plan.md` section 1 (Hookpaw, Michel, Astrid's favour).
- Has the GM confirmed or changed any quick-build choices? (Update the sheets if so.)
- Will characters be built before the session or at the table? (Allow about 45 minutes if at the table.)
- Offer next: printable PDFs, a one-page GM at-the-table card, a printable wanted poster, a session 2 outline.
- After session 1: record what happened, reputations, advancements and active threads below.

## Session log
### Session 1 (date and attendance: ______)
Recorded from the GM's recap:
- The party **discovered that Captain Sparrowhawk is a figurehead** (Kell Sweetgrass), who never wanted anyone hurt and was **not on board with the bomb**.
- They **stopped Aiden Birch** bombing the hospital with a **sleep dart**. **Daisy** took Aiden away to her workshop to keep him safe from the Marquisate.
- **Astrid Montague** saw the hospital was saved. She gave them **a favour** and a **map of the possible routes of the Wavebreaker**. **Daisy** gave extra information that narrows the location.
- The **Tinker** finished **Daisy's diving rig** in her workshop, and Daisy **gave it to the Tinker**.
- Every PC **increased their reputation with the Marquisate**. They collected **new weapons** from the fort and **stayed the night there**. Session ended there.
- The Marquisate then agreed to **lend the party a ship** to search for the treasure.
- **Details from the GM:** the party **knows about Saffron's role** but has **never met her**. **Only the party** knows Sparrowhawk is Kell. **Everyone gained +1 Marquisate reputation** and took **generic weapons**. The **bomb** was probably taken by the Marquisate (guards and Astrid arrived afterwards).
- **Not recorded yet:** date and attendance, clock result, advances.

### Session 2 (planned)
See `gm/08-session-2-plan.md` and `gm/09-session-2-gm-card.md`. Record: date, attendance, which area they searched first, clock result, who found the chest and what they did with it, reputations, advances, loose threads.

## Change log
- 2026-10-27: Project created. PDFs added by user and extracted. Wrote GM sheets, adventure guide, character hooks, player sheets, teasers, and this file.
- 2026-12-21: Session 1 recorded. Added session 2 plan, GM card, lake map key and maps, player briefing, session 2 teasers, "After Session 1" blocks on the six player sheets, new NPCs in `gm/03-npcs-and-places.md`, and updated `AI-Prompt.md`.
