# The Needs of the Many (markov_chains)

- Date: 2026-12-03. Moxfield last updated **2026-11-23T18:28:31.793Z** (sync exit 0; 100 cards, 90 distinct).
- Edgar Markov · bracket 3 · $40/card cap. Game Changers in the list: Necropotence, Teferi's Protection.
- Price: $4.10 (foil $5.30), Scryfall, fetched **2026-12-03 02:43 UTC**. Under the cap. The verdict would be the same if the card were free.
- Legal (white), not a Game Changer. Commander Spellbook: **0** new combos (baseline 2).
- EDHREC: 35 of 3,976 Edgar Markov decks (0.9%). Its top commanders are Star Trek precon commanders.

## Verdict: ADD, in the Teferi's Protection slot, instead of Bolt Bend

Teferi's Protection is still in the Moxfield list. The 2026-11-24 review (Addendum 1) already decided it should go (Armageddon has left the pod, and it shuts off the life-change engine) and put Bolt Bend in its place. That swap hasn't been made yet. So the real question is **which card fills that slot**. The Needs of the Many is the better fit.

## The card, verified

`{1}{W}` Instant: "As an additional cost to cast this spell, sacrifice a creature. Creatures you control gain hexproof and indestructible until end of turn. You gain hexproof until end of turn. Prevent all damage that would be dealt to you this turn. Exile The Needs of the Many." No official rulings.

Bolt Bend, re-fetched 02:44 UTC: `{3}{R}` Instant, "costs {3} less to cast if you control a creature with power 4 or greater. Change the target of target spell or ability with a single target."

## What each card covers once Teferi's leaves

| Threat | Already covered by (after Teferi's) | Bolt Bend | Needs of the Many |
|---|---|---|---|
| Destroy wipe (Wrath, Damnation) | Clever Concealment, Akroma's Will | no | **yes** (indestructible) |
| Damage wipe (Blasphemous Act style) | Clever Concealment, Akroma's Will | no | **yes** |
| Exile wipe (Farewell), -X/-X wipe, edicts | Clever Concealment (Farewell only) | no | no |
| Spot removal on a creature | Akroma's Will, Clever Concealment, Malakir Rebirth | yes, and it redirects the removal | yes (hexproof for the whole board) |
| Spot removal on an enchantment (Grave Pact, Necropotence) | Clever Concealment | **yes** | no |
| Lethal damage aimed at you | nothing | only one single-target burn spell | **yes**, damage only, this turn |

The 11-24 review itself said Bolt Bend "adds a fourth answer to single-target removal, which already has three," and then accepted it anyway because the slot was open. The Needs of the Many is also a fourth answer to spot removal on creatures. But it is also the third answer to a creature wipe, which matters most for a go-wide deck, and the cheapest one: Clever Concealment is 4 mana with convoke, and Akroma's Will is 4. It also covers part of the one job the earlier review warned would be lost with Teferi's: "protection for yourself from lethal damage."

## The sacrifice is a cost the deck wants to pay

The extra cost is a free death in this deck. Grouped by trigger scope, from `cards.md`:

- **Any creature dies:** Blood Artist, Cordial Vampire, Vein Ripper, Blade of the Bloodchief, Elenda ("another creature"), High-Society Hunter ("another **nontoken** creature", so only if you sacrifice a nontoken creature)
- **A creature you control dies:** Grave Pact, Bastion of Remembrance, Cruel Celebrant, Edgar, Ancient Bloodlord ("another creature … you control"), Skullclamp (equipped creature)
- **Sacrifice triggers:** Carmen ("a player sacrifices a permanent"), Mirkwood Bats ("sacrifice a token")

Cast in response to a wrath with Grave Pact out, the board survives and every opponent sacrifices a creature before the wrath resolves.

## Steel-man for Bolt Bend, and why it still loses

Bolt Bend at `{R}` is a counterspell and a removal spell at once, and it is the only one of the two that can save Grave Pact or Necropotence from Disenchant-type removal. That's a real point, since Clever Concealment would be the only other answer to that once Teferi's leaves. Against it:

- It does nothing against wipes.
- Its discount isn't guaranteed early.
- Red is the deck's thinnest colour: 12 lands produce R, and one of them is Voldaren Estate, which only pays for Vampire spells. White has 16 lands (Voldaren Estate included).

For a deck whose plan is a wide board, a wrath is the bigger threat.

## Costs, stated plainly

- It's a one-shot (it exiles itself), like Teferi's.
- It does nothing against Farewell, -X/-X, edicts or life loss. Clever Concealment is still the only answer to exile wipes.
- It protects creatures only. Enchantments are as exposed as they would be after the Bolt Bend swap, apart from the one card Bolt Bend would have saved.
- It needs a creature to sacrifice. If you have no creatures, you have nothing to protect anyway.

## Cut

**Teferi's Protection.** This uses the reasoning already in `2026-11-24-bolt-bend-for-teferis-protection.md` Addendum 1, and doesn't add any new reason. Game Changers go 2 → 1. No second cut is needed: the 10-30, 11-02 and 12-02 reviews found no further cuttable card, and nothing here changes that.

Runner-up for the slot: **Bolt Bend** (ADD IF the thing actually killing your enchantments is targeted removal rather than wipes). The two don't fit together without a second cut.

## Open question

The verdict depends on one thing about how games go: **when the board dies, is it to a creature wipe, or are Grave Pact and Necropotence dying to targeted removal?** If it's the second, Bolt Bend stays the pick.

## Figures used

- Scryfall, 2026-12-03 02:43–02:44 UTC: The Needs of the Many $4.10, Bolt Bend $7.14.
- EDHREC card page: Edgar Markov 35/3,976 decks (0.9%).
- `combos.py --add`: 0 new combos.
