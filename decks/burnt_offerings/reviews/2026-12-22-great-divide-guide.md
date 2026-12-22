# burnt_offerings: Great Divide Guide (ADD, cut Primal Beyond)

**STALE SYNC:** Moxfield returned HTTP 403 on 2026-12-22. The last synced list is from 2026-12-06T23:40:56.6Z.
This review treats the list the owner pasted on 2026-12-15 as the deck (see the 2026-12-15 Hallowed Fountain review for how it differs from the sync).
**Confirm Primal Beyond is still in the deck** before swapping.

Context: Ashling, the Limitless · bracket 2 · no budget cap (the owner wants the mana base cheap) · unknown rotating 4-player pod.

## Verified text (card_facts.py, fetched 2026-12-22 03:16 UTC)

> **Great Divide Guide** `{1}{G}`, Creature (Human Scout Ally), 2/3
> Each land and Ally you control has "{T}: Add one mana of any color."
> Ruling (2025-10-02): it is an Ally, so it gives the ability to itself.

Colour identity G, so it's legal. Not a Game Changer. Not an Elemental.

**Scope:**
- **Whose permanents:** lands and Allies **you control**.
- **Turn:** any.
- **Targeted:** no.
- **Who chooses:** you.

## Steel-man

The deck's hardest colour demand isn't any card's mana cost. It's Ashling's keep cost: "sacrifice it unless you pay {W}{U}{B}{R}{G}" on every token, every turn. The 12-06 shape review recorded that this "is rarely paid before turn 7."
- **Guide on the battlefield:** any five untapped lands pay WUBRG.
- **The only other card that does that:** Chromatic Lantern ("Lands you control have '{T}: Add one mana of any color.'"), and it costs {3}. Guide is a second copy of that effect, one mana cheaper, and it also taps for mana itself.

## What already pays WUBRG and what can't

The spending restriction decides this, because the keep cost is paid while a triggered ability resolves. It is not a spell and not an activated ability.

| Pays the keep cost | Can't pay it |
|---|---|
| Chromatic Lantern (all lands any colour) | Smokebraider and Flamebraider: "Spend this mana only to cast Elemental spells or activate abilities of Elemental(s/ sources)" |
| Jegantha, the Wellspring: "{T}: Add {W}{U}{B}{R}{G}. This mana can't be spent to pay generic mana costs." | Primal Beyond: "Spend this mana only to cast an Elemental spell or activate an ability of an Elemental" |
| Timeless Lotus: "{T}: Add {W}{U}{B}{R}{G}" (costs {5} and enters tapped) | Abundant Countryside, Unclaimed Territory, Secluded Courtyard: colour for creature spells only (or the chosen type) |
| Faeburrow Elder: one of each colour among your permanents | |
| Selvala and Springleaf Parade (any colour, but each needs a board) | |

Only one item in the "pays" column comes down before turn 3: none. Guide would be the first card the deck can play on turn 2 that fixes every land.

## Attacks on the case

1. **It's not an Elemental.**
   - Ashling can't evoke it. Herald's Horn (if it names Elemental) doesn't discount it. Smokebraider and Flamebraider mana can't cast it.
   - meta.json makes on-theme Elementals a tiebreaker only, so this doesn't veto it.
2. **It's a fragile creature where Lantern is an artifact.** Blasphemous Act and Time Wipe in this deck kill it, and so does any opponent's removal. Lantern survives all of that, so Guide is the worse of the two copies. But the question is whether a second copy beats the worst card in the deck, not whether Guide beats Lantern.
3. **The deck already has plenty of ramp.** True, but Guide's main job is turning on every land, not adding mana. That's the specific gap the keep cost exposes.
4. **Synergy check (three verified cards):**
   - Chromatic Lantern: two copies of the effect make it much more likely you have one.
   - Ashling's keep cost.
   - The tapped-land base. With Guide, Kishla Village and Cori Mountain Monastery (each "{T}: Add" one colour only) tap for any colour.

   Three named cards, so the synergy claim holds.

The case survives. Attack 2 is real, but it argues for keeping Lantern as well, not against Guide.

## Community check

- EDHREC (overall rank 2528): its homes are Avatar/Ally decks (Toph, the First Metalbender 18,692/35,240; Avatar Aang 16,984/22,375). It isn't among Ashling's listed cards, and The Ur-Dragon runs it at 3.0%. It's an Ally-tribal card that most 5-colour players haven't picked up yet. That's popularity, not quality, so the case rests on the keep-cost analysis.
- Commander Spellbook (`combos.py --add --near`): baseline 0, 0 new, 0 near. No bracket concern.

## The cut

| Rank | Card | Why |
|---|---|---|
| **1** | **Primal Beyond** | The named land cut since 11-30. Its colour is Elemental-only, so it can't pay the keep cost or any noncreature spell. The 12-06 shape review says 36 lands + 3 MDFCs (Malakir Rebirth, Fell the Profane, Bala Ged Recovery) is enough, and Guide is a mana source that replaces the land. |
| 2 | Kishla Village | Makes only {G}, the surplus colour. Kept over Primal Beyond because its {G} is unrestricted and it has a surveil sink. |
| 3 | Exotic Orchard | Its colours depend on opponents' lands. Fine in an unknown pod, so it stays. |

Spared: nonland cards. The 12-06 shape counts are balanced, and taking a land slot doesn't disturb them.

## Verdict

**ADD Great Divide Guide, cut Primal Beyond.**

Price: $1.17 (Scryfall, 2026-12-22 03:16 UTC). Not a factor; the verdict would be the same if it were free.

## What would change this

- If the owner reports the keep cost is now paid routinely by turn 5–6, the gap is closed and this becomes NO.
- If Primal Beyond has already left the deck, Kishla Village is the cut instead.
