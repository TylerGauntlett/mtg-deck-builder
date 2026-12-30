# burnt_offerings: Mutable Explorer (ADD, cut Ingot Chewer)

**STALE SYNC:** Moxfield returned HTTP 403 on 2026-12-30. The last synced list is from 2026-12-06T23:40:56.6Z.
This review treats the list the owner pasted on 2026-12-15 as the deck (differences are in the 2026-12-15 Hallowed Fountain review).
**Confirm Ingot Chewer and Foundation Breaker are both still in the deck** before swapping.

Context: Ashling, the Limitless · bracket 2 · no budget cap · unknown rotating 4-player pod.

## Verdict

**ADD, cut Ingot Chewer.** Moderate confidence: the card is good here, but the cut is close.
This reverses the 2026-11-30 forty-card batch, which rejected it in one line ("ramp/fixing, already 17 deep") without counting the second Mutavault from Ashling's copy.

## Verified text (Scryfall, fetched 2026-12-30 21:13-21:14 UTC)

> **Mutable Explorer** `{2}{G}` Creature (Shapeshifter), 1/1. Changeling. When this creature enters, create a tapped Mutavault token.
> Ruling: changeling "functions in all zones", so it is an Elemental spell in hand and gets Ashling's evoke.

> **Mutavault**: Land. {T}: Add {C}. {1}: This land becomes a 2/2 creature with all creature types until end of turn. It's still a land.

> **Ashling, the Limitless**: "Elemental permanent spells you cast from your hand gain evoke {4}… Whenever you sacrifice a nontoken Elemental, create a token that's a copy of it… At the beginning of your next end step, sacrifice it unless you pay {W}{U}{B}{R}{G}."

Identity G, legal, not a Game Changer. Its enters trigger has no target and always works.

## The owner's claim: correct, with a condition

- **Evoked for {4} with Ashling out:** original makes one Mutavault, the copy makes another. **Two lands total.**
- **Hard-cast for {2}{G}:** one land, and a 1/1 that stays.
- The evoke costs one more mana than the hard cast. It buys the second land.
- Only the Explorer copy has to be paid for or sacrificed. **Both Mutavaults stay for free.**

| Also in play | Mutavaults per evoke | Why |
|---|---|---|
| Ashling only | 2 | original + copy |
| Annie Joins Up | 3 | Ashling's trigger happens twice: 2 copies |
| Yarok | 4 | each enters trigger happens twice |
| Twinflame Travelers | 6 | 2 copies, and all three enters triggers happen twice |

## Steel-man

1. **Colourless mana pays the deck's main cost in full.** Evoke {4} is entirely generic. The lands can't pay the {W}{U}{B}{R}{G} keep cost, but they leave the coloured lands free for it.
2. **It speeds up the two turns that matter.** Counting lands only and one land drop every turn, an evoke on turn 4 gives:

   | Milestone | Without | With |
   |---|---|---|
   | Two {4} evokes in one turn (8 mana) | turn 8 | turn 6 |
   | One evoke + keep cost (9 mana) | turn 9 | turn 7 (colours permitting) |

   Other ramp shortens both columns.
3. **Landfall.** Each Mutavault entering triggers:
   - Omnath, Locus of Rage: a 5/5 Elemental each, plus 3 damage for each Explorer that dies
   - Omnath, Locus of the Roil: a +1/+1 counter each, and a card each at eight or more lands
   - Avenger of Zendikar: a counter on every Plant each
4. **Chromatic Lantern** (and Great Divide Guide, if it went in on 12-22) lets the Mutavaults tap for any colour.
5. **The value survives a creature wipe.** Lands stay through Blasphemous Act and Time Wipe unless animated. Most Ashling value is on creatures.

## Attack

1. **Mana is already deep** (about 14 nonland pieces). True, and it is why this isn't a free add. But only Cavalier of Thorns, Risen Reef and Celestial Reunion lines put extra lands in play, and Cavalier and Reef depend on what is on top. Explorer always hits.
2. **Turn 3 clash.** Ashling wants turn 3 too. Explorer is a turn 4 play, and in a hand without Ashling it is only one land for three mana.
3. **Weak late.** On an empty board on turn 12 it is two lands that become 2/2s for {1} each. Poor, though not dead.
4. **No colour fixing** without Lantern or Guide. The keep cost is still the deck's hardest payment.
5. **Animated Mutavaults are tokens**, so sacrificing one doesn't trigger Ashling. They are Elementals, though, so one dying does trigger Omnath, Locus of Rage.

None of these sinks it. Attack 1 decides that it needs a real cut.

## The cut

| Rank | Card | Reasoning |
|---|---|---|
| **1** | **Ingot Chewer** | Artifacts only. Foundation Breaker (evoke {1}{G}, also doubled), Titan of Industry (doubled) and Wistfulness (once; its copy has no mode) still cover artifacts, and all three hit enchantments too. Chewer's trigger also has no "may": with no other target, it must destroy one of your own artifacts |
| 2 | Gathering Stone | Same {4}, same role, now the third cost reducer behind Urza's Incubator and Herald's Horn. **Spared:** its {1} discount also gives two evokes on six lands, so it ties Explorer on that milestone, and it finds cards |
| 3 | Selvala | Non-Elemental, dies to wipes, bounced by Sunderflock. **Spared:** with a 5-power copy in play she alone pays the keep cost |
| - | Timeless Lotus, Jegantha | Among the few cards that pay WUBRG alone (12-01) |
| - | Any land | Never cut a land for a three-mana ramp creature |

**Consistency.** Chewer was spared three times for "two artifact kills for {R}". That is still true and is the real cost of this swap. It was also the named runner-up cut on 12-06 (nine-card batch). Since then Annie Joins Up has added a removal effect, and this add is a land engine rather than another additive finisher.

**Counts:** generators unchanged (Elemental for Elemental), mana +1, artifact answers 4 to 3, average MV down slightly (5 out, 3 in).

## Community and combos

- EDHREC, 2026-12-30: Explorer is in **3.0%** of Ashling decks (937/31,099). Ingot Chewer is in 46.1% (14,332), Foundation Breaker in 75.9% (23,589).
- **The numbers disagree with this verdict.** The case rests on this list having two Omnaths, Avenger, Twinflame, Yarok and Annie to multiply the lands. That disagreement is part of why confidence is only moderate.
- Commander Spellbook (`combos.py --add`): baseline 0, 0 new.

## Price

$1.79 (Scryfall, 2026-12-30 21:13 UTC). Not a factor.

## What would change this

- **Artifact decks are common in your pod:** keep Chewer. Cut Gathering Stone instead only if its upkeep look rarely finds anything.
- **Foundation Breaker has left the deck:** don't cut Chewer.
- **You often run out of cards rather than mana:** this becomes NO. Track which one stops your second evoke on turns 6-8.
