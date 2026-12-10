# Mightform Harmonizer: lander_commander review (2026-12-10)

- **Moxfield sync: STALE.** Moxfield returned HTTP 403. Graded against the last sync
  (Moxfield updated 2026-12-06T19:39:37.797Z).
- **Verdict: NO.** It turns one creature that already has trample into a kill on one
  player. Finishers are already this deck's most crowded role, and the slot the deck
  actually needs filled is interaction.
- Pod premise used: games run turns 9–12 (from the 2026-08-31 audit, not re-asked here).

## The card (card_facts.py, fetched 2026-12-10 22:49 UTC)

> Mightform Harmonizer {2}{G}{G}. Creature — Insect Druid 4/4
> Landfall — Whenever a land you control enters, double the power of target creature you control until end of turn.
> Warp {2}{G}

Legal in this deck (mono-G identity). Not a Game Changer.
Ruling (2025-07-25): "double" means +X/+0, where X is the power when the effect starts to apply.

Price: USD $3.10 (foil $3.42), fetched 2026-12-10 22:49 UTC. Under the $40 cap. Price
plays no part in the verdict, and the NO would stand if the card were free.

## Steel-man

- It has land text, which is the deck's tiebreaker. Doubling stacks for each land, so it
  multiplies rather than adds. The rubric's closing filter favours cards like that.
- This deck makes a lot of landfall triggers. Aesi, Azusa, Exploration, Dryad and Oracle
  give extra land drops, and the fetch lands (Fabled Passage, Evolving Wilds,
  Terramorphic Expanse) each trigger landfall twice. Ancient Greenwarden makes it
  "trigger an additional time". Three triggers multiply a creature's power by 8.
- Warp costs {2}{G}. For three mana you get a one-turn pump that comes back later.
- It works with the deck's three creatures that have their own trample (script grep):
  **Cultivator Colossus** ("power and toughness are each equal to the number of lands
  you control"), **Mossborn Hydra** (trample, doubles its own counters on landfall) and
  **Rampaging Baloths** (6/6 trample). **Overwhelming Stampede** uses "the greatest power
  among creatures you control", so doubling first increases the team-wide pump.
- Spellbook: completes 0 new combos (baseline 10). EDHREC: in 6.4% of Aesi decks (878/13,742).

## Attack

1. **It kills one player per turn, and only with trample.** Every doubling happens at
   sorcery speed, before blockers are declared, so the table sees the 40-power creature
   coming and blocks it with a token. The kill needs a trample body already on the
   battlefield. There are 6 trample sources in total: 3 creatures with their own
   trample (Baloths, Colossus, Mossborn) and 3 that grant it (Herd Heirloom, Overwhelming
   Stampede, Craterhoof). Two of the granters already kill the whole table on their own.
2. **It mostly makes already-winning boards win harder.** The best targets are Colossus at
   10+ lands and Mossborn Hydra after a few lands. Both already decide the game or force
   removal. When Harmonizer is the only creature you have, it doubles itself to 8/4 with
   no trample.
3. **The role is full.** This was counted in the Kalonian Hydra, Hexhaven and Jumbo
   Cactuar reviews and checked against today's list: Craterhoof, Overwhelming Stampede,
   Finale (X ≥ 10), Avenger, Rampaging Baloths, Greensleeves, Scute Swarm, Koma, Verdant
   Kraken, Cultivator Colossus and Mossborn Hydra.
4. **The Aesi commander-damage line falls short.** Aesi has power 5. Two doublings make
   20, one short of 21. Three doublings (40) also need Heirloom for trample, and they send
   the deck's only card-draw engine into combat.
5. **There's no good cut.** Jin-Gitaxias, the standing first cut, is already promised to
   Courser of Kruphix (2026-12-08). The next cuts are Yavimaya Elder and Propaganda, and
   both were kept for specific reasons (Elder recurs through Finale; Propaganda depends on
   the pod). Harmonizer doesn't beat either for a reason specific to this deck. It only
   beats them by "it's a strong card".

## Would change my mind

- A pod where games stall with big boards facing each other and no one can close. A
  repeatable one-player kill each turn is worth more there than in the turn 9–12 games
  the audit describes.
- The deck moving toward a single-threat plan (Voltron or commander damage) with more
  evasion.

## Counter-proposal

This is the same answer as the last four reviews: spend the slot on interaction. The
2026-09-01 audit's list (Krosan Grip, Reality Shift, An Offer You Can't Refuse, Aetherize)
is still not in the deck.
