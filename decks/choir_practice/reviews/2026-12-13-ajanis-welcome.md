# Ajani's Welcome (2026-12-13): NO. Of the two decks it fits Choir Practice better, but it doesn't beat anything in Choir

**STALE SYNC.** Moxfield returned HTTP 403. This uses the last sync, Moxfield updated **2026-11-16T22:56:16.937Z**, plus the user's pasted changes from 2026-12-09 (see the 12-10 Coat of Arms review). **Confirm the named card is still in the deck** before you act on it.

Asked as "Markov Chains or Choir Practice?" The Markov Chains half is in `decks/markov_chains/reviews/2026-12-13-ajanis-welcome.md`.

## Verified text (Scryfall, fetched 2026-12-13 23:05 UTC)

> **Ajani's Welcome** `{W}` Enchantment
> Whenever a creature you control enters, you gain 1 life.

Legal and mono-white, so it's legal in both decks. Not a Game Changer. No official rulings. Price **$3.63** (23:05 UTC). That's under the $40 cap and plays no part in the verdict.

**Scope:** "a creature **you control**" means it ignores opponents' creatures. It triggers on any player's turn and isn't targeted. It counts **every** creature type, tokens included.

## Which deck it fits

Choir Practice, clearly. The card does almost nothing alone (1 life). Its value depends on payoffs for "whenever you gain life":

| | Choir Practice | Markov Chains |
|---|---|---|
| A counter for every lifegain trigger | Archangel of Thune (each creature), Lyra, Archangel of Dawn (each Angel), Exemplar of Light (itself, plus a draw once a turn) | none |
| Life thresholds per turn or per game | Resplendent Angel (5/turn), Valkyrie Harbinger (4/turn), Ob Nixilis, the Ascended (any gain), Righteous Valkyrie (+7), Angel of Destiny (+15) | none |
| Drain on a lifegain trigger | none | Vito, Thorn of the Dusk Rose; Marauding Blight-Priest |
| Amplifier | Angel of Vitality (+1 per gain, so 2 life per creature) | none |

## Steel-man (Choir)

1. **It's a separate trigger, so Thune counts it.** Thune triggers once for each life-gain event. With Thune out, every creature that enters puts a +1/+1 counter on your whole team. That's a second Cathars' Crusade for 1 mana. Lyra, Archangel of Dawn does the same for Angels.
2. **It counts non-Angels.** Servos, Spirits, the Emperor's Samurai and Castle Ardenvale's Humans all count. Bishop of Wings, Seraph Sanctuary and Righteous Valkyrie (Angels or Clerics only) don't count them.
3. **It survives creature wipes.** The 12-08 pod report says wipes are common, and Bishop and Righteous Valkyrie die in them.
4. **It's cheap.** At MV 1, in a deck with an average non-land MV of 3.59.

## Attack

1. **It feeds a category the deck already has plenty of.** The 10-30 Authority of the Consuls review added Authority because it was a lifegain source that *didn't* key off your own creatures entering. Its words were "a multiplier on the existing engine, not a 12th feeder." Ajani's Welcome is that 12th feeder. Every Angel that enters already triggers Bishop of Wings (4), Seraph Sanctuary (1) and Righteous Valkyrie (its toughness). So with Thune out, each Angel already gives 3 separate counter waves. Welcome makes it 4. Each extra trigger adds less than the one before.
2. **The wipe argument only half works.** The enchantment survives the wipe, but the payoffs (Thune, Lyra AoD, Exemplar, Harbinger, Resplendent) are all creatures and die. After a wipe it's 1 life per creature until a payoff comes back. It's the same weakness the 10-30 review noted for Authority ("1 mana for a card that does nothing alone"), and the deck already runs that card.
3. **The thresholds don't need it.** Resplendent needs 5 in a turn, and one Angel entering gives Bishop 4 + Sanctuary 1 = 5 already. Harbinger needs 4, which Bishop covers alone. Ob Nixilis needs any gain at all.
4. **It's a bad topdeck.** On turn 10 or later, which is how long this pod's games go, it's a 1-mana card that does nothing on that turn.
5. **No combos:** `combos.py --add --near`: baseline 0, 0 new, 0 near.

## The cut test

The standing next cut is **Kindred Judgment** (12-10 review). It's `{5}{W}{W}` Sorcery: "Choose a creature type. Destroy all creatures that aren't of the chosen type." To earn the slot, Welcome would have to beat it. It doesn't:

- Kindred Judgment is a **wipe that spares your Angels**, and this pod wins on the ground. Welcome would trade the deck's interaction for a 12th engine feeder, which takes from the thin category to add to the deep one.
- Kindred Judgment is weak (7 mana, and it kills your non-Angels). But if that slot opens, it should go to whatever role the deck is short on, not to more lifegain.

**Verdict: NO.** The rejection doesn't depend on price, and it would stand if the card were free.

## What would change it

- If Thune and Lyra, Archangel of Dawn are often on the battlefield when you're casting lots of non-Angel tokens, Welcome's unique coverage (non-Angels) starts to matter. Report it and I'll re-check.
- If Bishop of Wings or Seraph Sanctuary leaves the list, the feeder count drops and this becomes a closer call.

## Sources

- Moxfield: 403. Last sync 2026-11-16T22:56:16.937Z.
- Scryfall `card_facts.py lookup`: Ajani's Welcome, 2026-12-13 23:05 UTC. Kindred Judgment and Giada, Font of Hope, 23:06 UTC.
- EDHREC: **unavailable** (HTTP 403 on the card endpoint, 2026-12-13). No inclusion figure was used.
- Commander Spellbook via `combos.py`, 2026-12-13.
