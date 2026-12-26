# Arnyn, Deathbloom Botanist (2026-12-26): NO

**STALE SYNC.** Moxfield returned HTTP 403; last sync is Moxfield updated **2026-12-07T04:41:38.987Z**. The user pasted the current list during this review (100 cards, same as the 12-17 paste), and every count below uses it. Against the sync:

- **In:** All-Out Assault, Bastion of Remembrance, Caretaker's Talent, Legion's Landing, Rebuff the Wicked, Sorin Markov
- **Out:** Clever Concealment, Edgar Ancient Bloodlord, Herald's Horn, Marauding Blight-Priest, Shared Animosity, Vito

## The card (Scryfall, 2026-12-26 21:20 UTC)

> `{2}{B}` Legendary Creature — Vampire Druid 2/2. Deathtouch.
> Whenever a creature **you control** with **power or toughness 1 or less** dies, **target opponent** loses 2 life and you gain 2 life.

Ruling (2026-03-20): it uses the creature's power or toughness "as it last existed on the battlefield". Lords and counters therefore count against it. Legal, not flagged as a Game Changer.

## Best case

A 3-mana Vampire (so it makes an eminence token) that drains 2 for each 1/1 sacrificed, twice Blood Artist's rate. With Viscera Seer or Bartolomé, five plain tokens are 10 damage to one player and 10 life. It is strongest when no lord is out, which includes some of the deck's worse draws. Bloodletter doubles the loss on your turn.

11 creatures in the 99 have base power or toughness 1 or less: Blood Artist, Bloodghast, Viscera Seer, Indulgent Aristocrat, Cruel Celebrant, Cordial Vampire, Elenda, Henrika (front), Master of Dark Rites, Bartolomé, Voice of Victory. All but Voice are Vampires.

## What killed it

**1. The deck switches it off.**

- **Static, straight away (5):** Legion Lieutenant, Stromkirk Captain, Captivating Vampire, Edgar Charmed Groom, All-Out Assault. One is enough to make every Vampire token a 2/2.
- **Conditional or counters (6):** Bloodline Keeper (flipped), Caretaker's Talent level 3, Cordial Vampire, Indulgent Aristocrat, Patron of the Vein, Elspeth's 0. Edgar's own attack trigger does it too.
- With one Vampire lord out, only **one** of the 10 small Vampires still qualifies: Blood Artist, as a 1/2.
- Chance of having drawn at least one of the 5 static ones: 48% in 12 cards, 57% in 15. For all 11: 78% and 85%. (Drawn, not necessarily in play.)

Still works through a lord: a creature wearing Skullclamp (+1/-1) that would otherwise be a 2/2, and non-Vampire tokens (Voice's Warriors, Elspeth's Soldiers, Bastion's Soldier), except under All-Out Assault or a token-wide pump. With Cordial out, sacrificing everything before its triggers resolve keeps plain tokens at 1/1.

**2. It would be the sixth death or sacrifice drain, and the only one with a size condition.**

| Card | Fires on | Per 1/1 token sacrificed | Size condition |
|---|---|---|---|
| Blood Artist | any creature dies | 1 to one player, gain 1 | no |
| Vein Ripper | any creature dies | 2 to one opponent, gain 2 | no |
| Cruel Celebrant | your creature or planeswalker dies | 1 to **each** opponent, gain 1 | no |
| Bastion of Remembrance | your creature dies | 1 to **each** opponent, gain 1 | no |
| Mirkwood Bats | you create **or** sacrifice a token | 1 to **each** opponent (again on creation) | no |
| **Arnyn** | your **small** creature dies | 2 to one opponent, gain 2 | **yes** |

With three opponents alive, Bastion does 3 total damage per death for the same mana, and it survives creature wipes.

**3. The healing has no follow-up now.** Vito and Marauding Blight-Priest were the "whenever you gain life" payoffs, and both are out. The current 99 has none, so the 2 life is only 2 life.

**4. No cut it clearly beats.** Anowon, the Ruin Sage is the weakest slot (named cut on 12-07), but it is repeating removal against each opponent; Arnyn adds to a category already five deep. Runners-up, all spared: Ghostly Prison (different role, deterrence), High-Society Hunter (draws on nontoken deaths), Cruel Celebrant (same role, cheaper, hits everyone, unconditional).

## Community and combos

- EDHREC: 1,724 / 23,001 Edgar Markov decks (7.5%). Low, consistent with the NO.
- Commander Spellbook, run on the pasted list: 0 combos in the deck, 0 new, 0 near.

## Counter-proposal: Vito, if Anowon's slot opens

The goal was more damage and healing from each sacrifice. **Vito, Thorn of the Dusk Rose** (`{2}{B}`: "Whenever you gain life, target opponent loses that much life") does that at any token size, by turning the life from Blood Artist, Cruel Celebrant, Bastion, Vein Ripper and Sanctum Seeker into damage. It needs one of those out; Arnyn doesn't.

Vito left the list since 12-07 and the reason isn't recorded, so this is a suggestion, not an ADD. It also completes one infinite with Bloodthirsty Conqueror (Spellbook 314-6191). The deck had that pair before and `meta.json` accepts late-game loops.

## Verdict: **NO**

It wants tokens to stay small, and the deck spends 11 cards and its commander making them bigger. It would still be NO if free.

**What would change it:** cutting most of the lords for a pure sacrifice build, or finding that your sacrifices nearly always happen with no lord or counters out. In that second case, try it over Anowon.

## Prices (own line, not a factor)

Scryfall, 2026-12-26 21:20-21:21 UTC: Arnyn $0.35 (foil $0.33) · Bastion $0.30 · Anowon $2.27 · Vito $11.53.
