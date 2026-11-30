# Side deck: second pass on the cuts

- Date: 2026-11-30. Moxfield last updated **2026-11-30T22:06:13.283Z**. The sideboard holds 19 cards. Three of them (Realmwalker, Descendants' Fury, Cream of the Crop) were covered in `2026-11-30-reconsider-three-cuts.md`.
- Prices: Scryfall, fetched 2026-11-30 22:37 UTC. EDHREC and Commander Spellbook were queried in the same session.
- **Method.** Each cut reason was re-read for the two errors the last pass found:
  1. judging a card on one role and missing another;
  2. reading a card's text too narrowly.

## Verdicts

| Card | Verdict | Cut / reason |
|---|---|---|
| **Haunting Voyage** ($0.35) | **ADD** | Kindred Summons |
| Hoofprints of the Stag ($0.25) | NO (reason corrected) | Slow, costs mana every token |
| Distant Melody ($0.51) | NO | Shinestriker does the job better |
| Crib Swap ($0.18) | NO | Swords to Plowshares is the same role, cheaper |
| Bane of Progress ($0.37) | NO | Symmetric wipe of your own ~10 rocks and enchantments |
| Fellwar Stone ($3.03) | NO | Ramp is 17 deep |
| 10 lands | NO | The replacements are upgrades |

## Haunting Voyage: ADD, cut Kindred Summons

- **The miss.** The earlier cut called it "2 creatures once, for 6 mana" and ignored the foretell clause: "If this spell was foretold, return **all** creature cards of that type from your graveyard to the battlefield instead."
- **Why foretell fits this deck.**
  - Foretell for {2} on a spare early turn, then cast it later for {5}{B}{B}, naming Elemental.
  - Every evoke puts a nontoken Elemental in the graveyard, so the deck fills its own graveyard as its main plan.
  - By turn 7–8 that is typically 5+ Elementals coming back at once.
  - They were not cast, so there is no evoke sacrifice: they **stay**, and every enters trigger fires.
  - Twinflame Travelers and Yarok double those triggers.
  - The result is a permanent board for Jubilation, Return of the Wildspeaker and Mass of Mysteries. The shape review named a board that accumulates as the deck's weak spot.
- **Other modes.** Unforetold, it still returns two creatures. Graveshifter is a changeling, so it counts as an Elemental.
- **Limits.**
  - Graveyard hate blanks it.
  - **Endurance** ("up to one target player puts all the cards from their graveyard on the bottom") can be aimed away from yourself, but the two cards pull in opposite directions.
  - Total cost is 9 mana across two turns.
- EDHREC: 49.5% of Ashling decks (14,421/29,105). Spellbook: 0 new combos.
- **Cut: Kindred Summons.** Both are 7-mana one-shots that put Elementals onto the battlefield.
  - Kindred Summons pulls random cards from the library, and the number depends on how many Elementals you control.
  - Haunting Voyage picks cards you have already used, and its count grows with the deck's own plan.
  - Summons was kept over Avacyn as a "sure one-time payoff". Voyage keeps that property: it can't be answered once it resolves.
- **Runner-up cut:** Endurance, if the Shroudstomper swap from the shape review isn't happening.

## Hoofprints of the Stag: still NO, but the reason was wrong

- **The earlier claim** was "isn't copied by anything". That is wrong. It is a Kindred Enchantment — Elemental. Twinflame Travelers says "If a triggered ability of **another Elemental you control** triggers, it triggers an additional time", so each draw adds two counters while Twinflame is out.
- **Why it's still out.**
  - Each 4/4 flier costs {2}{W} at sorcery speed. That mana competes with evoke {4} and the WUBRG keep cost.
  - Without Twinflame it needs four draws per token.
  - Descendants' Fury, Replicator and Haunting Voyage now fill the "permanent board" role better.
- 8.6% inclusion.

## The rest

- **Distant Melody:** it counts Elementals you control, and the deck evokes them away.
  - Shinestriker, evoked through Ashling for {4}, draws X twice (four times with Twinflame).
  - Not an Elemental, so nothing doubles it. The comparison holds. 35.0% inclusion.
- **Crib Swap:** changeling doesn't matter on an instant. Swords to Plowshares does the same job for 1 mana.
- **Bane of Progress:** "destroy **all** artifacts and enchantments" hits Sol Ring, Arcane Signet, Chromatic Lantern, Timeless Lotus, Replicator, Abundant Growth, Fertile Ground, Gardenize, Garruk's Uprising, Springleaf Parade (and Descendants' Fury if re-added). Ashling's copy does it twice. Wistfulness is the one-sided version.
- **Fellwar Stone:** no missed role. A flat +1 rock in a deck with 17 ramp pieces, now including Gardenize.
- **Lands** (Thriving ×5, Rain-Slicked Copse, Seaside Citadel, Raging Ravine, Opal Palace, Ancient Ziggurat):
  - Most were replaced by shocks, Sundown Pass, Stormcarved Coast, Mystic Monastery, Fell Mire, Malakir Mire and Baxter Building. Each of those is untapped more often or adds a thin colour.
  - Ancient Ziggurat's creature-only mana can pay Ashling's evoke, since that is casting a creature spell. The deck already runs three creature-restricted lands (Unclaimed Territory, Secluded Courtyard, Abundant Countryside), so a fourth adds risk on the keep-cost turns.
  - Raging Ravine becomes an Elemental creature when animated, but it costs {2}{R}{G} per turn and enters tapped. Not a real role.

## Running total of re-adds from both passes

| Add | Cut |
|---|---|
| Realmwalker | Eclipsed Flamekin |
| Descendants' Fury | Elemental Spectacle |
| Haunting Voyage | Kindred Summons |

Curve: adds MV 3 + 4 + 6 = 13, cuts 3 + 6 + 7 = 16. Bracket 2 holds: no Game Changers and no new combos.
