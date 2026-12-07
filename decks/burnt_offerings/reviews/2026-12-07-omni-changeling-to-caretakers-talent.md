# burnt_offerings: Omni-Changeling → Caretaker's Talent (NO)

## Inputs

- Moxfield list last updated **2026-12-06T23:40:56.6Z** (sync exit 0, 100 cards, 90 distinct). Omni-Changeling is **in** the list. Caretaker's Talent is **not**. Primal Beyond is still in, and Heroic Intervention is not.
- Prices, from Scryfall at **2026-12-07 01:44 UTC**:
  - Caretaker's Talent: **$12.47** (foil $13.42)
  - Omni-Changeling: **$0.30** (foil $0.46)
- Commander Spellbook (`combos.py --add "Caretaker's Talent"`): 0 new combos and 0 near-misses. The baseline has 0, so cutting Omni breaks nothing.
- EDHREC: Omni-Changeling's figure on Ashling decks was 4.6% on 11-30. Today's `edhrec.py card` returned no Ashling-specific figure.

## What's new

The earlier review today (`2026-12-07-caretakers-talent.md`) said NO to Talent and named **Primal Beyond** as the free slot. This proposal names a different cut: **Omni-Changeling**. Changing the cut doesn't touch the reasons that review gave, which were never about the slot:

1. **L1 duplicates Garruk's Uprising.** Uprising reads: "Whenever a creature you control with power 4 or greater enters, draw a card." It has no per-turn cap.
2. **Card draw isn't the gap.** The gap is protection for Ashling, still 1 card (Malakir Rebirth).
3. **Talent isn't an Elemental.**

So the only question left is whether **Omni is a worse card than Talent in this deck.** It isn't. If anything, Omni is a worse slot to give up than Primal Beyond.

## Head to head

| | Omni-Changeling | Caretaker's Talent |
|---|---|---|
| Gets Ashling's evoke {4} | yes, through changeling | no |
| Ashling makes a token copy when it's sacrificed | yes: 2 enters triggers per evoke | no |
| Twinflame Travelers doubles its triggers | yes: Omni is an Elemental | no: the Class isn't a creature |
| Urza's Incubator / Gathering Stone discount | yes, both ("Creature spells of the chosen type", "Spells you cast of the chosen type") | no |
| Primal Beyond's restricted colours can pay | yes ("only to cast an Elemental spell") | no |
| Convoke with Ashling tokens, Plants, Parade changelings | yes | no |
| Permanent copy of an Ashling token | yes, hard-cast (5 mana, convoke) | yes, L2 (4 mana total, once) |
| Can copy an opponent's creature | yes | no |
| Ongoing card draw | no | L1, once per turn |

- **Talent's one unique job, ongoing draw, is the one the deck already covers.**
- **Its other job, a permanent copy of an Ashling token,** is done by Omni and done better by **Replicator**: "{2}, {T}: Create a tapped token that's a copy of target token you control", repeatable every turn. The 12-06 Kindle review already counted Kindle as "the third way to copy the token". Talent L2 would be the fourth, and it works once.
- **Omni is a generator** in the 12-06 shape review's table, and generators are the base the deck is built on. Talent would add a non-Elemental to a draw category that is already deep.
- **The Elemental count drops by one** (37 nonland Elementals or changelings, per the 12-02 count). The owner's on-theme preference is a tiebreaker only, but it points the same way.

### What would make Omni the right cut

Omni's real weaknesses are in the 11-30 review:
- it is a 0/0 on an empty board
- 11 legendary creatures in the deck are poor targets for it

If Omni has been dead in hand in actual games, that's a fact I don't have, and it would make Omni cuttable. **It wouldn't make Talent the add.** The slot would still go to the protection gap.

## Verdict

**NO.** Keep Omni-Changeling.

- **If the goal is a free slot:** the open one is still **Primal Beyond**, and it should go to **Heroic Intervention** ($8.88 on 2026-12-07 01:27 UTC; "Permanents you control gain hexproof and indestructible until end of turn"). Lightning Greaves is the alternative. Neither has had a full review yet.
- **If you add Talent anyway:** cut **Primal Beyond** or **Jenova**, not Omni. Jenova is the like-for-like non-Elemental 3-drop, as the earlier review said.

**If it were free:** the NO stands. Price isn't part of the reasoning.

**Speed premise:** none of this depends on how fast games go.
