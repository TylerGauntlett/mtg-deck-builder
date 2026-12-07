# burnt_offerings: Caretaker's Talent (NO)

## Inputs

- Moxfield list last updated **2026-12-06T23:40:56.6Z** (sync exit 0, 100 cards, 90 distinct).
- Caretaker's Talent costs **$12.47** (foil $13.42), from Scryfall at **2026-12-07 00:47 UTC**. It is legal, inside the colour identity (W) and not a Game Changer.
- EDHREC: Talent is not on Ashling, the Limitless's commander page. The card endpoint returned **HTTP 403**, so there's no exact inclusion figure.
- Commander Spellbook (`combos.py --add`): **0 new combos, 0 near-misses** (the baseline has 0).

## Verified text

`{2}{W}` Enchantment — Class.
- **L1:** "Whenever one or more tokens you control enter, draw a card. This ability triggers only once each turn."
- **L2 (`{W}`):** "When this Class becomes level 2, create a token that's a copy of target token you control." Ruling: the copy "copies the characteristics of the original token as stated by the effect that created the original token".
- **L3 (`{3}{W}`):** "Creature tokens you control get +2/+2."

## Best case

This deck is a better home for Talent than Markov Chains, because **Ashling's main action makes a token.** Her text says "Whenever you sacrifice a nontoken Elemental, create a token that's a copy of it." So L1 reads close to "draw a card on any turn you evoke." That refills the hand, and evoke is the action that empties it.
- **L2** for `{W}`: copy an Ashling token. The new copy didn't come from Ashling's effect, so it doesn't carry her "sacrifice it unless you pay {W}{U}{B}{R}{G}". **It's permanent**, and its enters trigger fires again.
- **L3:** the temporary copies get +2/+2. That pushes Shriekmaw (3/2) and Mulldrifter (2/2) to power 4+ for Garruk's Uprising.

Token sources in the deck, all on the "you control" side: Ashling (every evoke, Incandescent Soulstoke's end-step sacrifice, Descendants' Fury), Avenger of Zendikar, Belonging, Omnath Locus of Rage (landfall), Vernal Sovereign, Titan of Industry, Springleaf Parade, Replicator, Mass of Mysteries' myriad, and five Incarnations with encore. **The density test passes easily.**

## Why NO

1. **The engine role is already filled at a better rate.** Compared as effect × frequency × duration:
   - **Talent L1:** 1 card, at most **once per turn**, from any token. Permanent.
   - **Garruk's Uprising** ({2}{G}, already in the deck): "Whenever a creature you control with power 4 or greater enters, draw a card." That's 1 card per qualifying creature, with **no per-turn cap**. Permanent. It also gives the team trample.

   **17 Elementals in the deck have power 4 or more**, and their Ashling copies are the same size. Omnath Rage's 5/5s and Titan's 4/4 Rhino qualify too. On the turns where Talent would draw, Uprising usually draws as well, and on a multi-evoke turn it draws more than once while Talent stops at one. Talent's real edge is turns where you only evoke small Elementals (Mulldrifter, Shriekmaw, Slithermuse, Foundation Breaker, Ingot Chewer). Most of those already draw cards or remove something on their own. This is the same rate on the same event as Uprising, so it adds to the deck rather than multiplying anything.
2. **Card draw isn't the gap.** Every review since 11-30 found draw deep: Mulldrifter, Shinestriker, Slithermuse, Wistfulness, Subterfuge, Garruk's Uprising, Jenova, Selvala, Baxter Building, plus recursion from Greenwarden and Graveshifter. The 12-06 shape review lists two open gaps:
   - **protection for Ashling**, with 1 card (Malakir Rebirth)
   - **cost reduction**

   Talent fills neither. The deck usually loses when Ashling dies or mana runs short, not when it runs out of cards.
3. **It isn't an Elemental.** Talent gets no evoke and no Ashling copy. Urza's Incubator, Gathering Stone, Smokebraider and Flamebraider can't help pay for it, and neither can the coloured mana from Unclaimed Territory, Secluded Courtyard or Primal Beyond. On turn 3 it competes with Ashling and Urza's Incubator for the same mana.
4. **L2 and L3 are a lot of mana for this deck.** L2 is good, but it happens once: one extra enters trigger and one permanent copy. L3 brings the total to 8 mana, in a deck whose spare mana already goes to the next {4} evoke and the WUBRG keep cost.
5. **There's no free slot.** The 12-06 batch found exactly three cuttable slots. Fellwar Stone has gone for Urza's Incubator. Primal Beyond and Time Wipe are still in the list, but they're held for Living Death and Promise of Loyalty, which you haven't applied yet. Past those, the cut would be Jenova, Replicator or Descendants' Fury, and each has a standing defence in an earlier review.

**If it were free:** the NO stands. Price is not part of the reasoning.

**Speed premise:** none of this depends on how fast the deck is. The rejection rests on redundancy with Garruk's Uprising and on what the deck is short of.

**Community check:** Talent doesn't appear on Ashling's EDHREC page, so inclusion is low. That agrees with the NO, for a reason specific to this deck: Uprising already turns Ashling's big copies into cards.

## Counter-proposal

None for draw. The real gap is protection (Heroic Intervention / Lightning Greaves, pointed to since 11-30).

## If you want it anyway

The like-for-like cut is **Jenova, Ancient Calamity**. Both are non-Elemental, 3 mana, and draw. Jenova needs a Mutant to die during your turn. Talent needs only a token to enter, which happens far more reliably here. That's the one swap I'd call roughly even, not an upgrade.

## Revision (same day): Living Death and Promise of Loyalty declined

The owner is **not** making the Primal Beyond → Living Death or Time Wipe → Promise of Loyalty swaps. Neither slot is reserved any more, so **reason 5 ("there's no free slot") no longer applies.** I re-ran the cut against those two slots:

- **Time Wipe: don't cut it for Talent.** It's one of the deck's two real wipes, with Blasphemous Act. The 12-02 wipe-count review set two as the floor ("Two real wipes is the normal amount"). Cutting it for a draw engine would leave one wipe to fund a category that is already deep.
- **Primal Beyond: cuttable.** Its coloured mana is "Spend this mana only to cast an Elemental spell or activate an ability of an Elemental". The move to 36 lands was justified by cost reduction, and Urza's Incubator is now in the list.

**The verdict is still NO.** Reasons 1–3 were never about the slot:
1. Garruk's Uprising already turns Ashling's power-4+ copies into cards, with no per-turn cap.
2. Card draw isn't the gap.
3. Talent isn't an Elemental.

A free slot should go to the gap the 12-06 shape review named: **protection for Ashling (still 1 card, Malakir Rebirth).** Verified 2026-12-07 01:27 UTC:
- **Heroic Intervention** ($8.88, G, instant): "Permanents you control gain hexproof and indestructible until end of turn." It also saves the board from a wipe.
- **Lightning Greaves** ($3.43, colourless): "Equipped creature has haste and shroud… Equip {0}". It protects Ashling permanently against targeted removal, but not against wipes.

So: **Primal Beyond → Heroic Intervention** is the swap I'd make, and Greaves is the alternative. Neither card has been through the full rubric yet, so run a review on whichever you pick before adding it.
