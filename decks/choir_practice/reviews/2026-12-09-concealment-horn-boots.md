# Clever Concealment, Herald's Horn, Swiftfoot Boots: keep or cut? (2026-12-09)

**STALE SYNC, USER-PASTED LIST USED.** Moxfield returned HTTP 403 (last sync: Moxfield updated 2026-11-16T22:56:16.937Z). The user pasted the current list in chat, and this review uses that. Changes compared with the stale sync:

- **In:** Smile at Death (12-06), Resourceful Defense (12-08), The Book of Exalted Deeds (not reviewed here before)
- **Out:** Urza's Incubator (moved to Burnt Offerings)
- **To the sideboard:** Tome of Legends, Grasp of Fate
- Still 37 lands (27 Plains + 10 others), and still 24 Angels counting Giada, so 23 in the 99.

All three named cards are already in the main deck, so the question is whether each one **keeps its slot**. Context: Giada · bracket 3 · Game Changers 2/3 (Drannith Magistrate, Farewell) · pod report from 2026-12-08: **games run long (turn 10+) and board wipes are common**.

## Verdicts

| Card | Verdict |
|---|---|
| Clever Concealment | **KEEP.** It's the deck's only answer to exile, bounce and sacrifice wipes, and the pod reports that wipes are common |
| Herald's Horn | **KEEP.** In long games it's a reducer plus card advantage, and the reducer category is thinner now that Incubator is gone |
| Swiftfoot Boots | **KEEP.** It's the weakest of the three, but it isn't the deck's weakest card. Hexproof (not shroud) lets your own targeted effects reach the equipped creature |

## Verified text (Scryfall, fetched 2026-12-09 03:13–03:14 UTC)

- **Clever Concealment** `{2}{W}{W}` Instant, Convoke. "Any number of target nonland permanents you control phase out."
- **Herald's Horn** `{3}` Artifact. "Creature spells you cast of the chosen type cost {1} less to cast. At the beginning of your upkeep, look at the top card of your library. If it's a creature card of the chosen type, you may reveal it and put it into your hand."
- **Swiftfoot Boots** `{2}` Equipment. "Equipped creature has hexproof and haste." Equip {1}.
- **Lightning Greaves** `{2}` Equipment. "Equipped creature has haste and shroud." Equip {0}.

## Clever Concealment: KEEP

The deck's ways through a board wipe (verified text):

| Card | What it stops |
|---|---|
| Flawless Maneuver | "Creatures you control gain indestructible": **destroy only** |
| Akroma's Will | indestructible plus protection from each colour. Protection doesn't stop non-targeted wipes, so effectively **destroy only** |
| Avacyn, Sephara | **destroy only**, and only while they survive |
| Resourceful Defense | doesn't stop the wipe, but **keeps the counters** |
| Smile at Death | doesn't stop the wipe, but **brings back** power-2-or-less creatures each upkeep |
| **Clever Concealment** | **any** wipe: exile (Farewell-style), bounce, -X/-X, sacrifice. It also protects non-creatures like Cathars' Crusade and Court of Grace from enchantment wipes |

It's the only card in the list that stops a wipe that isn't a destroy effect. The pod report (wipes common, long games) makes this role more valuable than it was on 11-24, when it was last kept. A phased-out creature never leaves the battlefield, so its counters stay where they are and Resourceful Defense isn't needed.

The weak point from 11-24 still holds: convoke is harder than it looks if your creatures have already attacked. At full cost it's still 4 mana for the deck's only exile-proof protection. **Price:** $4.31. Not a factor. **EDHREC:** in 10.8% of Giada decks (4,389/40,651). The community runs it rarely, but the community's Giada decks weren't built for a pod that reports frequent wipes.

## Herald's Horn: KEEP

