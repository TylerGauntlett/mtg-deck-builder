# Reconsidering three cuts: Realmwalker, Descendants' Fury, Cream of the Crop

- Date: 2026-11-30. List synced from Moxfield, last updated **2026-11-30T22:06:13.283Z**: 100 cards, 37 lands plus 3 MDFC backs.
- All three are already out of the list, so each is judged as a re-add and needs a cut.
- Prices: Scryfall, fetched 2026-11-30 22:30–22:31 UTC. EDHREC and Commander Spellbook queried in the same session.
- Earlier verdicts are in `2026-11-30-forty-card-batch.md`.

## Verdicts

| Card | Verdict | Cut |
|---|---|---|
| Realmwalker ($2.40) | **ADD** | Eclipsed Flamekin |
| Descendants' Fury ($0.30) | **ADD** | Elemental Spectacle |
| Cream of the Crop ($0.62) | **NO** | — |

## Realmwalker: ADD (earlier cut was wrong)

The user's point: it is a cheap early play that works as card draw, because much of the library is Elementals.

- Text: "You may look at the top card of your library any time. You may cast creature spells of the chosen type from the top of your library."
- **Hit rate (script count):** 35 of the 99 are Elemental creature cards (34 Elementals plus the changeling Graveshifter; Ashling is in the command zone). That is 35% per look. Average mana value of a hit is about 5.0.
- **Why the earlier cut was wrong.** I cut it because cards cast from the library top don't get Ashling's evoke {4} ("Elemental permanent spells you cast **from your hand**"). That is true, but it measured Realmwalker as an engine piece and never as card advantage. I already withdrew the same argument for Celestial Reunion later in that review: some Elementals are better hard-cast and kept (Twinflame Travelers, Yarok, Risen Reef, both Omnaths, Avenger of Zendikar, Mass of Mysteries).
- **Native evoke still works from the top.** Ruling: "You may also pay alternative costs if any are available." Mulldrifter (evoke {2}{U}), Shriekmaw ({1}{B}) and Ingot Chewer ({R}) cast from the top are sacrificed, and Ashling's second ability copies any sacrificed nontoken Elemental wherever it was cast from.
- **Risen Reef clears misses.** "look at the top card of your library. If it's a land card, you may put it onto the battlefield tapped. If you don't ... put it into your hand." Each Elemental entering removes a non-Elemental from the top and gives Realmwalker a fresh look.
- **Limits.** 65% of looks miss, and a miss stays on top until drawn or moved. Hits cost full mana (about 5), which competes with evoking from hand. It is a 2/3 with no protection.
- EDHREC: 45.4% of Ashling decks (13,228/29,105). Spellbook: 0 new combos.
- **Cut: Eclipsed Flamekin.** Same slot (3-mana card selection). It looks at four cards once and takes one; Realmwalker repeats every turn. Flamekin was already a runner-up cut in the shape review ("low-impact dig"). Runner-up cut: Kodama's Reach (ramp is 17 deep).
- Endurance and Shatter the Sky are still in the list and are weaker than Flamekin, but the shape review already assigned those slots to Shroudstomper and Heroic Intervention. If those swaps aren't happening, cut Endurance instead.

## Descendants' Fury: ADD (earlier cut reasoning was backwards)

- Text: "Whenever one or more creatures you control deal combat damage to a player, you may sacrifice one of them. If you do, reveal cards from the top of your library until you reveal a creature card that shares a creature type with the sacrificed creature. Put that card onto the battlefield."
- **The error.** I cut it because the attackers are mostly Ashling's hasty tokens, and Ashling doesn't copy sacrificed tokens. But the token is sacrificed at the next end step anyway. Sacrificing it to Fury costs nothing, and it becomes a random Elemental from the library that **stays**, with its enters trigger.
- With 35 Elemental creature cards in the 99 it effectively never misses. The average hit is about 5 mana of permanent body per turn, with no WUBRG keep cost. The shape review named that as the deck's weak spot: combat payoffs need a board that accumulates.
- Other verified interactions:
  - Mass of Mysteries: myriad token copies are exiled at end of combat, so they are also free to sacrifice.
  - Jenova: "Whenever a Mutant you control dies during your turn" still draws when the Mutant token is sacrificed in combat.
  - Garruk's Uprising and Jubilation give trample, which helps damage connect.
  - Sacrificing a nontoken Elemental attacker instead gives an Ashling copy plus the library hit.
- **Limits.** It does nothing without combat damage to a player, it is once per combat, and it is a 4-mana enchantment with no immediate effect. The hit is random.
- EDHREC: 54.7% of Ashling decks (15,910/29,105). Spellbook: 0 new combos.
- **Cut: Elemental Spectacle** (the runner-up named when Fury was cut). It is a 6-mana one-shot; Fury adds a body every turn the deck attacks. Runner-up cut: Kindred Summons.
- Unverified: how often a hasty token connects in this pod. If opponents usually have blockers back, this is weaker than stated.

## Cream of the Crop: NO

- Text: "look at the top X cards of your library, where X is that creature's power. If you do, put one of those cards on top of your library and the rest on the bottom." It never adds a card.
- With Realmwalker back it does more: each evoke gives two triggers (original and token), and choosing from the top 5 raises Realmwalker's hit chance from 35% to about 88%. Risen Reef also uses the top card.
- That is two cards in the 99 that use the top of the library, with one creature tutor (Celestial Reunion) to find them. Without one of them it only improves the next draw.
- EDHREC: 39.4% of Ashling decks (11,471/29,105). Spellbook: 0 new combos.
- Would change: a third card that casts or plays from the top of the library.

## Aggregate

- Adds MV 3 + 4 = 7; cuts MV 3 + 6 = 9. Elemental creature count drops by one (Flamekin out; Realmwalker is a changeling, so the count for tribal purposes is unchanged).
- Non-generator card advantage goes from 4 to 5. Payoffs: Spectacle out, Fury in.
- Bracket 2 holds: no Game Changers, no new combos.
