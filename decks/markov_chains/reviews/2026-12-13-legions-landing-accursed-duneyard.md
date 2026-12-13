# markov_chains: Legion's Landing, Accursed Duneyard (2026-12-13)

> **STALE LIST.** Moxfield returned HTTP 403 on sync. This review uses the last
> synced list (Moxfield updated **2026-12-07T04:41:38.987Z**). The named cut is
> marked "confirm this is still in the deck".

## Verdicts

| Card | Price | Verdict |
|---|---|---|
| **Legion's Landing** | $2.34 | **NO** (revised; see follow-up). The ADD IF needed Shared Animosity's slot, and All-Out Assault has already taken it. |
| **Accursed Duneyard** | $0.41 | **NO**. A colourless land in a deck with 62 black pips, bought for regeneration that stops one destroy effect on one creature for `{2}`. Same verdict as 2026-09-03, and nothing has changed. |

---

## 1. Legion's Landing: ADD IF (cut Shared Animosity)

> `{W}` Legendary Enchantment. *When Legion's Landing enters, create a 1/1 white Vampire creature token with lifelink. When you attack with three or more creatures, transform Legion's Landing.*
> **Adanto, the First Fort**: Legendary Land. *`{T}`: Add `{W}`. `{2}{W}`, `{T}`: Create a 1/1 white Vampire creature token with lifelink.*

Rulings (2017-09-29): it still transforms if some attackers are later removed. **Creatures that enter attacking don't count**, so Voice of Victory's Mobilize Warriors don't help flip it.

**Best case.** It's a turn-1 play that makes a Vampire body. On the deck's first attack with three creatures, it becomes an **untapped `{W}` land that didn't use a land drop**, so it ramps by one. After that, it's a mana sink that makes a lifelink Vampire every turn, and a creature wipe can't touch it. It does something for both modes:

