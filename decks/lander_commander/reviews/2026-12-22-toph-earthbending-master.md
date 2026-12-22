# Toph, Earthbending Master: lander_commander review (2026-12-22)

- **Moxfield sync: STALE.** Moxfield returned HTTP 403. Graded against the last sync
  (Moxfield updated 2026-12-06T19:39:37.797Z). **Confirm the named cut is still in the deck.**
- **Verdict: ADD, replacing Hexhaven Invigorator.**
- The request said "Top, earthbender master"; read as Toph, Earthbending Master. (Toph,
  Greatest Earthbender is red-green, so illegal under Aesi.)

## The card (Scryfall, fetched 2026-12-22 02:56 UTC)

> Toph, Earthbending Master {3}{G}. Legendary Creature, 2/4
> Landfall — Whenever a land you control enters, you get an experience counter.
> Whenever you attack, earthbend X, where X is the number of experience counters you have.
> (Target land you control becomes a 0/0 creature with haste that's still a land. Put X
> +1/+1 counters on it. When it dies or is exiled, return it to the battlefield tapped.)

Legal, identity G, not a Game Changer. Rulings (2025-10-02): experience stays with you if
Toph dies, and the animated land keeps its other types and abilities.

Scope: "whenever **you attack**" means any attacker, not Toph herself. It happens once per
attack, on your turn.

**Price:** USD $39.66 (foil $40.96), 34 cents under the $40 cap. Price plays no part in
the verdict.

## Steel-man

1. **She makes sacrifice lands reusable without a land drop.** Earthbend an untapped
   Evolving Wilds, then crack it. It was a creature, so it dies and returns tapped. On each
   later attack that is two landfall triggers (the basic and the returning land) and one
   extra land. With Aesi it is also two cards. Free to crack: Evolving Wilds, Terramorphic
   Expanse, Fabled Passage. With a mana cost: Myriad Landscape, Blighted Woodland, and
   Waterlogged Grove (draws a card instead of fetching).
2. **That helps a measured weakness.** The audit found the extra land drops short of lands
   to play. This puts lands straight onto the battlefield.
3. **With no sacrifice land she makes a growing threat**, which comes back as a land if it
   is destroyed or exiled. Ancient Greenwarden doubles the experience.

## Attack

- **Slow to start.** Unless something else can attack, she does nothing the turn she lands.
- **Sacrifice-land density is moderate.** In 20 cards seen, the chance of at least one of
  the five fetching lands is about 68%, and about 50% for the three free ones. Otherwise
  she is a one-body beater with no trample, in the deck's most crowded role.
- **It is one or the other.** Cracking the land loses its counters (not your experience).
- **She answers none of the audit's gaps** (instant-speed interaction, sweepers, graveyard
  hate). Neither does the card she replaces.
- **Bounce** returns the animated land to hand, not to the battlefield.

## Combo and bracket check

`combos.py --add` reports 2 new combos (baseline 10). Both need **Toph + Springheart
Nantuko + one of Lotus Cobra / Tireless Provisioner**:

After Toph animates a land that taps for {G} (e.g. a Forest), bestow Nantuko on it and play
a land. Each landfall makes one mana, pays {1}{G} with the previous token's mana, and copies
the land. Result: infinite landfall.

- The house rule bars intentional early **two-card** infinites. This is three cards plus an
  attack and a land drop, so it is not a veto. The deck already has three-card infinites
  through Kodama of the East Tree.
- It is cheaper than those: 8 mana across three cards, spread over turns, so it can come up
  before Kodama's lines would.
- The 2026-08-31 review rejected Nissa, Who Shakes the World partly because she completed a
  Nantuko infinite. That was judged a two-card line; this one needs a third card.
- If the pod dislikes it, Nantuko is the piece to remove, or simply decline to pay.

## Community check

Toph is absent from EDHREC's Aesi page, its Landfall and Lands Matter themes, and the
Tatyova page. She is in 3.8% of Omnath, Locus of Creation decks (459/11,984) and 2.7% of
Hearthhull decks (800/29,346). Her homes are earthbend commanders (Bumi, Unleashed 60.4%).
This is real evidence against her being a staple here. Price probably explains some of it,
but that is a guess. The verdict rests on beating one specific weak card, not on her being
a top landfall card.

## Cut

| Rank | Card | Why |
|---|---|---|
| **1** | **Hexhaven Invigorator** (MV 4) | Same mana value and role. Its land search needs it to be dealt damage, and nothing in the 99 does that (re-checked today), so opponents control it. Toph works from your own land drops and attacks. Also {G}{G}{G}{G} becomes {3}{G}. |
| 2 | Jin-Gitaxias, Progress Tyrant (MV 7) | No land text and the standing first cut, but already assigned to Courser of Kruphix (2026-12-08). If you skipped Courser, cut Jin and keep Hexhaven. |
| 3 | Nissa, Worldsoul Speaker (MV 4) | Spared: the only card turning landfall into free permanents, and she needs no attack. |

What you lose: a 6/6 vigilance blocker. The 2026-11-26 review allowed Hexhaven if most
attacks on you come from a few big creatures. If it has been doing that job, use Jin.

Delta: lands 43, creatures 30 and average mana value unchanged; green pips 61 to 58.
Game Changers stay at **3/3** (Cyclonic Rift, Mystical Tutor, Rhystic Study; the count of 2
in `meta.json` is out of date).

## Unsure about

- Whether the Courser and Mistrise Village swaps were made.
- How often the pod leaves someone open to a small attacker. If attacking is rarely
  possible, Toph drops to a NO.
