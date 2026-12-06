# Metallic Mimic (markov_chains)

- Date: 2026-12-06. Moxfield last updated **2026-11-23T18:28:31.793Z** (sync exit 0; 100 cards, 90 distinct).
- Edgar Markov · bracket 3 · $40/card cap.
- Price: **$1.03**, Scryfall, fetched **2026-12-06 17:46 UTC**. Well under the cap. The NO below would hold if the card were free.
- Colourless, Commander legal, not a Game Changer.
- EDHREC: 3,669 of 53,461 Edgar Markov decks (**6.9%**).
- Commander Spellbook: **0** new combos (baseline 2). There are 5 near-combos, all built around persist creatures or Murderous Redcap, and the deck runs neither.

## Verdict: NO

This would be the 7th way to grow the Vampire team, in the deck's deepest category. It's also the only Vampire in the list that **doesn't trigger Edgar**. And it doesn't beat any of the lords the deck already runs.

## The card, verified

> **Metallic Mimic** `{2}`: Artifact Creature, Shapeshifter, 2/1
> As this creature enters, choose a creature type.
> This creature is the chosen type in addition to its other types.
> Each other creature you control of the chosen type enters with an additional +1/+1 counter on it.

Rulings: creatures of the chosen type that enter **at the same time** as Mimic don't get a counter. The chosen type is set **as it enters**.

## Steel-man

It's a colourless 2-drop you can cast off any land on turn 2. Choose Vampire, and every later Edgar eminence token, Coffin token, Baron Bertram token and Vampire spell enters as a 2/2 or bigger. Those counters are **permanent**, unlike the five static lords' bonuses, which vanish when the lord dies. So the board keeps its size through spot removal on a lord. The counters also add toughness, which is the hole the Heraldic Banner review (2026-10-28) pointed out in +1/+0 effects. On the battlefield it's a Vampire too, so the lords pump it and Anowon's upkeep sacrifice skips it.

## Why the case fails

**1. Mimic isn't a Vampire spell.** Its card type is Shapeshifter, and it only becomes a Vampire as it enters. So, from the verified text:
- Edgar's eminence ("Whenever you cast another **Vampire spell**") doesn't trigger, so you don't get a token.
- Herald's Horn (chosen type: Vampire) doesn't make it cheaper and won't reveal it.
- Voldaren Estate's coloured mana ("Spend this mana only to cast a **Vampire spell**") can't pay for it. That doesn't matter much, because it costs only generic mana.
- Forerunner of the Legion can't find it.

Every other Vampire in the list brings a 1/1 with it as long as Edgar is in the command zone. Mimic gives that token up. Mimic + token is 2 bodies from Edgar alone. Legion Lieutenant + token is 2 bodies, and both get bigger.

**2. It's an anthem, and the deck has plenty.** Static "other Vampires get +X" effects in the list (from `cards.md`): Legion Lieutenant, Captivating Vampire, Edgar Charmed Groom, Stromkirk Captain, Lord of Lineage (Bloodline Keeper's back face, +2/+2). That's **5**. Cordial Vampire adds repeatable counters. The 2026-09-03 review counted 18 pump effects overall. Door of Destinies, Vanquisher's Banner and Heraldic Banner were each rejected as one more of these. Mimic is **additive**: it adds one more effect to a category that's already deep. It doesn't multiply anything the deck does.

**3. Rate and duration compared with the closest card.** Legion Lieutenant costs the same 2 mana.
- Legion Lieutenant: +1/+1 to **every** other Vampire, including the ones already on the battlefield, **while it lives**.
- Mimic: +1 to each Vampire that enters **after** it, **forever**.

Mimic is better only if the lord is removed and you keep making Vampires afterwards. It's worse whenever you draw it late onto an existing board: the board you already have gets nothing. Played on turn 2 it's at its best, but on turn 2 Lieutenant does the same job and brings an eminence token as well.

**4. Board size doesn't win the drain games.** The Banner review found that none of the deck's drain payoffs read power. When Edgar is answered and the deck falls back to aristocrats, the counters do nothing. A creature's death triggers Blood Artist, Cruel Celebrant and Grave Pact the same way whether it's a 1/1 or a 2/2.

**5. Small anti-synergy with Skullclamp.** Skullclamp gives "+1/-1", so a 1/1 token with Skullclamp equipped dies right away and you draw 2. A token that entered with Mimic's counter survives Skullclamp, so drawing off it costs a sacrifice outlet activation. The lords already cause the same problem while they're on the battlefield. Mimic makes it permanent.

**6. Worst case.** Topdecked on turn 12 with an empty board, after a wipe: a 2/1 that improves future draws and does nothing right now. Opening hand: fine, but Lieutenant is better in the same slot.

**7. Combos (bracket check).** Mimic is a well-known piece of persist loops. `combos.py` finds 5 near-combos (Viscera Seer, Carrion Feeder and Bartolomé each paired with a persist creature, plus Murderous Redcap). None of them are complete in this deck. If you ever added a persist creature, this would become a 3-card infinite that only needs Mimic + a free sac outlet. That conflicts with the "no early infinites" rule. It isn't a veto today, but it's another reason not to add it.

## Disagreement check

EDHREC puts it in 6.9% of Edgar decks. It's popular in decks like Magda (65.9%) and Hakbal (52.9%), where Mimic is the only cheap lord available or the commander pays off counters. Edgar has plenty of cheap Vampire lords, and nothing in this list rewards counters. The community's low number agrees with this verdict for the same reason.

## Cut

There's no cut to pay for it. If anything left, it would be one of the static lords, and Mimic doesn't beat any of them:
- **Stromkirk Captain** is the closest: 3 mana and needs red. But it gives team-wide first strike, which Mimic can't, and it brings an eminence token.
- **Captivating Vampire** steals creatures with its tap-five ability.
- **Legion Lieutenant** is better at the same cost, as covered above.

The 10-30, 11-02 and 12-02 reviews found nothing else to cut, and this review doesn't change that.

## Speed premise

This verdict doesn't depend on how long games run. In fast games, Lieutenant does the same job immediately and brings a token. In long games, the drain plan decides more games, and counters don't feed it.

## Sources

- `card_facts.py lookup "Metallic Mimic" "Herald's Horn" "Legion Lieutenant" "Captivating Vampire" "Edgar, Charmed Groom" "Cordial Vampire" "Stromkirk Captain" "Edgar Markov" --deck markov_chains --rulings`, 2026-12-06 17:46 UTC.
- `card_facts.py lookup "Voldaren Estate" "Skullclamp" "Carrion Feeder" "Anowon, the Ruin Sage"`, 2026-12-06 17:47 UTC.
- `edhrec.py card "Metallic Mimic" --deck markov_chains`: Edgar Markov 3,669/53,461 (6.9%).
- `combos.py markov_chains --add "Metallic Mimic" --near`: baseline 2, 0 new, 5 near.
