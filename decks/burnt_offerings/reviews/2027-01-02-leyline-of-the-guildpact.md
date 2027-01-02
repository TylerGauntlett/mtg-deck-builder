# burnt_offerings: Leyline of the Guildpact (NO)

**STALE SYNC:** Moxfield returned HTTP 403 on 2027-01-02. The last synced list is from 2026-12-06T23:40:56.6Z.
This review uses the 100-card list the owner pasted on 2027-01-02. It shows that **Great Divide Guide** (12-22) and **Mutable Explorer** (12-30) are in, and Primal Beyond and Ingot Chewer are out.

Context: Ashling, the Limitless · bracket 2 · no budget cap · unknown rotating 4-player pod.

## Verdict

**NO.** It would be the third card that makes every land tap for any colour, and the most expensive of the three. It adds no mana, and it makes an evoke plus the keep cost at most about 1 point more likely. Still NO if it were free.

Same verdict as the 2026-11-30 forty-card batch ("closest miss among the fixers"). The deck has since added Great Divide Guide, so the case is weaker now.

## Verified text (Scryfall, fetched 2027-01-02 04:43 UTC)

> **Leyline of the Guildpact** `{G/W}{G/U}{B/G}{R/G}` Enchantment. If this card is in your opening hand, you may begin the game with it on the battlefield. Each nonland permanent you control is all colors. Lands you control are every basic land type in addition to their other types.

> **Chromatic Lantern** `{3}`: Lands you control have "{T}: Add one mana of any color." {T}: Add one mana of any color.

> **Great Divide Guide** `{1}{G}`: Each land and Ally you control has "{T}: Add one mana of any color."

Five-colour identity, legal, not a Game Changer. **Scope:** only permanents you control, always on, no targets.

## Steel-man

1. **Keep cost.** Any five lands pay {W}{U}{B}{R}{G}, including Unclaimed Territory, Secluded Courtyard, Abundant Countryside and the Mutavault tokens, which normally can't.
2. **Free in the opening seven** (7.1% of hands): perfect mana from turn 1.
3. **Maxes the colour counters.** Shinestriker draws 5 and Shimmercreep drains 5, each again on Ashling's copy. Faeburrow Elder taps for WUBRG.
4. **Convoke.** Any creature can pay any colour for Clever Concealment, Collective Inferno and Omni-Changeling.
5. It is castable with four green mana, and it survives creature wipes, which Guide does not.

## What sinks it

1. **The effect is already here twice, cheaper.** Lantern (3) and Guide (2) also tap for mana themselves. Leyline costs 4 and doesn't. A third copy does raise the chance of seeing at least one in 14 cards from 26% to 37%, so it is not worthless, but see the simulation.
2. **The keep cost is short on mana as well as colours.** Evoke {4} plus WUBRG is nine mana in one turn before discounts. Leyline fixes only the colours.
3. **Turn 4 is the first evoke.** Casting Leyline then replaces the deck's main play.
4. **Only three cards count colours** (Shinestriker, Shimmercreep, Faeburrow Elder). Ashling is red and those cards count themselves, so they already start at 2 or 3.
5. **It does nothing alone on an empty board late**, and it is not an Elemental: no evoke, copy or discount.

## Simulation

60,000 games per row, half on the play. Percent of games where the condition is met on that turn.

| Change | All five colours available with Ashling out, T6 / T7 / T8 | Evoke and keep in the same turn, T7 / T8 / T9 |
|---|---|---|
| Current list | 51 / 62 / 70 | 33.8 / 45.9 / 57.5 |
| Leyline for a card that makes no mana | 54 / 65 / 73 | 34.4 / 46.8 / 58.5 |
| Leyline for Gathering Stone | 54 / 65 / 72 | 33.6 / 45.4 / 57.0 |
| Leyline for Mutable Explorer | 54 / 64 / 72 | 33.1 / 44.9 / 56.6 |
| Leyline for Chromatic Lantern | 49 / 60 / 68 | 32.1 / 43.5 / 55.3 |
| Leyline for Timeless Lotus | 52 / 62 / 70 | 28.7 / 40.6 / 52.5 |

It helps colours by about 3 points, but the play the deck wants by 1 point at most. Every mana-slot swap tested makes that play less likely.

**Limits:** compare rows, not exact values. It plays Ashling first, then the cheapest mana pieces, allows free re-draws of hands with fewer than 2 or more than 5 lands, treats Exotic Orchard as any colour and leaves out Selvala, Springleaf Parade, Ashling, Rekindled, Risen Reef and Cavalier of Thorns. It assumes an Elemental is in hand. It does not value the larger Shinestriker and Shimmercreep triggers.

## Cuts considered

| Card | Why it stays |
|---|---|
| Gathering Stone | Closest. Discounts every evoke and finds Elementals each upkeep; the swap is slightly negative above |
| Chromatic Lantern | Same land effect for one less, and it taps for mana |
| Timeless Lotus | Pays the whole keep cost alone; the worst swap tested |
| Mutable Explorer | Adds two lands per evoke and triggers landfall (12-30) |
| A removal or protection spell | The only kind of swap that gains anything, and at most 1 point is not worth an answer |

## Community and combos

- EDHREC, 2027-01-02: Leyline isn't in the lists on Ashling's page, whose 27 enchantments go down to 1,565 decks (about 5% of 31,261). Ashling isn't among Leyline's 24 top commanders. Chromatic Lantern is in 61.7% (19,301/31,261). This agrees with the verdict.
- Commander Spellbook: baseline 0, 0 new. One combo comes within reach, with Coalition Victory, which the deck doesn't run.

## Price

$5.22 (Scryfall, 2027-01-02 04:43 UTC). Not a factor.

## Cheaper versions of the effect

Prismatic Omen `{1}{G}` ($5.15, 04:44 UTC) has the same land line for two mana. It tested the same as Leyline, within half a point, so it isn't a recommendation either. The gap is total mana, not a third fixer.

## What would change this

- **Great Divide Guide or Chromatic Lantern leaves the deck:** Leyline is worth another look, though Prismatic Omen should be compared first.
- **The deck moves to about eight or more colour-counting cards.**
- **You regularly have nine mana and still can't pay WUBRG.** That would mean colours are the real problem at your table.