- **Reducer.** Since Incubator left, the deck's Angel discounts are Starnheim Aspirant ("Angel spells you cast cost {2} less"), Pearl Medallion ({1}, white spells), Herald's Horn ({1}, chosen type), and Giada's Angel-only mana. Horn is now one of three cost reducers, not one of five. The 12-06 review already warned that the mana category got thinner when Incubator left.
- **Card advantage.** 23 Angels in the 99. Early on, each upkeep has roughly a 1-in-4 chance (23/≈90) of a free Angel. In games that run to turn 10+, a turn-3 Horn sees about 7 upkeeps, or about 1.5–2 extra Angels, and each of them also costs 1 less. The long-game report makes this better, not worse.
- **Serves both modes.** More Angels means more Giada counters and more bodies for the go-wide plan, and more Bishop of Wings and Righteous Valkyrie triggers for the lifegain plan.
- **Downsides.** A topdecked Horn on turn 10 is weak, and it does nothing for the non-Angel spells (Smile at Death, Resourceful Defense, Farewell, the removal). Farewell's artifact mode exiles it, so leave that mode off.

**EDHREC:** in 57.0% of Giada decks (23,161/40,651). `edhrec.py card` got a 403, so the figure comes straight from the same JSON endpoint (`json.edhrec.com/pages/cards/heralds-horn.json`). **Price:** $2.31. Not a factor.

## Swiftfoot Boots: KEEP (weakest of the three)

**Steel-man.** Six cards key off Giada (verified 12-09):

- Flawless Maneuver: "If you control a commander, you may cast this spell without paying its mana cost"
- Akroma's Will: both modes
- Angelic Field Marshal: Lieutenant
- Folk Hero: "Commander creatures you own have…"
- Norn's Choirmaster: "Whenever a commander you control enters or attacks, proliferate"

Giada herself is a 2/2. The things that stop targeted removal on her are Lightning Greaves, Swiftfoot Boots and Giver of Runes. Giver taps, and it is itself a 1/2 that dies to anything.

**Why it isn't redundant with Greaves.** Greaves gives **shroud**, which also blocks your own targeting. Boots gives **hexproof**, which only stops opponents. Three cards in this list target your own creatures:

- **Giver of Runes**: "Another target creature you control gains protection…"
- **Resourceful Defense**: "put those counters on target permanent you control", plus the {4}{W} move
- **Smile at Death**: returns cards from the graveyard, so it isn't affected

A Greaves-wearer can't receive a Resourceful Defense counter pile or a Giver shield. A Boots-wearer can. That makes Boots the right equipment for whichever creature carries the counter pile.

**Better in long games with wipes.** Equipment survives creature wipes, and after a rebuild it re-equips Giada (or the next Angel) and gives haste. Haste matters most after a wipe. Boots also covers the case the 12-06 review flagged: Smile at Death's Giada line breaks if Giada gets **exiled** by Swords or Path, and hexproof stops that.

**Attack.** It does nothing against wipes, which the pod says are the common threat. It costs {1} more to equip than Greaves. It's the third Giada-protection card, so the deck is fairly deep in this role.

**Why it still stays.** No better card was proposed. The earlier reviews named the finisher slots (**Kindred Judgment, Vanquisher's Banner**) as the next cuts (12-01, 12-06, 12-08). Both rank below Boots, so Boots isn't the deck's weakest card. **If you are looking for a slot,** take Kindred Judgment or Vanquisher's Banner before Boots. Of the three cards reviewed here, Boots is the one to cut first.

**EDHREC:** in 37.9% of Giada decks (15,426/40,651). **Price:** $1.87. Not a factor.

## Unsure / would change the verdict

- **Clever Concealment:** if the wipes in your pod are mostly **destroy** effects (Wrath, Damnation), Flawless Maneuver and Akroma's Will already cover them, and Concealment drops to the weakest of the three. If they're exile, bounce or sacrifice, it's untouchable.
- **The Book of Exalted Deeds** hasn't been reviewed in this repo. It has three white pips, which matters for curve and pip load. It's out of scope here.

## Sources

- Moxfield: 403. List as pasted by the user on 2026-12-09. Last sync 2026-11-16T22:56:16.937Z.
- Scryfall `card_facts.py lookup`, 2026-12-09 03:13–03:14 UTC.
- EDHREC card pages (Giada rows): Clever Concealment 4,389/40,651; Swiftfoot Boots 15,426/40,651; Herald's Horn 23,161/40,651.
