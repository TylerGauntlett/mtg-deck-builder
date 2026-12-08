# Courser of Kruphix — lander_commander

- Date: 2026-12-08
- **Moxfield sync: STALE.** Moxfield returned HTTP 403. Graded against the last sync
  (Moxfield updated 2026-12-06T19:39:37.797Z). Confirm the named cut is still in the deck.
- Verdict: **ADD, replacing Jin-Gitaxias, Progress Tyrant** (confirm this is still in the deck)

## Card (Scryfall, fetched 2026-12-08 18:54 UTC)

> Courser of Kruphix {1}{G}{G}, Enchantment Creature — Centaur, 2/4
> Play with the top card of your library revealed.
> You may play lands from the top of your library.
> Landfall — Whenever a land you control enters, you gain 1 life.

Colour identity G, legal. Rulings that matter:
- Playing a land from the top "counts as your land play for the turn". Courser does
  **not** add land drops. It only gives existing drops a second source zone.
- The 2021-03-19 ruling: after playing a land off the top, the new top card is revealed,
  and you can play it if you have another land drop left.

Price: USD $1.95 (fetched 2026-12-08 18:54 UTC). Under the $40 cap. Price plays no part
in the verdict, and the verdict would be the same if the card were free.

## What the deck is short of

The deck has plenty of extra land drops and little to feed them. Counts are from a
grep of `cards.json`. Card text was checked live today.

- **Permanent extra-land-drop sources (5):** Aesi ("an additional land"), Azusa ("two
  additional lands"), Dryad of the Ilysian Grove, Exploration, Oracle of Mul Daya.
  Urban Evolution adds a one-shot drop.
- **Ways to play lands from a zone other than hand (3):** Oracle of Mul Daya (top of
  library), Ramunap Excavator and Ancient Greenwarden (graveyard). Only **one** of these
  uses the library, and it shares the 4-drop slot with everything else.

With Aesi plus Azusa you have four land drops a turn, but the hand usually runs out of
lands first. Every land played from the top skips the hand entirely. It is card
advantage, and with Aesi it also draws a card. That makes it the deck's preference, a
card that "converts lands into cards", in its purest form.

## Steel-man

1. **Card advantage with no extra land drop.** About 43% of the library is land (43 lands
   in 100). On Courser alone, a bit under half your turns give a free land, and the land in
   hand stays there. That works out to about +0.4 cards a turn on a 3-drop with 4 toughness.
2. **It scales with the deck's engine.** With k land drops, a revealed land refills the
   top and the chain keeps going (per the ruling). With Aesi each land is also a draw,
   and the draw itself can set up the next land on top. Synergy with five named, verified cards:
   Aesi, Azusa, Dryad, Exploration, Oracle of Mul Daya.
3. **It works with the deck's 15 shuffle effects.** These include Fabled Passage, Evolving
   Wilds, Terramorphic Expanse, Myriad Landscape, Blighted Woodland, Cultivate, Kodama's
   Reach, Rampant Growth and Search for Tomorrow. A nonland card on top can be shuffled
   away before you use the drop. Seeing the top card also helps you sequence Coiling
   Oracle: cast it when the top card is a spell, and play the land yourself when it's a land.
4. **It's a second copy of Oracle of Mul Daya's effect.** Oracle is the only top-of-library
   land source the deck has. Courser makes that effect show up about twice as often,
   for one mana less.
5. **The body holds the ground.** A 2/4 blocks the early 2- and 3-power attackers. The
   lifegain is a small bonus alongside Tatyova.

## Attack

- **No extra land drop.** On its own, Courser is a weaker Oracle of Mul Daya. Without Aesi,
  Azusa or another extra drop, it gives about 0.4 cards a turn. That's fine, but it isn't
  an engine. Answer: the deck has five permanent drop-adders plus a commander that is
  always available. The no-drop case is turns 3–5 at worst.
- **The top card is revealed.** Opponents see your next draw. If you Mystical Tutor
  something to the top, they see it, and it blocks the top-land plan for a turn.
  This is real but minor at a casual bracket 3 table.
- **GG at 3.** 13 Forests, Dryad, and basic-searching fetches and ramp make this easy.
  Green already has 61 of the deck's 83 coloured pips.
- **It doesn't fix a gap.** The 2026-08-31 audit's gaps were instant-speed interaction,
  artifact/enchantment answers, sweepers and graveyard hate. Courser addresses none of
  them. It strengthens the deck's core engine instead. That's the right job for a card
  replacing a 7-drop that also fixes no gap.
- **Speed premise:** not relevant. This is a 3-drop, not a grind card, so the verdict
  doesn't depend on how long games run in the pod.

## Community check

- EDHREC: Courser is in **23.8%** of Aesi decks (4215/17741). It's in 58.2% of Azusa decks
  and 22.9% of Tatyova decks. Overall rank 1391. It's a solid but not universal pick here,
  which matches "good in this exact shell".
- Commander Spellbook (`combos.py --add`): completes **0** new combos and puts 0 within
  reach. The baseline is 10. That means no bracket 3 combo concerns.

## Cut

| Rank | Card | Why |
|---|---|---|
| **1** | **Jin-Gitaxias, Progress Tyrant** (MV 7) | No land text. "Copy that spell … triggers only once each turn". It copies one of only 22 artifact/instant/sorcery cards, and most of those are ramp rocks and cheap spells. It's one of 8 creatures at MV 7+ (the others are Avenger, Cultivator Colossus, Koma, Nezahal and Verdant Kraken at 7, and Craterhoof and Terastodon at 8). The Spock, Kalonian Hydra, Hexhaven and Jumbo Cactuar reviews each named it next in line once Zendikar's Roil left. |
| 2 | Yavimaya Elder (MV 3) | It's slow value that puts lands *in hand*, the same job as Courser but worse with five drop-adders. It costs the same 3 mana, so the curve doesn't change. I'd still keep it over Jin: it's a sac-for-value creature that recurs through Finale. |
| 3 | Propaganda | It's defensive, and the right choice depends on the pod. Cut it only if your table rarely attacks you on purpose. |

Trading Jin (MV 7) for Courser (MV 3) lowers the non-land average a little. It doesn't
change pips in any meaningful way, adds one top-of-library land source (1 → 2) and
removes one top-end body (8 → 7 creatures at MV 7+).

**If you're keeping Jin on purpose** (for example, to punish a spellslinger at the table),
cut Yavimaya Elder instead. The ADD stands either way.

## Unsure about

- How often the table punishes the revealed top card. I'd guess almost never in casual pods.
- Whether the Mistrise Village-for-Island swap from 2026-12-07 has gone in. It doesn't
  affect this review, because Courser adds no Island dependency.