- **Aggro:** a 1-drop body the lords pump (it's a Vampire), and the flip happens during the attacks the deck already makes.
- **Aristocrats:** repeatable fodder that survives a wipe. That's the audit's Finding 1, the deck's structural gap.

Verified payoffs, by trigger scope:

- **Token creation:** Elspeth, Storm Slayer (*"If one or more tokens would be created under your control, twice that many"*: two per activation); Baron Bertram Graywater (*"Whenever one or more tokens you control enter"*, once per turn); Mirkwood Bats (*"Whenever you create or sacrifice a token"*); Idol of Oblivion (*"Activate only if you created a token this turn"*).
- **A creature you control enters:** Impact Tremors; Welcoming Vampire (power 2 or less, once per turn).
- **Lifegain from lifelink:** Vito (*"Whenever you gain life, target opponent loses that much life"*), Marauding Blight-Priest (*"Whenever you gain life, each opponent loses 1 life"*).
- **Vampire lords:** Legion Lieutenant, Captivating Vampire, Edgar Charmed Groom, Stromkirk Captain, Lord of Lineage.

**Attacking that case:**

- **It's additive, in the deck's deepest category.** The 11-02 review counted 10 token sources. Elspeth and Voice of Victory came in after that and Bastion went out, so the count is now about 11. On 12-07, Cori-Steel Cutter was rejected for *"one conditional 1/1 per turn in the deck's deepest category"*, and Adanto's rate is worse than the Cutter's: `{2}{W}` and a tap for each 1/1. On rate alone, it loses to Bloodline Keeper (a free 2/2 flyer each turn), the Coffin (free each upkeep) and Elspeth's +1 (two free tokens).
- **Not a Vampire spell.** It's an enchantment, so Edgar's eminence doesn't trigger off it, and Herald's Horn won't discount it.
- **Worst case.** It's fine early: turn 1, and it flips around turn 3–4. If you topdeck it late on a wide board, cast it before combat and it flips that turn. If you topdeck it on an empty board after a wipe, it's an unflipped 1/1 lifelinker, and that's the bad end. Before the wipe, it only counts as wipe-proof if it has already flipped.

**What makes it different from the Cutter.** The Cutter's 1/1 wasn't a Vampire, and it was the Cutter's only job. Landing's token is a Vampire with lifelink, it costs 1, and the card **becomes a land**. That makes it two things in one slot: a ramp piece and a token engine that survives creature wipes. Neither half would earn a slot alone. Together, at 1 mana, they beat the weakest card in the deck. They don't beat a card the deck actually needs.

**EDHREC:** 16.9% of Edgar Markov decks (9,083 / 53,795). Moderate. My independent reason to agree is the land half: it's ramp that doesn't take a slot from the token category.

**Spellbook:** completes 0 new combos and 0 near-combos (baseline 2).

**Bracket:** not a Game Changer. No infinites and no tutors.

### The cut

**Shared Animosity** (confirm this is still in the deck). The 12-06 All-Out Assault review already ruled it out: cutting it *"costs the most redundant part of the deck's deepest category. Akroma's Will, the five anthems and Edgar's counters still cover the winning swing without Animosity."* That reasoning still holds. Animosity only helps when you're already attacking with a wide board. Landing helps an opening hand and a post-wipe board.

**Why this is ADD IF and not ADD.** Animosity is the one cuttable card past reviews have found. The 10-30, 11-02, 12-02 and 12-06 reviews each looked for another and found none, and I didn't find one either. The 12-06 review gave that slot to All-Out Assault, for **always-on deterrence**, which it said the deck had no card for. Landing fills no new gap; it adds to two existing ones. So if you want Assault, Assault keeps the slot and Landing is a NO, because there's no second cut. The synced list (12-07 04:41) has Animosity and not Assault, which suggests you passed on Assault. If you did, Landing gets the slot.

**Runners-up, all spared for their earlier reasons:**

- Anowon: spared on 11-02, 11-16 and 12-07.
- Olivia's Wrath: the only one-sided wipe.
- Charismatic Conqueror: spared on 12-07 for its tap-or-token punisher.
- Lands: not cut for a spell. Adanto is a land only after it flips.

**Price, on its own line:** $2.34 (foil $7.43), fetched 2026-12-13 22:07 UTC. Price played no part in the verdict.

---

## 2. Accursed Duneyard: NO

> Land. *`{T}`: Add `{C}`. `{2}`, `{T}`: Regenerate target Shade, Skeleton, Specter, Spirit, Vampire, Wraith, or Zombie.*

**Best case.** You keep one key Vampire through a destroy-based wipe or spot removal, every turn, from a land slot.

**Why not:**

- **Colourless, in a `BBB` deck.** There are 62 black pips. Necropotence, Grave Pact, Bloodletter of Aclazotz and Vein Ripper each need `BBB`. The colourless-only utility lands already in the deck (War Room, Vault of the Archangel, plus Phyrexian Tower, which taps for `{C}` without a sacrifice) are each there for a stronger reason. The cut would have to be a coloured land.
- **Narrow protection.** Each activation covers **one** creature and needs `{2}` held up on an opponent's turn, which the deck rarely does (the 12-06 review made the same point about Vault). Regeneration does nothing against sacrifice, exile, -X/-X (including your own Olivia's Wrath, which skips Vampires anyway), or "can't be regenerated" wipes. The deck's most important creature, Vein Ripper, already has ward.
- **Nothing has changed since 2026-09-03**, which rejected it as *"regeneration for `{2}`"* that the deck doesn't need. Since then the deck has gone down to 34 lands, which makes each coloured source more valuable, not less.

**EDHREC:** 7.3% of Edgar Markov decks (3,824 / 52,469). Low, and that agrees with this verdict. Its homes are Zombie and Skeleton commanders (Temmet 78.9%, Varina 39.1%).

**Spellbook:** 0 new, 0 near.

**Price, on its own line:** $0.41, fetched 2026-12-13 22:07 UTC. **The NO holds even if the card is free.**

