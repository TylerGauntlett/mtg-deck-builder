# Ajani's Welcome (2026-12-13): NO

**STALE SYNC.** Moxfield returned HTTP 403. This uses the last sync, Moxfield updated **2026-12-07T04:41:38.987Z**.

Asked as "Markov Chains or Choir Practice?" Choir Practice is the better home for it (see `decks/choir_practice/reviews/2026-12-13-ajanis-welcome.md`), but it's a NO there too.

## Verified text (Scryfall, fetched 2026-12-13 23:05 UTC)

> **Ajani's Welcome** `{W}` Enchantment
> Whenever a creature you control enters, you gain 1 life.

Legal here (W fits Edgar's R/W/B). Not a Game Changer. **$3.63**, which isn't a factor in the verdict.

## Steel-man

Edgar's eminence and the token makers mean lots of creatures enter. If either lifegain-to-drain card is on the battlefield, each one becomes a ping:

- **Vito, Thorn of the Dusk Rose:** "Whenever you gain life, target opponent loses that much life." That's 1 to **one** opponent.
- **Marauding Blight-Priest:** "Whenever you gain life, each opponent loses 1 life."
- **Bloodletter of Aclazotz** doubles that loss on your turn.

## Attack

1. **There are only two payoffs, and both are creatures.** Without Vito or Blight-Priest out, it's 1 life per creature. That's the whole card most of the time, and both payoffs die in a creature wipe.
2. **The deck already has this effect unconditionally.** **Impact Tremors** (`{1}{R}`): "Whenever a creature you control enters, this enchantment deals 1 damage to each opponent." Same trigger, hits every opponent, and needs no second card. Welcome is the version of Tremors that needs a second piece.
3. **The deck doesn't need the life.** Blood Artist, Cruel Celebrant, Vein Ripper, Bloodthirsty Conqueror, Edgar, Ancient Bloodlord and the lifelink tokens already gain life as part of the plan.
4. **No combos:** `combos.py --add --near`: baseline 2, 0 new, 0 near.
5. **There's no slot.** The Legion's Landing review from earlier today found no cuttable card for a stronger 1-drop. Welcome is weaker than Landing.

**Verdict: NO.** The rejection doesn't depend on price, and it would stand if the card were free.

## Sources

- Moxfield: 403. Last sync 2026-12-07T04:41:38.987Z.
- Scryfall `card_facts.py lookup`, 2026-12-13 23:05–23:06 UTC: Ajani's Welcome, Vito, Marauding Blight-Priest, Impact Tremors.
- EDHREC: unavailable (HTTP 403).
- Commander Spellbook via `combos.py`, 2026-12-13.