---

## Figures used

| What | Value | Source / time |
|---|---|---|
| Moxfield list | last updated 2026-12-07T04:41:38.987Z (sync failed, HTTP 403) | `build_card_details.py`, 2026-12-13 |
| Prices | Legion's Landing $2.34 (foil $7.43) · Accursed Duneyard $0.41 | Scryfall, 2026-12-13 22:07 UTC |
| EDHREC | Landing 9,083 / 53,795 Edgar decks (16.9%) · Duneyard 3,824 / 52,469 (7.3%) | EDHREC card pages |
| Spellbook | baseline 2 combos. Each candidate adds 0 new and 0 near | `combos.py --add --near` |

**Tooling note.** `edhrec.py card "Legion's Landing"` fails. The `slug()` function turns the apostrophe into a hyphen (`legion-s-landing`), and EDHREC answers that URL with a 403, not a 404. The figure above came from `cards/legions-landing` directly. Dropping apostrophes before hyphenating would fix it.

## Open question

**Did you pass on All-Out Assault?** If yes: Legion's Landing in, Shared Animosity out. If you still plan to add Assault, Landing has no slot.

---

## Follow-up: "I already took All-Out Assault" (Legion's Landing → NO)

**New facts.** Moxfield still returns 403 (exit 3). You pasted the current list instead. Compared with the 12-07 sync:

- **Out:** Anowon, the Ruin Sage · Clever Concealment · Herald's Horn (moved to the sideboard) · Shared Animosity
- **In:** All-Out Assault · Bastion of Remembrance · Caretaker's Talent · Rebuff the Wicked

`cards.json` was not hand-edited. The next successful sync will pick these changes up.

**What this changes.** The ADD IF depended on Shared Animosity's slot being free, and Assault has taken it. Above, I said that in that case *"Landing is a NO, because there's no second cut"*, and that still holds.

**The new list, checked for anything that rescues it:**

- **Caretaker's Talent** (*"Whenever one or more tokens you control enter, draw a card. This ability triggers only once each turn."*) does improve Landing. Adanto's `{2}{W}`, `{T}` has no timing restriction. If you activate it on an opponent's turn, you get a token and a card on a turn your sorcery-speed makers don't cover. But Bloodline Keeper's `{T}: Create a 2/2 black Vampire creature token with flying` already does this, for free and with a bigger token. That makes Adanto the second instant-speed Talent enabler, so the gain is additive, not new.
- **Bastion of Remembrance** is one more payoff for fodder. The deck already has plenty of fodder.
- **Cut candidates, re-checked:**
  - **Charismatic Conqueror:** spared 12-07 for its tap-or-token punisher.
  - **Olivia's Wrath:** the only one-sided wipe.
  - **Stromkirk Captain, Captivating Vampire, Legion Lieutenant:** spared 12-06.
  - **Rebuff the Wicked:** replaced Clever Concealment as the deck's protection. It's 1 mana and it's what keeps Grave Pact alive (09-04 review).
  - **Lands:** Adanto only counts as a land after it flips, so cutting a land for it lowers the deck's real land count from 34 to 33.
  - **Ghostly Prison:** the only card I'd seriously consider. The 10-02 shape review left an open question: does it send attacks away from you or toward you? I don't have that data. It's also a different role (deterrence, which Assault now shares).

**Verdict: Legion's Landing NO.** This is a slot problem, not a card problem: it's a good card with no card worse than it to replace. **What would change it:** if your games show Ghostly Prison isn't redirecting attacks, Landing is a reasonable swap for it. You can judge that better than I can.

**Accursed Duneyard: still NO.** Nothing in the new list affects it.

Prices re-fetched for this follow-up: Bloodline Keeper $9.14 and All-Out Assault $3.60 (Scryfall, 2026-12-13 22:11 UTC). Legion's Landing is unchanged from above, and price plays no part in either verdict.
